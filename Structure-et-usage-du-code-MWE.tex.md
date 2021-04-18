# Structure

## Généralités

Ce code s'intitule `MWE.tex` (pour MinimalWorkEnvironnement) et sert de base pour les sous-programmations (voir sous-sous-programmations) à injecter ensuite dans les programmations "parentes". Elle contient le minimum d'instructions nécessaires pour compiler sans erreur un élément de document à l'aide du package ACODTF.

```bash
\makeatletter %instruction conditionnelle pour automatiser la compilation selon que l'on compile le code master.tex ou des sous-programmations (énorme gain de temps et de confort)
\@ifundefined{ifmaster}
	{\expandafter\newif\csname ifmaster\endcsname
	\masterfalse}
  	{\mastertrue}
\makeatother

\ifmaster
\begin{comment}
\else
\fi

\documentclass[a4paper, 11pt, twoside, fleqn]{memoir}

\usepackage{AOCDTF}

\input{glossary_entry}
\input{acronym_entry}

\typemedia{paper} %choix screen ou paper pour les vidéos et schémas animés

\decoupagechapitre{1} %juste pour éviter les erreurs lors de la compilation des sous-programmations (passera en commentaire)
\marqueurchapitre

%lien d'édition des figures Tikz sur le site mathcha.io (rajouter le lien d'une modification effectuée sur la figure tikz avec le nom du modificateur car il n'y a qu'un lien par compte)

%lien mathcha Nom Prénom : 

%--------------------------------------
%corps du document
%--------------------------------------

\begin{document} %corps du document

\ifmaster
\end{comment}
\else
\fi

	%--------------------------------------
	%espace de rédaction du document
	%--------------------------------------
	
\ifmaster
\else
\end{document}
\fi
```

# Usage

Ce petit code permet d'aérer la structure d'un document ainsi que de faciliter la navigation dans l'ensemble de son code. Il permet de coder les éléments du document occupant un nombre conséquent de lignes (typiquement les figures codées) depuis un code `copier/coller` de ce code `MWE.tex` via la commande Texmaker `Fichier > Nouveau en copiant à partir d'un document existant`.

La compilation de cette sous-programmation, qu'elle soit seule ou incluse dans une programmation parente, est automatique. Le package AOCDTF contient les commandes nécessaire pour mettre en commentaire le préambule des sous-programmation (ainsi que l'instruction `\end{document}) une fois injectée dans sa programmation parente. Cela évite ainsi tout conflit comme par exemple la déclaration en doublon de classe ou de package.

Tout comme dans le code `master.tex`, l'instruction suivante permet de constater le résultat compilé selon l'usage du document :
```bash
\typemedia{paper} %choix screen ou paper pour les vidéos et schémas animés
``` 
 
Une fois le code de la sous-programmation rédigé et vérifié, on injecte ce bloc de code automatiquement vierge de tout préambule dans sa programmation parente à l'aide de deux instructions au fonctionnement similaire  : 
- `\include{file}` : instruction facilement exécutée depuis Texmaker `LaTeX > \include{file}`, qui permettra de retrouver le fichier de code dans un navigateur de fichier. L'instruction `\include{file}` est à utiliser lors de l'inclusion de chapitres en tant que sous-programmations en produisant un saut de page dans la programmation parente à l'endroit du document ou l'instruction est appelée.
- `\input{file}` : instruction facilement exécutée depuis Texmaker `LaTeX > \input{file}`, qui permettra de retrouver le fichier de code dans un navigateur de fichier. L'instruction `\input{file}` est à utiliser lors de l'inclusion de figure, schéma, tableau... en tant que sous-programmations en insérant le code "fille" comme s'il s'agissait de lignes écrites dans la programmation parente à l'endroit du document ou l'instruction est appelée.

## Glossaire

Le template couvre un maximum de cas de figure en terme de programmation type, dont l'usage d'un index et/ou d'un glossaire dans le document, ce qui sera à priori exceptionnel. Toutefois, les instructions `\input{glossary_entry}` et `\input{acronym_entry}` renvoient vers les fichiers de code `glossary_entry.tex` et `acronym_entry.tex`, dans lesquels peuvent être ajoutés par ordre alphabétique des entrées de glossaires et des acronymes. 
Dans le cas de figure du template, ces deux instructions servent à éviter les erreurs de programmations des sous-programmations.
Tout est détaillé dans ce [chapitre](). 

## Instruction inutilisées

Dans le préambule sont appelées deux instructions inutilisées, `\marqueurchapitre` et `\decoupagechapitre{1}`, qui ne sont là que pour éviter que le code ne produise d'erreur lors de la compilation servant à vérifier le résultat avant injection dans sa programmation parente.

## Lien Tikz

```bash
%lien d'édition des figures Tikz sur le site mathcha.io (rajouter le lien d'une modification effectuée sur la figure tikz avec le nom du modificateur car il n'y a qu'un lien par compte)

%lien mathcha Nom Prénom : 
```

Ces commentaires sont destinés à des sous-programmations de figures dessinées sur le site [mathcha.io](https://www.mathcha.io). Il s'agit d'un site de dessin à la main contenant une option de traduction du dessin en code TeX (lisible à l'aide du système graphique Tikz). Pour modifier le dessin original, il conviendra de créer un lien de partage du dessin et de le mentionner en commentaire avec le nom et prénom de l'auteur. 