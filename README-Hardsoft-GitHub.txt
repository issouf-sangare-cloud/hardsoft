# Hardsoft Technologies — synchronisation GitHub manuelle

## Fichiers
- `index.html` : boutique publique.
- `admin.html` : administration et préparation de publication.
- `data.json` : données publiées (produits, catégories, zones, réglages et images).
- `data.js` : copie historique conservée comme solution de secours lors de la première mise à jour.
- `sw.js` : cache hors connexion et mise à jour du cache.
- `manifest.json` et `manifest-admin.json` : installation PWA.

## Première mise en place
1. Déposez tous ces fichiers à la racine du dépôt GitHub Pages, au même niveau.
2. Validez le commit et attendez le déploiement GitHub Pages.
3. Ouvrez la boutique une première fois avec Internet pour mettre les fichiers en cache.

## Publier les modifications
1. Ouvrez `admin.html`, déverrouillez l'administration et effectuez vos modifications.
2. Ouvrez l'onglet **Publier**, puis touchez **Préparer data.json**.
3. Dans GitHub, ouvrez le dépôt du site, téléversez le nouveau `data.json` à la racine en remplaçant l'ancien, puis validez le commit.
4. Après le déploiement, ouvrez la boutique avec Internet. Elle récupère le nouveau `data.json` et actualise son cache.
5. Revenez dans l'administration et touchez **J'ai publié sur GitHub** pour effacer l'indicateur local de modifications en attente.

## Hors connexion
La boutique conserve en cache la dernière version de `data.json` chargée avec succès. Si le réseau est indisponible, elle utilise cette copie en cache. Le panier et les favoris restent stockés localement sur chaque appareil.

## À savoir
- La synchronisation est volontairement manuelle : les modifications faites dans l'administration ne sont pas visibles aux clients tant que le nouveau `data.json` n'a pas été téléversé et validé sur GitHub.
- Les modifications locales de l'administration restent sur le navigateur de l'appareil qui les a effectuées. Pour travailler sur un autre appareil, publiez d'abord puis ouvrez l'administration en ligne sur l'autre appareil.
- Aucun jeton GitHub ni secret d'accès n'est intégré aux fichiers publics.
- `data.js` est conservé pour assurer la compatibilité de secours avec l'ancienne version ; après installation, `data.json` devient la source de données publiée prioritaire.
