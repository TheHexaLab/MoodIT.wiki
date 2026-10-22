# Temps réel (WebSocket)

MoodIT pousse les changements (chat, forum, cours, quiz, rôles, analyses MCP, présence vocale) via **un seul WebSocket natif par onglet**, multiplexé en « rooms ». Pas de STOMP ni de SockJS : protocole JSON maison.

```
Navigateur (appSocket.ts)
   │  wss://<origine>/ws   (cookie moodit_token envoyé automatiquement)
   ▼
Caddy ─► nginx (location /ws, Upgrade, timeouts 3600 s) ─► GATEWAY /ws
                                                            │ WebSocketProxyConfig : contrôle Origin
                                                            │ AuthHandshakeInterceptor : token + /auth/validate
                                                            │ WebSocketProxyHandler : 1 connexion aval par client
                                                            ▼  (Authorization: Bearer <jwt>)
                                                    CORE-SERVICE /ws
                                                            │ JwtHandshakeInterceptor : signature
                                                            │ RealtimeWebSocketHandler : join / leave / voice_*
                                                            │ SubscriptionRegistry (rooms en mémoire)
                                                            ▲
                         RealtimeEventPublisher ◄── services REST (après commit)
                                                 ◄── mcp-service via /internal/realtime/mcp/**
```

---

## 1. Gateway : proxy WebSocket

Le gateway WebMvc ne relaie pas nativement le WebSocket ; le proxy est écrit à la main (`gateway/src/main/java/com/moodit/gateway/ws/`).

| Classe | Rôle |
|---|---|
| `WebSocketProxyConfig` | Enregistre le handler sur `/ws`, ajoute `AuthHandshakeInterceptor`, `setAllowedOrigins(app.cors.allowed-origins)` |
| `AuthHandshakeInterceptor` | Extrait le token (cookie `moodit_token`, sinon `?token=` si `allow-legacy-token`), appelle `POST /auth/validate` ; range le token dans les attributs de session |
| `WebSocketProxyHandler` | Pour chaque client, ouvre une connexion aval `StandardWebSocketClient` vers `app.core-service.ws-url` avec `Authorization: Bearer <token>` ; relaie texte et binaire dans les deux sens |
| `DownstreamRelayHandler` | Côté aval : recopie les trames de core vers le client, ferme le client si core ferme |

Contrôles au handshake :

| Situation | Résultat |
|---|---|
| `Origin` hors `FRONT_ORIGIN` | refus (anti-CSWSH : un site tiers ne peut pas profiter du cookie) |
| Token absent | `401` |
| Token inactif (`/auth/validate` → `false`) | `401` |
| auth-service injoignable | `503` (fail-closed) |
| Core injoignable / refus aval | fermeture `SERVER_ERROR` |

- `FRONT_ORIGIN` accepte plusieurs valeurs séparées par des virgules (`parseAllowedOrigins` : trim + filtre des vides). Liste vide → **échec au démarrage** (sinon `setAllowedOrigins([])` désactiverait le contrôle). En `prod`, `app.cors.allowed-origins=${FRONT_ORIGIN}` sans repli.
- En `prod`, `?token=` est refusé (`app.auth.allow-legacy-token=false`) : cookie seulement.
- Le token est transmis à core **en header**, pas en query, pour ne pas apparaître dans les URL/journaux.
- `/ws` figure dans `app.public.routes` : le `JwtAuthFilter` HTTP le laisse passer, l'authentification se fait au handshake.
- Décorateur concurrent : `SEND_TIME_LIMIT_MS = 10 000`, `BUFFER_SIZE_LIMIT = 512 Ko` (même valeurs dans core).

---

## 2. Core : handshake et handler

### Handshake

`core-service/.../realtime/WebSocketConfig.java` enregistre `RealtimeWebSocketHandler` sur `/ws` (hors préfixe `/api`, cf. `WebMvcConfig`) avec `JwtHandshakeInterceptor` :

- token lu dans `?token=`, à défaut `Authorization: Bearer` (le gateway utilise le header) ;
- `WsJwtValidator` vérifie **uniquement** signature + expiration (même `JWT_SECRET`) ; la validation forte « token actif » a été faite par le gateway ;
- l'email (`sub`) est rangé dans l'attribut de session `userEmail` ; échec → `401`.

### Protocole entrant (client → serveur)

`core-service/src/main/java/com/moodit/core_service/realtime/RealtimeWebSocketHandler.java` :

