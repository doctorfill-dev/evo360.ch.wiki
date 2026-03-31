# FAQ : Problèmes fréquents

---

## Le site ne se met pas à jour après une modification dans le CMS

1. Attendre **1–2 minutes** : le build et le déploiement prennent du temps.
2. Vider le cache du navigateur (`Cmd+Shift+R` sur Mac, `Ctrl+Shift+R` sur Windows).
3. Vérifier que la modification a bien été sauvegardée (bouton **Save** dans le CMS).
4. Si le problème persiste : vérifier le statut du déploiement sur [GitHub Actions](https://github.com/doctorfill-dev/evo360.ch/actions).

---

## ⚠️ Les images ont disparu après une modification dans le CMS

C'est le problème le plus courant et le plus critique.

**Ce qui se passe** : Keystatic renomme et réécrit tous les fichiers images lors d'une sauvegarde, même si seul du texte a été modifié. Les anciens fichiers (`fitness_1.webp`, `coaching_1.webp`…) sont vidés et remplacés par un nom générique `image.webp`. Les variantes responsives (`@400w`, `@800w`) ne sont pas générées automatiquement.

**Symptômes :**
- Icônes d'image brisées sur le site
- Sections entières sans image (services, équipe, hero…)
- Erreurs 404 dans la console sur des chemins `image@400w.webp`

**Que faire immédiatement :**
1. **Ne pas refaire de sauvegarde CMS** : cela aggraverait le problème.
2. Contacter `dev@doctorfill.ch` ou Jonathan.
3. Le développeur restaure les images via git et relance `npm run resize`.

**Comment éviter le problème :**
- Tester toute modification sur la branche `dev` avant d'appliquer sur `main`.
- Après chaque sauvegarde, vérifier rapidement que les images sont toujours présentes sur le site.
- Ne modifier qu'une section à la fois plutôt que tout le formulaire d'un coup.

---

## Une page affiche une erreur 404

- Vérifier l'URL : elle doit correspondre exactement au slug défini dans le CMS.
- Si la page vient d'être créée, attendre le déploiement (~2 min).
- Si une ancienne URL renvoie une 404 après un renommage, c'est normal : Google désindexera progressivement l'ancienne URL.

---

## Le déploiement échoue dans GitHub Actions

1. Aller sur [GitHub Actions](https://github.com/doctorfill-dev/evo360.ch/actions) et ouvrir le job en erreur.
2. Lire le message d'erreur dans les logs.
3. Causes fréquentes :
   - **Secret Cloudflare expiré** (`CLOUDFLARE_API_TOKEN`) → renouveler dans Cloudflare Dashboard > My Profile > API Tokens
   - **Erreur de build Eleventy** (template mal formé) → vérifier le fichier récemment modifié
   - **Conflit de merge** non résolu → contacter `dev@doctorfill.ch`

---

## Je ne peux pas me connecter au CMS

- Vérifier que le compte GitHub utilisé est `lololapro` ou un compte autorisé.
- Si vous utilisez un autre compte, contacter `dev@doctorfill.ch` pour obtenir les accès.

---

## La barre promotionnelle ne s'affiche pas

- Vérifier dans le CMS (Page d'accueil → **Barre promotionnelle**) que **Afficher la barre promotionnelle** est bien coché.
- Vérifier que le champ **Texte** n'est pas vide.
- Si la bannière a déjà été fermée par l'utilisateur, elle reste masquée jusqu'au vidage du cache local (ou sur un autre navigateur).

---

## Une image uploadée ne s'affiche pas

- Vérifier que le champ image est bien sauvegardé dans le CMS.
- Vérifier que le nom du fichier ne contient pas d'accents, espaces ou caractères spéciaux.
- Contacter `dev@doctorfill.ch` pour que `npm run resize` soit lancé : cette étape est indispensable après tout upload.

---

## Comment savoir si Google indexe bien le site ?

→ [Google Search Console](https://search.google.com/search-console) > **Couverture** : pages indexées vs. erreurs.

Vérifier que le sitemap est soumis : `https://evo360.ch/sitemap.xml`
