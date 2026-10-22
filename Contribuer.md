# Contribuer

Comment l'équipe s'organise sur GitHub : où trouver le travail, comment nommer ses branches et ses PR, et ce que font les automatisations.

---

## 1. Trouver une tâche

Tout le travail est dans les [issues](https://github.com/TheHexaLab/MoodIT/issues) et suivi dans le [Kanban du projet](https://github.com/orgs/TheHexaLab/projects/1).

- **Épopées** (label `épopée`) : une par grande section (Fichiers, Messagerie, Salons, Customization, Quiz, Gestion, Sécurité, Infrastructure, Correctifs). Chaque tâche est une **sous-issue** de son épopée.
- **Responsable** : indiqué en tête de chaque issue (« Responsable : … »). Assignez-vous l'issue sur GitHub quand vous la prenez.
- **Priorité** : champ **Priority** de l'issue (Urgent, High, Medium, Low). C'est ce champ, et non un label, qu'utilise le Priority board.
- **Type** : labels `fonctionnalité`, `bogue`, `sécurité`, `performance`, `technique`, `infrastructure`, `exploration`.

💡 L'épopée « Correctifs issus de la revue du code » ([#21](https://github.com/TheHexaLab/MoodIT/issues/21)) passe avant les nouvelles fonctionnalités.

---

## 2. Le Kanban

| Vue | Usage |
|---|---|
| **Priority board** | Colonnes de statut (Backlog → Ready → In progress → In review → Done), découpées par priorité |
| **Epics** | Les épopées et l'avancement de leurs sous-issues |
| **Roadmap** | Ligne du temps : quand chaque tâche a commencé et fini |
| **My items** | Vos issues |

Déplacez la carte quand vous commencez (**In progress**), quand la PR est ouverte (**In review**) et quand elle est fusionnée (**Done**).

**Dates automatiques** : le workflow « Dates du Kanban » (`.github/workflows/project-dates.yml`) passe toutes les 30 minutes :
- Statut In progress, In review ou Done → **Start date** = date du jour, si elle est vide.
- Statut Done → **Target date** = date du jour, si elle est vide.
- Retour de Done à In progress → Target date effacée.

Il n'y a rien à remplir à la main : la Roadmap se construit seule. Le workflow a besoin du secret `MOODIT_PROJECT_TOKEN`.

---

## 3. Branches

Préfixez la branche selon le type de changement, suivi du numéro d'issue si possible :

| Préfixe | Pour |
|---|---|
| `feat/` (ou `feature/`) | nouvelle fonctionnalité |
| `fix/` (ou `bugfix/`, `hotfix/`) | correction de bogue |
| `refactor/` | restructuration sans changement de comportement |
| `docs/` | documentation |
| `test/` | tests |
| `chore/` (ou `ci/`, `build/`) | outillage, dépendances, CI |

Exemple : `feat/43-systeme-amis`.

---

## 4. Pull requests

### Titre
Suivez le format des *commits conventionnels* : `type(portée): description`.

```text
feat(messagerie): demandes d'amis
fix(core): validation du schéma au démarrage en prod
ci: ajouter permission-service à la matrice
```

### Description
- Liez l'issue : `Closes #43`. L'issue se ferme à la fusion.
- Remplissez le gabarit (`pull_request_template.md`) : tests effectués, captures d'écran, notes pour la revue.

### Labels automatiques
Le workflow « Labels de PR » (`.github/workflows/pr-labels.yml`) pose et met à jour ces labels à chaque push et à chaque modification du titre :

| Catégorie | Labels | Déterminé par |
|---|---|---|
| Service touché | `frontend`, `gateway`, `auth-service`, `core-service`, `permission-service`, `execution-service`, `mcp-service`, `voice-service`, `ci`, `migration BD`, `déploiement` | fichiers modifiés (`.github/labeler.yml`) |
| Taille | `taille XS` (< 10 lignes) à `taille XL` (≥ 1000) | lignes ajoutées + supprimées |
| Type | `feat`, `fix`, `refactor`, `docs`, `test`, `chore` | préfixe du titre, sinon préfixe de la branche |

### Labels manuels (état de revue)
| Label | Quand |
|---|---|
| `prêt pour revue` | la PR peut être revue |
| `changements demandés` | la revue demande des modifications |
| `bloqué` | la PR attend autre chose (une autre PR, une décision) |
| `ne pas fusionner` | à ne pas fusionner pour l'instant |

### Avant de demander une revue
- [ ] Les tests du ou des services touchés passent (voir [Tests et CI](Tests-et-CI)).
- [ ] `npm run lint` passe sans avertissement si le frontend est touché.
- [ ] Toute nouvelle route d'écriture a sa règle dans permission-service et son entrée dans le manifeste de routes (voir [Permissions](Permissions)).
- [ ] Toute modification du schéma a son script dans `migrations/` (voir [Base de données](Base-de-données)).

---

## 5. Signaler un bogue

Ouvrez une issue avec le label `bogue` : ce qui se passe, ce qui était attendu, les étapes pour reproduire, et des captures si utile. Pour une faille de sécurité, utilisez le label `sécurité` et n'incluez pas de détails exploitables dans le titre, car le dépôt est public.
