# Tutoriel CMS

## Accès

Pour accéder au CMS : **https://evo360.ch/keystatic/**

Si les images de cette documentation sont trop petites, vous pouvez faire un `clic droit > ouvrir l'image dans un nouvel onglet` (sur macOS).

Se connecter avec le compte GitHub `lololapro`. Si un autre compte GitHub est utilisé, la personne peut consulter les informations, mais ne peut pas les modifier. Si besoin d'ajouter un compte GitHub supplémentaire, contacter `dev@doctorfill.ch` ou Laura.

> Les identifiants du compte peuvent être demandés auprès de Laura.

---

## Comprendre `main` et `dev`

Le CMS possède en haut à gauche une liste déroulante pour choisir sur quelle version du site travailler.

- **`main`** → modifie le site de production : **evo360.ch**
- **`dev`** → modifie le site de test : https://dev-evo360.jonathan-9fc.workers.dev/

L'idée est de d'abord tester les modifications sur le site de test, puis de les appliquer sur `main` une fois validées. Il est possible de bypass le site de test et d'appliquer directement sur `main`.

Il existe une troisième option (plus technique) : faire la modification sur `dev`, puis utiliser les trois petits points à droite de la liste déroulante pour créer une *pull request*. Cela fusionne automatiquement `dev` dans `main` sans refaire le travail à double.

<div align="center">
  <img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/1a248090-2ed5-4985-bcaa-37518838150f" />
</div>

---

## Modifier du texte

Le CMS est simple d'utilisation : changer le texte dans les champs, puis cliquer **Save** en haut à droite.

> ⚠️ Les changements mettent **1–2 minutes** à apparaître sur le site. Soyez patients.

<div align="center">
  <img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/e65d5d41-d84a-4316-9cfb-e24a57819673" />
</div>

---

## Modifier ou remplacer une image

1. Cliquer sur le champ image dans le CMS
2. Uploader la nouvelle image
3. Cliquer **Save**

Après un upload, **contacter le développeur** pour qu'il lance `npm run resize`. Cette étape génère les versions optimisées pour mobile // sans elle, les images peuvent s'afficher floues ou ne pas apparaître du tout.

### Tailles recommandées

| Usage | Dimensions | Format |
|---|---|---|
| Carte service (accueil) | 800 × 600 px | WebP / JPG |
| Header page service | 1200 × 800 px | WebP / JPG |
| Photo équipe | 600 × 600 px (carré) | WebP / JPG |
| Post Instagram | 600 × 600 px (carré) | WebP / JPG |
| Logo partenaire | // | SVG |

---

## ⚠️ Attention : les images peuvent disparaître après une sauvegarde

Keystatic **renomme tous les fichiers images** à chaque sauvegarde du formulaire // même si vous n'avez modifié que du texte. Les anciens fichiers sont vidés et les variantes responsives ne sont pas régénérées.

**Si des images disparaissent après une sauvegarde :**
1. Ne pas refaire de sauvegarde CMS (cela aggraverait le problème)
2. Contacter `dev@doctorfill.ch` immédiatement

→ Voir [FAQ // Les images ont disparu](./FAQ) pour la procédure complète.

---

## Activer la barre promotionnelle

1. CMS → **Page d'accueil** → **Barre promotionnelle**
2. Cocher **Afficher la barre promotionnelle**
3. Remplir le **Texte de la promotion**
4. Le champ **Lien** peut rester vide
5. **Save**
