# Déploiement — MoodIT

> Déploiement de production sur un VPS unique avec Docker Compose, tel que décrit dans le dépôt (`docker-compose-hetzner.yml`, `deploy/`).
> Il n'existe pas d'environnement de préproduction (staging) : chaque mise à jour part directement en prod ([#91](https://github.com/TheHexaLab/MoodIT/issues/91)).
>
> Voir aussi : [Installation](Installation) · [Architecture](Architecture) · [Base de données](Base-de-données) · [Salons vocaux](Salons-vocaux) · [Exécution de code](Exécution-de-code) · [Analyse MCP](Analyse-MCP)

---

# Table des matières

1. [Vue d'ensemble](#1-vue-densemble)
2. [Fichiers de déploiement](#2-fichiers-de-déploiement)
3. [Premier déploiement](#3-premier-déploiement)
4. [Variables de `.env.docker`](#4-variables-de-envdocker)
5. [Caddy (HTTPS et en-têtes)](#5-caddy-https-et-en-têtes)
6. [Vocal : LiveKit en production](#6-vocal--livekit-en-production)
7. [Piston](#7-piston)
8. [LLM](#8-llm)
9. [Migrations de schéma](#9-migrations-de-schéma)
10. [Mises à jour : `deploy/update.sh`](#10-mises-à-jour--deployupdatesh)
11. [Exploitation](#11-exploitation)
12. [Problèmes connus](#12-problèmes-connus)

---

# 1. Vue d'ensemble

```text
Internet ──443/80──► caddy ──► frontend (nginx :5173) ──► gateway :8080 ──► services internes
         ──443─────► caddy (livekit.moodit.ca) ──► livekit :7880   (signalisation WSS)
         ──7882/udp, 7881/tcp, 3478/udp, 5349/tcp ──► livekit      (média WebRTC / TURN, en direct)
```

- **Caddy** est le seul conteneur publié sur 80/443 ; TLS Let's Encrypt automatique.
- Le **frontend** (image nginx, `frontend/Dockerfile`) sert les fichiers statiques et proxifie `/api/`, `/mcp/`, `/exec/`, `/auth/`, `/gateway/` et `/ws` vers `gateway:8080`.
- Tous les autres conteneurs sont sur le réseau Docker `internal` (bridge), sans port publié — sauf LiveKit (média).
- Le domaine `moodit.ca` est codé en dur dans `deploy/Caddyfile`, `deploy/livekit-prod.yaml` (`turn.domain`, chemins du certificat), `deploy/update.sh` (`HEALTH_URL`) et `deploy/env.docker.example`.

---

# 2. Fichiers de déploiement

| Fichier | Rôle |
|---|---|
| `docker-compose-hetzner.yml` (racine) | Compose de **production utilisé** (référencé par `deploy/update.sh` et `deploy/DEPLOY.md`) |
| `docker-compose-prod.yml` (racine) | Ancienne variante prod : sert encore à la CI pour démarrer Piston (voir [Tests et CI](Tests-et-CI)) |
| `docker-compose-ci.yml` | Override CI : publie Piston sur `2000` |
| `deploy/DEPLOY.md` | Guide pas-à-pas d'un VPS Hetzner vide à l'app en HTTPS |
| `deploy/env.docker.example` | Modèle de `.env.docker` (secrets de prod) |
| `deploy/Caddyfile` | Reverse-proxy public, redirection HTTP→HTTPS, en-têtes de sécurité, LiveKit, certificat TURN |
| `deploy/livekit-prod.yaml` | Config du SFU en prod (`use_external_ip: true`, TURN intégré, 50 participants/salon) |
| `deploy/livekit.yaml` | Config LiveKit de **dev** (`node_ip: 127.0.0.1`) — ne pas utiliser en prod |
| `deploy/update.sh` | Mise à jour : sauvegarde BD, `git reset`, rebuild, rollback, health check |

## 2.1 `docker-compose-prod.yml` vs `docker-compose-hetzner.yml`

| | `docker-compose-prod.yml` | `docker-compose-hetzner.yml` |
|---|---|---|
| Point d'entrée | `frontend` publié sur `${FRONTEND_PORT}`, `gateway` publié sur `${GATEWAY_PORT}` | `caddy` seul publié (80/443) ; frontend et gateway en `expose` |
| LLM | Conteneurs `ollama` + `ollama-init` (`qwen2.5:7b-instruct`, réservation GPU NVIDIA) | Pas d'Ollama ; `mcp-service` pointe sur Groq (`LLM_BASE_URL: https://api.groq.com/openai/v1`, `LLM_MODEL: llama-3.3-70b-versatile`) |
| Vocal | `voice-service` présent mais **pas de LiveKit** (commentaire : « chantier distinct ») | `livekit` (v1.13.9) + `voice-service` qui en dépend ; build arg `VITE_VOICE_ENABLED` pour le frontend |
| Ressources | Pas de `mem_limit` ni `restart` | `restart: unless-stopped`, `mem_limit` et `-Xmx` par service |

> ⚠️ Le commentaire d'en-tête de `docker-compose-hetzner.yml` indique `docker compose -f deploy/docker-compose-hetzner.yml` alors que le fichier est **à la racine** : utiliser `-f docker-compose-hetzner.yml` depuis la racine.

## 2.2 Conteneurs (`docker-compose-hetzner.yml`)

| Conteneur | Image / build | Mémoire | Ports hôte | Notes |
|---|---|---|---|---|
| `moodit_caddy` | `caddy:2-alpine` | — | 80, 443 | Volumes `caddy_data`, `caddy_config` |
| `moodit_postgres` | `postgres:16` | 512m | — | `init.sql` sur volume vierge ; volume `postgres_data` |
| `moodit_frontend` | `./frontend` | 128m | — | Build arg `VITE_VOICE_ENABLED: "${VOICE_ENABLED:-false}"` |
| `moodit_gateway` | `./gateway` | 512m (`-Xmx256m`) | — | |
| `moodit_core` | `./core-service` | 640m (`-Xmx320m`) | — | |
| `moodit_auth` | `./auth-service` | 512m (`-Xmx256m`) | — | |
| `moodit_permission` | `./permission-service` | 512m (`-Xmx256m`) | — | |
| `moodit_voice` | `./voice-service` | 512m (`-Xmx256m`) | — | Dépend de `livekit`, `permission-service`, `core-service` |
| `moodit_livekit` | `livekit/livekit-server:v1.13.9` | — | 7881/tcp, 7882/udp, 3478/udp, 5349/tcp | Lit `caddy_data` en lecture seule (cert TURN) |
| `moodit_mcp` | `./mcp-service` | 512m (`-Xmx256m`) | — | LLM Groq (voir [section 8](#8-llm)) |
| `moodit_piston` | `./piston` | 1g | — | `privileged: true` ; volume `piston_data` |
| `moodit_piston_init` | `curlimages/curl:latest` | — | — | One-shot : installe les runtimes puis s'arrête |
| `moodit_execution` | `./execution-service` | 512m (`-Xmx256m`) | — | Démarre après `piston-init` réussi |

Les images Java sont buildées sur le VPS (`eclipse-temurin:25-jdk` → `eclipse-temurin:25-jre`). Le `bootJar` des Dockerfiles **ne lance pas les tests** (cf. commentaire de `.github/workflows/tests.yml`).

---

# 3. Premier déploiement

Résumé de `deploy/DEPLOY.md` (s'y référer pour le détail) :

1. **Serveur** : Hetzner Cloud, Ubuntu 24.04, type CAX21 (ARM, 4 vCPU / 8 Go) ou CX32 (x86). Clé SSH.
2. **DNS** : enregistrements A (et AAAA) vers l'IP du VPS pour `moodit.ca`, `www.moodit.ca`, et pour le vocal `livekit.moodit.ca` et `turn.moodit.ca`.
3. **Préparer le serveur** :
   ```bash
   curl -fsSL https://get.docker.com | sh
   ufw allow OpenSSH && ufw allow 80 && ufw allow 443 && ufw --force enable
   apt-get install -y git
   git clone <URL_DU_REPO> moodit && cd moodit
   ```
4. **Secrets** :
   ```bash
   cp deploy/env.docker.example .env.docker
   nano .env.docker
   openssl rand -base64 64   # JWT_SECRET, APP_SECURITY_PEPPER, INTERNAL_TOKEN (un par secret)
   ```
5. **Démarrer** (depuis la racine) :
   ```bash
   docker compose --env-file .env.docker -f docker-compose-hetzner.yml up -d --build
   ```
6. **Vérifier** : `https://moodit.ca` en HTTPS ; inscription → code par courriel → connexion ; soumission d'un quiz de code (Piston) ; analyse MCP (admin).

> ⚠️ Toujours passer `--env-file .env.docker`. `env_file:` n'injecte les variables que **dans** les conteneurs ; l'interpolation `${...}` du compose (`LIVEKIT_KEYS`, `VITE_VOICE_ENABLED`, `${GATEWAY_PORT}`, healthcheck Postgres) lit l'environnement du shell ou `--env-file`. `deploy/update.sh` le fait ; l'étape 5 de `deploy/DEPLOY.md` et son tableau « Exploitation » l'omettent.

> 💡 Le guide `deploy/DEPLOY.md` (étape 4) propose `sed -i 's/moodit.example.com/TON_DOMAINE/' deploy/Caddyfile`, mais le `Caddyfile` actuel utilise déjà `moodit.ca` en dur. Pour un autre domaine, modifier tous les fichiers listés en [section 1](#1-vue-densemble), y compris la CSP.

---

# 4. Variables de `.env.docker`

Modèle : `deploy/env.docker.example` (son commentaire d'en-tête parle de `deploy/.env.docker.example`, le vrai nom est sans point). Différences avec le `.env` de dev :

| Variable | Valeur prod | Remarque |
|---|---|---|
| `POSTGRES_DB` / `POSTGRES_USER` / `POSTGRES_PASSWORD` | `moodit_db` / `moodit` / fort | |
| `POSTGRES_HOST` / `POSTGRES_PORT` | `postgres` / `5432` | Nom du service compose |
| `JWT_SECRET`, `APP_SECURITY_PEPPER`, `INTERNAL_TOKEN` | `openssl rand -base64 64` | **Sans repli** en prod : un service refuse de démarrer si l'un manque (`application-prod.properties`) |
| `JWT_EXPIRATION_MS` | `604800000` | |
| `SPRING_PROFILES_ACTIVE` | `prod` | Active `application-prod.properties` (cookie `Secure`, `allow-legacy-token=false`, `ddl-auto=validate` pour auth/permission) |
| `DEV_FIXED_2FA_CODE` | **ne pas définir** | auth-service refuserait de démarrer |
| `MAIL_USERNAME` / `MAIL_PASSWORD` | compte SMTP | Mot de passe d'application Gmail |
| `LLM_API_KEY` | `gsk_...` | Clé Groq dans le modèle actuel (voir [section 8](#8-llm)) |
| `FRONT_ORIGIN` | `https://moodit.ca` | Obligatoire en prod (gateway, sans repli) ; sinon le WebSocket est refusé |
| `FRONTEND_HOST` / `FRONTEND_PORT` | `moodit.ca` / `5173` | |
| `*_SERVICE_HOST` / `*_SERVICE_PORT`, `GATEWAY_*`, `EXEC_SERVICE_*`, `VOICE_SERVICE_*` | noms des services compose, mêmes ports qu'en dev | |
| `VOICE_ENABLED` | `true` | Backend (core) **et** UI vocale au build du frontend |
| `LIVEKIT_URL` | `wss://livekit.moodit.ca` | URL publique WSS (le site est en HTTPS) |
| `LIVEKIT_API_URL` | `http://livekit:7880` | API serveur, interne au réseau Docker |
| `LIVEKIT_API_KEY` / `LIVEKIT_API_SECRET` | clé / `openssl rand -base64 48` | Secret ≥ 32 octets (HS256). Obligatoires sous profil prod (`voice-service/src/main/resources/application-prod.properties`) |
| `VOICE_TOKEN_TTL` | `21600` | 6 h |

> ⚠️ Changer `VOICE_ENABLED` exige un **rebuild** de l'image frontend (Vite fige le flag au build).

---

# 5. Caddy (HTTPS et en-têtes)

`deploy/Caddyfile` :

| Bloc | Rôle |
|---|---|
| `(security_headers)` | `X-Frame-Options DENY`, CSP stricte, `X-Content-Type-Options nosniff`, `Referrer-Policy`, HSTS 1 an, suppression de `Server` / `X-Powered-By` |
| `http://moodit.ca, http://www.moodit.ca` | Redirection 301 vers HTTPS **avec** les en-têtes de sécurité |
| `moodit.ca, www.moodit.ca` | `encode gzip zstd` + `reverse_proxy frontend:5173` (upgrade WebSocket natif) |
| `livekit.moodit.ca` | `reverse_proxy livekit:7880` (signalisation seulement) |
| `turn.moodit.ca` | `respond 404` ; sert uniquement à obtenir/renouveler le certificat TURN (`issuer acme` fige Let's Encrypt pour garder un chemin de cert stable) |
| `:443` + `tls internal` (commenté) | Variante de test sans domaine |

Points d'attention de la CSP :

- `script-src` autorise `'self'` + le **hash** du script inline de thème de `frontend/index.html`. Si ce script change, recalculer le hash (procédure en commentaire dans le `Caddyfile`).
- `connect-src` autorise `https://livekit.moodit.ca` et `wss://livekit.moodit.ca` ; sans eux, le navigateur bloque la connexion vocale.

---

# 6. Vocal : LiveKit en production

Voir aussi [Salons vocaux](Salons-vocaux). Le vocal est sur `feature/voice-chat-prototype`, pas encore dans `main` ([#42](https://github.com/TheHexaLab/MoodIT/issues/42)).

## 6.1 Configuration (`deploy/livekit-prod.yaml`)

| Clé | Valeur | Rôle |
|---|---|---|
| `port` | 7880 | Signalisation, atteinte par Caddy en interne |
| `rtc.tcp_port` | 7881 | Repli ICE/TCP |
| `rtc.udp_port` | 7882 | Port UDP unique (mux) pour le média |
| `rtc.use_external_ip` | `true` | Annonce l'IP publique du VPS (découverte par STUN) |
| `turn.enabled` / `turn.domain` | `true` / `turn.moodit.ca` | TURN intégré |
| `turn.udp_port` / `turn.tls_port` | 3478 / 5349 | TURN/UDP et TURN/TLS |
| `turn.cert_file` / `turn.key_file` | `/caddy-data/caddy/certificates/acme-v02.api.letsencrypt.org-directory/turn.moodit.ca/...` | Cert obtenu par Caddy, lu dans `caddy_data` monté en lecture seule |
| `room.max_participants` | 50 | Plafond par salon (coût O(n²) de la rotation de clés E2EE) |

Les clés d'API ne sont pas dans ce fichier : elles arrivent par `LIVEKIT_KEYS: "${LIVEKIT_API_KEY}: ${LIVEKIT_API_SECRET}"` (interpolé depuis `--env-file .env.docker`). Le compose n'injecte volontairement **pas** tout `.env.docker` dans LiveKit (il interpréterait les `LIVEKIT_*` comme sa config).

## 6.2 Pare-feu

Le média ne passe pas par Caddy. Ouvrir sur le VPS (et dans le firewall Hetzner Cloud s'il est actif) :

```bash
ufw allow 7882/udp    # média WebRTC
ufw allow 7881/tcp    # repli ICE/TCP
ufw allow 3478/udp    # TURN/UDP
ufw allow 5349/tcp    # TURN/TLS
```

> ⚠️ Le commentaire de `deploy/livekit-prod.yaml` ne mentionne que 7881/7882 ; `deploy/DEPLOY.md` et `docker-compose-hetzner.yml` publient aussi 3478/udp et 5349/tcp.

## 6.3 Renouvellement du certificat TURN

LiveKit ne lit le certificat qu'au démarrage ; Caddy le renouvelle environ tous les 60 jours. `deploy/DEPLOY.md` prescrit un cron hebdomadaire sur le VPS (`crontab -e`) :

```text
0 5 * * 1  docker restart moodit_livekit
```

Au tout premier déploiement, LiveKit peut redémarrer en boucle quelques secondes, le temps que Caddy obtienne le certificat (`depends_on: caddy`).

---

# 7. Piston

- Image : `piston/Dockerfile` = `ghcr.io/engineer-man/piston:latest` patchée (limite `body-parser` relevée à 32 Mo pour les bundles JS).
- `privileged: true`, exigé par isolate ([#24](https://github.com/TheHexaLab/MoodIT/issues/24)). Aucun port publié, jamais routé par le gateway ; seul `execution-service` l'appelle (`PISTON_URL: http://piston:2000`).
- `piston-init` installe : `python 3.12.0`, `node 20.11.1`, `typescript 5.0.3`, `bash 5.2.0`, `php 8.2.3`, `go 1.16.2`, `rust 1.68.2`, `gcc 10.2.0`, `mono 6.12.0`, `java 15.0.2`, `sqlite3 3.36.0`, puis vérifie la présence des 12 runtimes. Les paquets persistent dans le volume `piston_data`.
- Ajouter un langage = l'ajouter dans `piston-init` **et** dans l'assembleur de `execution-service`.
- Tests manuels contre le Piston déployé : `execution-service/scripts/README.md` (`sql-isolation-e2e.js`, `sql-deployed-e2e.js`, sans effet de bord).

Détails : [Exécution de code](Exécution-de-code).

---

# 8. LLM

| Source | Configuration |
|---|---|
| `docker-compose-hetzner.yml` (service `mcp-service`) | `LLM_BASE_URL: https://api.groq.com/openai/v1`, `LLM_MODEL: llama-3.3-70b-versatile`, `LLM_TIMEOUT_MS: "60000"` ; clé `LLM_API_KEY` dans `.env.docker` |
| `mcp-service/src/main/resources/application-prod.properties` | Repli `LLM_BASE_URL` = `http://ollama:11434/v1` si la variable manque (écrasé par le compose) |
| `docker-compose-prod.yml` | Ollama local (`qwen2.5:7b-instruct`) |
| Équipe | La prod utiliserait un modèle Hugging Face auto-hébergé |

⚠️ La configuration du dépôt (Groq) et celle annoncée pour la prod (modèle Hugging Face auto-hébergé) sont **à aligner** ([#33](https://github.com/TheHexaLab/MoodIT/issues/33)). Dans tous les cas, si la clé est absente ou l'appel échoue, mcp-service bascule sur un repli déterministe.

Détails : [Analyse MCP](Analyse-MCP).

---

# 9. Migrations de schéma

`init.sql` ne s'exécute que sur un volume Postgres **vierge**. Après le premier déploiement, toute évolution de schéma passe par un script de `migrations/`, appliqué **à la main, avant** de déployer l'image qui en dépend ([#96](https://github.com/TheHexaLab/MoodIT/issues/96)). `deploy/update.sh` **n'applique aucune migration**.

Procédure :

```bash
# 1. Sauvegarde (update.sh en fait aussi une, mais seulement au moment du déploiement)
docker exec moodit_postgres pg_dump -U "$POSTGRES_USER" "$POSTGRES_DB" > backup-$(date +%F).sql

# 2. Appliquer le(s) script(s) manquant(s) — idempotents
docker exec -i moodit_postgres psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" < migrations/2026-10-12_device_key.sql

# 3. Déployer
./deploy/update.sh
```

(Les en-têtes des scripts donnent la forme équivalente `psql "$DATABASE_URL" -f migrations/<script>.sql`.)

| Script | Requis par |
|---|---|
| `migrations/2026-07-12_audit_log.sql` | core-service (entité `AuditLog`) |
| `migrations/2026-07-14_hash_codes.sql` | auth-service (codes HMAC de 44 caractères) |
| `migrations/2026-10-12_device_key.sql` | core-service (entité `DeviceKey`, vocal chiffré) |

> ⚠️ Ne jamais supprimer le volume `postgres_data` en prod.
>
> ⚠️ Les en-têtes des migrations affirment que core-service tourne en `ddl-auto=validate` et refuserait de démarrer sans la table. En réalité, la ligne `%prod.spring.jpa.hibernate.ddl-auto=validate` de `core-service/src/main/resources/application.properties` est ignorée par Spring ([#27](https://github.com/TheHexaLab/MoodIT/issues/27)) et `core-service/src/main/resources/application-prod.properties` ne définit pas `ddl-auto` : une table manquante provoquera des **erreurs à l'exécution**, pas un échec au démarrage. auth-service et permission-service sont bien en `validate` sous `prod`.

---

# 10. Mises à jour : `deploy/update.sh`

```bash
./deploy/update.sh          # ne fait rien s'il n'y a pas de nouveau commit
./deploy/update.sh --force  # rebuild/redéploie même sans nouveau commit
```

Le script se place à la racine du dépôt et utilise `docker compose --env-file .env.docker -f docker-compose-hetzner.yml`. Il est conçu pour être lancé à la main ou en cron (verrou, idempotent).

| Étape | Détail |
|---|---|
| Verrou | `flock` sur `.update.lock` : une seule mise à jour à la fois |
| Détection | `git fetch origin <branche courante>` ; sort si `HEAD` = `origin/<branche>` (sauf `--force`) |
| 1. Sauvegarde | `pg_dump` de `moodit_postgres` → `backups/db-AAAAMMJJ-HHMMSS.sql.gz` ; conserve les **7** plus récentes. Si `pg_dump` échoue, la mise à jour est annulée. Si le conteneur est absent : avertissement, pas de sauvegarde |
| 2. Code | `git reset --hard origin/<branche>` (ne touche que les fichiers suivis : `.env.docker` est préservé) |
| 3. Rebuild | `build` puis `up -d` ; en cas d'échec → **rollback** : `git reset --hard <ancien commit>` puis `up -d --build`, et sortie en erreur |
| 4. Nettoyage | `docker image prune -f` |
| 5. Health check | Après 8 s : `curl` sur `https://moodit.ca` (attend `200`) et aucun conteneur `exited`/`dead` (sauf `piston_init`). Sinon : **avertissement** seulement (pas de rollback) |

Journal : `update.log` à la racine du dépôt (le commentaire d'en-tête mentionne `~/moodit/update.log`, ce qui correspond si le dépôt est cloné dans `~/moodit`).

> ⚠️ Le rollback ne restaure que le **code** ; la base n'est pas restaurée automatiquement (la sauvegarde de l'étape 1 est disponible dans `backups/`).
>
> ⚠️ Le script déploie la branche **actuellement extraite** sur le VPS.

---

# 11. Exploitation

Depuis la racine du dépôt (`C="docker compose --env-file .env.docker -f docker-compose-hetzner.yml"`) :

| Action | Commande |
|---|---|
| État | `$C ps` |
| Logs | `$C logs -f <service>` |
| Mettre à jour | `./deploy/update.sh` |
| Redémarrer un service | `$C restart <service>` |
| Tout arrêter | `$C down` |
| Sauvegarde manuelle | `docker exec moodit_postgres pg_dump -U "$POSTGRES_USER" "$POSTGRES_DB" > backup-$(date +%F).sql` |

Dimensionnement (`deploy/DEPLOY.md`) : environ 3,5–4 Go observés sur 8 Go, grâce aux `mem_limit` / `-Xmx`.

---

# 12. Problèmes connus

| Problème | Issue |
|---|---|
| Pas d'environnement de préproduction | [#91](https://github.com/TheHexaLab/MoodIT/issues/91) |
| Migrations manuelles, pas de Flyway | [#96](https://github.com/TheHexaLab/MoodIT/issues/96) |
| Préfixes `%dev.` / `%prod.` jamais appliqués dans core-service | [#27](https://github.com/TheHexaLab/MoodIT/issues/27) |
| Piston en `privileged` | [#24](https://github.com/TheHexaLab/MoodIT/issues/24) |
| LLM : Groq dans le dépôt vs modèle hébergé annoncé | [#33](https://github.com/TheHexaLab/MoodIT/issues/33) |
| Vocal pas encore fusionné dans `main` | [#42](https://github.com/TheHexaLab/MoodIT/issues/42) |
| CI incomplète (services manquants, pas de Playwright) — les images déployées ne sont pas toutes testées | [#89](https://github.com/TheHexaLab/MoodIT/issues/89) |
