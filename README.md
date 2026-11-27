# PWA Test

Petite application web progressive (PWA) pour tester l'hébergement sur GitHub Pages.

## Mise en ligne sur GitHub Pages

1. Créer un dépôt public sur GitHub (ex. `pwa-test`).
2. Déposer **tous les fichiers à la racine** du dépôt (bouton *Add file → Upload files*), en gardant le dossier `icons/`.
3. Aller dans *Settings → Pages* : Source = *Deploy from a branch*, Branche = `main`, dossier = `/ (root)`, puis *Save*.
4. Attendre 1 à 2 minutes : l'appli est accessible sur `https://<ton-identifiant>.github.io/pwa-test/`.

## Tester

- **PC (Chrome/Edge)** : une icône d'installation apparaît dans la barre d'adresse, ou le bouton « Installer » dans l'appli.
- **Android (Chrome)** : menu ⋮ → *Installer l'application*.
- **iPhone (Safari)** : bouton Partager → *Sur l'écran d'accueil*.
- **Hors ligne** : ouvrir l'appli une fois, couper le réseau, la rouvrir — elle doit toujours fonctionner.

## Mettre à jour

Après modification des fichiers, changer `pwa-test-v1` en `pwa-test-v2` dans `sw.js` pour forcer le rafraîchissement du cache.
