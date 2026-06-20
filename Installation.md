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
# Copier ce fichier en .env et remplir les valeurs
# Ne JAMAIS committer .env dans le repo

# PostgreSQL
POSTGRES_DB=moodit_db
POSTGRES_USER=postgres
POSTGRES_PASSWORD=changez_moi

# JWT — générer avec: openssl rand -base64 64
JWT_SECRET=remplacer_par_un_secret_aleatoire_min_256_bits
JWT_EXPIRATION_MS=604800000

# Pepper (ajouté au mot de passe avant le hash BCrypt) — générer avec: openssl rand -base64 64
APP_SECURITY_PEPPER=une_valeur_longue_et_aleatoire_ici

# App
SPRING_PROFILES_ACTIVE=dev

# Mail (Gmail SMTP) — requis pour les codes de vérification / 2FA
MAIL_USERNAME=votre_email@domaine.com
MAIL_PASSWORD=votre_mot_de_passe(16caract)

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

Pour toute question :

- Ouvrir une issue GitHub
- Ou contacter l'équipe sur Teams
