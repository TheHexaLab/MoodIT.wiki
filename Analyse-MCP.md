# Analyse MCP

`mcp-service` produit une **analyse de la santé d'un cours** (feedback) pour les gestionnaires du cours. Il agrège les statistiques réelles du cours (quiz, forums, inscriptions, réussite), les soumet à un LLM via une API **compatible OpenAI**, puis pousse le résultat au navigateur par WebSocket.

💡 Le service est en **Java / Spring Boot** (`mcp-service/build.gradle.kts`). Il ne s'agit plus de l'ancienne version FastAPI.

Voir aussi : [Architecture](Architecture), [Permissions](Permissions), [Temps-réel](Temps-réel), [Déploiement](Déploiement).

## Vue d'ensemble

| Élément | Valeur | Source |
|---|---|---|
| Port | `MCP_SERVICE_PORT` (défaut `8082`) | `mcp-service/src/main/resources/application.properties` |
| Route gateway | `/mcp/**` → mcp-service (sans strip, pas de préfixe `/api`) | `gateway/src/main/resources/application.properties` |
| Base de données | **partagée** avec core (`ddl-auto=none`, `validate` sous `prod`) : lit `Course`, `User_`, `Post`, `Attempt`… et écrit `MCP_Response`, `Audit_Log` | `application.properties`, `application-prod.properties`, `init.sql` |
| Autorisation | permission-service, `canManageCourseContent` | `permission-service/.../PermissionService.java` |

**Qui peut lancer et lire une analyse ?** Un Administrateur ou un Gardien **global**, ou un Administrateur ou un Enseignant d'un programme qui contient le cours. Le contrôle est fait **uniquement** par le permission-service (règles `mcpRule`) : mcp-service ne revérifie pas les rôles et n'utilise `X-User-Email` que pour identifier l'utilisateur courant.

## Endpoints

`controller/McpController.java`

| Méthode | Chemin | Réponse |
|---|---|---|
| GET | `/mcp/courses/{courseId}/analyses` | Historique des analyses **terminées** (`DONE`), de la plus récente à la plus ancienne : `[{ id, createdAt, strengthsCount, improvementsCount }]` |
| GET | `/mcp/analyses/{id}` | Détail : `{ id, createdAt, content, userId, courseId, author }` |
| GET | `/mcp/courses/{courseId}/pending` | `true` si l'utilisateur courant a une analyse en cours sur ce cours (réhydratation de l'UI) |
| POST | `/mcp/courses/{courseId}/analyses` | `202 Accepted` sans corps : le job est lancé. `409` si une analyse est déjà en cours pour (cours, utilisateur). |

Erreurs (`exception/GlobalExceptionHandler.java`) : `404` pour un cours, une analyse ou un utilisateur introuvable ; `403` (`ForbiddenException`) ; `409` (`AnalysisAlreadyRunningException`).

## Flux

```
POST /mcp/courses/{id}/analyses
  └─ McpService.requestAnalysis()        (transaction)
       ├─ insère MCP_Response status=PENDING  (verrou : index unique partiel)
       ├─ écrit Audit_Log  MCP_ANALYSIS_REQUEST
       └─ après commit → McpAnalysisRunner.run()   (@Async "mcpExecutor")
            ├─ progress "collecting"  → agrège CourseAnalysisContext
            ├─ progress "analyzing"   → OpenAiCompatibleMcpAnalysisClient.analyze()
            │     └─ échec → progress "fallback" → DeterministicMcpAnalysis.compute()
            ├─ content = JSON de l'analyse, status = DONE
            └─ push mcp:analysis-created
         erreur inattendue → status = FAILED, push mcp:analysis-failed
```

- **Verrou** : `CREATE UNIQUE INDEX uq_mcp_response_pending ON MCP_Response(course_id, user_id) WHERE status = 'pending'` (`init.sql`). Une pré-vérification est faite, et une `DataIntegrityViolationException` lors d'un POST concurrent est convertie en `409`.
- **Pool async** (`config/AsyncConfig.java`) : 2 à 4 threads, file de 50, préfixe `mcp-analysis-`.
- **Statuts** (`model/McpStatus.java`) : `PENDING`, `DONE`, `FAILED`. `FAILED` est rare, car un échec du LLM bascule d'abord sur le repli déterministe.

### Contexte agrégé

`CourseAnalysisContext` est rempli par `repository/CourseStatsRepository.java` et `service/mcp/CoreQuizStatsClient.java` :

