# Permissions — `permission-service`

Le `permission-service` est le **point de décision** (PDP) unique de MoodIT : le gateway le consulte pour chaque requête REST authentifiée, `core-service` et `voice-service` le consultent pour les rooms WebSocket et le vocal. Les services aval ne revérifient pas les rôles.

> Prérequis : [Authentification](Authentification) (comment l'identité est établie) et [Architecture](Architecture) (propagation de `X-User-Email`).

---

## 1. Endpoints

`permission-service/src/main/java/com/moodit/permission_service/controller/PermissionController.java` (port `8084`) :

| Méthode | Chemin | Corps | Appelant |
|---|---|---|---|
| POST | `/permissions/validate` | `ValidateRequest { email, path, method, body?, query? }` | `gateway` (`JwtAuthFilter`) |
| POST | `/permissions/can-join` | `CanJoinRequest { email, scope, id }` | `core-service` et `voice-service` (`RemoteRoomAuthorizer`) |

Réponse : `ValidateResponse { allowed: boolean }`. Le service est `permitAll` (`config/SecurityConfig.java`) : il n'est protégé que par l'isolation réseau.

---

## 2. Comment `/permissions/validate` décide

`service/PermissionService.java#isAllowed` :

```
email/path/method manquant ─────────────────────────► false
pour chaque règle, dans l'ordre de buildRules() :
   method == règle.method (insensible à la casse)
   ET AntPathMatcher.match(règle.pattern, path) ?
      oui → charge User par email (inconnu → false)
            vars  = variables {xxx} du motif
            body  = JSON parsé (objet vide si absent/illisible)
            query = query string parsée (?a=1&b=2, décodage %xx, 1re occurrence)
            return règle.check(user, vars, body, query)   (exception → false)
aucune règle :
   GET / HEAD / OPTIONS            → true   (default-ALLOW, aucune requête BD)
   POST / PUT / PATCH / DELETE     → false  (default-DENY)
```

Points clés :

- **Première règle qui matche gagne** : l'ordre de la liste compte.
- Le `path` reçu est `request.getRequestURI()` du gateway (avec `/api`, `/mcp` ou `/exec`) ; la query string est transmise **à part** (`query`).
- Le corps n'est transmis que s'il a été mis en cache par le gateway (écriture JSON ≤ 1 Mo) ; sinon `""`.
- Les ids lus dans le body tolèrent une **chaîne numérique** (`"5"`) : `longField`, `longArrayField`. Valeur absente/illisible → `-1`, donc refus propre.
- Un refus renvoie **403 avant** que le service n'ait pu constater un 404 : un non-autorisé ne peut pas sonder l'existence d'une ressource.

> ⚠️ L'en-tête de `PermissionService.java` décrit encore un « default-allow » global ; le comportement réel (fin de `isAllowed`) est **default-deny sur les écritures**.

### Fabriques de règles

| Fabrique | Préfixe ajouté | Usage |
|---|---|---|
| `rule(method, path, (user, vars, body) -> …)` | `/api` | Routes de `core-service` et `voice-service` (`/api/voice/...`) |
| `rule(method, path, (user, vars, body, query) -> …)` | `/api` | Règle dépendant de la query (ex. `GET /roles?scope=…`) |
| `mcpRule(...)` | `/mcp` | `mcp-service` |
| `execRule(...)` | `/exec` | `execution-service` |

Écrire les motifs **sans** préfixe : `"/forums/posts"`, pas `"/api/forums/posts"`.

### Exemples de règles existantes

| Règle | Décision |
|---|---|
| `PATCH /api/me`, `PUT /api/me/settings`, `POST /exec/run`, `POST /exec/evaluate`, `POST/DELETE /api/keys/devices…` | `true` explicite (mutations « self » ou ouvertes) |
| `POST/PATCH/DELETE /api/establishments…` | Gardien (global) |
| `POST /api/establishments/programs` | Administrateur ou Gardien global |
| `GET /api/quizzes/{quizId}` | abonné à un programme du cours du quiz (`canAccessQuiz`) |
| `POST /api/voice/token` | `channelId` du body > 0 et `canAccessForum` |
| `POST/DELETE …/participants/{userId}/mute`, `POST …/kick` | `canModerateVoice` |
| `GET /api/keys/devices/{deviceId}` | `canSeeDeviceKey` |
| `POST /api/roles/change` | admin/gardien global, ou Administrateur **du** `programId` du body |
| `POST /api/roles/global/change` | `unassign` → Gardien ; `assign` Gardien → Gardien ; `assign` Administrateur → Gardien ou Admin ; sinon refus |
| `GET /api/roles` | `scope=global` → rôle global ; `scope=program` → rôle global ou Admin d'au moins un programme ; autre → refus |
| `GET/POST /mcp/courses/{courseId}/analyses`, `GET /mcp/analyses/{id}` | `canManageCourseContent` / `canManageAnalysisContent` |

Prédicats privés réutilisables (bas de `PermissionService.java`) : `hasRole` (rôle **global**, `User_Role`), `verifyUserId`, `isSelfFromPath`, `isSelfFromBody`, `canManageProgram`, `canManageCourseContent`, `canManageForumContent`, `canManageQuizContent`, `canManageAnalysisContent`, `canCreateCourse` (tous les `programIds` du body gérés), `quizAccess`, `isPostAuthor`, `isVoteOwner`, `canModerateForumPost`, `canModerateVoice`, `isCreator`.

Le schéma « gestion de contenu » récurrent : **Administrateur ou Gardien global**, OU **Administrateur/Enseignant dans un programme** contenant la ressource.

---

## 3. `MembershipService` (appartenance)

`service/MembershipService.java`, requêtes SQL natives dans `repository/MembershipRepository.java`. Toutes les méthodes sont `@Transactional(readOnly = true)`.

| Méthode | Règle |
|---|---|
| `canJoin(email, scope, id)` | Autorisation des rooms (voir §5) |
| `canAccessForum(userId, forumId)` | Abonné (`User_Program`) à un programme du cours du forum ; l'`Enrollment` seul ne suffit pas |
| `canAccessCourse(userId, courseId)` | Abonné à un programme du cours |
| `canAccessQuiz(userId, quizId)` | Abonné à un programme du cours du quiz |
| `canModerateVoice(user, forumId)` | Administrateur/Gardien global, ou Administrateur/Enseignant d'un programme du cours du canal |
| `canSeeDeviceKey(userId, deviceId)` | Propriétaire de l'appareil ou programme en commun ; `deviceId` validé comme UUID avant toute requête |
| `isSubscribedToProgram`, `isCourseInProgram`, `isEnrolledInCourse` | Abonnement, lien `program_course`, inscription directe |
| `hasRoleInProgram`, `hasRoleInAnyProgram` | Rôle dans `User_Program_Role` (un programme / au moins un) |
| `hasRoleInCourse`, `hasRoleInQuizCourse`, `hasRoleInForumCourse`, `hasRoleInAnalysisCourse` | Rôle de programme sur le cours (résolu depuis cours, quiz, forum ou analyse MCP) |
| `hasGlobalRole(userId)` | Au moins un rôle `global_assignable` dans `User_Role` |
| `isPostAuthor`, `isVoteOwner`, `isResourceOwner(type, id)` | Propriété (`post`, `vote` ; type inconnu → `false`) |
| `roleName(roleId)` | Nom d'un rôle (règle `roles/global/change`) |

---

## 4. Rôles

Définis dans `init.sql` (table `Role`) et nommés dans `permission-service/.../model/RoleNames.java` (comparaison **par nom**) :

| id | Nom | `program_assignable` | `global_assignable` | Portée |
|---|---|---|---|---|
| 1 | `Enseignant` | TRUE | FALSE | Programme : gère le contenu des cours du programme |
| 2 | `Administrateur` | TRUE | TRUE | Programme (tout sauf supprimer le programme) **ou** global (admin plateforme) |
| 3 | `Gardien` | FALSE | TRUE | Global uniquement : gère les administrateurs et les établissements |

- Rôle **global** : table `User_Role` (chargée en `EAGER` dans `model/User.java`, testée par `hasRole`).
- Rôle **de programme** : table `User_Program_Role (program_id, user_id, role_id)`.

Données de démo : `admin@usherbrooke.ca` → Gardien, `mich1234@usherbrooke.ca` → Administrateur global, `rosie1234@usherbrooke.ca` sans rôle global (abonnée au programme 1).

> 💡 Les commentaires de `init.sql` appellent encore le rôle 3 « Superadministrateur » ; le nom réel en base est `Gardien`.

---

## 5. Rooms WebSocket : `can-join` et `RemoteRoomAuthorizer`

`core-service/src/main/java/com/moodit/core_service/realtime/RemoteRoomAuthorizer.java` est l'**unique** implémentation de `RoomAuthorizer` : à chaque `join`, core envoie `POST /permissions/can-join { email, scope, id }`. Fail-closed : erreur ou service injoignable → refus. `voice-service` a son propre `authz/RemoteRoomAuthorizer` (même contrat).

| Scope | Règle (`MembershipService#canJoin`) |
|---|---|
| `user` | `id` == son propre `user_id` |
| `program` | abonné au programme |
| `channel`, `forum` | `canAccessForum` |
| `mcp` | `canAccessCourse` |
| `establishment` | toujours vrai (room unique `0`, catalogue public) |
| `adminRoles` | `hasGlobalRole` (room unique `0`) |
| `voiceModerate` | `canModerateVoice` (consulté par `voice-service`, pas une room) |
| autre | `false` |

Détails du protocole : [Temps-réel](Temps-réel).

---

## 6. Manifestes de routes et tests de couverture

Le default-deny transforme une règle oubliée en **fonction cassée** (403 silencieux) ; le default-allow des lectures pourrait exposer un GET sensible. Deux tests forcent une décision explicite.

### `MutatingRouteManifestTest` (dans chaque service exposé)

Présent dans `core-service`, `mcp-service` et `execution-service` (`src/test/java/.../MutatingRouteManifestTest.java`). Par introspection Spring (`ClassPathScanningCandidateComponentProvider` + `MergedAnnotations`, sans contexte ni BD), il liste les routes des `@Controller` et compare aux fichiers versionnés :

| Fichier | Contenu |
|---|---|
| `src/test/resources/mutating-routes.txt` | `POST`/`PUT`/`PATCH`/`DELETE` |
| `src/test/resources/readable-routes.txt` | `GET` |

- Si un manifeste est périmé, le test **le régénère et échoue** : il suffit de committer le fichier.
- Exclus : classes dont le package contient `.internal.` ou mappées sous `/internal`.
- Dans core, le préfixe externe `/api` est ajouté et le scan force `moodit.voice.enabled=true` pour voir les contrôleurs conditionnels.

### `RouteCoverageTest` (`permission-service`)

`permission-service/src/test/java/com/moodit/permission_service/service/RouteCoverageTest.java` lit les manifestes des trois services (chemins relatifs à la racine du dépôt) et les compare à `PermissionService#ruleSignatures()` (variables normalisées `{x}` → `{}`) :

| Test | Échoue si |
|---|---|
| `everyMutatingRouteHasARule` | une route mutante n'a pas de règle et n'est pas dans `INTENTIONALLY_UNGUARDED` (vide aujourd'hui) |
| `everyReadableRouteIsGatedOrExplicitlyPublic` | un GET n'a pas de règle et n'est pas dans `PUBLIC_READS` |

`PUBLIC_READS` actuel : `/api/me`, `/api/languages`, `/api/question-types`, `/api/programs`, `/api/programs/{}`, `/api/programs/{}/courses`, `/api/programs/{}/courses/{}`, `/api/establishments`, `/api/establishments/{}/programs`, `/api/establishments/{}/manageable-programs`, `/api/courses/{}`.

> ⚠️ `voice-service` n'a pas de manifeste : ses routes (`/api/voice/token`, modération) ont des règles mais ne sont pas couvertes par `RouteCoverageTest`. De plus, `permission-service` n'est pas dans la matrice de `.github/workflows/tests.yml` : ce test ne tourne qu'en local. Voir [Tests-et-CI](Tests-et-CI).

---

## 7. Ajouter une route protégée — pas à pas

1. **Écrire le contrôleur** dans le service (ex. `core-service`). Relever la méthode HTTP et le chemin **externe** (avec `/api` pour core).
2. **Régénérer le manifeste** : `./gradlew test --tests '*MutatingRouteManifestTest'` dans ce service. Le test échoue une première fois et réécrit `mutating-routes.txt` / `readable-routes.txt` ; relancer, puis committer.
3. **Localiser l'id de la ressource** :
   - dans le chemin → motif `{var}`, lu par `longVar(vars, "var")` ;
   - dans le body (convention : POST de création avec l'id parent) → `longField(body, "forumId")` ;
   - dans la query → variante `(user, vars, body, query)`.
4. **Choisir le prédicat** : appartenance (`membershipService.canAccessForum/Course/Quiz`), rôle global (`hasRole(user, RoleNames.ADMIN)`), rôle de programme (`canManageCourseContent`…), propriété (`isPostAuthor`, `isCreator`), self (`isSelfFromPath`). Toujours vérifier `id > 0` avant d'interroger la BD.
5. **Ajouter la règle** dans `buildRules()` via la bonne fabrique, sans préfixe. Vérifier qu'aucune règle **plus haut** ne matche déjà la même méthode + motif.
6. **Mutation volontairement ouverte** : règle explicite `(user, vars, body) -> true`. **GET non sensible** : l'ajouter à `PUBLIC_READS` avec un commentaire plutôt que d'écrire une règle.
7. **Nouvelle vérification d'appartenance** : méthode dans `MembershipService` + requête `EXISTS` dans `MembershipRepository` (+ cas dans `MembershipRepositoryTest`).
8. **Tester** : cas autorisé/refusé dans `PermissionServiceTest` (139 méthodes de test), puis `./gradlew test` dans `permission-service/` pour `RouteCoverageTest`.
9. **Côté front**, masquer l'action non autorisée (`frontend/src/helpers/permissions.ts`), sans en faire une sécurité.

Nouvelle room WebSocket : ajouter un `case` dans `MembershipService#canJoin` **et** le scope dans `ALLOWED_SCOPES` de `core-service/.../RealtimeWebSocketHandler.java`.

---

## 8. Tests du service

| Classe | Méthodes | Portée |
|---|---|---|
| `service/PermissionServiceTest` | 139 | Règles REST (mocks de `MembershipService`) |
| `repository/MembershipRepositoryTest` | 25 | Requêtes SQL (H2) |
| `service/MembershipServiceTest` | 24 | `canJoin`, appartenance |
| `service/RouteCoverageTest` | 2 | Couverture des manifestes |
| `PermissionServiceApplicationTests` | 1 | Contexte |

---

## 9. Limites connues

- **Refonte des rôles prévue** : le modèle actuel (Enseignant/Administrateur/Gardien, global vs programme, comparaison par nom) doit être revu ([#78](https://github.com/TheHexaLab/MoodIT/issues/78)).
- **Contournement des lectures par chemin encodé** : le moteur compare l'URI brute aux motifs ; un GET dont le chemin encodé ne matche plus aucune règle tombe dans le default-allow des lectures ([#25](https://github.com/TheHexaLab/MoodIT/issues/25)).
- **Confiance dans le réseau** : `permission-service` et les services aval n'ont aucune authentification propre ; ils ne doivent jamais être exposés hors du réseau Docker.
- **Coût** : chaque requête authentifiée fait un appel HTTP au PDP (plus un à l'auth-service) ; PDP arrêté → 503 partout.
