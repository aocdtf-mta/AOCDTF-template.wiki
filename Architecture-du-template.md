 ## Architecture générale 

Pour entamer la rédaction de tous les supports pédagogiques _d'une seule_ formation, le template AOCDTF doit être `copier/collé` et renommé : 
```bash 
AOCDTF-corpsdemetier-formation
```
**Dans ce type de système documentaire, il faut _impérativement_ bannir les accents et les espaces (remplacés par des _).**

Ce dossier présente une arborescence s'articulant autour de trois documents :
- `bibliographies` : ce dossier regroupe les bibliographies thématiques (mathématique, physiques...) des sources et références utilisées pour l'élaboration des supports pédagogiques. Ces bibliographies thématiques sont des fichiers de code LaTeX un peu particulières sous format `.bib` qui contiendront les _métadonnées_ de chaque référence. Plus de détails concernant l'usage de la bibliographie au chapitre...
- `matière_exemple` : ce dossier regroupe l'exemple d'arborescence type d'une matière (par exemple physique-chimie), qui va contenir les dossiers `matière_exemple/cours_exemple` et `matière_exemple/cours_diaporama_exemple` (par exemple résistance des matériaux).
- `fichiers_github` : ce dossier regroupe tous les éléments graphiques utilisés pour le `.readme`de ce dépôt sur Github, il ne servira pas pour la suite.

 ### Contenu de `cours_exemple`

Le dossier `cours_exemple.tex` contient deux codes de départ : 
- `master.tex` : code maitre contenant toutes les sous-programmations
- `MWE.tex` : MinimalWorkEnvironnement destiné à la rédaction de sous-programmation sur Texmaker `Fichier > Nouveau en copiant à partir d'un document existant` 

 ### Détail sur `master.tex`

La rédaction d'un cours s'effectue sur une architecture dite _master/slave_. Pour aérer le code initial d'un document conséquent, il convient de le _subdiviser_ en _sous-programmations_ (voir ce [chapitre](https://github.com/aocdtf-mta/AOCDTF-template/wiki/Paramètres,-trucs-et-astuces-sur-Texmaker), elles-mêmes pouvant être divisées en "sous-sous-programmations" et ainsi de suite. 
![](https://www.xm1math.net/texmaker/assets/portfolio/master.png) 

Ces sous-programmations seront principalement les chapitres, mais aussi des tableaux complexes, des animations... tous des codes trop longs pour être intégrés directement dans le corps de texte. En procédant ainsi, la navigation dans le code est d'autant plus facilitée qu'il ne faut ouvrir que le code `master.tex` pour avoir accès à tous les codes imbriqués dedans dans Texmaker.


