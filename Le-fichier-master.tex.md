# Structure du code

La rédaction d'un cours s'effectue sur une architecture dite _master/slave_. Pour aérer le code initial d'un document conséquent, il convient de le _subdiviser_ en _sous-programmations_ (voir ce [chapitre](https://github.com/aocdtf-mta/AOCDTF-template/wiki/Paramètres,-trucs-et-astuces-sur-Texmaker)), elles-mêmes pouvant être divisées en "sous-sous-programmations" et ainsi de suite. 

![](https://github.com/aocdtf-mta/AOCDTF-template/blob/main/fichiers_github/texmaker_master.png)

Ces sous-programmations seront principalement les chapitres, mais aussi des tableaux complexes, des animations... tous les codes trop longs pour être intégrés directement dans le corps de texte. En procédant ainsi, la navigation dans le code est d'autant plus facilitée qu'il ne faut ouvrir que le code `master.tex` pour avoir accès à tous les codes imbriqués dedans dans Texmaker.

Le code de `master.tex` ne contient finalement que les informations spécifiques au cours (matière, cours, formation, auteur...), le type de document (screen ou paper) et les appels des sous-programmations dans lesquelles seront codé le contenu. Pour désactiver telle ou telle ligne de code, il faut mettre le code en commentaire à l'aide du symbole `%` : 

``` bash
%--------------------------------------
%appel de la classe de document et de ses options
%-------------------------------------- 

\documentclass[a4paper, 11pt, twoside, fleqn]{memoir} %classe de document (type mémoire ou thèse)

\usepackage{AOCDTF} %appel du package AOCDTF avec tous les packages et instructions nécessaires à la charte graphique de l'AOCDTF

\addbibresource{../../bibliographies/exemple.bib} % appel des fichiers de code `.bib` contenant les clés de classification bibliographique

%--------------------------------------
%données du document
%--------------------------------------

\formationtrue %si \formationfalse alors l'intitulé de la formation n'apparait pas sur la page de titre

\corpsdemetier{Corps de métier}
\siglemetier{choix}
\nombreauteur{4} %y renseigner le nombre d'auteur de 0 à 5

\formation{Formation}
\matiere{Matière}
\cours{Cours}

\auteura{Prénom}{Nom}
\siglemetierauteura{choix} 
\auteurb{Prénom}{Nom}
\siglemetierauteurb{choix}
\auteurc{Prénom}{Nom}
\siglemetierauteurc{choix}
\auteurd{Prénom}{Nom}
\siglemetierauteurd{choix}

\typemedia{paper} %choix screen ou paper pour les vidéos et schémas animés

\decoupagechapitre{5} %espacement des marqueurs entre les différents chapitres (à régler en fin de rédaction) (5cm vaut un espacement équivalent à la hauteur du marqueur, une page ne peut en contenir que 5 avec cet espacement-la mais il est le plus équilibré)

%--------------------------------------
%corps du document
%--------------------------------------

\begin{document} %corps du document

%--------------------------------------
%préface, page de couverture, table des matières...
%--------------------------------------

\frontmatter %première partie du document (introduction, table des matière...)
	
\Framefalse %défini la booléenne Frame comme faux
	
	%--------------------------------------
	%page de couverture et de titre
	%--------------------------------------

\pagecouverture %affiche la page de couverture
\pagetitre %affiche la page de titre
\marqueurchapitre %affiche la page de titre

\media{\thetypemedia}{}{ %macro-commande qui définit une conditionnelle selon le type de média indiqué en début de code
	\makeatletter
	\setboolean{@twoside}{false}
	\makeatother}
	
	\pagestyle{plain} %style de page avec en-tête et pied-de-page
	\openany
	
	%--------------------------------------
	%listes de contenus
	%--------------------------------------
	
	{\hypersetup{linkcolor=black}\tableofcontents*} %table des matières en noir
	\newpage
	{\hypersetup{linkcolor=black}\listoftables*} %liste des tableaux en noir
	\newpage
	{\hypersetup{linkcolor=black}\listoffigures*} %liste des figures en noir
	{\hypersetup{linkcolor=black}\tcblistof[\chapter*]{frm}{Liste des formules}} %liste des équations en noir
	{\hypersetup{linkcolor=black}\tcblistof[\chapter*]{dfn}{Liste des définitions}} %liste des définitions en noir
	{\hypersetup{linkcolor=black}\tcblistof[\chapter*]{xmpl}{Liste des exemples}} %liste des définitions en noir

	\media{\thetypemedia}{\openright}{} %début de chapitre à "droite" mais comme demarrage de la numérotation inversé avec la page de titre, ça décale l'ouverture des chapitre à gauche

	%--------------------------------------
	%chapitre d'introduction
	%--------------------------------------

	\input{chap_preface}
		
%--------------------------------------
%corps de texte, annexes
%--------------------------------------

\mainmatter %corps du document (chapitre, annexe)

\Frametrue %défini la booléenne Frame comme vrai -> marqueurs de chapitre

	%--------------------------------------
	%inclusion des chapitres
	%--------------------------------------

\input{chap_premier_chapitre} %instruction pour appeler la première sous-programmation

	%--------------------------------------
	%style des annexes
	%--------------------------------------

	\Framefalse %défini la booléenne Frame comme false -> pas de marqueurs de chapitre
	\appendix %appel des annexes
	\appendixpage

	%--------------------------------------
	%inclusion des chapitres
	%--------------------------------------

	\input{ann_premiere_annexe}
	
%--------------------------------------
%conclusion, bibliographie
%--------------------------------------

\backmatter %fin du document (conclusion, bibliographie)

	%--------------------------------------
	%inclusion des chapitres
	%--------------------------------------

	\input{chap_conclusion}

	%--------------------------------------
	%bibliographie
	%--------------------------------------

	\nocite{AuteurAnnee, Organisme:Numeronorme-Annee, Site:abreviation} %instruction pour introduire les clés d'appel définissant des références bibliographiques avec leurs métadonnées dument renseigné dans une programme spécifique
	
	\printbibliography %ajout des références bibliographiques en fin de document
		
\end{document}
```

# Décomposition du code

Pour plus de clarté, le code est subdivisé en plusieurs parties, elles-même composées de plusieurs sous-parties.
 
## Appel de la classe de document et de ses options 
Partie du préambule dans laquelle seront paramètrés : 
	- classe du document : en l'occurence la classe (`memoir`)[http://www.ctan.org/tex-archive/macros/latex/contrib/memoir/memman.pdf], sélectionnée car il s'agit de la classe la plus adaptée au format de document en terme de divisions, de disposition, d'agencement ou encore du paramètrage de la mise en page (nous n'allions par utiliser la classe `letter` pour rédiger un document de 80 pages).
	- package : il ne subsiste dans ce document que le package `ACODTF` qui contiendra toutes les autres packages utilisés lors de la rédaction des documents. La bonne pratique voudrait que l'on appelle que les packages utilisés pour alléger la compilation du code mais cela impliquerai une liste de package longue comme le bras pour la rédaction de documents "complexes". Je vous invite à aller consulter le fichier [AOCDTF.STY](https://github.com/aocdtf-mta/AOCDTF-package/blob/main/AOCDTF.sty) pour y constater la liste de packages invoqués pour faire face au plus grand nombre de cas de figure.
	- bibliographie : sont appelés dans cette partie les différents fichiers `.bib` classés par _matière_ (physique, gestion...) enseignée dans la formation. Ces fichiers de code sont appelés dans le document sitôt que le cours fait appel à une référence enregistrée contenu dans le fichier se référant à la matière. 
