# Foot Luck – de GitHub à l'APK

## 1. Mettre les fichiers sur GitHub
1. Créez un compte sur https://github.com puis **New repository** (nom : `footluck`, public).
2. **Add file → Upload files** : déposez `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `logo.svg` (à la racine, sans dossier). Cliquez **Commit changes**.

## 2. Obtenir le lien du projet (GitHub Pages)
1. Dans le dépôt : **Settings → Pages**.
2. Source : **Deploy from a branch**, branche **main**, dossier **/ (root)** → **Save**.
3. Après 1 à 2 minutes, le lien apparaît : `https://VOTRE-NOM.github.io/footluck/`

## 3. Créer l'APK
1. Ouvrez https://www.pwabuilder.com, collez le lien GitHub Pages, cliquez **Start**.
2. Vérifiez que Manifest et Service Worker sont validés, puis **Package for stores → Android**.
3. Téléchargez le ZIP : il contient l'APK à installer sur le téléphone.
