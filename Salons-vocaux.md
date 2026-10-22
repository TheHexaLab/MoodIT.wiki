# Salons vocaux

Salons vocaux, caméra et partage d'écran **chiffrés de bout en bout**, attachés aux canaux de type `Voice` d'un cours. L'architecture repose sur un SFU **LiveKit**, un microservice `voice-service` qui émet les jetons d'accès, un annuaire de clés d'appareil dans `core-service` et un client React (`frontend/src/components/Voice/`).

> ⚠️ **Statut** : la fonctionnalité vit sur la branche `feature/voice-chat-prototype`, **pas encore fusionnée** ([#42](https://github.com/TheHexaLab/MoodIT/issues/42)). Les appels privés sont prévus ([#46](https://github.com/TheHexaLab/MoodIT/issues/46)).

Documents de conception dans le dépôt :
- [`voice-service/E2EE.md`](https://github.com/TheHexaLab/MoodIT/blob/feature/voice-chat-prototype/voice-service/E2EE.md) : chiffrement de bout en bout.
- [`voice-service/MODERATION.md`](https://github.com/TheHexaLab/MoodIT/blob/feature/voice-chat-prototype/voice-service/MODERATION.md) : contrat de modération.

Voir aussi : [Architecture](Architecture), [Permissions](Permissions), [Temps-réel](Temps-réel), [Déploiement](Déploiement).

## Vue d'ensemble

```
Navigateur ──POST /api/voice/token──► gateway ──► voice-service ──► permission-service (can-join)
    │                                                   └──────────► core /internal/keys/devices/{id}/owner
    │ JoinToken (JWT HS256)
    ▼
LiveKit SFU (signalisation 7880, média UDP 7882 / TCP 7881, TURN 3478/5349)
    ▲  trames chiffrées (E2EE), clés échangées sur le data channel « moodit.e2ee »
```

## Activation

| Flag | Portée | Défaut | Source |
|---|---|---|---|
| `VOICE_ENABLED` → `moodit.voice.enabled` | core-service : annuaire de clés, présence, fermeture des salons | `false` | `core-service/src/main/resources/application.properties` |
| `VOICE_ENABLED` → `VITE_VOICE_ENABLED` (build arg) | frontend : affichage de l'UI vocale | prod : masquée sauf `true` ; dev : visible sauf `false` | `docker-compose-hetzner.yml`, `frontend/src/services/voiceApi.ts` |

`voice-service` n'a **pas** de flag : son déploiement suffit à activer la fonctionnalité (`VoiceProperties.java`). Les beans vocaux de core (`DeviceKeyController`, `DeviceKeyService`, `DeviceKeyNotifier`, `VoiceChannelCloser`, `VoicePresenceService`, `VoicePresenceRegistry`, `InternalDeviceKeyController`) sont tous annotés `@ConditionalOnProperty(prefix = "moodit.voice", name = "enabled", havingValue = "true")`.

## LiveKit (SFU)

Image `livekit/livekit-server:v1.13.9` (dev et Hetzner), alignée sur `livekit-client` `^2.22.4` côté frontend. Les clés d'API arrivent par `LIVEKIT_KEYS: "${LIVEKIT_API_KEY}: ${LIVEKIT_API_SECRET}"`, jamais dans le YAML.

| Port | Protocole | Rôle |
|---|---|---|
| 7880 | TCP (WS/HTTP) | Signalisation. En prod, atteinte par Caddy (`livekit.moodit.ca` → `livekit:7880`). |
| 7881 | TCP | Repli ICE/TCP |
| 7882 | UDP | Média WebRTC (port unique multiplexé) |
| 3478 | UDP | TURN/UDP (prod seulement) |
| 5349 | TCP | TURN/TLS (prod seulement) |

| Fichier | Usage | Particularités |
|---|---|---|
| `deploy/livekit.yaml` | dev (Docker Desktop, `docker-compose-dev.yml`) | `node_ip: 127.0.0.1`, `use_external_ip: false`, pas d'ICE-Lite |
| `deploy/livekit-prod.yaml` | prod (`docker-compose-hetzner.yml`) | `use_external_ip: true`, TURN intégré sur `turn.moodit.ca` |

Les deux fichiers fixent `room.max_participants: 50`.

💡 En prod, LiveKit lit le certificat TLS de `turn.moodit.ca` obtenu par Caddy (volume `caddy_data` monté en lecture seule). LiveKit ne le charge qu'au démarrage : il faut le redémarrer après un renouvellement (voir `deploy/DEPLOY.md`). La CSP du `deploy/Caddyfile` autorise `https://livekit.moodit.ca` et `wss://livekit.moodit.ca` dans `connect-src`.

## voice-service

Port `VOICE_SERVICE_PORT` (défaut `8086`). Le gateway route `/api/voice/**` vers ce service **sans strip** ; cette route doit être déclarée avant le fourre-tout `/api/**` de core (`gateway/src/main/resources/application.properties`). Le service n'a pas de base de données.

### `POST /api/voice/token`

`voice/VoiceTokenController.java`. Corps (`VoiceTokenRequest`) : `{ "channelId": 11, "deviceId": "<uuid>" }`. L'identité vient du header `X-User-Email` posé par le gateway.

Étapes :
1. Pas de `X-User-Email` → `401`.
2. `RemoteRoomAuthorizer.canJoin(email, "channel", channelId)` via `POST /permissions/can-join` du permission-service. Échec ou service injoignable → `403` (fail-closed).
3. `DeviceOwnershipClient.activeOwner()` via `GET /internal/keys/devices/{deviceId}/owner?email=…` sur core, avec `X-Internal-Token`. Appareil absent, révoqué ou d'un autre utilisateur → `403 "Appareil non reconnu"`.
4. Signature du JoinToken et calcul de `canModerate` (scope `voiceModerate`) et `serverMuted`.

Réponse (`VoiceTokenResponse`) :

```json
{ "token": "…", "url": "wss://livekit.moodit.ca", "room": "channel:11",
  "userId": 7, "canModerate": true, "serverMuted": false }
```

| Convention | Valeur |
|---|---|
| Nom du salon | `channel:{channelId}` |
| Identité LiveKit | `{userId}.{deviceId}` (l'email n'est jamais exposé ; deux navigateurs du même compte = deux identités) |
| Nom affiché | `username` (claim `name`) |

### `LiveKitTokenFactory`

`voice/LiveKitTokenFactory.java`, avec jjwt :
- **JoinToken** : JWT **HS256 imposé** (LiveKit refuse HS384/HS512). Grant `video` : `roomJoin`, `room`, `canPublish`, `canSubscribe`, `canPublishData: true` (requis pour l'échange de clés E2EE). En cas de server-mute, `canPublishSources` exclut le micro. TTL = `VOICE_TOKEN_TTL` (défaut `21600` s).
- **Jeton d'administration** (60 s, sujet `moodit-voice-service`) : `roomList`, `roomAdmin`, `roomCreate`. Il sert uniquement aux appels voice-service → API serveur LiveKit (`livekit/LiveKitRoomAdmin.java`).
- Secret < 32 octets → `WeakKeyException` au démarrage (fail-fast).

### Configuration (`moodit.voice.*`)

| Propriété | Variable | Défaut dev |
|---|---|---|
| `moodit.voice.livekit.url` | `LIVEKIT_URL` (URL publique, `wss://` en prod) | `ws://localhost:7880` |
| `moodit.voice.livekit.api-url` | `LIVEKIT_API_URL` (API interne) | `http://localhost:7880` |
| `moodit.voice.livekit.api-key` | `LIVEKIT_API_KEY` | `devkey` |
| `moodit.voice.livekit.api-secret` | `LIVEKIT_API_SECRET` (≥ 32 octets) | valeur de dev |
| `moodit.voice.token-ttl-seconds` | `VOICE_TOKEN_TTL` | `21600` |
| `app.internal.token` | `INTERNAL_TOKEN` | valeur de dev |

En profil `prod` (`application-prod.properties`), toutes ces valeurs sont **obligatoires** (pas de repli).

### Endpoints internes (non routés par le gateway, `X-Internal-Token`)

| Méthode | Chemin | Appelant | Effet |
|---|---|---|---|
| POST | `/internal/devices/{deviceId}/eject?userId=` | core (`DeviceKeyNotifier`, à la révocation) | Retire l'identité `{userId}.{deviceId}` de tous les salons → `{ "removedFrom": n }` |
| POST | `/internal/channels/deleted` | core (`VoiceChannelCloser`) | Ferme les salons actifs des canaux supprimés → `{ "closed": n }` |

## core-service : package `voice`

| Composant | Rôle |
|---|---|
| `voice/VoiceChannelCloser.java` | Sur `ForumsDeletedEvent` (après commit), envoie tous les ids supprimés à `/internal/channels/deleted`. Meilleur effort, délais courts (1 s / 3 s). |
| `voice/e2ee/DeviceKeyController.java` | Annuaire des clés publiques d'appareil (voir ci-dessous). |
| `voice/e2ee/DeviceKeyService.java` | Logique d'enregistrement et de révocation. Plafond : **20 appareils actifs** par utilisateur (`MAX_ACTIVE_DEVICES`). |
| `voice/e2ee/DeviceKeyVerifier.java` | Vérifie que `dh_sig` est une signature valide de `dh_pub` par `sign_pub`. |
| `voice/e2ee/DeviceKeyNotifier.java` | Après commit : email « nouvel appareil » (auth-service `/internal/mail/new-voice-device`) et éjection d'un appareil révoqué (voice-service). |
| `internal/InternalDeviceKeyController.java` | `GET /internal/keys/devices/{deviceId}/owner` pour voice-service. |
| `realtime/VoicePresenceService.java`, `VoicePresenceRegistry.java` | Présence vocale : messages WS `voice_join` / `voice_leave` du client, diffusion de `voice:presence` sur les rooms `program:<id>`. Voir [Temps-réel](Temps-réel). |

### Annuaire de clés d'appareil

Préfixe `/api` ajouté globalement par `WebMvcConfig`.

| Méthode | Chemin | Rôle |
|---|---|---|
| POST | `/api/keys/devices` | Enregistrer son appareil |
| GET | `/api/keys/my-devices` | Lister ses appareils (écran « Mes appareils ») |
| DELETE | `/api/keys/devices/{deviceId}` | Révoquer un de ses appareils |
| GET | `/api/keys/devices/{deviceId}` | Lire la clé publique d'un appareil |

💡 `E2EE.md` mentionne `GET /api/keys/devices/me`, mais le code expose `/api/keys/my-devices` (`DeviceKeyController.java`, `frontend/src/components/Voice/e2ee/keyDirectory.ts`).

Table `Device_Key` : à créer avec `migrations/2026-10-12_device_key.sql` **avant** de déployer core en prod (`ddl-auto=validate`). Voir [Base-de-données](Base-de-données).

## Frontend (`frontend/src/components/Voice/`)

| Fichier | Rôle |
|---|---|
| `useVoiceRoom.ts` | Hook principal : jeton, création du `Room` LiveKit avec E2EE (`adaptiveStream`, `dynacast`), participants, micro, caméra, partage d'écran, codes de sécurité. |
| `VoicePanel.tsx` | UI du salon : participants, cadenas, actions de modération, contrôles. |
| `VideoTile.tsx` | Affichage d'une piste caméra ou écran. |
| `MyDevices.tsx` | Liste et révocation de ses appareils. |
| `e2ee/deviceCrypto.ts`, `deviceStore.ts`, `e2eeDb.ts` | Clés d'identité d'appareil (WebCrypto, IndexedDB). |
| `e2ee/keyDirectory.ts` | Client de l'annuaire `/api/keys/...`. |
| `e2ee/protocol.ts` | Annonces signées, enveloppes ECDH + HKDF + AES-GCM. |
| `e2ee/E2EEKeyExchange.ts` | Vérification des pairs, rotation des clés, anti-rejeu. |
| `e2ee/MooditKeyProvider.ts` | KeyProvider LiveKit maison (une clé par émetteur). |
| `e2ee/e2eeSetup.ts` | Vérifie `isE2EESupported()`, charge le worker `livekit-client/e2ee-worker`, topic `moodit.e2ee`. |
| `e2ee/trustStore.ts`, `safetyCode.ts` | TOFU et codes de sécurité. |

Client HTTP : `frontend/src/services/voiceApi.ts`. Tests Vitest : `e2ee/*.test.ts`.

## Chiffrement de bout en bout (résumé de `E2EE.md`)

**Objectif** : seuls les navigateurs présents dans le salon peuvent déchiffrer le média. Le SFU ne relaie que des trames opaques, et les clés ne transitent jamais en clair par un serveur MoodIT. Conséquence : aucun enregistrement ni aucune transcription côté serveur n'est possible.

**Trois niveaux de clés** :

| Niveau | Durée de vie | Usage |
|---|---|---|
| Clé d'identité d'appareil (ECDSA P-256 + ECDH P-256) | longue, IndexedDB, non extractible | Prouver « appareil X de l'utilisateur U » |
| Clé de session ECDH | une connexion au salon | Échange de clés, confidentialité persistante |
| Clé média (32 octets aléatoires) | une par émetteur, renouvelée à chaque arrivée ou départ | Chiffrement des trames (worker du SDK LiveKit, AES-GCM) |

**Échange** : chaque appareil diffuse une `SessionAnnounce` signée (fraîcheur ±2 min). La clé média est enveloppée pour chaque destinataire (`ECDH` → `HKDF-SHA-256` → `AES-256-GCM`) et envoyée sur le data channel LiveKit (`topic: "moodit.e2ee"`, `destinationIdentities`).

**Confiance** :
- **TOFU** : la première clé vue pour un `deviceId` est mémorisée. Si la clé change, le statut passe à `keyChanged` et le client refuse d'envoyer sa clé.
- **Codes de sécurité** : 12 groupes de 5 chiffres dérivés des deux `sign_pub`, à comparer de vive voix, puis « marquer vérifié ».
- **Email « nouvel appareil »** à chaque enregistrement.
- **Révocation** depuis « Mes appareils » avec éjection immédiate des salons.

**Rotation** : nouvelle clé à chaque arrivée ou départ, bascule après environ 1 s, regroupement des rotations (debounce 300 ms), `keyringSize: 16`, `ratchetWindowSize: 0`.

**Plafond de 50 participants** par salon (`room.max_participants`), car la rotation coûte O(n²) messages.

**Worker et CSP** : le worker E2EE est chargé en same-origin (`/assets/…`), compatible avec la CSP `script-src 'self'`. Le SDK est créé avec l'option `e2ee` (et non `encryption`) : `encryption` chiffrerait aussi le data channel et bloquerait l'échange de clés d'un arrivant.

**Garde-fous** : navigateur sans support E2EE → refus de rejoindre (jamais de repli en clair) ; E2EE activé avant la publication du micro.

**Hors périmètre** : métadonnées (qui, quand, qui parle), navigateur compromis, déni de service. Limite assumée : un appareil révoqué peut se réenregistrer comme nouvel appareil tant que la session du compte est valide.

## Modération (résumé de `MODERATION.md`)

**Modérateurs** : Administrateur ou Gardien **global**, ou Administrateur ou **Enseignant** d'un programme du cours du canal. La règle est `MembershipService.canModerateVoice` (permission-service, scope `voiceModerate`). Elle est vérifiée au gateway puis par voice-service. Voir [Permissions](Permissions).

Toutes les actions visent un `userId` et s'appliquent à **tous ses appareils**. Elles sont idempotentes, et le modérateur n'a pas besoin d'être dans le salon.

| Action | Requête | Réponse |
|---|---|---|
| Couper le micro | `POST /api/voice/channels/{channelId}/participants/{userId}/mute` | `204` |
| Lever le mute | `DELETE /api/voice/channels/{channelId}/participants/{userId}/mute` | `204` |
| Expulser | `POST /api/voice/channels/{channelId}/participants/{userId}/kick` | `200 {"removedDevices": n}` |

Erreurs : `403` si l'appelant n'est pas modérateur, `404` si la personne n'est pas dans le salon.

**Comportements** :
- **Server-mute** : la piste micro est coupée et le droit de publier `MICROPHONE` est retiré. Caméra, écran et data channel restent permis. Le mute **survit à une reconnexion** : le jeton est émis sans micro (`serverMuted: true`). La liste des personnes coupées est dans `room.metadata` (`{"serverMuted":[7,12]}`) et seul le serveur peut la modifier.
- **Lever le mute** : le participant peut rallumer son micro, mais il n'est pas rallumé automatiquement.
- **Expulsion** : tous les appareils sont déconnectés (`DisconnectReason.PARTICIPANT_REMOVED`). Ce n'est pas un bannissement.
- **Suppression du canal** : le salon LiveKit est fermé (`ROOM_DELETED`).

Implémentation : `moderation/VoiceModerationController.java`, `moderation/VoiceModerationService.java`.

## Caméra et partage d'écran

- `setCameraEnabled()` et `setScreenShareEnabled(…, { audio: true })` dans `useVoiceRoom.ts`.
- Pas de cryptographie spécifique : le SDK chiffre **toutes** les pistes publiées avec la clé média du participant, rotations comprises.
- `adaptiveStream` + `dynacast` : le SFU choisit les couches simulcast d'après les en-têtes RTP, sans lire le contenu.
- Le partage d'écran est indisponible sur mobile (capacité exposée par le hook).

## Tests

| Type | Emplacement | Commande |
|---|---|---|
| Unitaires voice-service | `voice-service/src/test/` (`VoiceTokenControllerTest`, `VoiceModerationControllerTest`, `VoiceModerationServiceTest`) | `./gradlew test` |
| Unitaires core | `core-service/src/test/.../voice/e2ee/` | `./gradlew test` |
| Unitaires crypto front | `frontend/src/components/Voice/e2ee/*.test.ts` | `npm run test` |
| E2E Playwright | `frontend/e2e/voice/` | `npm run e2e` |

### Lancer les tests Playwright

Détails dans `frontend/e2e/README.md`. Ils tournent contre la **stack de dev locale**, sans `webServer` Playwright.

```bash
cd frontend
npx playwright install chromium firefox          # Edge : canal msedge installé sur la machine
docker exec -i moodit_postgres psql -U postgres -d moodit_db < e2e/setup/dev-db.sql
# .env racine : DEV_FIXED_2FA_CODE=000000
docker compose -f ../docker-compose-dev.yml up -d   # Postgres + LiveKit
# puis ./gradlew bootRun dans permission-service, auth-service, core-service, voice-service, gateway
npm run dev
npm run e2e            # rapport : npm run e2e:report
```

- `e2e/setup/global-setup.ts` crée les comptes `e2e_alice`, `e2e_bob` et `e2e_carol` (domaine `@e2e.test`). Il faut **rejouer `dev-db.sql` après le premier run** pour donner le rôle Enseignant à `e2e_carol`.
- Exécution en série (`workers: 1`) : les tests partagent un salon, que `e2e/setup/livekit-admin.ts` vide avant chaque test.
- Projets : `chromium`, `msedge`, `firefox`. Les tests vocaux sont **ignorés sur Firefox** (le WebRTC du Firefox de Playwright échoue).
- Spécifications : `voice-e2ee.spec.ts` (audio déchiffré, rotations, multi-navigateurs), `voice-trust.spec.ts` (codes de sécurité, révocation en direct), `voice-moderation.spec.ts`, `voice-video.spec.ts` (caméra, écran, arrivant sur une vidéo en cours).
- « Entendre » ou « voir » est mesuré sur le flux reçu (niveau WebAudio, images décodées) : une trame mal déchiffrée donne du silence ou 0 image.
