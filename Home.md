# MoodIT — Wiki

> Plateforme étudiante de collaboration et de révision : forums de cours, quiz, exécution de code, salons vocaux et analyse de rétroaction par IA.
> Université de Sherbrooke · Génie informatique · En ligne sur [moodit.ca](https://moodit.ca)

---

## Documentation

### Démarrer
- [Installation](Installation) : mettre en place l'environnement de développement (Windows, macOS, Linux)
- [Contribuer](Contribuer) : issues, Kanban, branches, PR et labels

### Comprendre le système
- [Architecture](Architecture) : les services, leurs ports et le parcours d'une requête
- [Authentification](Authentification) : inscription, 2FA, cookie de session, gateway
- [Permissions](Permissions) : règles d'accès, rôles, ajout d'une route protégée
- [Temps réel](Temps-réel) : WebSocket, salles, événements
- [Base de données](Base-de-données) : schéma, données de démo, migrations

### Fonctionnalités
- [Exécution de code](Exécution-de-code) : correction des questions de code avec Piston
- [Salons vocaux](Salons-vocaux) : LiveKit, chiffrement de bout en bout, modération
- [Analyse MCP](Analyse-MCP) : rétroaction de cours par IA

### Opérations
- [Tests et CI](Tests-et-CI) : lancer les tests, workflows GitHub Actions
- [Déploiement](Déploiement) : serveur Hetzner, Caddy, mises à jour

---

## Stack technique

| Couche | Technologie |
|---|---|
| Frontend | React 19, TypeScript 6, Vite 8, React Router 7, KaTeX |
| Tests frontend | Vitest, Testing Library, Playwright (bout en bout) |
| Backend | Java 25, Spring Boot 4.0.6, Gradle, 7 microservices |
| Authentification | JWT HS256 dans un cookie HttpOnly, 2FA par courriel |
| Temps réel | WebSocket natif (protocole JSON maison) |
| Vocal | LiveKit (SFU + TURN), `livekit-client`, chiffrement de bout en bout |
| Exécution de code | Piston (bac à sable multilangage) |
| IA | Client compatible OpenAI vers un modèle hébergé (Ollama en local) |
| Base de données | PostgreSQL 16 |
| Infrastructure | Docker Compose, Caddy (HTTPS), nginx, serveur Hetzner |
| Tests d'API | Bruno |

Les services backend : `gateway` (8080), `core-service` (8081), `mcp-service` (8082), `auth-service` (8083), `permission-service` (8084), `execution-service` (8085), `voice-service` (8086). Voir [Architecture](Architecture).

---

## Équipe

| Membre | Rôle |
|---|---|
| **Philip Pigeon** | Scrum Master · Fullstack |
| **Michaël Normand** | Co-Scrum Master · MCP · API · Compilation navigateur |
| **Antoine Blais** | Fullstack · Authentification |
| **Anthony Samson** | WebSockets · Temps réel |
| **Lauralie Dufour** | Base de données · Docker · API |
| **Rosie Homier-Gaudreau** | API · Base de données · Frontend |

---

## Liens utiles

- [Kanban du projet (GitHub Projects)](https://github.com/orgs/TheHexaLab/projects/1)
- [Issues](https://github.com/TheHexaLab/MoodIT/issues)
- [Projet Figma](https://www.figma.com/files/team/1636819460683397706/all-projects?fuid=1639303022488629269)
