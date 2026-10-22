# Architecture

Vue d'ensemble technique de MoodIT : services, ports, flux d'une requête, propagation de l'identité, appels internes et structure du frontend.

> Source de vérité : le code de la branche `feature/voice-chat-prototype`. Les chemins cités sont relatifs à la racine du dépôt.

---

## 1. Services

Tous les services backend sont des modules Gradle **indépendants** (pas de build multi-projet) : Spring Boot **4.0.6**, Java **25** (toolchain dans chaque `build.gradle.kts`), images Docker `eclipse-temurin:25-jdk` (build) → `eclipse-temurin:25-jre` (exécution).

| Service | Port (défaut) | Responsabilité | Stack / dépendances notables | Base de données |
|---|---|---|---|---|
| `gateway` | `8080` (`GATEWAY_PORT`) | Point d'entrée unique : routage, authentification (JWT), appel du PDP de permissions, proxy WebSocket `/ws` | Spring Cloud Gateway **Server WebMvc** (BOM `2025.1.1`), `spring-boot-starter-websocket`, JJWT 0.12.6 | — |
| `core-service` | `8081` (`CORE_SERVICE_PORT`) | Domaine métier (établissements, programmes, cours, forums, quiz, rôles, audit, clés d'appareil du vocal), WebSocket temps réel | WebMVC, WebSocket, Data JPA, Validation, springdoc 2.8.8, MapStruct 1.6.3, JJWT | PostgreSQL |
| `mcp-service` | `8082` (`MCP_SERVICE_PORT`) | Analyse de cours par LLM (« MCP »), repli déterministe | WebMVC, Data JPA, client HTTP compatible OpenAI | PostgreSQL (partagée, ne possède pas le schéma) |
| `auth-service` | `8083` (`AUTH_SERVICE_PORT`) | Inscription, vérification courriel, connexion + 2FA, mot de passe oublié, émission/révocation du JWT, courriels | WebMVC, Security, Data JPA, Mail, springdoc 2.8.8, JJWT | PostgreSQL |
| `permission-service` | `8084` (`PERMISSION_SERVICE_PORT`) | PDP central : `/permissions/validate` (REST) et `/permissions/can-join` (rooms) | WebMVC, Security, Data JPA | PostgreSQL (lecture) |
| `execution-service` | `8085` (`EXEC_SERVICE_PORT`) | Exécution/correction de code étudiant via Piston | WebMVC, Security, Validation ; image avec étape `node:20-alpine` (bundle JS) | — |
| `voice-service` | `8086` (`VOICE_SERVICE_PORT`) | Signature des JoinToken LiveKit, modération vocale, éjection d'appareils | WebMVC, Validation, JJWT | — |
| `frontend` | `5173` (`FRONTEND_PORT`) | SPA React ; en conteneur, nginx sert les statiques et relaie vers le gateway | React 19, Vite 8, TypeScript 6 (voir §7) | — |
| `postgres` | `5432` (`POSTGRES_PORT`) | Base unique partagée | image `postgres:16`, `init.sql` monté | — |
| `pgadmin` (dev) | `9090` (`PGADMIN_PORT`) | Console d'administration BD | `dpage/pgadmin4`, `servers.json` | — |
| `livekit` | `7880` (signalisation), `7881/tcp`, `7882/udp` (+ `3478/udp`, `5349` TURN en prod Hetzner) | SFU WebRTC du vocal | `livekit/livekit-server:v1.13.9` | — |
| `piston` | `2000` (interne) | Bac à sable multi-langages (isolate), `privileged: true` | `ghcr.io/engineer-man/piston` patché (`piston/Dockerfile`) + `piston-init` (installe 11 paquets) | — |
| LLM | `11434` (Ollama) ou API externe | Modèle d'analyse pour `mcp-service` | `docker-compose-prod.yml` : Ollama `qwen2.5:7b-instruct` local ; `docker-compose-hetzner.yml` : Groq `llama-3.3-70b-versatile` | — |
| `caddy` (Hetzner) | `80`, `443` | TLS Let's Encrypt, en-têtes de sécurité (CSP, HSTS…), seul conteneur exposé | `caddy:2-alpine`, `deploy/Caddyfile` | — |

Fichiers Compose :

| Fichier | Contenu |
|---|---|
| `docker-compose-dev.yml` | Postgres, pgAdmin, LiveKit seulement — les services Java et Vite tournent sur le poste |
| `docker-compose-prod.yml` | Tous les services + Ollama/`ollama-init`, Piston/`piston-init` ; **pas** de LiveKit ni de Caddy |
| `docker-compose-hetzner.yml` | Variante VPS : Caddy ajouté, Ollama retiré (Groq), LiveKit avec TURN, `mem_limit` par conteneur |
| `docker-compose-ci.yml` | Override CI : publie le port 2000 de Piston |

Voir [Installation](Installation) et [Déploiement](Déploiement).

---

## 2. Flux d'une requête

### Production (Hetzner)

```
Navigateur
   │  HTTPS / WSS  (moodit.ca)
   ▼
┌──────────────────────┐   livekit.moodit.ca ─► livekit:7880 (signalisation WSS)
│ Caddy :443           │   média WebRTC : UDP 7882 directement sur le VPS
└─────────┬────────────┘
          │ reverse_proxy frontend:5173
          ▼
┌──────────────────────────────────────────────┐
│ frontend (nginx :5173)                       │
│  /            → statiques (SPA, fallback)    │
│  /api/ /mcp/ /exec/ /auth/ /gateway/ /ws     │
│               → proxy_pass http://gateway:8080│
└─────────┬────────────────────────────────────┘
          ▼
┌──────────────────────────────────────────────┐        POST /auth/validate
│ gateway :8080                                │ ─────────────────────────► auth-service :8083
│  JwtAuthFilter (REST)                        │        POST /permissions/validate
│  WebSocketProxyHandler (/ws)                 │ ─────────────────────────► permission-service :8084
└──┬──────────┬──────────┬──────────┬──────────┘
   │/api/voice│/api/**   │/auth/**  │/mcp/**   │/exec/**
   ▼          ▼          ▼          ▼          ▼
 voice:8086 core:8081  auth:8083  mcp:8082   execution:8085 ──► piston:2000
                │                    │
                └──── PostgreSQL ────┘ (+ auth, permission)
```

### Développement

Le serveur Vite (`frontend/vite.config.ts`) joue le rôle de nginx : il proxifie `/api`, `/mcp`, `/exec`, `/auth`, `/gateway` et `/ws` (avec `ws: true`) vers `http://${GATEWAY_HOST}:${GATEWAY_PORT}` (lus dans `../.env`). Le navigateur reste donc **mono-origine** (`localhost:5173`), condition du cookie `SameSite=Strict`.

> 💡 Le préfixe `/gateway/` est encore proxifié par nginx et Vite, mais le gateway n'expose plus d'endpoint `/gateway/test` (absent de `GatewayApplication.java`).

---

## 3. Table de routage du gateway

Source : `gateway/src/main/resources/application.properties`. ⚠️ **L'ordre des index est l'ordre d'évaluation** (première route qui matche) : `voice-service` doit précéder le fourre-tout `/api/**`.

| Index | id | Prédicat | Cible |
|---|---|---|---|
| 0 | `voice-service` | `Path=/api/voice/**` | `http://${VOICE_SERVICE_HOST:localhost}:${VOICE_SERVICE_PORT:8086}` |
| 1 | `core-service` | `Path=/api/**` | `http://${CORE_SERVICE_HOST:localhost}:${CORE_SERVICE_PORT:8081}` |
| 2 | `auth-service` | `Path=/auth/**` | `http://${AUTH_SERVICE_HOST:localhost}:${AUTH_SERVICE_PORT:8083}` |
| 3 | `mcp-service` | `Path=/mcp/**` | `http://${MCP_SERVICE_HOST:localhost}:${MCP_SERVICE_PORT:8082}` |
| 4 | `execution-service` | `Path=/exec/**` | `http://${EXEC_SERVICE_HOST:localhost}:${EXEC_SERVICE_PORT:8085}` |
| — | (proxy WS maison) | `/ws` | `app.core-service.ws-url=ws://${CORE_SERVICE_HOST}:${CORE_SERVICE_PORT}/ws` |

Aucun préfixe n'est retiré (pas de `StripPrefix`) :

- `core-service` ajoute `/api` à ses contrôleurs via `WebMvcConfig.addPathPrefix` (sauf packages `realtime` et `internal`) — `core-service/src/main/java/com/moodit/core_service/WebMvcConfig.java` ;
- `mcp-service` mappe sous `/mcp`, `execution-service` sous `/exec`, `voice-service` directement sous `/api/voice/...`.

**Routes publiques** (`app.public.routes`) : `/auth/login`, `/auth/register`, `/auth/verify`, `/auth/verify-email`, `/auth/verify-2fa`, `/auth/resend-code`, `/auth/forgot-password`, `/auth/reset-password`, `/auth/logout`, `/ws`. `/ws` est « public » pour le filtre HTTP car authentifié au handshake (voir [Temps-réel](Temps-réel)).

> 💡 Aucune route `/internal/**` n'est déclarée : les endpoints internes sont **inatteignables** depuis l'extérieur.

---

## 4. Propagation de l'identité

```
cookie moodit_token
      │
      ▼
JwtAuthFilter (gateway)
  1. route publique ? → retire X-User-Email, laisse passer
  2. met le body en cache (POST/PUT/PATCH JSON ≤ 1 Mo)
  3. retire tout X-User-Email fourni par le client
  4. JWT : signature + expiration (local)                  → 401 sinon
  5. POST auth-service /auth/validate (token encore actif) → 401 / 503
  6. POST permission-service /permissions/validate
       { email, path, method, body, query }                → 403 / 503
  7. injecte X-User-Email = subject du JWT
      │
      ▼
service aval (GatewayAuthFilter lit X-User-Email)
```

- Fichiers : `gateway/src/main/java/com/moodit/gateway/filter/JwtAuthFilter.java`, `CachedBodyRequest.java`, `StrippedHeaderRequest.java`, `WrappedRequest.java`.
- Fail-closed : auth-service ou permission-service injoignable → **503**.
- Les services aval **ne revérifient pas les rôles** : ils font confiance à `X-User-Email` (hypothèse documentée en tête de `PermissionService.java`). Ils ne doivent donc jamais être joignables hors du réseau Docker `internal`.
- Côté aval : `core-service/.../security/GatewayAuthFilter.java` (idem dans `mcp-service` et `execution-service`) pose une `Authentication` si le header est présent. `voice-service` lit `@RequestHeader("X-User-Email")` directement.

> ⚠️ `core-service/.../SecurityConfig.java` se termine par `.anyRequest().permitAll()` : contrairement au commentaire de `GatewayAuthFilter`, un appel direct sans header n'est **pas** rejeté par Spring Security dans core. `execution-service` utilise `.anyRequest().authenticated()`, `mcp-service` `.permitAll()`. L'isolation réseau est la vraie barrière.

Détails : [Authentification](Authentification), [Permissions](Permissions).

---

## 5. Endpoints internes (`/internal/**`)

Appels service-à-service, **non routés** par le gateway, authentifiés par le header `X-Internal-Token` (= `app.internal.token` = `INTERNAL_TOKEN`), comparé en temps constant (`MessageDigest.isEqual`). Si le jeton configuré est vide, le contrôle est désactivé ; les `application-prod.properties` de `auth-service`, `core-service`, `mcp-service` et `voice-service` déclarent `app.internal.token=${INTERNAL_TOKEN}` **sans repli** (démarrage refusé si absent).

| Appelant | Appelé | Endpoint | Usage |
|---|---|---|---|
| `mcp-service` (`McpRealtimeGateway`) | `core-service` | `POST /internal/realtime/mcp/analysis-created` · `analysis-failed` · `analysis-progress` | Pousser les évènements MCP sur le WebSocket |
| `mcp-service` (`CoreQuizStatsClient`) | `core-service` | `GET /internal/quiz-stats/course/{courseId}` | Statistiques de quiz d'un cours |
| `core-service` (`ExecutionClient`) | `execution-service` | `POST /internal/exec/evaluate` | Correction asynchrone des questions de code |
| `core-service` (`DeviceKeyNotifier`, après commit) | `auth-service` | `POST /internal/mail/new-voice-device` | Courriel « nouvel appareil » (vocal chiffré) |
| `core-service` (`DeviceKeyNotifier`, après commit) | `voice-service` | `POST /internal/devices/{deviceId}/eject?userId=…` | Éjecter un appareil révoqué |
| `core-service` (`VoiceChannelCloser`, après commit) | `voice-service` | `POST /internal/channels/deleted` | Fermer les salons vocaux supprimés |
| `voice-service` (`DeviceOwnershipClient`) | `core-service` | `GET /internal/keys/devices/{deviceId}/owner?email=…` | Vérifier qu'un appareil appartient à l'utilisateur |

Appels vers `permission-service` (sans jeton, réseau interne) :

| Appelant | Endpoint |
|---|---|
| `gateway` (`JwtAuthFilter`) | `POST /permissions/validate` |
| `core-service` (`realtime/RemoteRoomAuthorizer`) | `POST /permissions/can-join` |
| `voice-service` (`authz/RemoteRoomAuthorizer`) | `POST /permissions/can-join` (dont scope `voiceModerate`) |

> ⚠️ `execution-service` n'a pas de `application-prod.properties` : `app.internal.token=${INTERNAL_TOKEN:dev-internal-token-change-me}` garde son repli dev en production si la variable manque.

---

## 6. Ajouter un nouveau service — liste de contrôle

Dérivée du câblage des services existants.

1. **Module** : nouveau dossier avec `build.gradle.kts` (Spring Boot 4.0.6, toolchain Java 25), wrapper Gradle, `Dockerfile` multi-étapes `eclipse-temurin:25-jdk` → `25-jre`.
2. **Configuration** (`src/main/resources/application.properties`) :
   - `spring.config.import=optional:file:../.env[.properties]` ;
   - `spring.profiles.active=${SPRING_PROFILES_ACTIVE:}` (relais nécessaire en import de properties) ;
   - `server.port=${MONSERVICE_PORT:<port libre>}` ;
   - `application-prod.properties` : secrets **sans valeur de repli** (`${INTERNAL_TOKEN}`, etc.).
3. **`.env.example`** : `MONSERVICE_HOST` / `MONSERVICE_PORT`.
4. **Compose** : bloc dans `docker-compose-prod.yml` **et** `docker-compose-hetzner.yml` (`env_file: .env.docker`, réseau `internal`, `expose` plutôt que `ports`, `mem_limit` + `JAVA_TOOL_OPTIONS` côté Hetzner, `depends_on`). Ajouter le service au `depends_on` du gateway si pertinent.
5. **Gateway** : nouvelle entrée `spring.cloud.gateway.server.webmvc.routes[N]` + variable `app.<service>.url` si besoin. ⚠️ Un préfixe plus spécifique que `/api/**` doit être placé **avant** l'index du core.
6. **Nouveau préfixe d'URL** (hors `/api`, `/auth`, `/mcp`, `/exec`) : ajouter un `location` dans le nginx inline de `frontend/Dockerfile` et une entrée `proxy` dans `frontend/vite.config.ts`.
7. **Identité** : lire `X-User-Email` (filtre type `GatewayAuthFilter`) ; ne jamais prendre l'identité dans le body.
8. **Permissions** : règles dans `permission-service/.../PermissionService.java#buildRules()` (fabrique dédiée si le préfixe n'est pas `/api`, comme `mcpRule` / `execRule`). Toute route mutante sans règle est refusée (default-deny). Voir [Permissions](Permissions).
9. **Manifestes de routes** : copier `MutatingRouteManifestTest` (package de base + préfixe externe), committer `src/test/resources/mutating-routes.txt` et `readable-routes.txt`, puis ajouter ces chemins aux listes `MANIFESTS` / `READABLE_MANIFESTS` de `permission-service/.../RouteCoverageTest.java`.
10. **Endpoints internes** : sous `/internal/**`, exclus des manifestes (le scanner ignore les packages `.internal.` et les bases `/internal`), protégés par `X-Internal-Token`.
11. **CI** : ajouter le dossier à `matrix.service` dans `.github/workflows/tests.yml`.

> ⚠️ La matrice CI actuelle est `[auth-service, core-service, execution-service, gateway, mcp-service]` : **`permission-service` et `voice-service` n'y figurent pas**, donc `RouteCoverageTest` ne tourne pas en CI. Voir [Tests-et-CI](Tests-et-CI).

---

## 7. Frontend

### Versions (`frontend/package.json`)

| Paquet | Version |
|---|---|
| `react` / `react-dom` | `^19.2.6` |
| `react-router-dom` | `^7.17.0` |
| `vite` | `^8.0.12` (`@vitejs/plugin-react` `^6.0.1`) |
| `typescript` | `~6.0.2` |
| `livekit-client` | `^2.22.4` |
| `katex`, `prismjs`, `prism-react-renderer` | rendu maths / code |
| `vitest` | `^2.1.9` (+ `@testing-library/react`, `jsdom`) |
| `@playwright/test` | `^1.64.0` (dossier `frontend/e2e/`) |
| `eslint` | `^10.3.0` (`--max-warnings 0`) |

Scripts : `dev`, `build` (`tsc -b && vite build`), `lint`, `test` (`vitest run`), `e2e` (`playwright test`). Image : `node:20-alpine` → `nginx:alpine`. `VITE_VOICE_ENABLED` est figé **au build** (argument Docker).

> 💡 Aucune dépendance Axios ni STOMP/SockJS : HTTP via `fetch`, temps réel via `WebSocket` natif.

### Dossiers de `frontend/src`

| Dossier | Contenu |
|---|---|
| `pages/` | `LoginPage.tsx`, `Register/`, `VerifyCode/`, `ForgotPassword/`, `ResetPassword/`, `Dashboard/` (`Dashboard.tsx`, `dashboardApi.ts`, `dashboardDataSource.ts`, `programMerge.ts`), `Home.tsx`, `PopupTests.tsx` |
| `components/` | ~24 composants (popups de gestion, `MainPanel`, `CourseMenu`, `ProgramMenu`, `QuizEditor`, `UserMenu`, `ProtectedRoute.tsx`…) |
| `context/` | `CurrentUserProvider` (appel unique de `GET /api/me`), `ThemeProvider` |
| `helpers/` | `api.ts` (`apiFetch` + appels auth/me), `auth.ts`, `permissions.ts`, `roles.ts`, `serverError.ts`, `userSettings.ts`, `theme.ts`, `color.ts`, `forumLimits.ts` |
| `services/` | `appSocket.ts` (WebSocket), `voiceApi.ts` |
| `types/` | `domain.ts` |
| `mocks/`, `assets/` | données de démo, icônes |

Tests unitaires colocalisés (`*.test.ts[x]`) dans `helpers/`, `context/`, `services/`, `pages/Dashboard/`.

### Routage (`frontend/src/App.tsx`)

| Chemin | Élément |
|---|---|
| `/login` | `LoginPage` |
| `/register` | `Register` |
| `/verify-code` | `VerifyCode` |
| `/forgot-password` | `ForgotPassword` |
| `/reset-password` | `ResetPassword` |
| `/home` | `CurrentUserProvider` → `ProtectedRoute` → `Dashboard` |
| `/` | redirection vers `/home` |
| `*` | redirection vers `/login` |

`ProtectedRoute` lit le statut de `CurrentUserProvider` (`checking` → `LoadingPage`, `unauthed` → `/login`).

### `apiFetch` et cookie HttpOnly

`frontend/src/helpers/api.ts` : `apiFetch` appelle `fetch(input, { ...init, credentials: 'include' })`. Le JWT voyage dans le cookie **HttpOnly** `moodit_token`, invisible au JavaScript ; le front ne stocke plus de token. Sur un **401**, `clearToken()` purge un éventuel résidu `localStorage` et redirige vers `/login`. La déconnexion passe par `POST /auth/logout` (`components/UserMenu/UserMenu.tsx`), seul moyen d'effacer le cookie.
