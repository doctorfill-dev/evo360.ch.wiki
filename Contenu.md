# Guide du contenu

Cette page explique comment modifier les différentes sections du site via le CMS.

---

## Vue d'ensemble des sections

| Section | Accès dans le CMS |
|---|---|
| Barre promotionnelle | Page d'accueil → Barre promotionnelle |
| Hero (titre, images, stats) | Page d'accueil → Section Hero |
| Notre approche | Page d'accueil → Section Notre approche |
| Services (liste accueil) | Page d'accueil → Section Services |
| Tarifs & Abonnements | Page d'accueil → Section Tarifs |
| Témoignages | Page d'accueil → Section Témoignages |
| Équipe | Page d'accueil → Section Équipe |
| Instagram | Page d'accueil → Section Instagram |
| Footer | Page d'accueil → Footer |
| Pages détaillées services | Collections → Services |
| Articles de blog | Collections → Blog & Conseils |

---

## Modifier un élément existant

1. Ouvrir le CMS → choisir la section correspondante
2. Modifier les champs souhaités
3. Cliquer **Save** en haut à droite

---

## Ajouter une page de service

1. CMS → **Services** → **New entry**
2. Remplir les champs :
   - **Titre** : le slug URL est généré automatiquement (ex. `Check-Up 360` → `/services/check-up-360/`)
   - **Résumé** : accroche courte affichée sur la carte de la page d'accueil
   - **Image de couverture** : voir les tailles recommandées ci-dessous
   - **Prix / Grille tarifaire** : utiliser l'un ou l'autre, pas les deux
   - **Contenu détaillé** : éditeur riche (titres, listes, liens, images)
3. Pour masquer temporairement sans supprimer : cocher **Masquer ce service du site**
4. **Save**

> L'URL finale sera : `evo360.ch/services/[slug]`

---

## Gérer les membres de l'équipe

1. CMS → **Page d'accueil** → **Section Équipe** → liste des membres
2. Pour ajouter un membre : **Add item**
3. Remplir : nom, rôle, photo, accroche courte, diplôme, biographie
4. Pour réordonner : glisser-déposer les membres dans la liste
5. **Save**

---

## Mettre à jour les posts Instagram

1. CMS → **Page d'accueil** → **Section Instagram**
2. Chaque post : image (600×600 px), URL du post, texte alternatif (accessibilité)
3. L'ordre dans la liste = l'ordre d'affichage sur le site
4. **Save**

> Après upload des images, contacter le développeur pour lancer `npm run resize`.

---

## Recommandations pour les images

| Usage | Dimensions conseillées | Format |
|---|---|---|
| Carte service (accueil) | 800 × 600 px | WebP / JPG |
| Header page service | 1200 × 800 px | WebP / JPG |
| Photo équipe | 600 × 600 px (carré) | WebP / JPG |
| Post Instagram | 600 × 600 px (carré) | WebP / JPG |
| Hero (images empilées) | 1200 × 900 px | WebP / JPG |
| Logo partenaire | // | SVG |

**Après tout upload d'image**, le développeur doit lancer `npm run resize` pour générer les versions responsives. Sans cette étape, les images peuvent ne pas s'afficher correctement sur mobile.
