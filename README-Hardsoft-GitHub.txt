# Hardsoft Technologies — publication directe sur GitHub

## Fichiers
- `index.html` : boutique publique.
- `admin.html` : administration et publication directe du catalogue.
- `data.json` : données publiées (produits, catégories, zones, réglages et images).
- `data.js` : copie historique conservée comme solution de secours.
- `sw.js` : cache hors connexion et mise à jour du cache.
- `manifest.json` et `manifest-admin.json` : installation PWA.

## Première mise en place
1. Déposez tous les fichiers à la racine du dépôt GitHub Pages, au même niveau que `index.html`.
2. Validez le commit et attendez le déploiement GitHub Pages.
3. Ouvrez la boutique une première fois avec Internet pour mettre les fichiers en cache.

## Configurer la publication directe
1. Dans GitHub, créez un jeton Fine-grained depuis https://github.com/settings/personal-access-tokens/new.
2. Limitez le jeton au seul dépôt du site et accordez `Contents: Read and write`.
3. Dans `admin.html`, ouvrez l'onglet **Publier**.
4. Renseignez le propriétaire du dépôt, le nom du dépôt et la branche (généralement `main`).
5. Collez le jeton, puis touchez **Enregistrer la connexion**. Le jeton n'est conservé que dans `sessionStorage` pour la session en cours ; il est supprimé au verrouillage de l'administration.

## Publier les modifications
1. Ouvrez l'administration, effectuez vos modifications puis allez dans **Publier**.
2. Touchez **Publier directement sur GitHub** et confirmez.
3. L'administration met à jour `data.json` à la racine du dépôt via l'API GitHub et crée un commit. Le SHA du fichier existant est récupéré automatiquement pour le remplacer.
4. Après le déploiement GitHub Pages, la boutique récupère la nouvelle version en ligne. La dernière version chargée reste disponible hors connexion.

## Sécurité et limites
- Ne partagez jamais votre jeton. Utilisez un jeton Fine-grained limité à ce dépôt, avec uniquement les droits nécessaires.
- Le jeton n'est ni intégré au code ni enregistré dans `localStorage` ; il reste dans la session du navigateur et est effacé au verrouillage de l'administration.
- La publication directe nécessite une connexion Internet et un navigateur autorisant l'accès à `api.github.com`.
- Les modifications locales non publiées restent sur l'appareil où elles ont été faites.
- `data.js` est conservé pour compatibilité ; `data.json` reste la source prioritaire.
