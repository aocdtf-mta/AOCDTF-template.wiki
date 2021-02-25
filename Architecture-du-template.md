Dans ce chapitre sera abordé la structure générale du _template_ concernant le template. Y seront indiquées les étapes pour passer du template à l'initalisation d'une nouvelle formation et de nouveaux cours. Toutefois, nous n'entrerons pas dans les détails des programmations spécifiques et des choix typographiques, qui feront l'objet de chapitres distincts.

# Généralités

Ce dossier présente une arborescence s'articulant autour de trois documents :
- `bibliographies` : ce dossier regroupe les bibliographies attitrées à des _matières_ (mathématique, physiques...) contenant les sources et références utilisées pour l'élaboration des supports pédagogiques. Ces bibliographies par matière sont des fichiers de code LaTeX un peu particulièrs sous format `.bib` qui contiendront les _métadonnées_ de chaque référence utilisée pour la construction de tel ou tel cours. Plus de détails concernant l'usage de la bibliographie au chapitre XY
- `matiere` : ce dossier regroupe l'exemple d'arborescence type d'une _matière_ (par exemple physique), qui va contenir les dossiers `cours` et `cours_diaporama` (par exemple resistance_materiaux_diaporama). 
	- `cours` et `cours_diaporama` : ces deux dossiers contiennent deux codes de départ  ainsi que les chapitres contenant les programmations types d'éléments spécifiques. **C'est dans ces deux dossiers que seront ajoutés tous les fichiers liés à la rédaction d'une matière _(pas de sous-dossier)_** : 
		- `master.tex` : code maitre contenant toutes les sous-programmations
		- `MWE.tex` : MinimalWorkEnvironnement destiné à la rédaction de sous-programmation sur Texmaker, utilisé via la commande `Fichier > Nouveau en copiant à partir d'un document existant` 
- `fichiers_github` : ce dossier regroupe tous les éléments graphiques utilisés pour le `.readme` et le wiki de ce dépôt sur Github, il ne servira pas pour la suite.

# Nomenclature

Pour conserver une cohérence dans l'organisation des fichiers, il convient de respecter une nomenclature concernant les dénominations des nouveaux fichiers, selon plusieurs règles :

- **dans ce type de système documentaire, il faut _impérativement_ bannir les accents et les espaces (remplacés par des _) des noms de documents et fichiers.**
- un _dossier_ contient un ensemble de fichiers et d'autres dossier, un _fichier_ est un ensemble de données regroupées (code, image, vidéo...)
- une _matière_ est la première division pédagogique d'une formation (mathématique, chimie, histoire...), un _cours_ est une subdivision d'une matière (chimie atomique, Renaissance...)
- pour nommer le fichier du nouveau chapitre, tableau, figure... procéder comme suit avec différents sujets tels que : 
	- chap_x_mot-clé-général_mot-clé-précis(_mot-clé-plus-précis) => chapitre
	- ann_A_mot-clé-général_mot-clé-précis(_mot-clé-plus-précis) => annexe
	- sec_xx_mot-clé-général_mot-clé-précis(_mot-clé-plus-précis) => section (rare)
	- tab_mot-clé-général_mot-clé-précis(_mot-clé-plus-précis) => tableau
	- fig_mot-clé-général_mot-clé-précis(_mot-clé-plus-précis) => figure
	- eq_mot-clé-général_mot-clé-précis(_mot-clé-plus-précis) => équation
	- graph_mot-clé-général_mot-clé-précis(_mot-clé-plus-précis) => graphique
- respecter ces directives permet de retrouver très facilement un fichier type dans la masse de fichiers classés par ordre alphabétique dans le cadre d'un travail en équipe
 
# Initialisation d'une nouvelle formation

Pour entamer la rédaction de tous les supports pédagogiques _d'une seule_ formation, le template AOCDTF doit être `copier/coller` dans le même dossier que AOCDTF-template (supposément nommé Github) et renommé : 
```bash 
AOCDTF-corpsdemetier-formation
```
Les nouveaux cours sont initialisés en faisant `copier/coller` les dossier `matiere/cours` et `matiere/cours_diaporama` du dossier `AOCDTF-corpsdemetier-formation` nouvellement crée dans une nouvelle matière et renommé selon l'intitulé du cours *(sans majuscule, ni accent, ni espace)*.
Pour plus de clarté, il conviendra de supprimer les chapitres des programmations spécifiques que l'on retrouvera dans le dossier type `cours` conservé.

