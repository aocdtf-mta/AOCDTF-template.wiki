# Généralités

Le code `master.tex` pour les diaporamas est relativement plus simple que le code `master.tex` pour les cours. Selon la longueur du document, le code `master.tex` pourra même contenir la totalité du contenu du diaporama, sans sous-programmation.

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