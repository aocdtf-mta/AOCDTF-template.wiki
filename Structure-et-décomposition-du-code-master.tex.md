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

\usepackage{AOCDTF_diaporamatitre}

%--------------------------------------
%corps du document
%--------------------------------------

\begin{document}

\maketitle

\include{sec_premiere_section}

\end{document}
```

# Structure

## Préambule

# Préambule 

Partie du document dans laquelle seront paramètrés : 
- classe du document : en l'occurence la classe [`Beamer`](http://tug.ctan.org/macros/latex/contrib/beamer/doc/beameruserguide.pdf), sélectionnée pour rédiger des documents au format diaporama.
- package : il ne subsiste dans ce document que le package `ACODTF` qui contiendra toutes les autres packages utilisés lors de la rédaction des documents. La bonne pratique voudrait que l'on appelle que les packages utilisés pour alléger la compilation du code mais cela impliquerai une liste de package longue comme le bras pour la rédaction de documents "complexes". Je vous invite à aller consulter le fichier [AOCDTF.STY](https://github.com/aocdtf-mta/AOCDTF-package/blob/main/AOCDTF.sty) pour y constater la liste de packages invoqués pour faire face au plus grand nombre de cas de figure.


L'instruction `\PassOptionsToPackage{french}{translator}` permet de traduire les différents titres de section... 


