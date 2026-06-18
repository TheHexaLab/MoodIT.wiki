# Guide d'installation — MoodIT

> **Temps estimé :** 20–30 minutes  
> Sélectionner la section correspondant à votre système d'exploitation.

---

# Table des matières

1. [Installation selon le système d'exploitation](#1-installation-selon-le-système-dexploitation)
   1. [Windows](#11-windows)
   2. [macOS](#12-macos)
   3. [Linux (Ubuntu / Debian)](#13-linux-ubuntu--debian)
2. [Configuration commune](#2-configuration-commune)
3. [Lancer les services](#3-lancer-les-services)
4. [Configuration IntelliJ](#4-configuration-intellij)
5. [Vérification complète](#5-vérification-complète)

---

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

### Modifier les variables

```env
# PostgreSQL
POSTGRES_DB=moodit_db
POSTGRES_USER=postgres
POSTGRES_PASSWORD=changez_ce_mot_de_passe

# JWT — générer avec: openssl rand -base64 64
JWT_SECRET=remplacer_par_un_secret_aleatoire_min_256_bits
JWT_EXPIRATION_MS=86400000

# App
SPRING_PROFILES_ACTIVE=dev

# Services
FRONTEND_HOST=localhost
FRONTEND_PORT=5173

GATEWAY_HOST=localhost
GATEWAY_PORT=8080

CORE_SERVICE_HOST=localhost
CORE_SERVICE_PORT=8081

AUTH_SERVICE_HOST=localhost
AUTH_SERVICE_PORT=8083

MCP_SERVICE_HOST=localhost
MCP_SERVICE_PORT=8082

POSTGRES_HOST=localhost
POSTGRES_PORT=5432

PGADMIN_HOST=localhost
PGADMIN_PORT=9090
```

### Générer un secret JWT sécurisé

Linux / macOS :

```bash
openssl rand -base64 64 | tr -d '\n'
```

Windows PowerShell :

```powershell
[Convert]::ToBase64String((1..64 | ForEach-Object { Get-Random -Maximum 256 }))
```

### Faire une copie de vos variables d'environnement pour Docker

```bash
cp .env .env.docker
```


> 💡 Un fichier `.env.docker` sera utilisé lors du déploiement avec Docker Compose.
> Il est identique au `.env` mais les variables `_HOST` pointent vers les noms
> des conteneurs Docker plutôt que `localhost`. Assurez-vous de bien remplir `.env.docker` en conséquence!
>
> ⚠️ Ne jamais committer `.env` et `.env.docker`.
>
> ⚠️ Le secret JWT doit tenir sur une seule ligne.

---

# 3. Lancer les services

## Base de données PostgreSQL

### Démarrer les conteneurs de développement

```bash
docker compose -f docker-compose-dev.yml up -d
```

ou

```bash
docker-compose -f docker-compose-dev.yml up -d
```

### Arrêter les conteneurs de développement

```bash
docker compose -f docker-compose-dev.yml down -v
```

ou

```bash
docker-compose -f docker-compose-dev.yml down -v
```

### Vérifier que le conteneur fonctionne

```bash
docker ps
```

Résultat attendu :

```text
CONTAINER ID   IMAGE         STATUS         PORTS
xxxxxxxxxxxx   postgres:17   Up X seconds   0.0.0.0:5432->5432/tcp
```

---

# 4. Configuration IntelliJ

> ⚠️ Quatres fenêtres IntelliJ sont nécessaires :
>
> - une pour le service central (core-service)
> - une pour le service d'authentification (auth-service)
> - une pour le service de passerelle (gateway)
> - une pour le frontend
>
> Cela permet aux plugins et inspections de fonctionner correctement sur chaque module.

## Ouvrir les projets

### Core-Service

Navigation IntelliJ :

```text
File → Open
```

Sélectionner :

```text
MoodIT/core-service/
```

### Auth-Service

Navigation IntelliJ :

```text
File → Open
```

Sélectionner :

```text
MoodIT/auth-service/
```

### Gateway

Navigation IntelliJ :

```text
File → Open
```

Sélectionner :

```text
MoodIT/gateway/
```

### Frontend

Navigation IntelliJ :

```text
File → Open
```

Sélectionner :

```text
MoodIT/frontend/
```

---

## 4.1 Plugin Google Java Format

> 💡 À configurer dans les fenêtres core-service, auth-service et gateway.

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

## 4.2 Inspections camelCase

Navigation IntelliJ :

```text
File → Settings → Editor → Inspections
```

Vérifier que le profil sélectionné est :

```text
Project Default
```

---

## 4.3 Run configuration — Services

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

## 4.4 ESLint et Prettier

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

## 4.5 Run configuration — Frontend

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

# 5. Vérification complète

## Services (auth-service, core-service et gateway)

### Option A — Bruno

1. Ouvrir Bruno
2. Ouvrir la collection :
```text
bruno/tests_services
```
3. Les requêtes de l'équipe devraient apparaître automatiquement, sélectionnez la requête en fonction du service que vous voulez tester.
4. Appuyez sur le bouton `Send` et observez la réponse du service. Vous devriez voir un message qui confirme que le service est fonctionnel.

---

## Frontend

Ouvrir :

```text
http://localhost:5173
```

La page doit se charger sans erreur dans la console navigateur (`F12`).

### Option B — Frontend

1. S'assurer que tous les services sont démarrés (frontend, auth-service, core-service, gateway et PostgreSQL)

2. Ouvrir :

```text
http://localhost:5173
```

3. Cliquer sur chaque bouton **Tester** pour vérifier la connexion à chaque service

Résultat attendu :

| Bouton | Message |
|---|---|
| Gateway | `Gateway fonctionnel!` |
| Auth Service | `Service d'authentification fonctionnel!` |
| Core Service + BD | `Core + BD fonctionnels!` |


> 💡 Si un service est inaccessible, le message `Erreur: impossible de joindre le service` s'affichera en rouge.

---

Installation — auth-service & gateway

▎ Prérequis : avoir déjà suivi le wiki de base (repo cloné, etc.).

1. Outils à installer

- [ ] JDK 25 (Eclipse Temurin / Adoptium). Les deux services ciblent JavaLanguageVersion 25.
  - Vérifier : java -version → doit afficher 25.
- [ ] Docker Desktop (avec Docker Compose) — pour PostgreSQL 16 + pgAdmin.
  - Vérifier : docker --version et docker compose version.
- [ ] IntelliJ IDEA (recommandé) avec :
  - [ ] Plugin Lombok (intégré aux versions récentes).
  - [ ] Annotation processing activé : Settings → Build, Execution, Deployment → Compiler → Annotation Processors → Enable annotation processing. (Sinon les entités/DTO Lombok ne compilent pas.)
- [ ] Gradle : rien à installer — utiliser le wrapper fourni (./gradlew / .\gradlew.bat). Il télécharge automatiquement toutes les dépendances (Spring Boot 4.0.6, JJWT, Bucket4j, Caffeine, driver PostgreSQL, Spring Cloud Gateway…).

2. Configuration des variables d'environnement

- [ ] Copier le modèle : cp .env.example .env (à la racine du projet).
- [ ] Générer un JWT_SECRET (≥ 256 bits) : openssl rand -base64 64 → coller dans .env.
  - ⚠️ Le même JWT_SECRET est partagé par le gateway et l'auth-service (le .env unique s'en charge).
- [ ] Générer un APP_SECURITY_PEPPER : openssl rand -base64 64 → coller dans .env.
- [ ] Renseigner les accès SMTP Gmail (MAIL_USERNAME / MAIL_PASSWORD) — voir étape 3.
- [ ] Vérifier POSTGRES_* (valeurs par défaut OK pour le dev).

3. Mot de passe d'application Gmail (pour les courriels de vérification / 2FA)

▎ Un mot de passe Gmail normal ne fonctionne pas ; il faut un app password (16 caractères).

- [ ] Activer la validation en 2 étapes sur le compte Google utilisé.
- [ ] Aller dans Compte Google → Sécurité → Mots de passe des applications.
- [ ] Générer un mot de passe → copier les 16 caractères (sans espaces) dans MAIL_PASSWORD.
- [ ] Mettre l'adresse du compte dans MAIL_USERNAME.

4. Base de données

- [ ] Démarrer Postgres + pgAdmin : docker compose -f docker-compose-dev.yml up -d
  - Le schéma et les données de départ sont chargés automatiquement depuis init.sql (au premier démarrage du volume).
- [ ] (Optionnel) pgAdmin : http://localhost:9090 — login admin@admin.com / admin.
- [ ] ⚠️ Si tu modifies init.sql plus tard, recrée le volume : docker compose -f docker-compose-dev.yml down -v puis up -d.

5. Lancer les services

- [ ] Démarrer auth-service : cd auth-service && ./gradlew bootRun (ou via IntelliJ).
- [ ] Démarrer gateway : cd gateway && ./gradlew bootRun.
- [ ] Ports par défaut : gateway 8080, auth-service 8083, Postgres 5432, pgAdmin 9090.

6. Vérifier que tout marche

- [ ] Doc API (Swagger) de l'auth-service : http://localhost:8083/swagger-ui.html.
- [ ] Lancer les tests : ./gradlew test dans auth-service/ puis gateway/.

7. Lancer les tests

Depuis la racine du projet. Les 3 services backend sont des modules Gradle indépendants.

macOS / Linux (bash) :
(cd auth-service && ./gradlew test)
(cd gateway      && ./gradlew test)
(cd core-service && ./gradlew test)

Windows (PowerShell) :
cd auth-service; .\gradlew.bat test; cd ..
cd gateway;      .\gradlew.bat test; cd ..
cd core-service; .\gradlew.bat test; cd ..

- Cherche BUILD SUCCESSFUL.
- Sous PowerShell, utilise .\gradlew.bat (pas ./gradlew).

8. Tester les endpoints (Swagger)

Swagger UI de l'auth-service : http://localhost:8083/swagger-ui.html.

▎ ⚠️ Les utilisateurs de départ (admin, rosie1234, mich1234) ont un faux hash de mot de passe → ils ne peuvent pas se connecter. Pour tester, inscris un nouvel utilisateur.
▎ Le domaine de l'email doit être un établissement autorisé : @usherbrooke.ca.

Parcours complet (dans l'ordre)

1. POST /auth/register — crée une inscription en attente et envoie un code par courriel.
{
  "username": "rkarine",
  "firstName": "Karine",
  "lastName": "Roussel",
  "email": "karine.roussel@usherbrooke.ca",
  "password": "Sup3rPass!"
}

2. POST /auth/verify-email — confirme l'email avec le code reçu (crée le compte dans user_).
{ "email": "karine.roussel@usherbrooke.ca", "code": "123456" }

3. POST /auth/login — mot de passe validé → envoie un code 2FA (le token est null à ce stade).
{ "email": "karine.roussel@usherbrooke.ca", "password": "Sup3rPass!" }

4. POST /auth/verify-2fa — valide le code 2FA et renvoie enfin le JWT.
{ "email": "karine.roussel@usherbrooke.ca", "code": "123456" }

5. POST /auth/resend-code (si besoin) — renvoie un code. mode = "email" (inscription) ou "2fa" (connexion).
{ "email": "karine.roussel@usherbrooke.ca", "mode": "2fa" }

Utiliser le token

Récupère le token renvoyé par /auth/verify-2fa, puis dans Swagger clique Authorize 🔒 et colle-le (Bearer <token>) pour appeler les routes protégées.

9. Réponses d'erreur par endpoint

▎ Codes renvoyés par l'auth-service (corps JSON { "message": "..." }).

┌──────────────────────┬──────────────┬──────────────────────────────────────────────────────────────────────────┐
│       Endpoint       │  ✅ Succès   │                            Erreurs possibles                             │
├──────────────────────┼──────────────┼──────────────────────────────────────────────────────────────────────────┤
│                      │              │ 400 champs invalides · 403 domaine non autorisé (hors @usherbrooke.ca) · │
│ POST /auth/register  │ 200          │  409 email ou username déjà pris · 429 cooldown 60 s / plafond de 5      │
│                      │              │ renvois                                                                  │
├──────────────────────┼──────────────┼──────────────────────────────────────────────────────────────────────────┤
│ POST                 │ 200          │ 400 code invalide, expiré, ou trop de tentatives (≥ 5) · 409             │
│ /auth/verify-email   │              │ email/username déjà confirmé entre-temps                                 │
├──────────────────────┼──────────────┼──────────────────────────────────────────────────────────────────────────┤
│ POST /auth/login     │ 200 (token   │ 400 champs invalides · 401 email inconnu ou mauvais mot de passe · 429   │
│                      │ null)        │ compte bloqué 15 min (trop de codes 2FA erronés)                         │
├──────────────────────┼──────────────┼──────────────────────────────────────────────────────────────────────────┤
│ POST                 │ 200 (renvoie │ 400 code invalide ou expiré · 429 trop de tentatives → blocage 15 min    │
│ /auth/verify-2fa     │  le JWT)     │                                                                          │
├──────────────────────┼──────────────┼──────────────────────────────────────────────────────────────────────────┤
│ POST                 │ 200          │ 400 aucune inscription/connexion en cours, ou aucun code à renvoyer ·    │
│ /auth/resend-code    │              │ 429 cooldown / blocage actif                                             │
└──────────────────────┴──────────────┴──────────────────────────────────────────────────────────────────────────┘

Note sur le 429 selon le point d'entrée

- Via Swagger (port 8083, auth-service direct) : les 429 viennent du throttle par email (cooldown/plafond) et du verrou 2FA de 15 min.
- Via le gateway (port 8080) : s'ajoute le rate limit par IP (5/min sur register/verify/resend, 10/min sur login) → 429 + en-tête Retry-After: 60.

---

Pour toute question :

- Ouvrir une issue GitHub
- Ou contacter l'équipe sur Teams