Par exemple, un ouvrage de référence sur la résistance des matériaux sera référencé dans le fichier de code `physique.bib` et sera appelé dans le fichier `master.tex` du *cours* de résistance des matériaux - de la *matière* de physique via l'instruction : 

``` bash
\addbibresource{../../bibliographies/physique.bib}
```
Petite astuce : 
Pour retrouver (ou vérifier) le chemin d'accès d'un fichier `.bib` sous forme d'instruction, il existe deux solutions :
	- soit vous vous aidez du fichier de code `/AOCDTF-template/bibliographies/INDICATEUR_ARBORESCENCE.tex` que est appelé dans le code avec `LaTeX > \includegraphics{file}`. Cela produira une ligne contenant le chemin d'accès pour le fichier `.tex` susmentionné qui sera identique au chemin d'accès vers le fichier `.bib`, qu'il suffira de `copier/coller` dans l'instruction, en remplaçant bien le fichier `INDICATEUR_ARBORESCENCE.tex` par le fichier souhaité en `.bib`.

	- soit vous cliquez sur l'intitulé du code `physique.bib` apparaissant sur l'espace de navigation et cela ouvre effectivement le code choisi. Dans le cas contraire, cette action n'aboutit à rien (et cela prévaut pour toutes les programmations et sous-programmations présentes dans cet espace de navigation

