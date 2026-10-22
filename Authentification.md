# Authentification — `auth-service` et `gateway`

Fonctionnement de l'authentification de MoodIT : parcours, protections anti-abus, stockage des secrets, rôle du gateway et tests.

> Deux services sont concernés : `auth-service` (logique, table des comptes, courriels) et `gateway` (validation du JWT à chaque requête). L'autorisation (qui peut faire quoi) est décrite dans [Permissions](Permissions).

---

## 1. Vue d'ensemble

```
Navigateur ──(cookie moodit_token)──► nginx / Vite ──► GATEWAY :8080
                                                        │ JwtAuthFilter
                                                        │  1. signature + expiration (local)
                                                        │  2. POST /auth/validate ───► AUTH-SERVICE :8083 ──► PostgreSQL
                                                        │  3. POST /permissions/validate ─► PERMISSION-SERVICE :8084
                                                        ▼
                                                  service aval (X-User-Email)
```

- Le navigateur ne parle qu'au gateway (via nginx en conteneur, via le proxy Vite en dev).
- Le JWT est transporté **uniquement** par le cookie HttpOnly `moodit_token` ; il n'apparaît plus dans le corps des réponses.
- **Double validation** : le gateway vérifie la signature localement (rejet rapide), puis l'auth-service confirme que le token est encore le **token actif** (`active_token_hash` en BD). Une nouvelle connexion ou un `logout` invalide donc l'ancien token (session unique, révocation).

---

## 2. Cookie de session `moodit_token`

Fabrique unique : `auth-service/src/main/java/com/moodit/auth_service/config/AuthCookie.java`.

| Attribut | Valeur | Raison |
|---|---|---|
| `HttpOnly` | `true` | Invisible au JavaScript (un XSS ne peut pas lire le token) |
| `Secure` | `app.cookie.secure` : `false` par défaut (dev http), `${COOKIE_SECURE:true}` sous le profil `prod` | HTTPS seulement en production |
| `SameSite` | `Strict` | Protection CSRF ; l'app est mono-origine |
| `Path` | `/` | — |
| `Max-Age` | `app.jwt.expiration / 1000` | Jamais plus long que le JWT |

`clear()` produit le même cookie avec `Max-Age=0` (mêmes attributs, sinon le navigateur ne le supprime pas).

Le cookie n'est posé qu'à **deux** endroits, `POST /auth/verify-email` et `POST /auth/verify-2fa` (`AuthController#authResponse`) : le token est mis dans `Set-Cookie`, puis retiré du corps (`AuthResponse.token` est `@JsonInclude(NON_NULL)`).

Mode « legacy » (`app.auth.allow-legacy-token`, défaut `true`, **forcé à `false`** dans `gateway/src/main/resources/application-prod.properties`) : en dev, le gateway accepte aussi `Authorization: Bearer` (REST) et `?token=` (WebSocket), pour Bruno et les tests API. Le cookie a toujours priorité.

---

## 3. Endpoints

`AuthController` (`/auth`) :

| Méthode | Chemin | Corps | Réponse |
|---|---|---|---|
| POST | `/auth/register` | `RegisterRequest` (username 3–64, prénom/nom ≤ 128, email, mot de passe 8–128) | `200 { message }` générique |
| POST | `/auth/verify-email` | `{ email, code }` | `200 AuthResponse` + cookie (auto-login) |
| POST | `/auth/login` | `{ email, password }` | `200 AuthResponse` **sans** token (2FA requise) |
| POST | `/auth/verify-2fa` | `{ email, code }` | `200 AuthResponse` + cookie |
| POST | `/auth/resend-code` | `{ email, mode }` — `mode` ∈ `email` \| `2fa` | `200 { message }` |
| POST | `/auth/forgot-password` | `{ email }` | `200 { message }` générique |
| POST | `/auth/reset-password` | `{ email, code (6 chiffres), newPassword (8–128) }` | `200 { message }` |
| POST | `/auth/logout` | — (lit le cookie) | `200` + cookie effacé |
| POST | `/auth/validate` | header `Authorization: Bearer <jwt>` | `true` / `false` — appelé par le gateway |

