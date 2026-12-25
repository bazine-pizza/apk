# Pizzeria Bazine — بيتزا عند بازين مراد
Site statique, en arabe RTL, sans dépendance, sans base de données et prêt pour GitHub Pages.

## Aperçu local
Décompressez l'archive et ouvrez `index.html` dans un navigateur moderne.
Le panier et le mode sombre sont conservés dans le navigateur lorsque le stockage local est disponible.

## Publication sur GitHub Pages
1. Créez un dépôt GitHub public, par exemple `pizzeria-bazine`.
2. Décompressez le ZIP. Envoyez **le contenu** à la racine du dépôt (pas le dossier parent) : index.html, style.css, script.js, assets, README.md, .nojekyll.
3. Dans le dépôt, ouvrez Settings > Pages.
4. Dans Build and deployment, choisissez Deploy from a branch, puis main et / (root). Cliquez sur Save.
5. Une fois le déploiement terminé, GitHub affiche l'URL de votre site, habituellement https://VOTRE-NOM.github.io/pizzeria-bazine/.

## Mise à jour
- Noms et prix : tableau `menu` en haut de script.js (nom arabe, tarif normal, tarif mega).
- Horaires : fonction `isOpen` dans script.js et texte de la section contact dans index.html. Le statut utilise le fuseau Africa/Algiers.
- Téléphone/WhatsApp : numéro `number` dans script.js et liens dans index.html.
- Adresse et lien Google Maps : section contact dans index.html.
- Photos : assets/photos (15 photos distinctes fournies, 3 doublons retirés). Les photos non identifiées sont regroupées dans la galerie, pas attribuées à des pizzas précises.
- Logo : nouvelle identité typographique HTML/CSS (nom arabe, initiale B, nom original), photo de l'enseigne préservée.

## À confirmer avant publication
Les tarifs sont provisoires et sont explicitement signalés sur le site. Vérifiez-les.
Les commandes ouvrent un message prérempli dans WhatsApp ; le client doit l'envoyer lui-même.
Le site n'envoie pas de commande ni de paiement automatiquement. Le lien Maps effectue une recherche par adresse, sans coordonnées GPS vérifiées.
Aucun serveur backend, abonnement ou clé API nécessaire.

## Application Android (APK via GitHub Actions)

Ce même dépôt contient aussi un projet Android natif minimal (`android/`)
qui embarque exactement les fichiers du site à la compilation. Le menu,
le panier, le mode sombre et les photos sont utilisables hors connexion.
Les liens WhatsApp, téléphone et Google Maps ouvrent les applications externes.
Application : بيتزا بازين — package dz.bazine.pizzeria — Android 6.0+ (API 23).

### Générer l'APK sans Android Studio

1. Décompresser le ZIP et envoyer **tout son contenu** dans le dépôt GitHub.
   Vérifier que le fichier caché `.github/workflows/android-apk.yml` est bien présent
   dans le dépôt, avec son chemin exact. Si l'interface d'envoi ne copie pas les
   fichiers cachés, créer ce fichier manuellement via Add file > Create new file
   et copier son contenu.
2. Onglet Actions > **Build Android APK** > Run workflow > Run workflow.
   Le workflow démarre également automatiquement lors d'une modification du site
   ou du projet Android sur main/master.
3. Quand le workflow se termine avec succès, cliquer sur cette exécution puis,
   en bas, sur **Pizzeria-Bazine-APK** dans Artifacts.
4. Décompresser l'artefact téléchargé : il contient `Pizzeria-Bazine.apk`.
5. Transférer l'APK sur le téléphone, ouvrir le fichier et autoriser l'installation
   depuis la source utilisée, si Android le demande.

GitHub Actions utilise Java 17, Gradle 8.9, Android SDK 35. Sans secrets,
l'APK est signé en mode debug, prêt pour une installation de test.
**Une nouvelle exécution peut utiliser une autre clé debug** : Android ne pourra
pas installer cette version par-dessus l'ancienne. Pour des mises à jour fiables,
utiliser une clé de signature permanente, décrite ci-dessous.

### Signature permanente (facultative)

Générer une clé localement avec le JDK (ne jamais publier la clé ni ses mots de passe) :

    keytool -genkeypair -v -keystore bazine.jks -alias bazine -keyalg RSA -keysize 2048 -validity 10000

Dans Settings > Secrets and variables > Actions, créer :
- BAZINE_KEYSTORE_BASE64 : le contenu de bazine.jks encodé en Base64 (une seule ligne).
- BAZINE_STORE_PASSWORD : mot de passe du keystore.
- BAZINE_KEY_ALIAS : bazine
- BAZINE_KEY_PASSWORD : mot de passe de la clé.

Pour encoder le fichier sous Linux : `base64 -w 0 bazine.jks`.
Sous macOS : `base64 < bazine.jks | tr -d '\n'`.
Conserver une sauvegarde privée de la clé. Avec ces secrets, le workflow produit
un APK release signé. Pour les mises à jour, augmenter versionCode dans
android/app/build.gradle et conserver la même clé.

Le site GitHub Pages reste disponible indépendamment de l'application.
Les contenus sont intégrés dans l'APK : après avoir modifié les prix ou photos,
il faut regénérer et redistribuer l'APK pour mettre à jour l'application installée.