![](https://github.com/aocdtf-mta/AOCDTF-template/blob/main/fichiers_github/texmaker_structure.png)

## Données du document

Dans cette partie sont à renseigner les différents données nécessaire à l'identification d'un cours.

### True/false

Comme l'indique le commentaire de l'instruction `\formationtrue`, si celle-ci est laissée en l'état, la formation indiquée dans l'instruction `\formation{Formation}` quelques lignes plus loin apparait sur la page de titre et de couverture. Si on remplace cette instruction par `\formationfalse`, l'instruction n'apparait plus dans la page de titre et de couverture.

Les instructions type '\xxxtrue' et '\xxxfalse' sont des macro-commandes booléennes supprimant généralement l'intitulé apparaissant dans l'instruction dans le document final et elles apparaitront tout au long du document.

### Corps de métier

Chaque corps de métier aura transmis son blason "transparent", ainsi que son sigle, listés comme suit (à mettre à jour) : 

| Corps de métier  				| Sigle 		| Blason 	|
| ------------- 				| ------------- 	| ------------- |
| Technologies Associées  			| MTA  			| <img src="https://github.com/aocdtf-mta/AOCDTF-package/blob/main/fichiers_multimedias/blason_MTA.png" width="75"/>	|
| Serruriers Métalliers Du Devoir 		| SMDD  		| <img src="https://github.com/aocdtf-mta/AOCDTF-package/blob/main/fichiers_multimedias/blason_SMDD.png" width="75"/>	|
| aucun 					|  nul			| <img src="https://github.com/aocdtf-mta/AOCDTF-package/blob/main/fichiers_multimedias/blason_nul.png" width="75"/>	|
| à choisir 					|  choix		| <img src="https://github.com/aocdtf-mta/AOCDTF-package/blob/main/fichiers_multimedias/blason_choix.png" width="75"/>	|

Il s'agira d'indiquer dans les instructions correspondantes `\siglemetier{}` et `\siglemetierauteura/b/c/d{}` le sigle du corps de métier choisi dans le tableau ci-dessus. Cela appellera l'affichage du blason du corps de métier correspondant.

### Auteur(s) du document

L'instruction `\nombreauteur{}` permet de renseigner le nombre d'auteurs sur le document rédigé (auteur/co-auteur/correcteur). Il s'agit ensuite d'indiquer le nom et prénom des auteurs dans les crochets indiqués, ainsi que le sigle de son métier si il est affilié à un corps de métier. S'il n'en est affilié à aucun de référencé dans le tableau ci-dessus, contacter l'équipe pour y rajouter un blason ou indiquer `\siglemetierauteura/b/c/d{nul}`