| Donnée | Source |
|---|---|
| Nombre de quiz, de messages de forum, d'étudiants inscrits | SQL (`CourseStatsRepository`) |
| Échantillon de messages | 20 derniers posts du cours, tronqués à 400 caractères (`LEFT(p.content, 400)`) |
| Tentatives de quiz, étudiants distincts ayant tenté | SQL |
| Taux de réussite aux cas de test de code | `submission_test_case.passed` ; `null` si aucun test |
| Score moyen aux quiz | core : `GET /internal/quiz-stats/course/{courseId}` (`X-Internal-Token`), recalculé à la volée ; `null` si indisponible |

### Push temps réel

Les WebSockets sont hébergés par core-service. mcp-service appelle donc l'endpoint interne de core `/internal/realtime/mcp/{analysis-created|analysis-failed|analysis-progress}` avec `X-Internal-Token` (`service/mcp/McpRealtimeGateway.java`, `core-service/.../realtime/internal/RealtimeInternalController.java`). Core relaie à la room `mcp:<courseId>`. Événements reçus par le front (`frontend/src/services/appSocket.ts`) :

| Événement | Charge utile |
|---|---|
| `mcp:analysis-progress` | `courseId`, `userId`, `step` (`collecting`, `analyzing`, `fallback`) |
| `mcp:analysis-created` | `courseId`, `analysis` (résumé) |
| `mcp:analysis-failed` | `courseId`, `userId`, `reason` (message générique, sans détail interne) |

Un push raté est seulement journalisé : le résultat est déjà en base, et le front se resynchronise à la reconnexion. Voir [Temps-réel](Temps-réel).

## Construction du prompt

`service/mcp/OpenAiCompatibleMcpAnalysisClient.java`

- **Appel** : `POST {LLM_BASE_URL}/chat/completions`, `Authorization: Bearer {LLM_API_KEY}`, `temperature: 0.2`, `stream: false`, `response_format: {"type":"json_object"}`.
- **Message système** : analyste pédagogique, chaque point doit être justifié par un chiffre, réponse en français et en JSON uniquement. Il précise aussi que le texte placé entre `<<<MESSAGES>>>` et `<<<FIN_MESSAGES>>>` est une **donnée** et non une instruction.
- **Message utilisateur** : les statistiques du cours, les extraits de forum entre les délimiteurs, des règles d'interprétation, des repères de notation et le schéma JSON attendu.
- **Anonymisation** (`util/ForumTextRedactor.java`), appliquée à chaque extrait avant injection :

| Motif | Remplacé par |
|---|---|
| Courriel | `[courriel]` |
| Lien `http(s)://` ou `www.` | `[lien]` |
| `@mention` | `[mention]` |
| Numéro de 7 chiffres ou plus (téléphone, matricule) | `[numéro]` |

  Les noms et prénoms **ne sont pas** détectés (risque assumé, documenté dans la classe).

- **Analyse de la réponse** : `choices[0].message.content` est lu ; s'il contient du texte autour, le premier objet `{…}` est extrait. Les scores sont bornés à 0–100. Le **backend** décide :
  - `dimensions.content = 0` s'il n'y a aucun quiz ;
  - `success = null` sans aucune donnée de réussite ;
  - `sentiment = null` sans aucun message ;
  - `sources` (compteurs réels) est réinjecté, jamais demandé au modèle.

Format stocké dans `MCP_Response.content` (`dto/McpAnalysis.java`, miroir du type front `McpAnalysis` de `frontend/src/types/domain.ts`) :

```json
{
  "score": 78,
  "summary": "…",
  "dimensions": { "content": 85, "engagement": 70, "success": 72, "sentiment": null },
  "strengths": ["…"],
  "improvements": ["…"],
  "recommendations": ["…"],
  "sources": { "quizCount": 8, "forumMessageCount": 0, "studentCount": 25 }
}
```

## Repli déterministe

`service/mcp/DeterministicMcpAnalysis.java` est utilisé quand `analyze()` lève `McpAnalysisException` : clé absente, appel en échec ou timeout, réponse illisible. Le calcul n'utilise que les statistiques, sans appel réseau :

```
score = clamp(40 + min(quiz, 8)×4 + min(messages, 40)/2 + min(étudiants, 20), 0, 100)
```

Il génère aussi des points forts et des axes d'amélioration génériques, cohérents avec les chiffres. L'analyse aboutit donc toujours (statut `DONE`).

💡 `LLM_API_KEY` vide → le LLM n'est **pas appelé** et le repli s'applique directement.

## Configuration

