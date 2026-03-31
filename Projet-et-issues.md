# Projet et issues

## Projet GitHub

Toutes les tâches, bugs et idées pour evo360.ch et sportmed360.ch sont regroupés dans un seul projet GitHub :

**[Voir le projet GitHub](https://github.com/orgs/doctorfill-dev/projects/4)**

> Même si les deux sites ont chacun leur dépôt, toutes les issues sont créées dans le dépôt `evo360.ch` et taguées avec le label correspondant (`evo360` ou `sportmed360`).

---

## Organisation des issues

Les issues sont organisées en arborescence parent / enfant :

```
Issue parent (thème global)
├── Sous-tâche 1
├── Sous-tâche 2
│   ├── Tâche technique (@cutiips)
│   └── Tâche off-site (@lololapro)
└── Sous-tâche 3
```

### Labels utilisés

| Label | Description |
|---|---|
| `evo360` | Issue liée au site evo360.ch |
| `sportmed360` | Issue liée au site sportmed360.ch |
| `seo` | Référencement naturel et local |
| `off-site` | Actions hors-code (GBP, avis, annuaires) |
| `google-ads` | Campagne Google Ads |
| `content` | Contenu éditorial |
| `infrastructure` | CI/CD, déploiement, GitHub Actions |
| `cms` | Gestion de contenu (CMS) |
| `legal` | Conformité légale |
| `documentation` | Documentation et guides |

### Milestones

Les milestones regroupent les issues par thème de travail (ex. "SEO & Référencement", "Campagne Google Ads"). Elles permettent de suivre l'avancement global d'un chantier.

---

## Vues du projet

Le projet propose plusieurs vues pour naviguer :

| Vue | Utilité |
|---|---|
| **Board** | Vue Kanban par statut (Todo, In Progress, Done) |
| **Backlog** | Toutes les issues par priorité |
| **evo360** | Issues filtrées pour evo360.ch uniquement |
| **sportmed360** | Issues filtrées pour sportmed360.ch uniquement |

---

## Créer une nouvelle issue

1. Aller sur [github.com/doctorfill-dev/evo360.ch/issues](https://github.com/doctorfill-dev/evo360.ch/issues)
2. Cliquer sur **New issue**
3. Remplir le titre et la description
4. Ajouter les labels appropriés (`evo360` ou `sportmed360` + la catégorie)
5. Assigner la personne concernée si applicable
6. Rattacher l'issue au milestone correspondant
7. Soumettre

> Pour rattacher une issue à une issue parent, utiliser la section **Relationships** dans le panneau de droite.

---

## Statuts des issues

| Statut | Signification |
|---|---|
| **Todo** | Tâche identifiée, pas encore commencée |
| **In Progress** | En cours de traitement |
| **Done** | Terminée et validée |
