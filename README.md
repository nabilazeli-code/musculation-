# Carnet muscu

Appli de suivi de musculation (programme Haut A / Jambes / Haut B) : séance du jour, charges, répétitions, minuteur de repos, progression automatique, calcul des disques, historique, courbes et records.

C’est une appli web installable (PWA) : une fois publiée avec GitHub Pages, elle s’installe sur Android comme une vraie appli et fonctionne sans réseau.

## Mise en ligne avec GitHub Pages

1. Crée un dépôt public sur GitHub (par exemple `carnet-muscu`).
2. Ajoute tous les fichiers de ce dossier à la racine du dépôt (bouton **Add file → Upload files**).
3. Va dans **Settings → Pages**, choisis **Deploy from a branch**, branche `main`, dossier `/ (root)`, puis **Save**.
4. Après une ou deux minutes, l’appli est en ligne sur `https://TON-PSEUDO.github.io/carnet-muscu/`.

## Installation sur Android

Ouvre l’adresse dans Chrome, puis touche **Installer** dans l’appli (Accueil ou Réglages), ou menu **⋮ → Installer l’application**.

## Tes données

Les séances sont enregistrées sur le téléphone, dans l’appli. Rien n’est envoyé sur GitHub.
Pense à faire une sauvegarde régulière (**Réglages → Faire une sauvegarde complète**) : si tu effaces les données de Chrome ou changes de téléphone, tu pourras tout restaurer avec **Restaurer une sauvegarde**.

## Mettre l’appli à jour

Remplace `index.html` dans le dépôt, puis change le numéro de version dans `sw.js` (`carnet-muscu-v1` → `carnet-muscu-v2`). La nouvelle version s’affiche à la deuxième ouverture de l’appli.

## Fichiers

| Fichier | Rôle |
| --- | --- |
| `index.html` | L’appli complète |
| `manifest.webmanifest` | Nom, icônes et couleurs pour l’installation |
| `sw.js` | Fonctionnement hors connexion |
| `icon-*.png`, `apple-touch-icon.png` | Icônes |