`AuthDevController` (`@Profile("dev")`) : `GET /auth/verify/{username}` promeut une inscription en attente sans courriel. Inexistant hors profil `dev`.

`InternalMailController` : voir §7.

---

## 4. Parcours

### 4.1 Inscription → vérification du courriel (auto-login)

```
POST /auth/register
   ├─ username pris (compte ou autre pending)  → 409
   ├─ domaine non autorisé                      → 403
   ├─ email déjà confirmé                       → 200 générique + courriel « compte existant » au propriétaire
   └─ OK → Pending_Registration (mot de passe déjà haché, code HMAC, expire 15 min) + courriel du code

POST /auth/verify-email { email, code }
   ├─ code absent / expiré / erroné → 400 (5 erreurs → code invalidé)
   └─ OK → crée User_, supprime le pending, émet le JWT → cookie
```

- Le compte n'existe dans `User_` qu'après vérification : la présence dans la table **est** la preuve de l'email confirmé.
- Domaine autorisé : domaine exact **ou sous-domaine** d'un `Establishment.domain_email`, testé label par label (`AuthService#isAllowedDomain`) — `etu.usherbrooke.ca` passe, `evilusherbrooke.ca` non.
- Anti-énumération : un email déjà confirmé reçoit **la même réponse** qu'une vraie inscription. Le 409 sur username est conservé (le formulaire doit l'indiquer).
- Les courses concurrentes sont fermées par les contraintes `UNIQUE` (`DataIntegrityViolationException` traduite) ; `register` n'est volontairement pas `@Transactional`.

### 4.2 Connexion → 2FA

```
POST /auth/login
   ├─ compte introuvable          → 401 (BCrypt factice pour égaliser le temps)
   ├─ verrou login actif          → 401 (même réponse qu'un mauvais mot de passe)
   ├─ mauvais mot de passe        → 401, failed_login_attempts++ (5 → verrou 15 min)
   ├─ verrou 2FA actif            → 429
   ├─ code 2FA encore valide      → 200 sans nouveau code (le compteur n'est PAS remis à zéro)
   └─ sinon                       → nouveau code (15 min), courriel, 200 sans token

POST /auth/verify-2fa { email, code }
   ├─ tout échec (compte inconnu, verrou, pas de code, expiré, erroné) → 400 « Code invalide ou expiré. »
   │    erroné : verification_attempts++ ; 5 → code invalidé + verrou 15 min
   └─ OK → JWT émis, hash stocké (active_token_hash) → cookie
```

### 4.3 Renvoi de code

`POST /auth/resend-code` :
- `mode: "2fa"` : refusé si verrou 2FA actif (429) ou aucun code en cours (400) ; cooldown 60 s ; **ne remet pas** `verification_attempts` à zéro.
- `mode: "email"` (défaut) : cooldown 60 s + plafond de 5 renvois (`resend_count`), remet le compteur d'essais à zéro.

### 4.4 Mot de passe oublié / réinitialisation

```
POST /auth/forgot-password { email }   → TOUJOURS 200 « Si un compte existe… »
   verrou reset actif ou cooldown 60 s → aucun courriel (en silence)
   sinon → reset_code (HMAC, 15 min), courriel ; reset_attempts remis à 0 seulement si aucun code valide

POST /auth/reset-password { email, code, newPassword }
   ├─ tout échec → 400 générique ; erroné : reset_attempts++ (5 → code invalidé + verrou 15 min)
   └─ OK → nouveau mot de passe ; active_token_hash = null (sessions révoquées) ; verrou login levé
```

Les champs `reset_*` sont séparés des `verification_*` (2FA) pour éviter toute collision de codes.

### 4.5 Déconnexion

`POST /auth/logout` lit `moodit_token`, met `active_token_hash` à `null` (tout JWT antérieur devient invalide au `validate`), renvoie le cookie de suppression. Idempotent (cookie absent ou illisible → 200).

---

## 5. Protections anti-abus

Constantes dans `AuthService` : `RESEND_COOLDOWN_SECONDS = 60`, `MAX_RESEND = 5`, `MAX_VERIFY_ATTEMPTS = 5`, `MAX_LOGIN_ATTEMPTS = 5`, `LOCKOUT_MINUTES = 15`.

