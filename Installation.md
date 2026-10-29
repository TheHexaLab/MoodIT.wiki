# Guide d'installation — MoodIT

> **Temps estimé :** 30–45 minutes
> Sélectionner la section correspondant à votre système d'exploitation, puis suivre la [configuration commune](#2-configuration-commune).
>
> Page à jour pour la branche `feature/voice-chat-prototype` (7 services Spring Boot + frontend). Le vocal n'est pas encore fusionné dans `main` ([#42](https://github.com/TheHexaLab/MoodIT/issues/42)) : sur `main`, `voice-service` et LiveKit sont absents.
>
> Voir aussi : [Architecture](Architecture) · [Base de données](Base-de-données) · [Tests et CI](Tests-et-CI) · [Déploiement](Déploiement)

---

# Table des matières

1. [Installation selon le système d'exploitation](#1-installation-selon-le-système-dexploitation)
   1. [Windows](#11-windows)
   2. [macOS](#12-macos)
   3. [Linux (Ubuntu / Debian)](#13-linux-ubuntu--debian)
2. [Configuration commune](#2-configuration-commune)
3. [Infrastructure de développement (Docker)](#3-infrastructure-de-développement-docker)
4. [Base de données : schéma et migrations](#4-base-de-données--schéma-et-migrations)
5. [Lancer les services](#5-lancer-les-services)
6. [Configuration IntelliJ](#6-configuration-intellij)
7. [Composants optionnels](#7-composants-optionnels)
8. [Vérification complète](#8-vérification-complète)

---

## Versions de référence

| Outil | Version | Source |
|---|---|---|
| JDK | 25 (Temurin) | `toolchain { languageVersion = JavaLanguageVersion.of(25) }` dans chaque `*/build.gradle.kts` ; images `eclipse-temurin:25-*` |
| Spring Boot | 4.0.6 | `*/build.gradle.kts` |
| Node.js | 22 LTS recommandé | CI : `node-version: '22'` (`.github/workflows/tests.yml`). Les images Docker buildent avec `node:20-alpine` (`frontend/Dockerfile`, étape `jsvendor` de `execution-service/Dockerfile`) |
| PostgreSQL | 16 | `image: postgres:16` (`docker-compose-dev.yml`, `docker-compose-hetzner.yml`, CI) |
| LiveKit | v1.13.9 | `livekit/livekit-server:v1.13.9` (`docker-compose-dev.yml`) |

# 1. Installation selon le système d'exploitation

## 1.1 Windows

> ⚠️ OS recommandé selon le contrat d'équipe. Tout autre choix se fait au risque et péril du membre.

### 1.1.1 JDK 25

#### Installation

1. Télécharger le `.msi` depuis :
   - https://adoptium.net
   - Choisir : `JDK 25` + `Windows x64`

2. Lancer l'installateur

3. Cocher :

```text
Set JAVA_HOME variable
```

#### Vérification

```powershell
java --version
echo $env:JAVA_HOME
```

Résultat attendu :

```text
openjdk 25 ...
C:\Program Files\Eclipse Adoptium\jdk-25...
```

---

### 1.1.2 Node.js

#### Installation

1. Télécharger le `.msi` depuis :
   - https://nodejs.org
   - Choisir : version ≥ v22.x.x `LTS`

2. Lancer l'installateur avec les options par défaut

#### Vérification

```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned

node --version
npm --version
```

Résultat attendu :

```text
v22.x.x ou supérieur pour la version de Node.js
```

> 💡 Node.js 24.x est compatible avec le projet.

---

### 1.1.3 Docker Desktop

#### Installation

1. Télécharger :
   - https://www.docker.com/products/docker-desktop

2. Installer Docker Desktop

3. Redémarrer la machine si demandé

4. Ouvrir Docker Desktop

5. Attendre que l'icône devienne active dans la barre des tâches

#### Vérification

```powershell
docker --version
docker compose version
```

> 💡 Docker Desktop nécessite WSL 2 sur Windows 10/11. L'installateur le configure automatiquement.

---

### 1.1.4 Git

#### Installation

1. Télécharger :
   - https://git-scm.com

2. Installer avec les options par défaut

#### Vérification

```powershell
git --version
```

---

### 1.1.5 IntelliJ IDEA

#### Installation

1. Télécharger :
   - https://www.jetbrains.com/idea

2. La version `Ultimate` est gratuite avec une adresse `@usherbrooke.ca` :
   - https://www.jetbrains.com/student

> 💡 Au premier lancement de IntelliJ, il est impératif d'activer la license étudiante dans `Help → Manage Subscriptions`.

---

### 1.1.6 Bruno

#### Installation

1. Télécharger :
   - https://www.usebruno.com

2. Lancer l'installateur

➡️ Passer ensuite à : [Configuration commune](#2-configuration-commune)

---

## 1.2 macOS

### 1.2.1 Homebrew

> ⚠️ Installer Homebrew avant les autres dépendances.

#### Installation

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

#### Vérification

```bash
brew --version
```

---

### 1.2.2 JDK 25

#### Installation

```bash
brew install --cask temurin@25
```

#### Vérification

```bash
java --version
```

### Si plusieurs versions Java sont installées

```bash
export JAVA_HOME=$(/usr/libexec/java_home -v 25)
```

### Rendre le changement permanent

```bash
echo 'export JAVA_HOME=$(/usr/libexec/java_home -v 25)' >> ~/.zshrc
source ~/.zshrc
```

---

### 1.2.3 Node.js

#### Installation

```bash
brew install node@22
```

### Si `node` n'est pas trouvé

```bash
echo 'export PATH="/opt/homebrew/opt/node@22/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

#### Vérification

```bash
node --version
npm --version
```

Résultat attendu :

```text
v22.x.x ou supérieur pour la version de Node.js
```

> 💡 Node.js 24.x est compatible avec le projet.

---

### 1.2.4 Docker Desktop

#### Installation

1. Télécharger :
   - https://www.docker.com/products/docker-desktop

2. Choisir :
   - `Mac Apple Silicon`
   - ou `Mac Intel`

3. Glisser Docker dans `Applications`

4. Lancer Docker Desktop

#### Vérification

```bash
docker --version
docker compose version
```

---

### 1.2.5 Git

#### Vérification

```bash
git --version
```

### Installer une version plus récente

```bash
brew install git
```

---

### 1.2.6 IntelliJ IDEA

#### Installation

```bash
brew install --cask intellij-idea
```

Ou télécharger directement :

- https://www.jetbrains.com/idea

La version `Ultimate` est gratuite avec une adresse `@usherbrooke.ca` :

- https://www.jetbrains.com/student

> 💡 Au premier lancement de IntelliJ, il est impératif d'activer la license étudiante dans `Help → Manage Subscriptions`.

---

### 1.2.7 Bruno

#### Installation

```bash
brew install --cask bruno
```

Ou télécharger :

- https://www.usebruno.com

➡️ Passer ensuite à : [Configuration commune](#2-configuration-commune)

---

## 1.3 Linux (Ubuntu / Debian)

### 1.3.1 JDK 25

> ⚠️ Les distributions dérivées d'Ubuntu (Linux Mint, Pop!_OS, etc.) utilisent parfois un nom de code non reconnu par Adoptium.

#### Vérifier le nom de code

```bash
lsb_release -cs
```

#### Ubuntu natif (`focal`, `jammy`, `noble`)

```bash
wget -qO - https://packages.adoptium.net/artifactory/api/gpg/key/public | sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/adoptium.gpg

echo "deb https://packages.adoptium.net/artifactory/deb $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/adoptium.list

sudo apt update
sudo apt install temurin-25-jdk -y
```

#### Distribution dérivée d'Ubuntu

```bash
wget -qO - https://packages.adoptium.net/artifactory/api/gpg/key/public | sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/adoptium.gpg

echo "deb https://packages.adoptium.net/artifactory/deb noble main" | sudo tee /etc/apt/sources.list.d/adoptium.list

sudo apt update
sudo apt install temurin-25-jdk -y
```

#### Vérification

```bash
java --version
```

### Sélectionner Java 25

```bash
sudo update-alternatives --config java
```

### Configurer `JAVA_HOME`

```bash
echo 'export JAVA_HOME=/usr/lib/jvm/temurin-25-amd64' >> ~/.bashrc
source ~/.bashrc
```

---

### 1.3.2 Node.js

#### Installation

```bash
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install nodejs -y
```

#### Vérification

```bash
node --version
npm --version
```

Résultat attendu :

```text
v22.x.x ou supérieur pour la version de Node.js
```

> 💡 Node.js 24.x est compatible avec le projet.

---

### 1.3.3 Docker Engine + Docker Compose

#### Installation

```bash
# Désinstaller les anciennes versions
sudo apt remove docker docker-engine docker.io containerd runc

# Installer les dépendances
sudo apt update
sudo apt install ca-certificates curl gnupg -y

# Ajouter la clé Docker
sudo install -m 0755 -d /etc/apt/keyrings

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

sudo chmod a+r /etc/apt/keyrings/docker.gpg

# Ajouter le repository Docker
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | \
sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Installer Docker
sudo apt update

sudo apt install \
docker-ce \
docker-ce-cli \
containerd.io \
docker-buildx-plugin \
docker-compose-plugin -y
```

#### Permettre Docker sans `sudo`

```bash
sudo usermod -aG docker $USER
newgrp docker
```

> ⚠️ Une déconnexion/reconnexion peut être nécessaire.

#### Vérification

```bash
docker --version
docker compose version
```

---

### 1.3.4 Git

#### Installation

```bash
sudo apt install git -y
```

#### Vérification

```bash
git --version
```

---

### 1.3.5 IntelliJ IDEA

#### Installation

Version Community :

```bash
sudo snap install intellij-idea-community --classic
```

Version Ultimate :

```bash
sudo snap install intellij-idea-ultimate --classic
```

La version `Ultimate` est gratuite avec une adresse `@usherbrooke.ca` :

- https://www.jetbrains.com/student

> 💡 Au premier lancement de IntelliJ, il est impératif d'activer la license étudiante dans `Help → Manage Subscriptions`.

---

### 1.3.6 Bruno

#### Installation

```bash
sudo snap install bruno
```

Ou télécharger le `.AppImage` :

- https://www.usebruno.com

---

# 2. Configuration commune

> Les étapes suivantes sont identiques pour tous les systèmes d'exploitation.

## 2.1 Cloner le repository

```bash
git clone git@github.com:TheHexaLab/MoodIT.git
cd MoodIT
```

Pour travailler sur le vocal, se placer sur la branche du prototype :

```bash
git checkout feature/voice-chat-prototype
```

---

## 2.2 Installer les dépendances du frontend

```bash
cd frontend
npm install
cd ..
```

---

## 2.3 Configurer les variables d'environnement

### Copier le fichier `.env`

```bash
cp .env.example .env
```

Chaque service Spring lit ce fichier via `spring.config.import=optional:file:../.env[.properties]` (dans son `application.properties`) : le chemin est **relatif au dossier du service**, il faut donc lancer chaque service depuis son propre dossier (c'est le cas avec IntelliJ ouvert sur le dossier du service ou `./gradlew bootRun` lancé dans ce dossier). Le frontend lit aussi `GATEWAY_HOST` / `GATEWAY_PORT` de ce fichier (`loadEnv(mode, '../', '')` dans `frontend/vite.config.ts`).

> ⚠️ Ne jamais committer `.env` ni `.env.docker` (ignorés par `.gitignore` : `.env`, `.env.*`, sauf `.env.example`).
>
> ⚠️ Les secrets (JWT, pepper) doivent tenir sur une seule ligne.

### Variables de `.env.example`

| Variable | Valeur d'exemple | Rôle |
|---|---|---|
| `POSTGRES_DB` | `moodit_db` | Nom de la base créée par le conteneur Postgres et utilisée par tous les services avec BD |
| `POSTGRES_USER` | `postgres` | Utilisateur Postgres |
| `POSTGRES_PASSWORD` | `changez_moi` | Mot de passe Postgres |
| `JWT_SECRET` | — | Secret HMAC des JWT de session (auth-service, gateway, core-service). Générer avec `openssl rand -base64 64` |
| `JWT_EXPIRATION_MS` | `604800000` | Durée de vie du JWT (7 jours). Sert aussi à dériver le `Max-Age` du cookie (auth-service) |
| `APP_SECURITY_PEPPER` | — | Pepper ajouté au mot de passe avant BCrypt ; clé HMAC des codes 2FA/vérification (auth-service) |
| `SPRING_PROFILES_ACTIVE` | `dev` | Profil Spring. `dev` en local ; `prod` en déploiement |
| `DEV_FIXED_2FA_CODE` | commenté (`000000`) | Code 2FA fixe, **dev seulement** (voir [2.4](#24-code-2fa-fixe-dev-uniquement)) |
| `MAIL_USERNAME` / `MAIL_PASSWORD` | — | Compte SMTP Gmail (mot de passe d'application de 16 caractères) pour les codes de vérification / 2FA (`spring.mail.*` de auth-service) |
| `LLM_API_KEY` | `ollama` | Clé du LLM de mcp-service. Doit être non vide (placeholder `ollama` pour Ollama local) |
| `LLM_BASE_URL`, `LLM_MODEL`, `LLM_TIMEOUT_MS` | commentés | Pour pointer un Ollama de l'hôte hors Docker (voir [7.3](#73-analyse-mcp-llm-local)) |
| `INTERNAL_TOKEN` | — | Jeton partagé des appels service-à-service (`/internal/**`) : core, mcp, auth, execution, voice. Doit être **identique** pour tous |
| `FRONTEND_HOST` / `FRONTEND_PORT` | `localhost` / `5173` | Hôte et port du frontend |
| `FRONT_ORIGIN` | `http://localhost:5173` | Origine navigateur autorisée à ouvrir le WebSocket (anti-CSWSH, gateway) |
| `GATEWAY_HOST` / `GATEWAY_PORT` | `localhost` / `8080` | Gateway (point d'entrée unique) |
| `CORE_SERVICE_HOST` / `CORE_SERVICE_PORT` | `localhost` / `8081` | core-service |
| `MCP_SERVICE_HOST` / `MCP_SERVICE_PORT` | `localhost` / `8082` | mcp-service |
| `AUTH_SERVICE_HOST` / `AUTH_SERVICE_PORT` | `localhost` / `8083` | auth-service |
| `PERMISSION_SERVICE_HOST` / `PERMISSION_SERVICE_PORT` | `localhost` / `8084` | permission-service |
| `EXEC_SERVICE_HOST` / `EXEC_SERVICE_PORT` | `localhost` / `8085` | execution-service |
| `VOICE_SERVICE_HOST` / `VOICE_SERVICE_PORT` | `localhost` / `8086` | voice-service |
| `POSTGRES_HOST` / `POSTGRES_PORT` | `localhost` / `5432` | Postgres |
| `PGADMIN_HOST` / `PGADMIN_PORT` | `localhost` / `9090` | pgAdmin (port publié par `docker-compose-dev.yml`) |

### Variables lues par le code mais absentes de `.env.example`

Toutes ont une valeur par défaut dans les `application.properties` ; à ajouter dans `.env` seulement si nécessaire.

| Variable | Défaut | Service | Rôle |
|---|---|---|---|
| `VOICE_ENABLED` | `false` | core-service (`moodit.voice.enabled`) | Active la présence vocale et l'annuaire des clés d'appareil (vocal chiffré) |
| `LIVEKIT_URL` | `ws://localhost:7880` | voice-service | URL publique du SFU renvoyée au navigateur |
| `LIVEKIT_API_URL` | `http://localhost:7880` | voice-service | API serveur LiveKit (éjection des appareils révoqués) |
| `LIVEKIT_API_KEY` / `LIVEKIT_API_SECRET` | `devkey` / `dev-livekit-secret-change-me-32bytes-min` | voice-service, conteneur `livekit` | Clé/secret signant les JoinToken. Le secret doit faire ≥ 32 octets |
| `VOICE_TOKEN_TTL` | `21600` | voice-service | TTL du JoinToken (s) |
| `PISTON_URL` | `http://localhost:2000` | execution-service | URL de l'API Piston |
| `PISTON_RUN_TIMEOUT_MS` / `PISTON_COMPILE_TIMEOUT_MS` / `PISTON_HTTP_TIMEOUT_MS` | `3000` / `10000` / `20000` | execution-service | Limites d'exécution |
| `SQL_MAX_DUMP_CHARS` | `524288` | execution-service | Taille max du dump SQL entre les 2 phases |
| `COOKIE_SECURE` | `false` (dev), `true` (prod) | auth-service | Attribut `Secure` du cookie de session |
| `ALLOW_LEGACY_TOKEN` | `true` | gateway | Accepte un JWT hors cookie (`Authorization: Bearer`, `?token=`) — utile pour Bruno. Forcé à `false` en prod |
| `VITE_VOICE_ENABLED` | — | frontend | En dev, l'UI vocale est affichée sauf si `false` ; en build de prod, masquée sauf si `true` (`frontend/src/services/voiceApi.ts`) |
| `VITE_WS_URL` | même origine + `/ws` | frontend | Surcharge l'URL du WebSocket (`frontend/src/services/appSocket.ts`) |

> 💡 `docker-compose-dev.yml` interpole `${LIVEKIT_API_KEY}` et `${LIVEKIT_API_SECRET}` pour le conteneur `livekit` : si elles ne sont pas dans `.env`, LiveKit démarre avec des clés vides et le vocal ne fonctionne pas. Pour le vocal en local, ajouter dans `.env` la même paire que celle que verra voice-service (par exemple les valeurs de repli ci-dessus) et `VOICE_ENABLED=true`.

### Générer un secret sécurisé

Linux / macOS :

```bash
openssl rand -base64 64 | tr -d '\n'
```

Windows PowerShell :

```powershell
[Convert]::ToBase64String((1..64 | ForEach-Object { Get-Random -Maximum 256 }))
```

> 💡 `.env.docker` (variables `_HOST` = noms des conteneurs) ne sert qu'aux compose de production. Son modèle est `deploy/env.docker.example` — voir [Déploiement](Déploiement).

---

## 2.4 Code 2FA fixe (dev uniquement)

Pour se connecter sans boîte courriel (tests manuels, Playwright), auth-service accepte un code 2FA fixe :

```env
SPRING_PROFILES_ACTIVE=dev
DEV_FIXED_2FA_CODE=000000
```

- Propriété Spring : `moodit.auth.dev-fixed-2fa-code=${DEV_FIXED_2FA_CODE:}` (`auth-service/src/main/resources/application.properties`), vide = désactivé.
- Classe : `auth-service/src/main/java/com/moodit/auth_service/config/DevFixedTwoFactorCode.java`.
- Seul le **code** change : écran 2FA, plafond d'essais, verrou et hash HMAC restent ceux de la prod.
- Garde-fou : si la propriété est renseignée **et** que le profil `dev` n'est pas actif (ou que `prod` l'est aussi), auth-service **refuse de démarrer** (`IllegalStateException`). Le code doit faire exactement 6 chiffres. Couvert par `DevFixedTwoFactorCodeTest`.

> ⚠️ Ne jamais définir `DEV_FIXED_2FA_CODE` dans `.env.docker`.

> 💡 Sous le profil `dev`, auth-service expose aussi `GET /auth/verify/{username}` (`AuthDevController`, `@Profile("dev")`), qui confirme une inscription en attente sans code courriel.

---

# 3. Infrastructure de développement (Docker)

`docker-compose-dev.yml` ne démarre **que l'infrastructure** ; les services Spring et le frontend tournent sur l'hôte.

| Conteneur | Image | Port(s) hôte | Rôle |
|---|---|---|---|
| `moodit_postgres` | `postgres:16` | `${POSTGRES_PORT}` → 5432 | Base de données. Monte `./init.sql` dans `docker-entrypoint-initdb.d` (exécuté sur volume vierge seulement). Fuseau `America/Toronto` |
| `moodit_pgadmin` | `dpage/pgadmin4` | `${PGADMIN_PORT}` → 80 | Interface web. Identifiants : `admin@admin.com` / `admin`. Serveur préconfiguré via `servers.json` (hôte `postgres`) |
| `moodit_livekit` | `livekit/livekit-server:v1.13.9` | 7880 (signalisation), 7881/tcp (repli ICE), 7882/udp (média) | SFU vocal. Config `deploy/livekit.yaml` (`node_ip: 127.0.0.1`, valable pour un test sur la machine locale seulement). Retirable : aucun autre conteneur n'en dépend |

Piston (exécution de code) et Ollama (LLM) ne sont **pas** dans le compose de dev — voir [Composants optionnels](#7-composants-optionnels).

### Démarrer

```bash
docker compose -f docker-compose-dev.yml up -d
```

### Arrêter

```bash
docker compose -f docker-compose-dev.yml down
```

> ⚠️ `down -v` supprime aussi les volumes (`postgres_data`, `pgadmin_data`) : la base est recréée à partir de `init.sql` au prochain `up`. Pratique pour repartir de zéro, mais toutes les données locales sont perdues.

### Vérifier

```bash
docker ps
```

Résultat attendu (extrait) :

```text
IMAGE                            STATUS         PORTS
postgres:16                      Up (healthy)   0.0.0.0:5432->5432/tcp
dpage/pgadmin4                   Up             0.0.0.0:9090->80/tcp
livekit/livekit-server:v1.13.9   Up             0.0.0.0:7880-7881->7880-7881/tcp, 0.0.0.0:7882->7882/udp
```

---

# 4. Base de données : schéma et migrations

- Le schéma et les données de démo sont dans `init.sql` (racine). Postgres ne l'exécute **que** sur un volume vierge.
- Aucun service ne crée les tables : auth-service et permission-service sont en `ddl-auto=none`, mcp-service aussi. Dans core-service, les lignes `%dev.spring.jpa.hibernate.ddl-auto=update` / `%prod...=validate` sont une syntaxe Quarkus ignorée par Spring ([#27](https://github.com/TheHexaLab/MoodIT/issues/27)) : en pratique, rien n'est généré.
- Il n'y a pas d'outil de migration (Flyway/Liquibase) : les évolutions de schéma sont des scripts SQL idempotents dans `migrations/`, appliqués à la main ([#96](https://github.com/TheHexaLab/MoodIT/issues/96)).

| Script | Effet |
|---|---|
| `migrations/2026-07-12_audit_log.sql` | Extension `pg_trgm` + table `Audit_Log` (+ index) |
| `migrations/2026-07-14_hash_codes.sql` | Élargit `verification_code` / `reset_code` à `VARCHAR(64)` (codes hachés HMAC) |
| `migrations/2026-10-12_device_key.sql` | Table `Device_Key` (clés publiques d'appareil du vocal chiffré) |

### Base locale existante (volume créé avant un changement de schéma)

Deux options :

1. **Repartir de zéro** (perd les données locales) : `docker compose -f docker-compose-dev.yml down -v` puis `up -d`. Le `init.sql` courant contient déjà toutes les tables, dont `Device_Key` et `Audit_Log`.
2. **Appliquer les scripts manquants** (idempotents, rejouables) :

```bash
docker exec -i moodit_postgres psql -U postgres -d moodit_db < migrations/2026-07-12_audit_log.sql
docker exec -i moodit_postgres psql -U postgres -d moodit_db < migrations/2026-07-14_hash_codes.sql
docker exec -i moodit_postgres psql -U postgres -d moodit_db < migrations/2026-10-12_device_key.sql
```

Adapter `-U` / `-d` à `POSTGRES_USER` / `POSTGRES_DB`. Sous PowerShell, la redirection `<` n'existe pas : utiliser `Get-Content migrations\2026-10-12_device_key.sql | docker exec -i moodit_postgres psql -U postgres -d moodit_db`.

> 💡 Symptôme typique d'une migration manquante : erreur SQL « relation "device_key" does not exist » dès qu'une fonction du vocal chiffré est utilisée, ou « value too long for type character varying(6) » au login.

Détails du schéma : [Base de données](Base-de-données).

---

# 5. Lancer les services

## 5.1 Services et ports

| Service | Port | Route gateway | Requis pour | Dépend de |
|---|---|---|---|---|
| `gateway` | 8080 | point d'entrée | tout | auth, permission, services aval |
| `auth-service` | 8083 | `/auth/**` | connexion | Postgres, SMTP (sauf code 2FA fixe) |
| `permission-service` | 8084 | — (appelé par gateway, core, voice) | toute requête authentifiée | Postgres |
| `core-service` | 8081 | `/api/**`, WebSocket `/ws` (relayé par le gateway) | application | Postgres, permission, auth/voice/execution (appels internes) |
| `mcp-service` | 8082 | `/mcp/**` | analyse MCP | Postgres, core, LLM (optionnel) |
| `execution-service` | 8085 | `/exec/**` | questions de code | Piston |
| `voice-service` | 8086 | `/api/voice/**` | salons vocaux | permission, core, LiveKit |
| `frontend` (Vite) | 5173 | — | UI | gateway (proxy Vite) |

Routes du gateway : `gateway/src/main/resources/application.properties` (la route `voice-service` est déclarée avant le fourre-tout `/api/**`). Le serveur Vite proxifie `/api`, `/mcp`, `/exec`, `/auth`, `/gateway` et `/ws` vers le gateway (`frontend/vite.config.ts`).

Voir [Architecture](Architecture) pour les flux entre services.

## 5.2 Ordre de démarrage conseillé

1. `docker compose -f docker-compose-dev.yml up -d`
2. `permission-service`
3. `auth-service`
4. `core-service`
5. `voice-service`, `mcp-service`, `execution-service` (selon les besoins)
6. `gateway`
7. `frontend`

## 5.3 Ligne de commande

Dans le dossier de chaque service :

```bash
cd core-service
./gradlew bootRun
```

Windows :

```powershell
cd core-service
.\gradlew.bat bootRun
```

> 💡 Sous Linux/macOS, si `./gradlew` renvoie « Permission denied » : `chmod +x ./gradlew` (le fichier est committé sans bit exécutable, cf. commentaire dans `.github/workflows/tests.yml`).

Frontend :

```bash
cd frontend
npm run dev
```

> ⚠️ permission-service n'a pas la ligne `spring.profiles.active=${SPRING_PROFILES_ACTIVE:}` des autres services : lancé hors Docker, son profil `dev` n'est actif que si `SPRING_PROFILES_ACTIVE` est une vraie variable d'environnement. Impact limité (seul le niveau de log diffère).

## 5.4 Scripts Windows : tout démarrer / tout arrêter

Deux scripts PowerShell lancent ou arrêtent toute la pile de dev en une commande : Postgres (`docker-compose-dev.yml`), les 6 services Java (`gradlew.bat bootRun`) et le frontend (`npm run dev`). Ils ne sont pas dans le dépôt : copier les deux blocs ci-dessous dans `dev-start.ps1` et `dev-stop.ps1` à la racine du projet, puis les exclure de git localement :

```powershell
Add-Content .git\info\exclude "dev-start.ps1`ndev-stop.ps1`n.dev-pids"
```

### Utilisation

```powershell
.\dev-start.ps1   # démarre tout, ouvre http://localhost:5173 quand tout répond
.\dev-stop.ps1    # arrête tout (les données de la BD sont conservées)
```

- Docker Desktop doit être ouvert et `.env` configuré ([2.3](#23-configurer-les-variables-denvironnement)).
- Chaque service s'ouvre dans sa propre fenêtre PowerShell (titre = nom du service) : c'est là qu'on lit ses logs ou son erreur de démarrage.
- `dev-start.ps1` refuse de démarrer si un des ports 8080–8085 ou 5173 est déjà pris, et attend au plus 5 minutes que tous répondent (le premier lancement compile tout, c'est plus long).
- `voice-service` n'est pas lancé : ajouter `"voice-service"` à `$services` et `8086` à la liste des ports (dans les deux scripts) si on en a besoin.
- Si PowerShell bloque l'exécution du script (« l'exécution de scripts est désactivée ») : `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.

### `dev-start.ps1`

```powershell
# Démarre toute la pile de dev locale : Postgres (Docker), les 6 services et le frontend.
# Chaque service s'ouvre dans sa propre fenêtre (titre = nom du service) pour lire ses logs.
# Arrêt : .\dev-stop.ps1
$root = $PSScriptRoot
$ports = @(8080, 8081, 8082, 8083, 8084, 8085, 5173)

# Déjà démarré ? On ne lance pas une deuxième copie (les ports seraient pris).
$busy = $ports | Where-Object { Get-NetTCPConnection -LocalPort $_ -State Listen -ErrorAction SilentlyContinue }
if ($busy) {
  Write-Host "Déjà en cours sur les ports : $($busy -join ', '). Lance d'abord .\dev-stop.ps1" -ForegroundColor Yellow
  exit 1
}

Write-Host "Démarrage de Postgres..." -ForegroundColor Cyan
docker compose -f "$root\docker-compose-dev.yml" up -d --wait
if ($LASTEXITCODE -ne 0) {
  Write-Host "Docker n'a pas démarré. Docker Desktop est-il ouvert ?" -ForegroundColor Red
  exit 1
}

$services = "auth-service", "permission-service", "core-service", "gateway", "mcp-service", "execution-service"
$windows = @()
foreach ($s in $services) {
  $cmd = "`$host.UI.RawUI.WindowTitle = '$s'; .\gradlew.bat bootRun"
  $windows += (Start-Process powershell -WorkingDirectory "$root\$s" -ArgumentList "-NoExit", "-Command", $cmd -PassThru).Id
}
$cmd = "`$host.UI.RawUI.WindowTitle = 'frontend'; if (-not (Test-Path node_modules)) { npm install }; npm run dev"
$windows += (Start-Process powershell -WorkingDirectory "$root\frontend" -ArgumentList "-NoExit", "-Command", $cmd -PassThru).Id

# Fenêtres à fermer par dev-stop.ps1.
$windows | Set-Content "$root\.dev-pids"

# Attend que TOUS les services et le frontend répondent, puis ouvre le navigateur (max 5 min).
Write-Host "Démarrage des services (1re fois : quelques minutes)..." -ForegroundColor Cyan
$deadline = (Get-Date).AddMinutes(5)
while ((Get-Date) -lt $deadline) {
  $down = $ports | Where-Object { -not (Get-NetTCPConnection -LocalPort $_ -State Listen -ErrorAction SilentlyContinue) }
  if (-not $down) {
    Write-Host "Prêt ! http://localhost:5173  (code 2FA : 000000)" -ForegroundColor Green
    Start-Process "http://localhost:5173"
    exit 0
  }
  Start-Sleep -Seconds 3
}
Write-Host "Toujours pas prêt après 5 min (ports : $($down -join ', ')) : regarde la fenêtre de ces services pour l'erreur." -ForegroundColor Yellow
```

### `dev-stop.ps1`

```powershell
# Arrête toute la pile de dev locale lancée par dev-start.ps1 : services, frontend, Postgres.
# Les données de la BD sont conservées (volume Docker).
$root = $PSScriptRoot

# Les applis Java tournent sous le démon Gradle (pas dans la fenêtre) : on les arrête par leur port.
foreach ($port in 8080, 8081, 8082, 8083, 8084, 8085, 5173) {
  Get-NetTCPConnection -LocalPort $port -State Listen -ErrorAction SilentlyContinue |
    ForEach-Object { Stop-Process -Id $_.OwningProcess -Force -ErrorAction SilentlyContinue }
}

# Puis on ferme les fenêtres ouvertes par dev-start.ps1.
if (Test-Path "$root\.dev-pids") {
  Get-Content "$root\.dev-pids" | ForEach-Object { taskkill /T /F /PID $_ 2>$null | Out-Null }
  Remove-Item "$root\.dev-pids"
}

docker compose -f "$root\docker-compose-dev.yml" down
Write-Host "Tout est arrêté." -ForegroundColor Green
```

---

# 6. Configuration IntelliJ

> ⚠️ Ouvrir **une fenêtre IntelliJ par module** (`File → Open`, puis sélectionner le dossier) pour que les plugins et inspections fonctionnent correctement :
>
> - `MoodIT/gateway/`
> - `MoodIT/auth-service/`
> - `MoodIT/permission-service/`
> - `MoodIT/core-service/`
> - `MoodIT/mcp-service/`
> - `MoodIT/execution-service/`
> - `MoodIT/voice-service/`
> - `MoodIT/frontend/`
>
> Seuls les services nécessaires à la tâche en cours doivent être ouverts. Chaque service est un projet Gradle indépendant (pas de build multi-projet à la racine).

## 6.1 Plugin Google Java Format

> 💡 À configurer dans chaque fenêtre de service Java.

### Installer le plugin

Navigation IntelliJ :

```text
File → Settings → Plugins → Marketplace
```

Chercher :

```text
google-java-format
```

Puis cliquer :

```text
Install
```

> 💡 IntelliJ peut proposer automatiquement l'installation via `Install Plugins`.

### Configurer le JRE IntelliJ

Navigation IntelliJ :

```text
Help → Edit Custom VM Options...
```

Ajouter :

```text
--add-exports=jdk.compiler/com.sun.tools.javac.api=ALL-UNNAMED
--add-exports=jdk.compiler/com.sun.tools.javac.code=ALL-UNNAMED
--add-exports=jdk.compiler/com.sun.tools.javac.file=ALL-UNNAMED
--add-exports=jdk.compiler/com.sun.tools.javac.parser=ALL-UNNAMED
--add-exports=jdk.compiler/com.sun.tools.javac.tree=ALL-UNNAMED
--add-exports=jdk.compiler/com.sun.tools.javac.util=ALL-UNNAMED
```

### Activer le plugin

Navigation IntelliJ :

```text
File → Settings → google-java-format Settings
```

Configurer :

- Cocher `Enable google-java-format`
- Code Style : `Default Google Java style`

### Activer le formatage automatique

Navigation IntelliJ :

```text
File → Settings → Tools → Actions on Save
```

Cocher :

```text
Reformat code
```

---

## 6.2 Inspections camelCase

Navigation IntelliJ :

```text
File → Settings → Editor → Inspections
```

Vérifier que le profil sélectionné est :

```text
Project Default
```

---

## 6.3 Run configuration — Services

>⚠️ Étape Optionnelle — IntelliJ reconnaît normalement la configuration Spring Boot automatiquement à l'ouverture d'IntelliJ dans le projet du service. N'effectuer les étapes suivantes **de cette section** que si la configuration n'a pas été détectée automatiquement après l'ouverture du fichier (**_vous n'êtes pas capable de lancer votre service avec le bouton de lancement ▶️_**).

Navigation IntelliJ :

```text
Run → Edit Configurations → + → Gradle
```

| Champ | Valeur |
|---|---|
| Name | _**Mettre le nom du service**_ |
| Store as project file | ✅ |
| Gradle project | _**Sélectionnez le dossier RACINE du service**_ |
| Run (Tasks) | `bootRun` |

Finaliser :

```text
Apply → OK
```

---

## 6.4 ESLint et Prettier

> 💡 À configurer dans la fenêtre frontend.

### ESLint

Navigation IntelliJ :

```text
File → Settings → Languages & Frameworks → JavaScript → Code Quality Tools → ESLint
```

Sélectionner :

```text
Automatic ESLint configuration
```

### Prettier

Navigation IntelliJ :

```text
File → Settings → Languages & Frameworks → JavaScript → Prettier
```

Cocher :

```text
On save
```

> 💡 Assurez vous que l'option `Automatic Prettier configuration` est sélectionnée.

---

## 6.5 Run configuration — Frontend

Navigation IntelliJ :

```text
Run → Edit Configurations → + → npm
```

| Champ | Valeur |
|---|---|
| Name | `Frontend - dev` |
| Store as project file | ✅ |
| package.json | `/chemin/absolu/vers/MoodIT/frontend/package.json` |
| Command | `run` |
| Scripts | `dev` |

---

---

# 7. Composants optionnels

L'application démarre sans ces composants ; seules les fonctions concernées sont indisponibles.

## 7.1 Vocal (voice-service + LiveKit)

Prototype retirable, branche `feature/voice-chat-prototype` uniquement ([#42](https://github.com/TheHexaLab/MoodIT/issues/42)). Détails : [Salons vocaux](Salons-vocaux).

1. Dans `.env`, ajouter :
   ```env
   VOICE_ENABLED=true
   LIVEKIT_API_KEY=devkey
   LIVEKIT_API_SECRET=dev-livekit-secret-change-me-32bytes-min
   ```
   (valeurs = replis dev de `voice-service/src/main/resources/application.properties` ; toute autre paire fonctionne si le secret fait ≥ 32 octets, puisque voice-service et le conteneur `livekit` lisent le même `.env`).
2. Recréer le conteneur LiveKit pour qu'il prenne les clés : `docker compose -f docker-compose-dev.yml up -d livekit`.
3. S'assurer que la table `Device_Key` existe ([section 4](#4-base-de-données--schéma-et-migrations)).
4. Lancer `voice-service` (8086) en plus des autres services, puis **redémarrer core-service** (`VOICE_ENABLED` conditionne ses beans de présence vocale et d'annuaire des clés).
5. Frontend : en `npm run dev`, l'UI vocale est affichée par défaut (sauf `VITE_VOICE_ENABLED=false`).

> ⚠️ `deploy/livekit.yaml` annonce `127.0.0.1` comme candidat ICE : le vocal local ne fonctionne qu'entre onglets/navigateurs **de la même machine**.

## 7.2 Exécution de code (execution-service + Piston)

Piston n'est déclaré que dans `docker-compose-prod.yml` / `docker-compose-hetzner.yml` ; l'override `docker-compose-ci.yml` publie son port 2000 sur l'hôte. Pour l'avoir en local, reprendre les commandes du job `integration` de la CI (`.github/workflows/tests.yml`), depuis la racine :

```bash
touch .env.docker   # requis : les services du compose prod le déclarent en env_file (vide suffit)
docker compose -f docker-compose-prod.yml -f docker-compose-ci.yml up -d --build piston
docker compose -f docker-compose-prod.yml -f docker-compose-ci.yml run --rm piston-init
```

- `docker compose` interpole tout le fichier prod : `FRONTEND_PORT`, `GATEWAY_PORT`, `POSTGRES_USER`, `POSTGRES_DB` doivent être définis (ils le sont dans `.env`, lu automatiquement par compose à la racine).
- `piston-init` installe 11 paquets (12 runtimes) puis s'arrête.
- Piston tourne en `privileged: true` (requis par isolate) ([#24](https://github.com/TheHexaLab/MoodIT/issues/24)).
- execution-service utilise `PISTON_URL` (défaut `http://localhost:2000`). Les questions HTML/JSX/TSX ont besoin des bundles JS (`app.vendor-dir`, défaut `/app/vendor`, construit par l'étape `jsvendor` de `execution-service/Dockerfile`).

Détails : [Exécution de code](Exécution-de-code).

## 7.3 Analyse MCP (LLM local)

`mcp-service` envoie les statistiques d'un cours à un LLM compatible avec l'API OpenAI (`POST {LLM_BASE_URL}/chat/completions`). En local, on fait tourner ce LLM avec **[Ollama](https://ollama.com)**, le même moteur que `docker-compose-prod.yml`. Rien ne sort de la machine.

> 💡 **Sans LLM**, la fonctionnalité marche quand même : si la clé est vide ou si l'appel échoue, `mcp-service` produit une analyse calculée sans IA à partir des vraies statistiques du cours (« repli déterministe »). Ce guide n'est utile que pour tester les vraies réponses du modèle.

### Configuration requise

| Modèle | Téléchargement | Mémoire libre conseillée | Remarque |
|---|---|---|---|
| `qwen2.5:7b-instruct` | ≈ 4,7 Go | 8 Go | Modèle utilisé par `docker-compose-prod.yml` et par l'évaluation `llmEval` |
| `qwen2.5:3b-instruct` | ≈ 1,9 Go | 4 Go | Plus léger, pour un portable sans carte graphique (réponses moins fines) |

Sans carte graphique (NVIDIA, ou Apple Silicon), le modèle tourne sur le processeur : une analyse peut prendre de 30 s à plus d'une minute, et la toute première est plus lente le temps que le modèle se charge en mémoire.

### Étape 1 — Installer Ollama

Choisir **une** des deux options.

#### Option A : Ollama installé sur la machine (recommandé)

**Windows**

1. Télécharger l'installateur sur https://ollama.com/download/windows et le lancer.
2. Ollama démarre en arrière-plan (icône dans la barre des tâches) et écoute sur `http://localhost:11434`.

**macOS**

```bash
brew install ollama
brew services start ollama
```

Ou télécharger l'application sur https://ollama.com/download/mac et la lancer.

**Linux**

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

Le script installe Ollama comme service `systemd` (vérifier avec `systemctl status ollama`).

#### Option B : Ollama dans Docker

Utile si on ne veut rien installer sur la machine. L'image est la même que celle de `docker-compose-prod.yml` (`ollama/ollama`), mais lancée seule, avec le port publié sur l'hôte :

```bash
docker run -d --name moodit_ollama -p 11434:11434 -v ollama_data:/root/.ollama ollama/ollama
```

Avec une carte NVIDIA (et le NVIDIA Container Toolkit, inclus dans Docker Desktop + WSL 2 sous Windows), ajouter `--gpus=all` après `docker run -d`.

Dans cette option, préfixer les commandes `ollama` des étapes suivantes par `docker exec -it moodit_ollama`, par exemple `docker exec -it moodit_ollama ollama pull qwen2.5:7b-instruct`.

### Étape 2 — Télécharger le modèle

```bash
ollama pull qwen2.5:7b-instruct
```

(ou `qwen2.5:3b-instruct` pour la version légère). Vérifier qu'il est présent :

```bash
ollama list
```

### Étape 3 — Vérifier que l'API répond

L'API compatible OpenAI d'Ollama est sous `/v1` :

```bash
curl http://localhost:11434/v1/models
```

La réponse doit lister le modèle téléchargé. Test d'une vraie génération :

```bash
curl http://localhost:11434/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"qwen2.5:7b-instruct","messages":[{"role":"user","content":"Réponds seulement: ok"}]}'
```

Sous PowerShell, utiliser `curl.exe` au lieu de `curl` (sinon c'est l'alias `Invoke-WebRequest` qui s'exécute), ou ouvrir directement `http://localhost:11434/v1/models` dans le navigateur.

### Étape 4 — Configurer `.env`

Dans le `.env` à la racine du dépôt :

```env
LLM_API_KEY=ollama
LLM_BASE_URL=http://localhost:11434/v1
LLM_MODEL=qwen2.5:7b-instruct
LLM_TIMEOUT_MS=120000
```

| Variable | Pourquoi |
|---|---|
| `LLM_API_KEY` | **Doit être non vide.** Ollama ignore la clé, mais `mcp-service` saute l'appel au LLM si elle est vide (`OpenAiCompatibleMcpAnalysisClient`). `ollama` sert de valeur bidon |
| `LLM_BASE_URL` | Sans elle, `mcp-service` vise Groq par défaut (`mcp-service/src/main/resources/application.properties`) |
| `LLM_MODEL` | Doit correspondre exactement au nom affiché par `ollama list` |
| `LLM_TIMEOUT_MS` | 120 s laisse le temps au premier appel de charger le modèle en mémoire (défaut : 60 s) |

### Étape 5 — Redémarrer `mcp-service`

Les variables ne sont lues qu'au démarrage : relancer `mcp-service` (bouton ▶️ d'IntelliJ ou `./gradlew bootRun` dans `mcp-service/`).

### Étape 6 — Tester dans l'application

1. Se connecter avec un compte qui peut gérer un cours (Administrateur ou Gardien global, ou Administrateur/Enseignant du programme du cours).
2. Ouvrir le popup d'analyse MCP d'un cours et lancer une analyse. La progression affiche « Collecte des données du cours… », puis « Analyse par l'IA en cours… ».
   - Si elle affiche **« IA indisponible : analyse de secours… »**, l'appel au LLM a échoué et le repli déterministe a pris le relais.
3. Dans la console de `mcp-service` :
   - **Aucun avertissement** : la réponse vient bien du LLM.
   - `LLM indisponible pour l'analyse #… — repli déterministe.` : l'appel a échoué. Le message qui suit indique pourquoi (connexion refusée, délai dépassé, modèle introuvable…).

### Dépannage

| Symptôme | Cause probable | Solution |
|---|---|---|
| `Connection refused` dans le message de repli | Ollama n'est pas démarré, ou n'écoute pas sur 11434 | Relancer Ollama (option A) ou `docker start moodit_ollama` (option B), puis refaire l'étape 3 |
| `model "…" not found` | `LLM_MODEL` ne correspond pas à un modèle téléchargé | `ollama list`, puis corriger `LLM_MODEL` ou faire `ollama pull` |
| Délai dépassé (timeout) | Modèle trop lent sur cette machine, surtout au premier appel | Relancer l'analyse (le modèle reste chargé quelques minutes), augmenter `LLM_TIMEOUT_MS`, ou passer à `qwen2.5:3b-instruct` |
| Repli immédiat, sans aucun appel | `LLM_API_KEY` vide, ou `mcp-service` pas redémarré après la modification de `.env` | Vérifier l'étape 4, puis l'étape 5 |
| Le front n'affiche jamais le résultat | `core-service` arrêté ou `INTERNAL_TOKEN` différent entre `core-service` et `mcp-service` | Le résultat est poussé par `core-service` ; vérifier que les deux ont le même `INTERNAL_TOKEN` |

### Évaluer le prompt (optionnel)

`mcp-service` contient une évaluation du prompt contre un vrai modèle, exclue des tests normaux. Une fois Ollama prêt :

```bash
cd mcp-service
./gradlew llmEval
```

Elle vise `http://localhost:11434/v1` et le modèle `qwen2.5:7b-instruct` par défaut ; elle est ignorée si Ollama ne répond pas. Voir [Tests et CI](Tests-et-CI).

> 💡 La production n'utilise pas ce modèle local : voir [Déploiement](Déploiement#8-llm) et [#33](https://github.com/TheHexaLab/MoodIT/issues/33). Fonctionnement détaillé de l'analyse : [Analyse MCP](Analyse-MCP).

---

# 8. Vérification complète

## 8.1 Conteneurs et services

- `docker ps` : `moodit_postgres` est `healthy`.
- Chaque service Spring affiche `Started <Nom>Application` dans sa console, sans exception au démarrage (une erreur de propriété non résolue ou une `IllegalStateException` de `DevFixedTwoFactorCode` indique une mauvaise configuration `.env`).

## 8.2 Frontend

1. S'assurer que Postgres, permission-service, auth-service, core-service et gateway sont démarrés.
2. Ouvrir `http://localhost:5173` : la page de connexion se charge sans erreur dans la console navigateur (`F12`).
3. Créer un compte avec une adresse d'un établissement autorisé (`usherbrooke.ca` ou `cegepvicto.ca`, insérés par `init.sql`).
4. Confirmer le courriel (code reçu par SMTP, ou `GET http://localhost:8083/auth/verify/{username}` directement sur auth-service en profil `dev`), puis se connecter avec le code 2FA (fixe si `DEV_FIXED_2FA_CODE` est défini).

## 8.3 Bruno

Ouvrir dans Bruno les collections du dossier `bruno/` :

| Collection | Contenu | État |
|---|---|---|
| `bruno/tests_core-service` | Requêtes REST par ressource (Programs, courses, forums, Users, Roles, establishments) sur `{{baseUrl}}` | Aucun environnement Bruno n'est committé : définir `baseUrl` dans un environnement local. Les routes protégées exigent un JWT (header `Authorization: Bearer` accepté en dev, `ALLOW_LEGACY_TOKEN=true`) |
| `bruno/tests_services` | `ws_connect` (WebSocket direct sur `ws://localhost:8081/ws?token=...`), `ws_dev_*`, `test_gateway`, `test_service_central`, `test_service_authentification` | ⚠️ Partiellement obsolète : les endpoints `/gateway/test`, `/api/test`, `/auth/test` et `/dev/ws/**` visés n'existent plus dans le code |

Voir [Tests et CI](Tests-et-CI) pour les tests automatisés (Gradle, Vitest, Playwright).

---

Pour toute question :

- Ouvrir une issue GitHub
- Ou contacter l'équipe sur Teams
