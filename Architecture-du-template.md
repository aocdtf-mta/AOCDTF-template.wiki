Pour entamer la rédaction de tous les supports pédagogiques _d'une seule_ formation, le template AOCDTF doit être `copier/collé` et renommé : 
```bash 
AOCDTF-corpsdemetier-formation
```
**Dans ce type de système documentaire, il faut _impérativement_ bannir les accents et les espaces (remplacés par des _).**

Ce dossier présente une arborescence s'articulant autour de trois documents :
- `bibliographies` : ce dossier regroupe les bibliographies thématiques (mathématique, physiques...) des sources et références utilisées pour l'élaboration des supports pédagogiques. Ces bibliographies thématiques sont des fichiers de code LaTeX un peu particulières sous format `.bib` qui contiendront les _métadonnées_ de chaque référence. Plus de détails concernant l'usage de la bibliographie au chapitre...
- `matière_exemple` : ce dossier regroupe l'exemple d'arborescence type d'une matière (par exemple physique-chimie), qui va contenir les dossiers `matière_exemple/cours_exemple` et `matière_exemple/cours_diaporama_exemple` (par exemple résistance des matériaux).Le dossier `cours_exemple.tex` contient deux codes de départ : 
- `master.tex` : code maitre contenant toutes les sous-programmations
- `MWE.tex` : MinimalWorkEnvironnement destiné à la rédaction de sous-programmation sur Texmaker `Fichier > Nouveau en copiant à partir d'un document existant` 

- `fichiers_github` : ce dossier regroupe tous les éléments graphiques utilisés pour le `.readme`de ce dépôt sur Github, il ne servira pas pour la suite.

