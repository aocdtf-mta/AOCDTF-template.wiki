# Généralités

Pour entamer la rédaction de tous les supports pédagogiques _d'une seule_ formation, le template AOCDTF doit être `copier/coller` et renommé : 
```bash 
AOCDTF-corpsdemetier-formation
```
Ce dossier présente une arborescence s'articulant autour de trois documents :
- `bibliographies` : ce dossier regroupe les bibliographies thématiques (mathématique, physiques...) des sources et références utilisées pour l'élaboration des supports pédagogiques. Ces bibliographies thématiques sont des fichiers de code LaTeX un peu particulières sous format `.bib` qui contiendront les _métadonnées_ de chaque référence utilisée pour la construction des cours. Plus de détails concernant l'usage de la bibliographie au chapitre XY
- `matière_exemple` : ce dossier regroupe l'exemple d'arborescence type d'une matière (par exemple physique-chimie), qui va contenir les dossiers `matière_exemple/cours_exemple` et `matière_exemple/cours_diaporama_exemple` (par exemple résistance des matériaux). 
- `matière_exemple/cours_exemple` et `matière_exemple/cours_diaporama_exemple` : ces deux dossiers contiennent deux codes de départ **et ça sera dans ceux-ci que seront ajoutés tous les fichiers liés à la rédaction d'une matière _(pas de sous-dossier)_** : 
	- `master.tex` : code maitre contenant toutes les sous-programmations
	- `MWE.tex` : MinimalWorkEnvironnement destiné à la rédaction de sous-programmation sur Texmaker via la commande `Fichier > Nouveau en copiant à partir d'un document existant` 
- `fichiers_github` : ce dossier regroupe tous les éléments graphiques utilisés pour le `.readme`de ce dépôt sur Github, il ne servira pas pour la suite.

# Nomenclature

Pour conserver une cohérence dans l'organisation des fichiers, il convient de respecter une nomenclature concernant les dénominations des nouveaux fichiers, selon plusieurs règles :

- **dans ce type de système documentaire, il faut _impérativement_ bannir les accents et les espaces (remplacés par des _) des noms de documents et fichiers.**
- un _dossier_ contient un ensemble de fichiers et d'autres dossier, un _fichier_ est un ensemble de données regroupées (code, image, vidéo...)
- pour nommer le fichier du nouveau chapitre, tableau, figure..., procéder ainsi `objet_mot-clé-général_mot-clé-précis(_mot-clé-plus-précis)` avec objets tels que :
	- chap_x_mot-clé-général_mot-clé-précis(_mot-clé-plus-précis) => chapitre
	- chap_A_mot-clé-général_mot-clé-précis(_mot-clé-plus-précis) => annexe
	- sec_xx_mot-clé-général_mot-clé-précis(_mot-clé-plus-précis) => section
	- tab_mot-clé-général_mot-clé-précis(_mot-clé-plus-précis) => tableau
	- fig_mot-clé-général_mot-clé-précis(_mot-clé-plus-précis) => figure
	- eq_mot-clé-général_mot-clé-précis(_mot-clé-plus-précis) => équation
	- graph_mot-clé-général_mot-clé-précis(_mot-clé-plus-précis) => graphique
- respecter ces directives permet de retrouver très facilement un fichier type dans la masse de fichiers classés par ordre alphabétique dans le cadre d'un travail en équipe
 


