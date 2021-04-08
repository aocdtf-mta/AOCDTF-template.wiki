# Structure

## Généralités

Pour la rédaction d'un diaporama, on procède de la manière que pour la rédaction d'un cours avec le code `MWE.tex (pour MinimalWorkEnvironnement). Il sert de base pour les sous-programmations (voir sous-sous-programmations) à injecter ensuite dans les programmations "parentes". Ce code contient le minimum d'instructions nécessaires pour compiler sans erreur un élément de document à l'aide du package ACODTF.

```bash
%utiliser les environnement \begin{comment} \end{comment} pour mettre en commentaire le préambule une fois la programmation appelée dans le document maître (!ne pas oublier de mettre en commentaire \end{document}!)

%\begin{comment}

%--------------------------------------
%appel de la classe de document et de ses options
%--------------------------------------
\PassOptionsToPackage{french}{translator}

\documentclass[10pt]{beamer}

\usepackage{AOCDTF_diaporama}

%lien d'édition des figures Tikz sur le site mathcha.io (rajouter le lien d'une modification effectuée sur la figure tikz avec le nom du modificateur car il n'y a qu'un lien par compte)

%lien éditeur Prénom Nom : 

%--------------------------------------
%corps du document
%--------------------------------------

\begin{document}

%\end{comment}


\end{document}
```

# Usage

Ce petit code permet d'aérer la structure d'un document ainsi que de faciliter la navigation dans l'ensemble de son code. Il permet de coder les éléments du document occupant un nombre conséquent de lignes (typiquement les figures codées) depuis un code `copier/coller` de ce code `MWE.tex` via la commande Texmaker `Fichier > Nouveau en copiant à partir d'un document existant`.

Une fois cette sous-programmation codée et vérifiée, comme indiqué dans la première ligne de commentaire, il faut utiliser l'environnement `comment` pour mettre en commentaire les blocs du code pouvant causer un conflit lors de l'injection de ce code dans une programmation parente : 
- avant `\documentclass{}` jusqu'à après `begin{document}`
- mettre en commentaire `\end{document}`

Suite à cette manipulation du code, on injecte ce bloc de code vierge de tout préambule dans sa programmation parente à l'aide de l'instruction `\input{file}`. Elle est facilement exécutée depuis Texmaker `LaTeX > \input{file}`, qui permettra de retrouver le fichier de code dans un navigateur de fichier. Cette instruction est à utiliser lors de l'inclusion de figure, schéma, tableau... en tant que sous-programmations en insérant le code "fille" comme s'il s'agissait de lignes écrites dans la programmation parente à l'endroit du document ou l'instruction est appelée.

## Erreur fréquente

L'oubli de mettre en commentaire le petit préambule produira une erreur lors de l'insertion de la sous-programmation dans son code "parent" car il y aura doublon d'instruction devant être unique par document (il ne peut pas y avoir deux classe de document appelée). L'oubli de mettre en commentaire l'instruction `\end{document}` ne produira pas d'erreur mais arrêtera la compilation du document à cette instruction, négligeant tout le code qui suivra, ce qui tronquera le document sortant.

## Lien Tikz

```bash
%lien d'édition des figures Tikz sur le site mathcha.io (rajouter le lien d'une modification effectuée sur la figure tikz avec le nom du modificateur car il n'y a qu'un lien par compte)

%lien mathcha Nom Prénom : 
```

Ces commentaires sont destinés à des sous-programmations de figures dessinées sur le site [mathcha.io](https://www.mathcha.io). Il s'agit d'un site de dessin à la main contenant une option de traduction du dessin en code TeX (lisible à l'aide du système graphique Tikz). Pour modifier le dessin original, il conviendra de créer un lien de partage du dessin et de le mentionner en commentaire avec le nom et prénom de l'auteur. 