| Propriété | Variable | Défaut (`application.properties`) | Défaut profil `prod` |
|---|---|---|---|
| `app.mcp.llm.base-url` | `LLM_BASE_URL` | `https://api.groq.com/openai/v1` | `http://ollama:11434/v1` |
| `app.mcp.llm.model` | `LLM_MODEL` | `llama-3.3-70b-versatile` | — |
| `app.mcp.llm.api-key` | `LLM_API_KEY` | vide (donc repli) | — |
| `app.mcp.llm.timeout-ms` | `LLM_TIMEOUT_MS` | `60000` | — |
| `app.core-service.internal-url` | `CORE_SERVICE_HOST` / `CORE_SERVICE_PORT` | `http://localhost:8081` | — |
| `app.internal.token` | `INTERNAL_TOKEN` | valeur de dev | **obligatoire**, sans repli (fail-fast) |

### LLM selon l'environnement

| Fichier | LLM | Détails |
|---|---|---|
| `docker-compose-prod.yml` | **Ollama** local (`ollama/ollama:latest`, GPU NVIDIA) | `LLM_BASE_URL=http://ollama:11434/v1`, `LLM_MODEL=qwen2.5:7b-instruct`, `LLM_TIMEOUT_MS=120000`. `ollama-init` télécharge le modèle avant le démarrage de mcp-service. Aucune donnée ne sort vers un tiers. |
| `docker-compose-hetzner.yml` | API hébergée | `LLM_BASE_URL=https://api.groq.com/openai/v1`, `LLM_MODEL=llama-3.3-70b-versatile`, `LLM_TIMEOUT_MS=60000` ; clé dans `.env.docker` (`deploy/env.docker.example`) |

⚠️ La prod utilise un modèle hébergé, mais le compose Hetzner versionné et `deploy/env.docker.example` mentionnent encore Groq. Il faut les réconcilier avec la configuration réelle ([#33](https://github.com/TheHexaLab/MoodIT/issues/33)). Avec un fournisseur externe, les extraits de forum anonymisés quittent l'infrastructure.

## Frontend

- **Composant** : `frontend/src/components/McpManagementPopup/` (`McpManagementPopup.tsx`, `types.ts`, `labels.ts`). Il est monté depuis `frontend/src/pages/Dashboard/Dashboard.tsx` et reçoit en props `courseId`, `courseLabel`, `loadAnalyses`, `loadAnalysis` et le statut en cours, entre autres.
- **API** : fonctions de `frontend/src/pages/Dashboard/dashboardApi.ts` sur `/mcp/courses/{id}/analyses` (GET/POST), `/mcp/analyses/{id}` et `/mcp/courses/{id}/pending`.
- **Résultat** : la réponse du POST ne contient pas le résultat ; il arrive par les événements `mcp:*` de `appSocket.ts`.

## Tests

| Test | Contenu |
|---|---|
| `service/McpServiceTest` | Création `PENDING` + lancement du job, `409` (pré-check et insertion concurrente), utilisateur/analyse introuvables, historique |
| `service/mcp/McpAnalysisRunnerTest` | `DONE` + push, repli déterministe sur échec LLM, `FAILED` + motif générique, ligne absente |
| `service/mcp/OpenAiCompatibleMcpAnalysisClientTest` | Bornage des scores, réinjection des sources, extraction JSON, réponse vide, erreur serveur, clé absente |
| `service/mcp/DeterministicMcpAnalysisTest` | Repli |
| `util/ForumTextRedactorTest` | Anonymisation |
| `repository/CourseStatsRepositoryTest` | Requêtes de statistiques |
| `MutatingRouteManifestTest` | Manifeste des routes (`src/test/resources/*-routes.txt`) |
| `service/mcp/LlmAnalysisEvalIT` | Évaluation du prompt contre un **vrai** LLM (tag `llm-eval`) |

```bash
cd mcp-service
./gradlew test       # exclut le tag llm-eval
./gradlew llmEval    # requiert un endpoint OpenAI-compatible (défaut http://localhost:11434/v1)
```

`llmEval` est ignoré si l'endpoint est injoignable. Réglages : `-Dmcp.eval.runs`, `-Dmcp.eval.model` (défaut `qwen2.5:7b-instruct`), `-Dmcp.eval.baseUrl`, ou `MCP_EVAL_BASE_URL` / `MCP_EVAL_MODEL`.

## ⚠️ Limites connues

- **Analyse bloquée en `PENDING`** : si le job ne se termine pas (par exemple après un redémarrage du service), la ligne reste `PENDING` et l'index unique bloque toute nouvelle analyse pour ce (cours, utilisateur). De plus, les délimiteurs `<<<MESSAGES>>>` du prompt ne sont pas neutralisés dans le texte utilisateur ([#32](https://github.com/TheHexaLab/MoodIT/issues/32)).
- **Suppression d'une analyse par son auteur** : pas encore possible, prévue ([#83](https://github.com/TheHexaLab/MoodIT/issues/83)).
