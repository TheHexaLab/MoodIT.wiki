# Exécution de code

Les questions **Code** des quiz sont corrigées par `execution-service` (Spring Boot), qui délègue toute exécution de code non fiable au bac à sable **[Piston](https://github.com/engineer-man/piston)** (API v2). Aucune exécution locale : tout passe par `PistonClient` (`execution-service/src/main/java/com/moodit/execution_service/piston/PistonClient.java`).

Voir aussi : [Architecture](Architecture), [Permissions](Permissions), [Déploiement](Déploiement), [Tests-et-CI](Tests-et-CI).

## Vue d'ensemble

| Élément | Valeur | Source |
|---|---|---|
| Port | `EXEC_SERVICE_PORT` (défaut `8085`) | `execution-service/src/main/resources/application.properties` |
| Route gateway | `/exec/**` → execution-service (sans strip) | `gateway/src/main/resources/application.properties` |
| Accès | tout utilisateur authentifié | `permission-service/.../PermissionService.java` |
| Sandbox | Piston, `PISTON_URL` (défaut `http://localhost:2000`) | `application.properties` |
| Image Piston | `piston/Dockerfile` (patchée) | |

## Endpoints

| Méthode | Chemin | Appelant | Rôle |
|---|---|---|---|
| POST | `/exec/evaluate` | frontend (bouton « Tester » de l'éditeur) | Évalue le code contre chaque harnais, renvoie un verdict par test. Sans persistance. |
| POST | `/exec/run` | frontend (bouton « play ») | Exécute le code tel quel, renvoie `stdout`/`stderr`/`exitCode`/`signal`/`compileOutput`/`timedOut`. |
| POST | `/internal/exec/evaluate` | core-service (correction d'une soumission) | Même logique que `/exec/evaluate`, authentifiée par `X-Internal-Token`. Non routée par le gateway. |

Contrôleurs : `controller/ExecutionController.java`, `controller/InternalExecutionController.java`.

**Corps de `evaluate`** (`dto/EvaluateRequest.java`, `dto/TestCaseInput.java`) :

```json
{
  "language": "Python",
  "version": null,
  "code": "def solution(x): ...",
  "testCases": [{ "name": "cas 1", "harnessCode": "return solution(2) == 4", "weight": 1 }]
}
```

Bornes : `code` ≤ 100 000 caractères, `harnessCode` ≤ 50 000, 1 à 100 `testCases`. `version` absente → `"*"` côté Piston.

**Réponse** (`dto/TestResult.java`) : `[{ name, weight, passed, detail }]`. `detail` contient un message d'échec (compilation, stderr, timeout) ; il est destiné au prof et ne doit pas être exposé à l'étudiant en passation.

**Erreurs** (`controller/GlobalExceptionHandler.java`) : langage non pris en charge → `422` ; Piston injoignable ou en erreur → `502`.

## Flux

```
Éditeur (« Tester »)  ──POST /exec/evaluate──►  gateway ──► execution-service ──► Piston /api/v2/execute
                                                                     ▲
core-service QuizService ──POST /internal/exec/evaluate (X-Internal-Token)──┘
```

- **Frontend** : `evaluateCode()` et `runCode()` dans `frontend/src/pages/Dashboard/dashboardApi.ts`.
- **Correction d'une soumission** : `QuizService.runCodeVerification()` appelle `ExecutionClient.evaluate()` (`core-service/src/main/java/com/moodit/core_service/service/ExecutionClient.java`) de façon **synchrone, hors transaction**. Si le service est injoignable ou si le nombre de verdicts ne correspond pas au nombre de harnais, `CodeVerificationUnavailableException` est levée et rien n'est persisté. Les verdicts sont stockés dans `Submission_Test_Case`.
- **Jeton interne** : `app.internal.token` = `INTERNAL_TOKEN` (identique dans core et execution-service). Jeton vide → contrôle désactivé (dev uniquement).

Chaque harnais tourne dans une **exécution Piston séparée**.

## Calcul du verdict

Logique dans `service/ExecutionService.java`.

1. Un **nonce** aléatoire est généré **par harnais** : `MOODIT_OK_` + 24 octets hex (`SecureRandom`).
2. `CodeAssembler` assemble code étudiant + harnais ; le programme assemblé n'émet le nonce (sur stderr) **que si le harnais renvoie vrai**.
3. Verdict = **réussi** si : pas de signal (timeout/OOM) **et** le nonce apparaît dans `stderr` ou `stdout`.
4. **L'exit code est ignoré** pour le verdict : un `exit(0)` anticipé n'émet pas le nonce → échec.
5. Échec de compilation (étape `compile` avec code ≠ 0) → échec, `detail` = sortie de compilation.

### SQL : sentinelles

Pour SQLite, le verdict est lu **sur la sortie**, uniquement entre les lignes `<nonce>_VERDICT_START` et `<nonce>_VERDICT_END`. Réussi si la dernière ligne non vide du bloc vaut `1`. Sentinelles absentes → échec. Tout ce que l'étudiant affiche avant est ignoré.

## Assemblage par langage (`CodeAssembler`)

Fichier : `execution-service/src/main/java/com/moodit/execution_service/assembly/CodeAssembler.java`. Les noms de langage sont normalisés (`canon()`) : `js`/`node` → `javascript`, `ts` → `typescript`, `cpp` → `c++`, `cs`/`c#` → `csharp`, `sh`/`shell` → `bash`, `golang` → `go`, `sqlite`/`sqlite3` → `sql`.

| Langage | Runtime Piston | Modèle d'isolation | Fichiers envoyés |
|---|---|---|---|
| Python | `python` | **RPC 2 processus** | `grader.py`, `student_server.py` |
| JavaScript | `javascript` | **RPC 2 processus** | `grader.js`, `student_server.js` |
| TypeScript | `typescript` | **RPC 2 processus** | `grader`, `student_server` (sans extension, compilés par Piston) |
| PHP | `php` | **RPC 2 processus** | `grader.php`, `student_server.php` |
| Bash | `bash` | **RPC** (un sous-processus par appel) | `grader.sh`, `student_server.sh` |
| JSX / TSX | `javascript` | **RPC + proxy DOM** | `main.js`, `jsx-server.js`, `react-runtime.js`, `component.tsx` |
| JSON | `javascript` | données inertes, harnais JS sur `data` | `main.js`, `submission.json` |
| HTML | `javascript` | données inertes, harnais JS sur `doc` | `main.js`, `htmlparser.js`, `submission.html` |
| Go | `go` | même programme, `main` étudiant renommé | `main.go` |
| Rust | `rust` | même programme, `main` étudiant renommé | `main.rs` |
| C | `c` | même programme, `#define main` | `main.c` |
| C++ | `c++` | même programme, `#define main` | `main.cpp` |
| C# | `csharp` | même programme, `Main` étudiant renommé | `main.cs` |
| Java | `java` | même programme, classe `__MooditMain` en premier (JEP 330) | `Main.java` |
| SQL | `sqlite3` | vues `solution1…` (lecture) ou **2 phases** (modification) | `main.sql` |

### Isolation RPC (langages interprétés)

- Le **noteur** (`grader.*`) exécute le harnais du prof **inchangé**, avec des **proxys** pour chaque fonction/classe étudiante (détectées par regex). Il contient le nonce et s'auto-supprime au démarrage.
- Le **serveur** (`student_server.*`) contient le vrai code étudiant et répond aux appels (JSON par ligne sur stdin/stdout). Il ne connaît pas le nonce.
- Identifiants internes préfixés `__moodit_` pour éviter les collisions.

Les langages compilés (Go, Rust, C, C++, C#, Java), JSON et HTML **n'utilisent pas** ce modèle : le code étudiant tourne dans le même programme que le harnais.

### SQL : deux modes

| Mode | Déclencheur | Fonctionnement |
|---|---|---|
| Lecture seule | harnais **sans** `-- @student` | Chaque requête étudiante devient une vue `solution1`, `solution2`… (`solution` = `solution1`). Le harnais prof suit, encadré par les sentinelles. |
| Modification | harnais **avec** `-- @student` | **Phase 1** (bac à sable jetable) : setup du prof (avant le marqueur) + code étudiant, puis `.dump` encadré par `<nonce>_DUMP_START/END`. **Phase 2** (noteur isolé) : rechargement du dump filtré (`CREATE TABLE`/`INSERT` des seules tables déclarées par le prof, `filterDumpToData`) + partie verdict du harnais (après le marqueur). |

Le dump est borné par `SQL_MAX_DUMP_CHARS` (défaut `524288`). En phase 2, une erreur renvoie un message générique pour ne pas exposer le harnais.

### JSX / TSX : bundle `react-runtime.js`

L'étape `jsvendor` de `execution-service/Dockerfile` (image `node:20-alpine`) bundle avec esbuild :

| Bundle | Contenu | Utilisé par |
|---|---|---|
| `/app/vendor/htmlparser.js` | `node-html-parser@6.1.13` | HTML |
| `/app/vendor/react-runtime.js` | `react@18.3.1`, `react-dom@18.3.1` (server + client + `act`), `happy-dom@14.12.3`, `@babel/standalone@7.24.7` | JSX, TSX |

Ces fichiers sont joints à la soumission (Piston n'a ni npm ni réseau). Le dossier est lu via `app.vendor-dir` (défaut `/app/vendor`). Le serveur JSX transpile `component.tsx` (Babel, presets `react` + `typescript`), rend ou monte `Composant` dans happy-dom. Le noteur expose au harnais `html`, `render`, `mount`, `click`, `fireEvent` et des proxys de nœuds DOM.

## Limites envoyées à Piston

`PistonClient.execute()` envoie `run_timeout` et `compile_timeout` ; les autres limites sont celles par défaut de Piston.

| Propriété | Variable | Défaut |
|---|---|---|
| `app.piston.run-timeout-ms` | `PISTON_RUN_TIMEOUT_MS` | `3000` |
| `app.piston.compile-timeout-ms` | `PISTON_COMPILE_TIMEOUT_MS` | `10000` |
| `app.piston.http-timeout-ms` (client HTTP) | `PISTON_HTTP_TIMEOUT_MS` | `20000` |

Côté `/exec/run`, la sortie brute est tronquée à 20 000 caractères ; les messages `detail` sont tronqués à 2 000.

## Runtimes installés

Le conteneur one-shot `piston-init` (`docker-compose-prod.yml`, `docker-compose-hetzner.yml`) installe les paquets puis vérifie la présence de chaque runtime :

| Paquet Piston | Runtime(s) exposé(s) |
|---|---|
| `python:3.12.0` | `python` |
| `node:20.11.1` | `javascript` (sert aussi JSON, HTML, JSX, TSX) |
| `typescript:5.0.3` | `typescript` |
| `bash:5.2.0` | `bash` |
| `php:8.2.3` | `php` |
| `go:1.16.2` | `go` |
| `rust:1.68.2` | `rust` |
| `gcc:10.2.0` | `c`, `c++` |
| `mono:6.12.0` | `csharp` |
| `java:15.0.2` | `java` |
| `sqlite3:3.36.0` | `sqlite3` |

`execution-service` ne démarre qu'après la fin de `piston-init` (`condition: service_completed_successfully`). Les paquets sont persistés dans le volume `piston_data`.

## Image Piston patchée

`piston/Dockerfile` part de `ghcr.io/engineer-man/piston:latest` et relève la limite de `body-parser` à **32 Mo** : la limite par défaut (100 Ko) rejette les soumissions qui embarquent `htmlparser.js` ou `react-runtime.js`.

```dockerfile
RUN sed -i "s/body_parser.json()/body_parser.json({ limit: '32mb' })/" /piston_api/src/index.js
```

## Résumé de `ISOLATION.md`

`execution-service/ISOLATION.md` documente le modèle d'isolation. Points clés :

- **Modèle par groupe** : RPC 2 processus (Python, JS, TS, PHP, Bash), RPC + proxy DOM (JSX, TSX), données inertes (JSON, HTML), source absente au runtime (compilés), isolation 2 phases (SQL).
- **Dépendances fragiles** à revérifier après toute mise à jour de Piston ou d'un runtime :
  - sous-processus autorisés dans le sandbox isolate ;
  - `child.stdout._handle.fd` (interne Node non documenté) pour la lecture synchrone en JS/TS/JSX ;
  - compilation TS de fichiers sans extension ;
  - sémantique `unlink` pour `grader.sh` ;
  - absence de la source des langages compilés dans le dossier d'exécution.
- **Résiduel** : un étudiant qui connaît déjà la sortie attendue (cas de test visibles) peut la produire. Mitigation : cas de test cachés.

## ⚠️ Limites connues

- **Forgerie de verdict en Python / C / C++** : le verdict peut être obtenu sans résoudre l'exercice ([#22](https://github.com/TheHexaLab/MoodIT/issues/22)).
- **Nonce lisible** depuis le code étudiant dans les langages compilés, en SQL et en Bash ([#23](https://github.com/TheHexaLab/MoodIT/issues/23)).
- **Piston tourne en `privileged: true`** (requis par isolate) dans les fichiers compose ([#24](https://github.com/TheHexaLab/MoodIT/issues/24)).

## Ajouter un langage

1. **Assembleur** : dans `CodeAssembler`, ajouter l'alias dans `canon()`, un `case` dans `assemble()` (avec émission du nonce si le harnais réussit) et dans `assembleRun()`. Préférer le modèle RPC pour un langage interprété.
2. **Piston** : ajouter le paquet à la boucle `for pkg in …` **et** le runtime à la boucle de vérification `for l in …` de `piston-init`, dans `docker-compose-prod.yml` et `docker-compose-hetzner.yml`.
3. **Base de données** : ajouter une ligne dans `Language` (`init.sql`) avec `start_code_template`, `harness_template` et, au besoin, `harness_language_id`. Voir [Base-de-données](Base-de-données).
4. **Tests** : cas unitaires dans `CodeAssemblerTest` et cas réels dans `ExecutionIntegrationTest`.
5. Si le langage a besoin d'une librairie JS, l'ajouter à l'étape `jsvendor` du `Dockerfile`.

## Tests

| Type | Commande | Piston requis |
|---|---|---|
| Unitaires (structure des programmes assemblés, Piston mocké) | `./gradlew test` | non |
| Intégration (`ExecutionIntegrationTest`) | `./gradlew test --tests "*ExecutionIntegrationTest"` | oui |
| Scripts manuels SQL | `execution-service/scripts/README.md` | oui |

Variables lues par `ExecutionIntegrationTest` :

| Variable | Défaut | Effet |
|---|---|---|
| `PISTON_URL` | `http://localhost:2000` | URL de Piston |
| `PISTON_REQUIRED` | `false` | `true` → précondition manquante = **échec** (CI) ; sinon le test est **ignoré** |
| `APP_VENDOR_DIR` | `/nonexistent-vendor` | Dossier contenant `react-runtime.js` ; sans lui, les cas JSX/TSX sont ignorés |

Exécution locale, en reprenant le job `integration` de `.github/workflows/tests.yml` :

```bash
# À la racine du dépôt. Les variables de port doivent résoudre pour que compose valide le fichier.
touch .env.docker
export FRONTEND_PORT=5173 GATEWAY_PORT=8080 POSTGRES_USER=postgres POSTGRES_DB=moodit_db
docker compose -f docker-compose-prod.yml -f docker-compose-ci.yml up -d --build piston
docker compose -f docker-compose-prod.yml -f docker-compose-ci.yml run --rm piston-init

# Bundle react-runtime.js (cas JSX/TSX)
docker build --target jsvendor -t moodit-jsvendor execution-service
cid=$(docker create moodit-jsvendor); mkdir -p vendor-ci
docker cp "$cid:/out/." vendor-ci/; docker rm "$cid"

cd execution-service
PISTON_URL=http://localhost:2000 APP_VENDOR_DIR="$PWD/../vendor-ci" PISTON_REQUIRED=true \
  ./gradlew test --tests "*ExecutionIntegrationTest"
```

`docker-compose-ci.yml` publie le port `2000` de Piston sur l'hôte.
