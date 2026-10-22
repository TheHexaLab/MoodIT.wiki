# Tests et CI — MoodIT

> Comment lancer les tests de chaque service, quels types de tests existent, et ce que vérifie l'intégration continue (GitHub Actions).
>
> Voir aussi : [Installation](Installation) · [Contribuer](Contribuer) · [Déploiement](Déploiement)

---

# Table des matières

1. [Vue d'ensemble](#1-vue-densemble)
2. [Services Java (Gradle)](#2-services-java-gradle)
3. [Frontend (Vitest, ESLint, tsc)](#3-frontend-vitest-eslint-tsc)
4. [Tests E2E (Playwright)](#4-tests-e2e-playwright)
5. [Bruno](#5-bruno)
6. [Workflows GitHub Actions](#6-workflows-github-actions)
7. [Trous connus](#7-trous-connus)

---

# 1. Vue d'ensemble

| Module | Outil | Commande | Dans la CI ? |
|---|---|---|---|
| `auth-service` | JUnit 5 / Spring Boot Test | `./gradlew test` | ✅ |
| `core-service` | JUnit 5, `@WebMvcTest`, `@DataJpaTest` (H2), Testcontainers | `./gradlew test`, `./gradlew integrationTest` | ✅ (les deux) |
| `execution-service` | JUnit 5 + intégration Piston réel | `./gradlew test` | ✅ (+ job Piston) |
| `gateway` | JUnit 5 / Spring Boot Test | `./gradlew test` | ✅ |
| `mcp-service` | JUnit 5, H2, éval LLM opt-in | `./gradlew test`, `./gradlew llmEval` | ✅ (`test` seulement) |
| `permission-service` | JUnit 5, `@DataJpaTest` (H2) | `./gradlew test` | ❌ |
| `voice-service` | JUnit 5 | `./gradlew test` | ❌ |
| `frontend` | Vitest (jsdom), ESLint, `tsc` | `npm run test`, `npm run lint` | ✅ |
| `frontend/e2e` | Playwright | `npm run e2e` | ❌ |

Les Dockerfiles de prod font `bootJar` / `vite build` : ils **ne lancent pas** les tests. La CI est le seul filet avant fusion (commentaires de `.github/workflows/tests.yml`).

---

# 2. Services Java (Gradle)

Chaque service est un projet Gradle indépendant. Depuis le dossier du service :

```bash
./gradlew test
```

Windows :

```powershell
.\gradlew.bat test
```

Rapport HTML : `<service>/build/reports/tests/test/index.html`.

> 💡 Linux/macOS : `chmod +x ./gradlew` si « Permission denied » (fichier committé sans bit exécutable).

## 2.1 Types de tests

| Type | Annotation / outil | Où | BD |
|---|---|---|---|
| Unitaire | `@ExtendWith(MockitoExtension.class)`, tests purs | tous les services | aucune |
| Contrôleur (slice web) | `@WebMvcTest` + MockMvc | auth-service, core-service | aucune |
| Repository (slice JPA) | `@DataJpaTest` + H2 | core-service (`repository/`, `*IT` de `service/`), permission-service (`MembershipRepositoryTest`, schéma `src/test/resources/membership-schema.sql`) | H2 en mémoire |
| JDBC | H2 | mcp-service (`CourseStatsRepositoryTest`) | H2 |
| Contexte complet | `@SpringBootTest` | `CoreServiceApplicationTests`, `GatewayApplicationTests`, `PermissionServiceApplicationTests` | Postgres réel pour core-service (datasource ouverte au démarrage, cf. commentaire de `tests.yml`) ; permission-service utilise la même datasource Postgres (non exercé en CI) |
| Intégration Postgres | Testcontainers, `@Tag("integration")` | core-service (`AuditLogSearchPlanIT`) | conteneur Postgres (Docker requis) |
| Intégration Piston | variables `PISTON_URL` / `PISTON_REQUIRED` | execution-service (`ExecutionIntegrationTest`) | — |
| Éval LLM | `@Tag("llm-eval")` | mcp-service (`LlmAnalysisEvalIT`) | — |
| Manifestes de routes | introspection Spring | `MutatingRouteManifestTest` (core, mcp, execution) + `RouteCoverageTest` (permission-service) | — |

> 💡 Les classes `ProgramServiceDeleteProgramIT` et `QuizServiceSubmitIT` (core-service) sont des `@DataJpaTest` H2 malgré le suffixe `IT` : elles tournent dans `./gradlew test`. Seul le tag `integration` est exclu.

## 2.2 core-service

```bash
./gradlew test              # unitaires + @WebMvcTest + @DataJpaTest (H2), sans Docker
./gradlew integrationTest   # Testcontainers (tag "integration"), Docker requis
```

- `tasks.test` exclut le tag `integration` ; la tâche `integrationTest` l'inclut et réutilise le classpath de `test` (`core-service/build.gradle.kts`).
- `AuditLogSearchPlanIT` garde le plan de recherche trigram (`pg_trgm`) contre les régressions.
- `CoreServiceApplicationTests` (`@SpringBootTest`) ouvre la datasource : il faut un Postgres sur `localhost:5432` (en local : `docker compose -f docker-compose-dev.yml up -d`). Les valeurs `.env` sont lues via `spring.config.import`.

## 2.3 execution-service

```bash
./gradlew test   # unitaires ; ExecutionIntegrationTest est IGNORÉ si Piston est injoignable
```

Pour exécuter réellement l'intégration (Piston démarré comme en [Installation § 7.2](Installation#72-exécution-de-code-execution-service--piston)) :

```bash
PISTON_URL=http://localhost:2000 PISTON_REQUIRED=true ./gradlew test --tests "*ExecutionIntegrationTest"
```

| Variable | Effet |
|---|---|
| `PISTON_URL` | Défaut `http://localhost:2000` |
| `PISTON_REQUIRED` | `false`/absent : précondition manquante → test **ignoré** (`assumeTrue`). `true` : précondition manquante → test **en échec** (empêche un gate de sécurité de passer « à vide ») |
| `APP_VENDOR_DIR` | Dossier des bundles JS ; absent → cas JSX/TSX/HTML ignorés |

Ces tests exécutent le vrai code assemblé contre Piston et vérifient notamment que l'isolation RPC des langages interprétés tient (une réponse fausse qui tente d'extraire le nonce échoue). Scripts manuels complémentaires pour le SQL : `execution-service/scripts/README.md`.

## 2.4 mcp-service

```bash
./gradlew test      # exclut le tag "llm-eval"
./gradlew llmEval   # éval du prompt contre un vrai Ollama (opt-in, non déterministe)
```

`llmEval` vise `mcp.eval.baseUrl` (défaut `http://localhost:11434/v1`) et est **ignoré** si l'endpoint est injoignable. Réglages : `-Dmcp.eval.runs=5`, `-Dmcp.eval.model=...`, `-Dmcp.eval.baseUrl=...` (Javadoc de `LlmAnalysisEvalIT`).

## 2.5 Manifestes de routes (core, mcp, execution → permission)

- `MutatingRouteManifestTest` (dans core, mcp, execution) génère par introspection `src/test/resources/mutating-routes.txt` (POST/PUT/PATCH/DELETE) et `readable-routes.txt` (GET). Le test **échoue si le fichier committé est périmé** et le régénère : il suffit de committer le fichier mis à jour.
- `RouteCoverageTest` (permission-service) lit ces manifestes et échoue si une route mutante n'a pas de règle dans `PermissionService#buildRules()` (moteur en default-DENY), ou si un GET n'est ni gaté ni déclaré public.

> ⚠️ permission-service n'étant pas dans la matrice CI, `RouteCoverageTest` ne tourne qu'en local ([#89](https://github.com/TheHexaLab/MoodIT/issues/89)). Le lancer après tout ajout de route : voir [Permissions](Permissions).

---

# 3. Frontend (Vitest, ESLint, tsc)

Depuis `frontend/` :

| Commande | Script `package.json` | Rôle |
|---|---|---|
| `npm run test` | `vitest run` | Tests unitaires/composants, une passe |
| `npm run test:watch` | `vitest` | Mode watch |
| `npm run lint` | `eslint . --max-warnings 0` | Lint **bloquant** : aucune erreur ni warning toléré |
| `npx tsc --noEmit -p tsconfig.json` | — | Typecheck (commande de la CI) |
| `npm run build` | `tsc -b && vite build` | Build de prod (typecheck inclus) |

Configuration Vitest : `frontend/vitest.config.ts` (séparée de `vite.config.ts`) — environnement `jsdom`, `globals: true`, fichiers `src/**/*.{test,spec}.{ts,tsx}`. Bibliothèques : `@testing-library/react`, `@testing-library/dom`.

---

# 4. Tests E2E (Playwright)

Référence : `frontend/e2e/README.md` et `frontend/playwright.config.ts`. Couvrent aujourd'hui le **vocal chiffré de bout en bout** (`frontend/e2e/voice/`). L'audio est vérifié en mesurant le niveau sonore des flux reçus : un signal prouve un audio **déchiffré**.

## 4.1 Configuration

| Paramètre | Valeur |
|---|---|
| `testDir` | `./e2e` |
| `globalSetup` | `./e2e/setup/global-setup.ts` (crée `e2e_alice`, `e2e_bob`, `e2e_carol` `@e2e.test`, les inscrit au programme 1 / cours 1, révoque leurs anciens appareils, enregistre les sessions dans `e2e/.auth/`) |
| `baseURL` | `E2E_BASE_URL` ou `http://localhost:5173` |
| Parallélisme | `fullyParallel: false`, `workers: 1` (salons et comptes partagés) |
| Timeouts | test 90 s, `expect` 15 s |
| Projets | `chromium`, `msedge` (canal Edge installé), `firefox` — micro/caméra simulés |
| Rapports | `e2e/report` (HTML), `e2e/results` (traces/captures en échec) |

Pas de `webServer` : la stack doit être lancée à la main.

## 4.2 Prérequis (une fois)

```bash
cd frontend
npx playwright install chromium firefox
docker exec -i moodit_postgres psql -U postgres -d moodit_db < e2e/setup/dev-db.sql
```

- `e2e/setup/dev-db.sql` (dev uniquement, idempotent) : crée `Device_Key` si absente, l'établissement `e2e.test`, et donne le rôle Enseignant du programme 1 à `e2e_carol`. **Rejouer après le premier `npm run e2e`** (le compte n'existe pas avant).
- `.env` (racine) : `DEV_FIXED_2FA_CODE=000000` (voir [Installation § 2.4](Installation#24-code-2fa-fixe-dev-uniquement)), plus `LIVEKIT_API_KEY` / `LIVEKIT_API_SECRET` (lus par `e2e/setup/livekit-admin.ts` pour vider le salon avant chaque test).

## 4.3 Lancer

1. `docker compose -f docker-compose-dev.yml up -d` (Postgres + LiveKit).
2. `./gradlew bootRun` dans permission-service, auth-service, core-service, voice-service, gateway (vocal activé : [Installation § 7.1](Installation#71-vocal-voice-service--livekit)).
3. `npm run dev` dans `frontend/`.
4. `npm run e2e`, puis `npm run e2e:report` pour le rapport HTML.

Variables de surcharge : `E2E_BASE_URL`, `E2E_PROGRAM_ID`, `E2E_COURSE_ID`, `E2E_PROGRAM_NAME`, `E2E_VOICE_CHANNEL`.

## 4.4 Contenu et limites

| Fichier | Couvre |
|---|---|
| `voice-e2ee.spec.ts` | 2 comptes s'entendent ; arrivée/départ d'un 3e (rotation de clés) ; même compte dans 2 navigateurs ; Chrome + Edge |
| `voice-trust.spec.ts` | Code de sécurité identique + « vérifié » ; révocation d'un appareil → éjection en direct |
| `voice-moderation.spec.ts` | Server-mute, expulsion, refus 403/404, fermeture du salon à la suppression du canal |
| `voice-video.spec.ts` | Caméra, partage d'écran, déchiffrement d'une vidéo déjà en cours |

- **Firefox** : le Firefox de Playwright n'établit pas la connexion WebRTC avec le LiveKit de dev ; tests vocaux ignorés sur ce projet.
- **Edge** : l'aperçu local de la fausse caméra est instable (`voice-video.spec.ts`).

> ⚠️ Playwright n'est pas exécuté en CI ([#89](https://github.com/TheHexaLab/MoodIT/issues/89)).

---

# 5. Bruno

Collections au format YAML OpenCollection dans `bruno/` — tests manuels, non exécutés en CI.

| Collection | Contenu | Remarques |
|---|---|---|
| `bruno/tests_core-service` | Dossiers `Programs`, `courses`, `forums`, `Users`, `Roles`, `establishments` ; URL `{{baseUrl}}/...` | Aucun environnement committé : définir `baseUrl` localement. En dev, le gateway accepte un JWT en `Authorization: Bearer` (`ALLOW_LEGACY_TOKEN`, défaut `true`) |
| `bruno/tests_services` | `ws_connect` (WebSocket `ws://localhost:8081/ws?token=PASTE_JWT_HERE`, commandes `join`/`leave` documentées), `ws_dev_*`, `test_gateway`, `test_service_central`, `test_service_authentification` | ⚠️ `test_*` visent `/gateway/test`, `/api/test`, `/auth/test` et `ws_dev_*` visent `/dev/ws/**` : aucun de ces endpoints n'existe plus dans le code |

---

# 6. Workflows GitHub Actions

| Fichier | Nom | Déclencheur | Présent sur |
|---|---|---|---|
| `.github/workflows/tests.yml` | `Tests` | `pull_request`, `push` sur `main` | `main` et `feature/voice-chat-prototype` (identiques) |
| `.github/workflows/project-dates.yml` | `Dates du Kanban` | `schedule` toutes les 30 min, `workflow_dispatch` | `main` |
| `.github/workflows/pr-labels.yml` | `Labels de PR` | `pull_request_target` | `main` |

## 6.1 `tests.yml`

### Job `gradle` — matrice

- `service: [auth-service, core-service, execution-service, gateway, mcp-service]`, `fail-fast: false`.
- **Absents de la matrice : `permission-service` et `voice-service`** ([#89](https://github.com/TheHexaLab/MoodIT/issues/89)).
- Conteneur de service `postgres:16` (`moodit_db` / `postgres` / `postgres`, port 5432) pour `CoreServiceApplicationTests`.
- JDK 25 Temurin (`actions/setup-java@v4`, cache Gradle).
- `chmod +x ./gradlew && ./gradlew test --no-daemon --console=plain`.
- core-service seulement : `./gradlew integrationTest` (Testcontainers).
- Artefact `test-results-<service>` (rapport HTML), publié même en échec.

### Job `frontend`

Node 22 (`actions/setup-node@v4`, cache npm) → `npm ci` → `npx tsc --noEmit -p tsconfig.json` → `npm run test` → `npm run lint`.

### Job `integration` — execution-service contre un vrai Piston

1. `touch .env.docker`, puis `docker compose -f docker-compose-prod.yml -f docker-compose-ci.yml up -d --build piston` et `run --rm piston-init` (variables bidon `FRONTEND_PORT`, `GATEWAY_PORT`, `POSTGRES_USER`, `POSTGRES_DB` pour l'interpolation).
2. Build de l'étape `jsvendor` de `execution-service/Dockerfile` et copie du bundle dans `vendor-ci/`.
3. `./gradlew test --tests "*ExecutionIntegrationTest"` avec `PISTON_URL=http://localhost:2000`, `APP_VENDOR_DIR=<workspace>/vendor-ci`, `PISTON_REQUIRED=true`.
4. Artefact `integration-results`.

## 6.2 `project-dates.yml` — « Dates du Kanban »

Remplit les champs **Start date** / **Target date** des issues selon leur statut dans le projet « MoodIT Kanban » (organisation `TheHexaLab`, projet n° 1), pour la vue Roadmap. Script : `.github/scripts/project_dates.py`.

| Statut | Action |
|---|---|
| In progress / In review / Done, Start date vide | Start date = aujourd'hui |
| Done, Target date vide | Target date = aujourd'hui |
| In progress / In review, Target date remplie | Target date effacée (tâche rouverte) |

- Dates en fuseau `America/Toronto`.
- Requiert le secret `MOODIT_PROJECT_TOKEN` (lecture des Projects de l'organisation + écriture des issues) ; `GITHUB_TOKEN` ne suffit pas. Échec explicite si absent.
- `workflow_dispatch` accepte `dry_run` (simulation).

## 6.3 `pr-labels.yml` — « Labels de PR »

Fusionné dans `main` (PR #104). Pose automatiquement :

- le **service touché** via `actions/labeler@v5` et `.github/labeler.yml` (`frontend`, `gateway`, `auth-service`, `core-service`, `permission-service`, `execution-service` (+ `piston/**`), `mcp-service`, `voice-service` (+ `deploy/livekit*.yaml`), `ci`, `migration BD`, …), avec `sync-labels: true` ;
- la **taille** selon lignes ajoutées + supprimées : `taille XS` (< 10), `S` (< 100), `M` (< 500), `L` (< 1000), `XL` ;
- le **type** (`feat`, `fix`, `refactor`, `docs`, `test`, `chore`) d'après le préfixe du titre (`feat: …`, `fix(core): …`) ou, à défaut, de la branche (`feat/…`), avec alias (`feature`→`feat`, `hotfix`→`fix`, `ci`→`chore`, …).

`pull_request_target` est utilisé pour pouvoir écrire les labels ; aucun code de la PR n'est extrait ni exécuté. Les labels d'état de revue restent manuels. Voir [Contribuer](Contribuer).

---

# 7. Trous connus

| Trou | Conséquence | Issue |
|---|---|---|
| `permission-service` et `voice-service` hors matrice | Leurs tests (dont `RouteCoverageTest`) ne bloquent pas une PR | [#89](https://github.com/TheHexaLab/MoodIT/issues/89) |
| Playwright non exécuté en CI | Régressions du vocal détectées seulement en local | [#89](https://github.com/TheHexaLab/MoodIT/issues/89) |
| Pas de staging | Les images ne sont validées qu'en prod | [#91](https://github.com/TheHexaLab/MoodIT/issues/91) |
| Migrations non testées automatiquement | Écart `init.sql` / `migrations/` non détecté | [#96](https://github.com/TheHexaLab/MoodIT/issues/96) |
| `ddl-auto` de core sans effet | Aucune validation du schéma au démarrage de core | [#27](https://github.com/TheHexaLab/MoodIT/issues/27) |
