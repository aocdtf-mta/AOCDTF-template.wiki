# Structure

Le code `master.tex` pour les diaporamas est relativement plus simple que le code `master.tex` pour les cours. 
Dans la pratique, il n'existe pas de chapitre dans un diaporama mais une suite de diapositives. Celles-ci peuvent s'apparenter à des pages pour les cours mais en étant autrement moins chargée en contenu. Leur code est donc beaucoup plus léger et tiendra en une dizaine de ligne de code.

```bash
%--------------------------------------
%appel de la classe de document et de ses options
%--------------------------------------
\PassOptionsToPackage{french}{translator}

\documentclass[10pt]{beamer}

\usepackage{AOCDTF_diaporama}

%--------------------------------------
%données du document
%--------------------------------------

\formationtrue %si \formationfalse alors l'intitulé de la formation n'apparait pas sur la page de titre

\corpsdemetier{Corps de métier}
\siglemetier{choix}
\nombreauteur{4}

\formation{Formation}
\matiere{Matière}
\cours{Cours}

\auteura{Nom}{Prénom}
\auteurb{Nom}{Prénom}
\auteurc{Nom}{Prénom}
\auteurd{Nom}{Prénom}

%--------------------------------------
%corps du document
%--------------------------------------

\begin{document}

\maketitle

\begin{frame}{Table des matières}
  \tableofcontents[hideallsubsections]
\end{frame}

\section{Une première section}

\end{document}
```

# Structure

## Préambule

# Préambule 

Partie du document dans laquelle seront paramètrés : 
- classe du document : en l'occurence la classe [`Beamer`](http://tug.ctan.org/macros/latex/contrib/beamer/doc/beameruserguide.pdf), sélectionnée pour rédiger des documents au format diaporama.
- package : il ne subsiste dans ce document que le package `ACODTF-diaporama` qui contiendra tous les autres packages utilisés lors de la rédaction des documents. La bonne pratique voudrait que l'on appelle que les packages utilisés pour alléger la compilation du code mais cela impliquerai une liste de package longue comme le bras pour la rédaction de documents "complexes". Je vous invite à aller consulter le fichier [AOCDTF-diaporama.STY](https://github.com/aocdtf-mta/AOCDTF-package/blob/main/AOCDTF-diaporama.sty) pour y constater la liste de packages invoqués pour faire face au plus grand nombre de cas de figure.

L'instruction `\PassOptionsToPackage{french}{translator}` permet de traduire les différents titres.

## Données du document 

Les données du document sont à renseigner de façon similaire aux [documents de cours](https://github.com/aocdtf-mta/AOCDTF-template/wiki/Décomposition-du-code-master.tex). Il subsiste un peu moins d'informations à renseigner du fait du format se voulant un peu plus sobre.

# Corps du document


Tout comme dans la rédaction d'un cours, le corps du document débute systématiquement par l'instruction `\begin{document}` et se clôture systématiquement par `\end{document}`. Il ne peut y avoir qu'une seule instruction `\begin{document}` par document sous peine d'erreur. S'il subsiste plusieurs instructions `\end{document}` dans le code, cela conduira l'arrêt de la compilation à la première instruction `\end{document}` appelée dans le code sans pour autant créer d'erreur.

Dans le cas d'un diaporama, il n'y a pas de segmentation du document telle qu'on peut la retrouver dans un document codé avec la classe `memoir`. Le diaporama est plus simplement structuré
 
- page de titre (`\maketitle`) : édition d'une page de titre selon la trame graphique voulue par l'AOCDTF contenant les données du document renseignées auparavant. Elle peut être désactivée par l'ajout d'un % en début de ligne

 Il subsiste deux lots d'instructions dans l'environnement de rédaction : 
- la page de titre (`\maketitle`) :  édition d'une page de titre selon la trame graphique voulue par l'AOCDTF contenant les données du document renseignées auparavant. Elle peut être désactivée par l'ajout d'un % en début de ligne
- 1ère diapositive sous forme d'une table des matière : 
```bash
\begin{frame}{Table des matières}
  \tableofcontents[hideallsubsections]
\end{frame}
```
Une diapositive débute par `\begin{frame}{Titre_diapositive}` et se clôture par `\end{frame}`. Dans l'environnement `{frame}` est donc codé la diapositive. Dans le cas de cette diapositive, on appelle la table des matières avec l'instruction '\tableofcontents[hideallsubsections]' avec les sous-sections cachées.

Un diaporama peut être divisé en section pour structurer la présentation avec l'instruction `\section{}`, c'est la division équivalente à une partie (`\part{}`) dans un document codé avec la classe `memoir`, c'est-à-dire que le nombre total de section doit pouvoir tenir sur la diapositive de table des matières (entre 6 et 7 selon la longueur du titre de section).

# Programmations type

Les différentes diapositives incluses dans le code `master.tex` contiennent l'ensemble (se voulant exhaustif) des codes spécifiques à certains éléments du document. Ces codes seront décryptés dans le chapitre XY de ce wiki.




