La rédaction d'un cours s'effectue sur une architecture dite _master/slave_. Pour aérer le code initial d'un document conséquent, il convient de le _subdiviser_ en _sous-programmations_ (voir ce [chapitre](https://github.com/aocdtf-mta/AOCDTF-template/wiki/Paramètres,-trucs-et-astuces-sur-Texmaker)), elles-mêmes pouvant être divisées en "sous-sous-programmations" et ainsi de suite. 

![](https://github.com/aocdtf-mta/AOCDTF-template/blob/main/fichiers_github/texmaker_master.png)

Ces sous-programmations seront principalement les chapitres, mais aussi des tableaux complexes, des animations... tous les codes trop longs pour être intégrés directement dans le corps de texte. En procédant ainsi, la navigation dans le code est d'autant plus facilitée qu'il ne faut ouvrir que le code `master.tex` pour avoir accès à tous les codes imbriqués dedans dans Texmaker.

Le code de `master.tex` ne contient finalement que les informations spécifiques au cours (matière, cours, formation, auteur...), le type de document (_screen_ ou _paper_) et les appels des sous-programmations dans lesquelles seront codé le contenu. Pour désactiver telle ou telle ligne de code, il faut mettre le code en commentaire à l'aide du symbole `%` : 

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

\makeindex %création d'index classique
\makeindex[name=theme_X,title=Index des noms du thème X] %création d'index sur une thématique particulière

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
	
	\printindex
	\printindex[theme_X]

	\nocite{AuteurAnnee, Organisme:Numeronorme-Annee, Site:abreviation} %instruction pour introduire les clés d'appel définissant des références bibliographiques avec leurs métadonnées dument renseigné dans une programme spécifique
	
	\printbibliography %ajout des références bibliographiques en fin de document
		
\end{document}
```
