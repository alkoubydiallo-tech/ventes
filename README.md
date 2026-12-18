# Application mobile « IHM Gestion » (iPhone et Android)

Ce dossier contient une application installable sur l'écran d'accueil. Elle ouvre en plein écran l'application web Google (devis, bons, factures, encaissements). Il n'y a rien à installer depuis l'App Store ni depuis le Play Store.

## 1. Renseigner l'adresse de votre application

1. Dans Google Sheets, ouvrez **Extensions > Apps Script**.
2. Allez dans **Déployer > Gérer les déploiements** et copiez l'**URL de l'application Web**. Elle se termine par `/exec`.
3. Ouvrez `index.html` et remplacez `https://script.google.com/macros/s/VOTRE_IDENTIFIANT_DE_DEPLOIEMENT/exec` par cette adresse.

## 2. Mettre le dossier en ligne (gratuit, avec GitHub Pages)

1. Créez un compte gratuit sur https://github.com.
2. Créez un nouveau dépôt avec **New repository**, par exemple `ventes`. Laissez-le **Public**.
3. Cliquez sur **Add file > Upload files** et déposez les 7 fichiers de ce dossier : index.html, manifest.webmanifest, sw.js, icone-192.png, icone-512.png, icone-maskable-512.png et apple-touch-icon.png. Validez ensuite avec **Commit changes**.
4. Allez dans **Settings > Pages**, choisissez Source **Deploy from a branch**, la branche **main** et le dossier **/ (root)**, puis cliquez sur **Save**.
5. Après une à deux minutes, l'adresse s'affiche, par exemple `https://votre-nom.github.io/ventes/`. C'est le lien à donner aux vendeurs.

Tout autre hébergement HTTPS convient aussi (Netlify, OVH, etc.).

## 3. Installer l'application sur les téléphones

**iPhone (Safari obligatoire)**
1. Ouvrez le lien dans Safari.
2. Touchez le bouton **Partager** (le carré avec une flèche).
3. Touchez **Sur l'écran d'accueil**, puis **Ajouter**.

**Android (Chrome)**
1. Ouvrez le lien dans Chrome.
2. Touchez le menu **⋮**, puis **Installer l'application** (ou **Ajouter à l'écran d'accueil**).

**Ordinateur (Chrome ou Edge sous Windows, Mac ou Linux)**
- Cliquez sur l'icône d'installation à droite de la barre d'adresse.
- Firefox et Safari sur ordinateur ouvrent aussi le lien normalement, sans installation.

L'icône **IHM Gestion** apparaît alors sur l'écran d'accueil. Chaque vendeur se connecte avec **son identifiant et son code personnel**, créés depuis le panneau.

## Bon à savoir

- Une connexion Internet est nécessaire, car les documents sont enregistrés dans votre Google Sheets.
- Pour scanner une étiquette, le bouton rouge ouvre l'appareil photo.
- Pour publier l'application dans l'App Store ou le Play Store, il faut un compte développeur payant (Apple : 99 $/an, Google : 25 $ une fois) et une validation par les magasins. L'installation depuis l'écran d'accueil décrite ci-dessus donne le même usage sans ces frais.