```json
{ "type": "join",  "scope": "program", "id": 12 }
{ "type": "leave", "scope": "program", "id": 12 }
{ "type": "voice_join",  "id": 42 }
{ "type": "voice_leave", "id": 42 }
{ "type": "ping" }
```

| `type` | Traitement |
|---|---|
| `join` | `scope` ∈ `ALLOWED_SCOPES` et `id` numérique → `RoomAuthorizer.canJoin(email, scope, id)` → `registry.join`. Refus : journalisé en debug, **aucune trame d'erreur** renvoyée. Un `join` `program` déclenche aussi l'envoi du snapshot de présence vocale |
| `leave` | toujours accepté (se désabonner n'expose rien) |
| `voice_join` / `voice_leave` | présence vocale (`id` = forum `Voice`) ; ignoré si `moodit.voice.enabled=false` |
| autre (`ping`…) | ignoré (JSON invalide aussi) |

`ALLOWED_SCOPES` = `channel`, `forum`, `program`, `user`, `mcp`, `establishment`, `adminRoles`. L'autorisation de chaque scope est décidée par `permission-service` (`/permissions/can-join`) via `RemoteRoomAuthorizer` : voir [Permissions](Permissions) (§5).

À la fermeture : retrait de la présence vocale **puis** de toutes les rooms.

### `SubscriptionRegistry`

`realtime/SubscriptionRegistry.java` — état **en mémoire** :

- `rooms` : `ConcurrentHashMap<"scope:id", Set<WebSocketSession>>` (sessions décorées `ConcurrentWebSocketSessionDecorator`) ;
- `decorated` : session brute → session décorée ;
- `broadcast(scope, id, payload)` (une room), `broadcastAll(payload)` (toutes les sessions, dédupliquées), `sendTo(session, payload)` (une session) ;
- une room vide est purgée ; une erreur d'envoi est journalisée sans interrompre la diffusion.

### Présence vocale

Beans conditionnés par `moodit.voice.enabled=true` (`@ConditionalOnProperty`) :

- `VoicePresenceService` : à `voice_join`, revérifie `canJoin(email, "channel", forumId)`, résout cours + programmes du forum, met à jour le registre, diffuse `voice:presence` sur chaque `program:<id>` concerné ;
- `VoicePresenceRegistry` : `forumId → participants par session` (+ routage cours/programmes résolu une fois), méthodes `synchronized`. La vérité média reste LiveKit ; ce registre n'est qu'un reflet pour la barre latérale, nettoyé automatiquement à la fermeture du WebSocket.

Voir [Salons-vocaux](Salons-vocaux).

---

## 3. Évènements sortants

Construits par `realtime/RealtimeEventPublisher.java` sous la forme `{ "type": "...", ...champs }` (valeurs `null` conservées). Ils reproduisent l'union `ServerEvent` de `frontend/src/services/appSocket.ts`.

| Room | Évènements |
|---|---|
| `channel:<forumId>` | `message:created`, `message:edited`, `message:deleted` |
| `forum:<forumId>` | `post:created` (`parentId`), `post:edited` (`title` pour un sujet), `post:deleted`, `post:voted` (`value` ∈ −1, 0, 1) |
| `program:<programId>` | `course:created`, `course:edited`, `course:deleted`, `section:changed`, `quiz:created`, `quiz:updated`, `quiz:reordered`, `quiz:deleted`, `voice:presence` |
| `user:<userId>` | `program:created`, `program:updated`, `program:deleted`, `subscription:added`, `subscription:removed`, `program:roleChanged`, `user:globalRolesChanged`, `quiz:attempt-graded`, `quiz:attempt-failed` |
| `mcp:<courseId>` | `mcp:analysis-created`, `mcp:analysis-failed`, `mcp:analysis-progress` (les deux derniers portent le `userId` du lanceur) |
| `establishment:0` | `establishment:updated`, `establishment:upserted`, `establishment:deleted` |
| `adminRoles:0` | `adminRoles:changed` (liste à jour des porteurs d'un rôle global) |
| toutes les sessions | `user:updated` (profil modifié, `broadcastAll`) |

> 💡 Pour le chat et le forum, `*:created` doit réémettre le `client_msg_id` / `client_post_id` reçu au POST : c'est ce qui permet au front de dédupliquer l'écho de son message optimiste.

### Publication après commit

Les services n'appellent pas le publisher directement dans la transaction : `ProgramService`, `EstablishmentService`, `ForumService`, `CourseService`, `RoleService` et `QuizService` ont chacun un helper privé `afterCommit(Runnable)` qui enregistre une `TransactionSynchronization` (exécution immédiate hors transaction). Aucun client ne reçoit donc un état qui serait annulé par un rollback. Côté vocal, `VoiceChannelCloser` et `DeviceKeyNotifier` utilisent `@TransactionalEventListener(phase = AFTER_COMMIT)`.

### Pont interne MCP

Le registre de sessions n'existe que dans `core-service`. `mcp-service` (`service/mcp/McpRealtimeGateway.java`) pousse donc ses résultats par HTTP :

| Endpoint (core) | Relayé vers |
|---|---|
| `POST /internal/realtime/mcp/analysis-created` `{ courseId, id, createdAt, strengthsCount, improvementsCount }` | `mcp:analysis-created` |
| `POST /internal/realtime/mcp/analysis-failed` `{ courseId, userId, reason }` | `mcp:analysis-failed` |
| `POST /internal/realtime/mcp/analysis-progress` `{ courseId, userId, step }` | `mcp:analysis-progress` |

`core-service/.../realtime/internal/RealtimeInternalController.java` : non routé par le gateway, header `X-Internal-Token` exigé (temps constant) → `403` sinon ; réponse `204`. Voir [Analyse-MCP](Analyse-MCP).

---

## 4. Frontend : `appSocket.ts`

`frontend/src/services/appSocket.ts`, instancié une fois dans `pages/Dashboard/Dashboard.tsx` (`useMemo(() => createAppSocket(), [])`).

| Aspect | Comportement |
|---|---|
| URL | `VITE_WS_URL` si défini, sinon `ws(s)://<host de la page>/ws` |
| Authentification | cookie HttpOnly envoyé automatiquement (même origine) ; plus de token en query |
| Façades | `channels`, `forums`, `courses` (rooms `program`), `programs` (rooms `user`), `mcp`, `establishments`, `adminRoles`, `voice` |
| Heartbeat | `{ type: 'ping' }` toutes les 30 s (évite la coupure d'un proxy/NAT inactif) |
| Reconnexion | backoff exponentiel 1 s → ×2, plafonné à 15 s ; aucune reconnexion après `close()` volontaire ou si le socket a été remplacé (double montage StrictMode) |
| Ré-abonnement | à chaque `onopen`, renvoie `join` pour toutes les rooms actives et `voice_join` pour les salons vocaux en cours |
| Resync | après une **re**connexion, appelle `onResync` des abonnés `mcp` et `courses` (les évènements manqués ne sont pas rejoués) |
| Parsing | `JSON.parse` en `ServerEvent`, aiguillage par `type` vers les handlers de la room |

nginx (`frontend/Dockerfile`) : `location /ws` sans slash final, en-têtes `Upgrade`/`Connection`, `proxy_read_timeout`/`proxy_send_timeout` à `3600s`. Vite : proxy `/ws` avec `ws: true`.

---

## 5. Tests

| Classe | Méthodes | Portée |
|---|---|---|
| `gateway` `ws/AuthHandshakeInterceptorTest` | 9 | cookie, query legacy, `/auth/validate`, 401/503 |
| `gateway` `ws/WebSocketProxyConfigTest` | 5 | parsing et fail-fast de `FRONT_ORIGIN` |
| `core-service` `realtime/RealtimeEventPublisherTest` | 10 | format et room des évènements |
| `core-service` `realtime/RealtimeWebSocketHandlerTest` | 7 | join/leave, scopes, refus |
| `core-service` `realtime/RemoteRoomAuthorizerTest` | 4 | appel `can-join`, fail-closed |
| `core-service` `realtime/WsJwtValidatorTest` | 4 | signature valide/absente/falsifiée |
| `frontend` `services/appSocket.test.ts` | 63 cas | façades, reconnexion, resync |

---

## 6. Limites connues

- **État en mémoire, instance unique** : rooms (`SubscriptionRegistry`), présence vocale (`VoicePresenceRegistry`) et connexions aval du gateway vivent dans la JVM. Impossible de lancer plusieurs instances de `core-service` sans bus partagé ; un redémarrage coupe tous les clients ([#95](https://github.com/TheHexaLab/MoodIT/issues/95)).
- **Pas de rejeu** : un client reconnecté ne reçoit pas les évènements manqués ; seuls `mcp` et `courses` implémentent un resync.
- **Join refusé silencieux** : aucune trame d'erreur n'est renvoyée au client.
- **Révocation en cours de session** : le token n'est validé qu'au handshake ; un `logout` ailleurs ne ferme pas une connexion WebSocket déjà ouverte.
