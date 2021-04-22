# Structure globale 

Le langage de programation LaTeX permet de séparer le format de rédaction (`.tex` et `.bib`) du format de diffusion et d'impression (principalement du `.pdf`) d'un document. Il va donc s'agir de rédiger un _code source_ dans une _interface de programmation intégrée_ (abrégée en IDE pour Integrated Development Environment), qui sera ensuite _compilé_ en un format de sortie voulu (principalement en PDF, mais cela peut également être du HTML ou encore du XML) grâce à un _moteur de compilation_.

Basiquement, pour produire un document, le code va s'articuler autour de deux parties :
- un **préambule** contenant les instructions de mise en page globale du document (classe de document, langue, en-tête, macro-commandes, packages...)
- un **environnement** de rédaction du document contenant le contenu de texte mis en page selon des instructions l'encadrant.

Le code très basique suivant : 
``` bash
%--------------------------------------
%préambule
%-------------------------------------- 
\documentclass{article} %classe de document
\usepackage[french]{babel} %package pour la rédaction en français
%--------------------------------------
%corps du document
%-------------------------------------- 
\begin{document} %environnement de rédaction
Bonjour, j'édite en \LaTeX{}!
\end{document}
```

Donnera : 

![](https://github.com/aocdtf-mta/AOCDTF-template/blob/main/fichiers_github/exemple_bonjour.png)

On remarque le préambule contenant : 
- la classe de document `article`, structurant le fichier pour un document de quelques pages (typiquement une publication scientifique)
- le package `{babel}` paramétré en `[french]` pour prendre en compte la langue française et ces spécificités typographiques

Et ensuite vient l'environnement de rédaction qui commence par `begin{document}`, dans lequel est rédigé *tout* le contenu du document et qui se termine par `\end{document}`. Tout ce qui sera codé après cette instruction ne sera pas pris en compte lors de la compilation du code.

On remarquera également que ni la police, ni l'espacement des mots, ni la taille... n'ont été paramétrés. Dans des documents plus volumineux, c'est tout l'agencement du texte qui sera déterminé par les instructions en TeX, le programmeur ne doit plus avoir d'incidence ce cette partie-là de la rédaction.

Au niveau de la nomenclature : 
- instruction : appelé aussi _balise_, indiquée toujours après le symbole `\` et généralement clôturée par les symboles {} (contenant un bloc ou nom)
- bloc : élément sur lequel agit généralement l'instruction, généralement indiqué entre les symboles { }, nommé aussi _argument_
- paramètre : élément de paramétrage agissant sur une instruction { }, il est généralement optionnel quand il indiqué entre les symbole [] souvent entre l'instruction et le bloc, nommé aussi _variable_
- environnement : instruction plus conséquente définissant un espace défini du corps de document (image, tableau, définition...), commençant toujours par `begin{}` et terminant toujours pas `\end{}`
- commentaire : partie d'une ligne de code après le symbole `%` qui n'aura pas d'incidence sur le code

Cet exemple de code une fois sauvegardé dans l'éditeur de code Texmaker produira un fichier au format `.tex`. Il s'agit du _code source_ dont le format est d'application depuis les années 80. Il convient de le conserver une fois le PDF publié car c'est dans ce fichier que pourront être codées les mises à jour du document.

Pour des informations exhaustives sur la structure et les instructions, consulter le [wikilivre sur LaTeX](https://fr.wikibooks.org/wiki/LaTeX/Premier_exemple).

# Package

## Généralités

Le _package_ est un ensemble de macro-commandes, appelé également _extension_ permettant d'exécuter des instructions plus complexes (tableaux, conditionnelles, mise en page spécifique, jeux de symboles, insertion de fichiers multimédias...). Ils sont appelés dans le préambule et les packages officiels sont regroupés dans la base de données Comprehensive TeX Archive Network [CTAN](https://www.ctan.org). La distribution TeXlive télécharge toute la base de données de packages de CTAN en local pour ne plus avoir à télécharger si le programmeur en appelle une en particulier.

## Package AOCDTF

Pour faciliter la lecture des documents produits pour l'AOCDTF, le dépôt [AOCDTF-package](https://github.com/aocdtf-mta/AOCDTF-package) a été édité, il contient deux packages propriétaires, [AOCDTF](https://github.com/aocdtf-mta/AOCDTF-package/blob/main/AOCDTF.sty) et [AOCDTF-diaporama](https://github.com/aocdtf-mta/AOCDTF-package/blob/main/AOCDTF_diaporama.sty), incluant tous les autres packages nécessaires comprenant les instructions de mise en page, de nouvelles macro-commandes et autres joyeusetés. Tout cela donnera aux publications rédigées avec ces packages une mise en forme personnalisée tout en restant dans le cadre des normes typographiques en vigueur.

Le fait d'utiliser un package propriétaire sur un dépôt Github dédié permet également de faire une passerelle entre stockage local et en ligne pour tenir à jour toutes les publications rédigées avec ce package. Une simple modification **validée après consultation** du dépôt [AOCDTF-package](https://github.com/aocdtf-mta/AOCDTF-package) combinée à extraction Git (instruction `pull`) en local suivi d'une re-compilation des fichiers `.tex` mettra à jour tous les documents.

Ces packages contiennent donc le préambule commun à _toutes_ les publications pour l'AOCDTF, ainsi que des packages absents de la base de données CTAN.