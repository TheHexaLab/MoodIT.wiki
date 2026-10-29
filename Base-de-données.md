# Base de données

MoodIT utilise **une seule base PostgreSQL 16** partagée par `core-service`, `auth-service`, `permission-service` et `mcp-service`. Le schéma est défini à la main dans `init.sql` ; aucun outil de migration n'est encore en place.

---

## 1. Conteneur PostgreSQL

| Élément | Valeur | Source |
|---|---|---|
| Image | `postgres:16` | `docker-compose-dev.yml`, `docker-compose-prod.yml`, `docker-compose-hetzner.yml`, CI (`.github/workflows/tests.yml`) |
| Conteneur | `moodit_postgres` | compose |
| Fuseau | `TZ` et `PGTZ` = `America/Toronto` | compose |
| Identifiants | `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` (défaut `moodit_db`) | `.env` / `.env.docker` |
| Port hôte | `${POSTGRES_PORT}` (dev seulement ; non publié en prod/Hetzner) | compose |
| Volume | `postgres_data` → `/var/lib/postgresql/data` | compose |
| Initialisation | `./init.sql` → `/docker-entrypoint-initdb.d/init.sql` | compose |
| Healthcheck | `pg_isready` toutes les 5 s | compose |

Connexion des services : `jdbc:postgresql://${POSTGRES_HOST:localhost}:${POSTGRES_PORT:5432}/${POSTGRES_DB:moodit_db}` (Hikari, 10 connexions max ; 5 pour `mcp-service`, qui fige aussi la session en UTC : `connection-init-sql=SET TIME ZONE 'UTC'`).

> ⚠️ `init.sql` n'est exécuté par l'image Postgres **que si le volume est vide**. Modifier `init.sql` n'a aucun effet sur une base existante : il faut appliquer une migration (§4) ou recréer le volume en dev (`docker compose -f docker-compose-dev.yml down -v`, ce qui **efface toutes les données**).

---

## 2. `init.sql` : schéma et données de démo

Le fichier (~1 700 lignes) contient, dans l'ordre :

1. les `CREATE TABLE` (avec contraintes, `CHECK`, clés étrangères) ;
2. les index (FK, index composites, index partiels uniques, index GIN trigram) — `CREATE EXTENSION IF NOT EXISTS pg_trgm` ;
3. les **données de départ** (démo UdeS / Faculté de génie).

### Tables par domaine

| Domaine | Tables | Notes |
|---|---|---|
| Comptes | `User_`, `Pending_Registration` | `User_` = comptes confirmés (hash du mot de passe, `active_token_hash`, champs 2FA, verrous, champs `reset_*`, `settings`, `avatar_color`). Voir [Authentification](Authentification) |
| Rôles | `Role`, `User_Role`, `User_Program_Role` | `Role.program_assignable` / `global_assignable`. `User_Role` = rôle global, `User_Program_Role` = rôle dans un programme. Voir [Permissions](Permissions) |
| Établissements et programmes | `Establishment`, `Program`, `User_Program`, `program_course` | `Establishment.domain_email` UNIQUE + `CHECK` regex ; `Program` UNIQUE `(code, cohort, establishment_id)` ; `User_Program` = abonnement |
| Cours | `Course`, `Enrollment` | `Enrollment` UNIQUE `(user_id, course_id)` |
| Forums | `F_Type`, `Forum`, `Post`, `Vote` | `F_Type` : `Discussion` (chat), `Thread` (sujets + réponses), `Voice` (salon vocal). `Post.post_parent_id` auto-référence. `Vote.value_ ∈ {-1, 1}`, porte **soit** `post_id` **soit** `quiz_id` (`CHECK`) |
| Quiz | `Quiz`, `Q_Type`, `Question`, `Answer`, `Drag_Item`, `Language`, `Test_Case` | `Q_Type` : Vrai/Faux, Choix unique, Choix multiple, Remise en ordre, Association, Code. `Language` : gabarits `start_code_template` / `harness_template`, `harness_language_id` auto-référence. Voir [Exécution-de-code](Exécution-de-code) |
| Tentatives | `Attempt`, `Submission`, `Submission_Test_Case` | `Attempt.status` (défaut `done`) ; index partiel `uq_attempt_pending` : une seule tentative `pending` par `(quiz, user)` |
| Analyse MCP | `MCP_Response` | `status` ∈ `pending`/`done`/`failed` ; index partiel `uq_mcp_response_pending` (une analyse en cours par `(cours, user)`). Voir [Analyse-MCP](Analyse-MCP) |
| Vocal chiffré | `Device_Key` | Clés **publiques** d'appareil (`device_id` UUID UNIQUE, `sign_pub`, `dh_pub`, `dh_sig`, `revoked_at`) ; jamais effacées, seulement révoquées. Voir [Salons-vocaux](Salons-vocaux) |
| Audit | `Audit_Log` | Append-only, actions de **gestion** ; `actor_email` en instantané (pas de FK) ; 3 index GIN trigram (`summary`, `actor_email`, `details`) pour la recherche `LIKE '%…%'` |

