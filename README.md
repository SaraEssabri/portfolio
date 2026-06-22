# Mon portfolio — mode d'emploi

Ce dossier contient un site portfolio prêt à l'emploi, fait avec Quarto.

## Ce qu'il faut installer une seule fois

1. **R** : https://cran.r-project.org/
2. **RStudio** (l'éditeur) : https://posit.co/download/rstudio-desktop/
3. **Quarto** : https://quarto.org/docs/get-started/  (souvent déjà inclus avec RStudio récent)

## Pour voir le site sur ton ordi

1. Ouvre RStudio.
2. Menu *File > Open Project...* et choisis ce dossier.
   (ou ouvre simplement le dossier dans RStudio)
3. En bas, dans l'onglet **Terminal**, tape :
   quarto preview
4. Le site s'ouvre tout seul dans ton navigateur. Tu peux modifier les fichiers
   .qmd : la page se met à jour automatiquement à chaque sauvegarde.

## Les fichiers à modifier

- `index.qmd` ........ page d'accueil (présentation)
- `competences.qmd` .. tes compétences
- `projets.qmd` ...... tes projets
- `logiciels.qmd` .... tes outils
- `stage.qmd` ........ tes stages
- `_quarto.yml` ...... réglages du site (titre, menu, thème, liens)

Remplace aussi :
- `photo.jpg` par ta vraie photo (même nom)
- `CV.pdf` par ton vrai CV (même nom)
- les liens LinkedIn / GitHub / email (dans index.qmd et _quarto.yml)

## Pour le mettre en ligne (gratuit, sur GitHub Pages)

1. Crée un compte sur https://github.com si tu n'en as pas.
2. Dans le Terminal de RStudio, tape :
   quarto publish gh-pages
3. Suis les instructions (il te demandera de te connecter à GitHub la 1re fois).
4. Quelques minutes après, ton site est en ligne à une adresse du type :
   https://tonpseudo.github.io/mon-portfolio

## Changer le thème (optionnel)

Dans `_quarto.yml`, remplace `theme: cosmo` par un autre :
flatly, lumen, litera, sandstone, yeti, minty, zephyr...
Liste complète : https://quarto.org/docs/output-formats/html-themes.html
