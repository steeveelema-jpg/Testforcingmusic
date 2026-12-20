# Fatum (Mon mix)

*de Steeve Eléma*

Application web mobile en un seul fichier (`index.html`) : une liste de musique qui défile librement et s'arrête sur un titre choisi à l'avance. Aucun serveur, aucune dépendance, tout est dans le fichier.

## Mettre en ligne avec GitHub Pages

1. Créez un dépôt sur github.com (bouton « New repository »), par exemple `ma-selection`.
2. Envoyez-y tous les fichiers de ce dossier : `index.html`, `manifest.webmanifest`, `sw.js`, les images `icon-*.png`, `README.md` et `.nojekyll`.
   - Sur le site : « Add file » puis « Upload files », puis « Commit changes ».
3. Dans le dépôt : « Settings » puis « Pages ».
4. Sous « Build and deployment », choisissez « Deploy from a branch », la branche `main` et le dossier `/ (root)`, puis « Save ».
5. Au bout d'une minute, l'adresse apparaît en haut de la page : `https://VOTRE-NOM.github.io/ma-selection/`.

**iPhone / iPad (Safari)** : ouvrez l'adresse dans Safari, touchez le bouton Partager, puis « Sur l'écran d'accueil ».

**Android** : ouvrez cette adresse dans Chrome, puis menu ⋮ et « Installer l'application » : elle s'ouvre alors en plein écran, sans barre d'adresse. Si seul « Créer un raccourci » apparaît, rechargez la page une fois puis réessayez.

## Utilisation

- Un appui dans le coin haut-droit de la page d'introduction ouvre les réglages (ou appui long sur le logo).
- Les réglages sont en 5 étapes : pochettes, titres, titre forcé (avec 3 favoris), déclenchement, page d'introduction.
- La page d'introduction s'ouvre en touchant l'écran. L'étoile ✦ en haut de la liste réarme le forçage.

## Données et vie privée

Vos réglages, pochettes et musiques importées restent dans le navigateur du téléphone (localStorage et IndexedDB). Ils ne sont pas envoyés sur GitHub. Ils sont propres à chaque adresse : changer d'adresse repart de zéro.

## Droits

Le fichier contient 8 extraits audio de 40 secondes. Un dépôt public les rend téléchargeables par tout le monde. Vérifiez la licence de chaque morceau avant de le laisser public, ou utilisez un dépôt privé (GitHub Pages sur dépôt privé demande un compte payant).