Suppression : la plupart des FK sont `ON DELETE CASCADE` (ex. supprimer un `Program` supprime ses `User_Program`, `User_Program_Role`, `program_course`). Exceptions : `Forum.f_type_id`, `Question.language_id`, `Question.q_type_id`, `Language.harness_language_id` (sans cascade).

### Données de démo

| Donnée | Contenu |
|---|---|
| `Establishment` | Université de Sherbrooke (`usherbrooke.ca`), Cégep de Victoriaville (`cegepvicto.ca`) — seuls domaines autorisés à s'inscrire |
| `Program` | Génie informatique (`GIN`, cohorte `71`) |
| `Role` | `Enseignant`, `Administrateur`, `Gardien` |
| `User_` | `admin`, `rosie1234`, `mich1234` (`@usherbrooke.ca`) avec des `password_hash` factices (`hash.pour.tester…`) : connexion impossible par le parcours normal |
| `User_Role` | `admin` → Gardien, `mich1234` → Administrateur |
| `Course` | `MAT115`, `GIF201`, et trois cours de démo MCP (`MCP100`, `MCP200`, `MCP150`) |
| `Forum` | Un forum `Discussion`, un `Thread` et un `Voice` générés pour **chaque** cours (`INSERT … SELECT FROM Course`) |
| `Language` | 16 langages (Python, JavaScript, TypeScript, SQL, Java, C, C++, C#, Bash, HTML, Rust, PHP, JSX, TSX, JSON, Go) |
| Quiz, questions, tentatives | Quiz de démo (tous les types sauf code ; questions de code multi-langages) |

> 💡 Les commentaires de `init.sql` nomment encore le rôle 3 « Superadministrateur » ; la valeur insérée est `Gardien`.

---

## 3. Gestion du schéma par les services (`ddl-auto`)

| Service | Sans profil / `dev` | `prod` | Source |
|---|---|---|---|
| `auth-service` | `none` | `validate` | `application.properties`, `application-prod.properties` |
| `permission-service` | `none` | `validate` | idem |
| `core-service` | non défini → `none` sur Postgres (`create-drop` sur H2, pour les tests `@DataJpaTest`) | `validate` | `application-prod.properties` |
| `mcp-service` | `none` (« ne possède pas le schéma ») | `validate` | idem |
| `execution-service`, `voice-service`, `gateway` | pas de base | — | — |

Aucun service ne modifie le schéma : il vient de `init.sql` et de `migrations/`. En prod, `validate` fait vérifier par Hibernate, au démarrage, que chaque table et colonne des entités existe ; sinon le service refuse de démarrer ([#27](https://github.com/TheHexaLab/MoodIT/issues/27)).

Le job CI `schema` (`.github/workflows/tests.yml`) le vérifie sur chaque PR : il crée une base Postgres avec `init.sql` puis rejoue toutes les migrations, et démarre `auth-service`, `core-service`, `mcp-service` et `permission-service` en profil prod. Une migration oubliée fait échouer le job.

> 💡 Les préfixes `%dev.` / `%prod.` (syntaxe **Quarkus**, ignorée par Spring Boot) subsistent sur des niveaux de journalisation dans `core-service`, `mcp-service` et `execution-service`, sans effet.

---|---|---|---|
| `auth-service` | `none` | `validate` | `application.properties`, `application-prod.properties` |
| `permission-service` | `none` | `validate` | idem |
| `mcp-service` | `none` (toujours ; « ne possède pas le schéma ») | non surchargé → `none` | `application.properties` |
| `core-service` | **non défini** (voir ci-dessous) | **non défini** | `application.properties` |
| `execution-service`, `voice-service`, `gateway` | pas de base | — | — |

`core-service/src/main/resources/application.properties` contient :

```properties
%dev.spring.jpa.hibernate.ddl-auto=update
%prod.spring.jpa.hibernate.ddl-auto=validate
```

La syntaxe `%profil.` vient de **Quarkus** ; Spring Boot ne la reconnaît pas et ces clés sont ignorées. Core tourne donc avec la valeur par défaut de Spring Boot pour une base non embarquée (`none`) : ni `update` en dev, ni `validate` en prod — contrairement à ce qu'affirment les en-têtes des migrations ([#27](https://github.com/TheHexaLab/MoodIT/issues/27)). Les mêmes préfixes `%dev.` / `%prod.` apparaissent sur des niveaux de journalisation dans `core-service`, `mcp-service` et `execution-service`, sans effet non plus.

> 💡 La bonne pratique déjà suivie par `auth-service` et `permission-service` : `ddl-auto=none` dans `application.properties`, `validate` dans `application-prod.properties`.

---

## 4. Migrations (`migrations/`)

Scripts SQL **manuels**, idempotents (`IF NOT EXISTS`, élargissement de colonne), à appliquer **une fois** sur une base existante **avant** de déployer l'image qui en dépend.

| Fichier | Effet | Service concerné |
|---|---|---|
| `2026-07-12_audit_log.sql` | `pg_trgm`, table `Audit_Log` (+ colonne `details` si absente), index | `core-service` |
| `2026-07-14_hash_codes.sql` | `verification_code` / `reset_code` passés de `VARCHAR(6)` à `VARCHAR(64)` (codes HMAC) | `auth-service` |
| `2026-10-12_device_key.sql` | table `Device_Key` + index | `core-service` |

Application (commande documentée dans chaque script) :

```bash
psql "$DATABASE_URL" -f migrations/2026-10-12_device_key.sql
```

Depuis l'hôte, via le conteneur :

```bash
docker exec -i moodit_postgres psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" < migrations/2026-10-12_device_key.sql
```

Règles :

- Toute modification de schéma doit être faite **à deux endroits** : `init.sql` (bases neuves) **et** un nouveau fichier `migrations/AAAA-MM-JJ_sujet.sql` (bases existantes).
- Rien n'enregistre quelles migrations ont été appliquées : tenir le suivi lors du déploiement (voir [Déploiement](Déploiement)).

Plan : remplacer ce mécanisme par **Flyway** (versionnement et application automatique au démarrage) ([#96](https://github.com/TheHexaLab/MoodIT/issues/96)).

---

## 5. pgAdmin

Service `pgadmin` de `docker-compose-dev.yml` uniquement (absent des compose de prod) :

| Élément | Valeur |
|---|---|
| Image | `dpage/pgadmin4` |
| URL | `http://localhost:${PGADMIN_PORT}` (`9090` dans `.env.example`) |
| Connexion pgAdmin | `admin@admin.com` / `admin` (`PGADMIN_DEFAULT_EMAIL` / `PGADMIN_DEFAULT_PASSWORD`) |
| Serveur préconfiguré | `servers.json` monté sur `/pgadmin4/servers.json` : « MoodIT », hôte `postgres`, port `5432`, base `moodit_db`, utilisateur `postgres` |

Le mot de passe de la base (`POSTGRES_PASSWORD`) est demandé à la première connexion. `servers.json` suppose les valeurs par défaut (`moodit_db` / `postgres`) : l'adapter si `.env` les change.

---

## 6. Conventions de nommage

Observées dans `init.sql` et les entités JPA :

| Convention | Exemples |
|---|---|
| Tables en `Pascal_Case` avec soulignés dans le DDL, sans guillemets → PostgreSQL les replie en **minuscules** | `Pending_Registration` → `pending_registration` ; les migrations et les `@Table` utilisent la forme minuscule (`@Table(name = "user_")`) |
| Suffixe `_` pour éviter un mot réservé | table `User_`, colonne `Vote.value_` |
| Abréviations de types | `F_Type` (forum), `Q_Type` (question) |
| Tables d'association : noms concaténés | `User_Program`, `User_Role`, `User_Program_Role`, `program_course` (seule en minuscules dans le DDL) |
| Colonnes en `snake_case`, FK `<entité>_id` | `establishment_id`, `post_parent_id`, `harness_language_id` |
| Clés primaires `id SERIAL` (entier 32 bits) ; PK composites pour les associations | `PRIMARY KEY(program_id, user_id)` |
| Préfixes d'objets | `idx_` (index), `uq_` (unique / index partiel unique), `chk_` (check) |
| Horodatage | `TIMESTAMP` (sans fuseau) + `DEFAULT NOW()` : `created_at`, `submitted_at`, `enrolled_at` |
| Booléens | préfixe `is_` / `allow_` : `is_daily`, `is_published`, `is_pinned`, `allow_retry` |

> 💡 Seule exception de casse : `core-service/.../model/Program.java` mappe `@Table(name = "Program")` ; aucun `globally_quoted_identifiers` n'est configuré, le nom est donc replié comme les autres. Préférer la forme minuscule pour toute nouvelle entité.

---

## 7. Limites connues

- Migrations manuelles sans journal d'application ; passage à Flyway prévu ([#96](https://github.com/TheHexaLab/MoodIT/issues/96)).
- Base unique partagée : `mcp-service` et `permission-service` lisent directement les tables de `core-service` (couplage par le schéma).
