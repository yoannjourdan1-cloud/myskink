# MySkink — lot 1 PWA

PWA installable, 0 €, local-first. Données personnelles en localStorage, aucun secret.

## Publication GitHub Pages
1. Créer le dépôt public `yoannjourdan1-cloud/myskink-app`.
2. Ajouter ce dépôt au jeton GitHub existant (Contents : lecture/écriture), ou déposer ces fichiers à la racine du dépôt.
3. Settings → Pages → Deploy from a branch → `main` / `/ (root)`.
4. URL attendue : https://yoannjourdan1-cloud.github.io/myskink-app/

Le jeton actuel est limité à cineadn-app, cine-adn et Jogosmalaisie : tentative de publication le 2026-12-19 → HTTP 404, dépôt myskink-app inexistant ou hors périmètre du jeton.

## Contenu
- `index.html` : application (5 onglets, notation, remplacement, achats, Ma peau, réglages, export/import)
- `data.json` : catalogue lot 1 extrait du prototype (30 produits, 26 exemplaires, routine matin 6 / soir 7, profil Ma peau)
- `manifest.webmanifest`, `sw.js` : installation PWA et hors-ligne
- `logo.jpg`, `icons/` : logo officiel et icônes générées