| Mécanisme | Colonnes | Protège contre |
|---|---|---|
| Table de staging `Pending_Registration` + `CleanupJob` | `pending_registration.*` | Pollution de `User_` |
| Cooldown 60 s + plafond 5 renvois | `last_code_sent_at`, `resend_count` | Bombardement de courriels |
| Verrou de connexion (5 mots de passe → 15 min) | `failed_login_attempts`, `login_locked_until` | Force brute du mot de passe |
| Verrou 2FA (5 codes → 15 min) | `verification_attempts`, `verification_locked_until` | Force brute des 6 chiffres |
| Verrou reset (5 codes → 15 min) | `reset_attempts`, `reset_locked_until`, `reset_last_sent_at` | Force brute du code de reset |
| Réponses uniformes + BCrypt/HMAC factices | — | Énumération de comptes (statut, message, temps) |

- Tous les verrous sont **par compte** : aucune IP n'est lue ni conservée. Il n'y a **pas** de limitation par IP dans le gateway (`GatewayConfig` n'enregistre que `JwtAuthFilter`).
- `verify2FA` et `resetPassword` ne sont pas `@Transactional` : sinon le rollback annulerait l'incrément du compteur.
- `CleanupJob` (`@Scheduled(fixedRate = 1800000)`, toutes les **30 min**, `@EnableScheduling` dans `AuthServiceApplication`) supprime les `Pending_Registration` dont le code a expiré.
- Les emails sont normalisés (`trim().toLowerCase()`) : authentification insensible à la casse.

---

## 6. Secrets et hachage

### Mot de passe : BCrypt « poivré » par HMAC

`AuthService#peppered` calcule `Base64(HMAC-SHA256(pepper, motDePasse))` (44 caractères), puis BCrypt (`BCryptPasswordEncoder`, `SecurityConfig`). Le pré-hachage évite la troncature de BCrypt à 72 octets et intègre tout le pepper (`app.security.pepper` = `APP_SECURITY_PEPPER`).

### Codes à 6 chiffres : stockés en HMAC

Codes de vérification, 2FA et reset : seul `hashCode(code) = peppered(code)` est persisté (`VARCHAR(64)`), comparé en temps constant (`MessageDigest.isEqual`). Le code en clair ne part que dans le courriel. Générés par `SecureRandom` (100000–999999). Migration correspondante : `migrations/2026-07-14_hash_codes.sql` (voir [Base-de-données](Base-de-données)).

### `JwtService`

| Méthode | Rôle |
|---|---|
| `generateToken(email)` | JWT HS256 : `sub` = email, `iat`, `exp` = maintenant + `app.jwt.expiration` |
| `extractEmail`, `isTokenValid` | Parse + vérifie la signature (`Keys.hmacShaKeyFor(JWT_SECRET)`) |
| `hashToken(token, email)` | SHA-256 appliqué 2 à 5 fois (`getHashCount` = somme des caractères de l'email % 4 + 2) |

Le commentaire du code l'assume : faire varier le nombre de passes n'ajoute aucune sécurité ; la comparaison avec `active_token_hash` est en temps constant (`AuthService#validate`).

Durée : `app.jwt.expiration=${JWT_EXPIRATION_MS:3600000}` (1 h par défaut ; `.env.example` propose `604800000`, 7 jours).

### `DevFixedTwoFactorCode`

`moodit.auth.dev-fixed-2fa-code=${DEV_FIXED_2FA_CODE:}` (vide = désactivé). Si renseigné :
- exige le profil `dev` **sans** `prod`, et exactement 6 chiffres — sinon **le démarrage échoue** ;
- seul le code **2FA de connexion** devient fixe (verrous, plafonds et hachage inchangés) ; le courriel 2FA n'est alors pas envoyé ;
- les codes d'inscription et de reset restent aléatoires.

Utile pour les tests E2E Playwright (voir [Tests-et-CI](Tests-et-CI)). Ne jamais le définir dans `.env.docker`.

### Courriels

`EmailService` : SMTP Gmail (`smtp.gmail.com:587`, STARTTLS, `MAIL_USERNAME` / `MAIL_PASSWORD`). Tous les envois sont `@Async("emailExecutor")` (pool 2–5 threads, file 50, `CallerRunsPolicy` — `AsyncConfig`) : une panne SMTP ne fait plus échouer la requête, elle est journalisée. Les domaines réservés (`.test`, `.example`, `.invalid`, `.localhost`) ne sont jamais envoyés (comptes E2E `@e2e.test`).

Courriels : code de vérification, compte déjà existant, code 2FA, code de reset, nouvel appareil vocal.

---

## 7. Endpoint interne : `InternalMailController`

`POST /internal/mail/new-voice-device` — `{ email, label (≤ 64), createdAt }` → `202 Accepted`.

- Appelé par `core-service` (`voice/e2ee/DeviceKeyNotifier`, après commit) quand un utilisateur enregistre un nouvel appareil pour le vocal chiffré ; déclenche `EmailService#sendNewVoiceDevice`.
- Non routé par le gateway (seul `/auth/**` l'est) ; `permitAll` dans `SecurityConfig`, mais header `X-Internal-Token` exigé (comparaison en temps constant) → `403` sinon.
- `app.internal.token=${INTERNAL_TOKEN}` sans repli sous le profil `prod`.

Voir [Salons-vocaux](Salons-vocaux).

---

## 8. Gateway : `JwtAuthFilter`

`gateway/src/main/java/com/moodit/gateway/filter/JwtAuthFilter.java`, enregistré sur `/*` (ordre 1) par `GatewayConfig`.

1. **Route publique** (`app.public.routes`, correspondance exacte ou préfixe `route + "/"`) : `X-User-Email` est retiré (`StrippedHeaderRequest`), le body n'est pas lu.
2. **Mise en cache du body** (`CachedBodyRequest`) si `POST`/`PUT`/`PATCH`, `Content-Type: application/json` et `Content-Length ≤ 1 Mo` : lisible par le filtre **et** par le service aval.
3. **Retrait de `X-User-Email`** fourni par le client.
4. **Extraction du token** : cookie `moodit_token`, sinon `Authorization: Bearer` si `allow-legacy-token`. Absent → `401 Token manquant`.
5. **Signature + expiration** (JJWT) → `401 Token invalide`.
6. **`POST /auth/validate`** → `false` : `401` ; injoignable : `503`.
7. **`POST /permissions/validate`** avec `{ email: sub, path: getRequestURI(), method, body, query }` → refus : `403 Accès refusé` ; injoignable : `503`.
8. **Injection** de `X-User-Email` = `sub` (`WrappedRequest`) puis routage.

`JWT_SECRET` doit être identique dans `gateway`, `auth-service` et `core-service` (validation WebSocket). Sous le profil `prod`, `gateway` et `auth-service` déclarent `app.jwt.secret=${JWT_SECRET}` sans repli.

Le handshake WebSocket suit la même logique dans `AuthHandshakeInterceptor` : voir [Temps-réel](Temps-réel).

---

## 9. Classes de `auth-service`

| Package | Classes |
|---|---|
| `controller/` | `AuthController`, `AuthDevController` (`@Profile("dev")`) |
| `internal/` | `InternalMailController` |
| `config/` | `AuthCookie`, `DevFixedTwoFactorCode`, `SecurityConfig` (routes `permitAll` + `BCryptPasswordEncoder`), `AsyncConfig`, `SwaggerConfig` |
| `dto/` | `RegisterRequest`, `LoginRequest`, `VerifyCodeRequest`, `ResendCodeRequest`, `ForgotPasswordRequest`, `ResetPasswordRequest`, `AuthResponse` |
| `model/` | `User` (`user_`), `PendingRegistration` (`pending_registration`), `Establishment` (lecture) |
| `repository/` | `UserRepository`, `PendingRegistrationRepository` (`deleteExpired`), `EstablishmentRepository` (`existsByDomainEmail`) |
| `service/` | `AuthService`, `JwtService`, `EmailService`, `CleanupJob` |
| `exception/` | voir ci-dessous |

`GlobalExceptionHandler` :

| Exception | Statut |
|---|---|
| `EmailAlreadyUsedException`, `UsernameAlreadyUsedException` | 409 |
| `InvalidCredentialsException` | 401 |
| `InvalidVerificationCodeException` | 400 |
| `TooManyRequestsException` | 429 |
| `DomainNotAllowedException` | 403 |
| `NotFoundException` | 404 |
| `MethodArgumentNotValidException` (`@Valid`) | 400 (premier message de champ) |

Schéma : `spring.jpa.hibernate.ddl-auto=none` par défaut, `validate` sous `prod` (`application-prod.properties`).

---

## 10. Tests

Lancer : `./gradlew test` dans `auth-service/` ou `gateway/`. Tous les tests listés sont autonomes (mocks), sauf `GatewayApplicationTests#contextLoads`.

### `auth-service` (84 méthodes de test)

| Classe | Nb | Ce qu'elle vérifie |
|---|---|---|
| `service/AuthServiceTest` | 46 | register (normalisation, username pris, domaine, anti-énumération, cooldown, plafond), login (verrous, timing, réutilisation du code actif), verifyEmail (auto-login), verify2FA (réponse générique, verrou), forgot/reset password (silence, usage unique, verrou), logout, validate, verifyDev |
| `controller/AuthControllerTest` | 20 | `@WebMvcTest` : statuts HTTP, `Set-Cookie` sur verify-email/verify-2fa, token absent du corps, logout, validation des DTO, `/validate` |
| `config/DevFixedTwoFactorCodeTest` | 5 | désactivé par défaut, actif seulement en `dev`, refus de démarrer en `prod`/sans profil, code malformé |
| `service/JwtServiceTest` | 4 | aller-retour, token invalide, `getHashCount` ∈ [2,5], hash déterministe |
| `config/AuthCookieTest` | 3 | attributs de sécurité, `Secure` en prod, cookie de suppression |
| `service/EmailServiceTest` | 3 | domaines réservés non envoyés |
| `internal/InternalMailControllerTest` | 3 | jeton valide → envoi ; absent/erroné → refus |

### `gateway` (33 méthodes de test)

| Classe | Nb | Ce qu'elle vérifie |
|---|---|---|
| `filter/JwtAuthFilterTest` | 18 | route publique, 401 (absent/invalide/révoqué), 503 (auth ou permission down), 403, `X-User-Email` forgé écrasé ou retiré, cookie prioritaire, mode legacy, transmission path/méthode/query, body relisable en aval |
| `ws/AuthHandshakeInterceptorTest` | 9 | handshake WS : cookie, query legacy, `/auth/validate`, 401/503 |
| `ws/WebSocketProxyConfigTest` | 5 | parsing de `FRONT_ORIGIN`, échec au démarrage si vide |
| `GatewayApplicationTests` | 1 | `contextLoads` |

Le frontend a ses propres tests (Vitest, dont `helpers/auth.test.ts`, `helpers/api.test.ts`) et des E2E Playwright : voir [Tests-et-CI](Tests-et-CI).

---

## 11. Configuration

| Variable | Usage |
|---|---|
| `JWT_SECRET` | Signature HS256 (≥ 32 octets) ; identique gateway / auth / core |
| `JWT_EXPIRATION_MS` | Durée du JWT et du cookie |
| `APP_SECURITY_PEPPER` | HMAC des mots de passe et des codes |
| `COOKIE_SECURE` | Forcer/désactiver `Secure` (défaut `true` en `prod`) |
| `ALLOW_LEGACY_TOKEN` | Tolérance Bearer/`?token=` (gateway, ignoré en `prod`) |
| `MAIL_USERNAME`, `MAIL_PASSWORD` | SMTP |
| `INTERNAL_TOKEN` | `/internal/mail/**` |
| `DEV_FIXED_2FA_CODE` | Code 2FA fixe (dev uniquement) |
| `SPRING_PROFILES_ACTIVE` | `dev` / `prod` |

---

## 12. Limites connues

1. **Dépendance forte** : chaque requête authentifiée appelle `/auth/validate` ; auth-service arrêté → tout est refusé (503).
2. **Secrets par défaut** (`dev-...-change-in-production`) : fournis seulement hors `prod`, à ne jamais déployer.
3. **`hashToken`** : schéma maison (2 à 5 SHA-256), fonctionnel mais sans valeur ajoutée.
4. **Pas de limitation par IP** : le verrou par compte ne détecte pas une attaque répartie sur de nombreux comptes (password spraying).
