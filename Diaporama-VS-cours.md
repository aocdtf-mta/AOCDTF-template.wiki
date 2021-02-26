# Généralités

Pour les besoins pédagogiques, il est pertinent de pouvoir uniformiser des documents type manuels théoriques complets ainsi que des diaporamas de présentations type Powerpoint. L'usage de LaTeX pour des présentation est un peu moins répandu mais tout aussi intéressant dans cette optique-là.

Dans la pratique, les documents répondent aux mêmes exigences d'uniformité et de normalisations mais leurs usages sont complémentaires. 
- cours théorique : support théorique complet balayant l'entièreté théorique du cours qu'il contient, séparé en un chapitres pour l'essentiel et annexes pour d'éventuelles précisions.
- diaporama : support d'enseignement projeté servant à aider le formateur lors de cours plutôt théoriques. Sa trame normalisée ne permet que d'inscrire un nombre limité de mots-clés sur chaque _diapositive_ , mais contenir aussi une voire deux images, des schémas ou encore des vidéos.

## Cours

Un document PDF de _cours_ est un document destiné à la lecture d'informations. Il doit compter un nombre variable de pages format A4 (d'une dizaine à une petite centaine tout compris) selon le sujet. Sa structure est claire et la navigation dans le document aisée, à l'aide de différents outils de référencement (liste de définitions, de tableaux, table des matières avec liens, index...).

Son objectif est de balayer tout le contenu théorique qu'on souhaite diffuser du cours dans ses chapitres et de donner des précisions techniques supplémentaires en annexes. Son contenu sera agrémenté de schémas, graphiques, figures, tableaux... dont l'unité graphique sera respectée à travers toutes les publications grâce au package AOCDTF et aux différents exemples de programmations-type détaillés dans le chapitre XY.

<img src="https://github.com/aocdtf-mta/AOCDTF-template/blob/main/fichiers_github/exemple_cours_1.png
" width="400"/><img src="https://github.com/aocdtf-mta/AOCDTF-template/blob/main/fichiers_github/exemple_cours_2.png
" width="400"/>

Il peut être décliné en deux version selon que l'on complète l'instruction `\typemedia{}` avec `screen` ou `paper`. Comme expliqué dans ce [chapitre](https://github.com/aocdtf-mta/AOCDTF-template/wiki/Décomposition-du-code-master.tex), le _cours_ peut être compilé à des fins d'impression papier ou d'usage sur plateformes multimédia.

**Son moteur de compilation est `PDFLaTeX` pour une compilation simple ou `Compilation rapide` correctement paramétrée pour une compilation complète avec extraction de la bibliographie.**

<img src="https://github.com/aocdtf-mta/AOCDTF-package/blob/main/fichiers_github/set2.png" width="600"/>

## Diaporama

Un document PDF de _diaporama de cours_ est un document destiné à la projection de _diapositives_ (format de 128mmX96mm) concernant le sujet de cours correspondants durant les temps d'enseignement. Il doit être rédigé dans un esprit de synthèse et comporter une _diapositive_ pour environ deux minutes de présentation.
Sa structure est donc synthétique et chronologique selon le déroulement du cours, avec une petite table des matière permettant d'avoir une vue d'ensemble de la présentation. Une _diapositive_ peut contenir plusieurs _slides_ permettant l'ajout d'éléments dans la même diapositive au fur et à mesure de sa présentation (voir exemple ci-dessous). 

Tout comme les cours théoriques, les diaporamas peuvent être agrémentés de schémas, graphiques, figures, tableaux... dont l'unité graphique sera également respectée à travers toutes les publications grâce au package AOCDTF-diaporama et aux différents exemples de programmations-type détaillés dans le chapitre XY. Toutefois, ces éléments devront voir leur dimensions adaptées pour la projection sur un écran.

<img src="https://github.com/aocdtf-mta/AOCDTF-template/blob/main/fichiers_github/exemple_diaporama_1.png" width="300"/><img src="https://github.com/aocdtf-mta/AOCDTF-template/blob/main/fichiers_github/exemple_diaporama_2.png" width="300"/><img src="https://github.com/aocdtf-mta/AOCDTF-template/blob/main/fichiers_github/exemple_diaporama_3.png" width="300"/>

Pour cela, je renvoie vers deux tutoriel pouvant aiguiller sur la rédaction et la présentation d'un diaporama : 
- [Réalisez un diaporama pour accompagner votre présentation](https://openclassrooms.com/fr/courses/5870121-realisez-un-diaporama-pour-accompagner-votre-presentation)
- [Améliorez l'impact de vos présentations](https://openclassrooms.com/fr/courses/3013891-ameliorez-limpact-de-vos-presentations)

S'agissant de supports de cours et non de supports de communication en entreprise, il conviendra de s'inspirer de ces tutoriels tout en les adaptant à l'usage axé pédagogie.
En pratique, un diaporama rédigé sur LaTeX ne permet pas autant de créativité qu'avec Powerpoint mais il garde l'avantage d'une cohérence graphique sur l'ensemble des diaporamas produits ainsi qu'une sobriété bienvenue. Son format de diffusion est le PDF, qui s'il est lu avec le bon [lecteur](https://get.adobe.com/fr/reader/), peut contenir des données multimédias pouvant grandement améliorer la qualité de la présentation tout en conservant la facilité d'usage et de diffusion inhérente au format PDF.

**Son moteur de compilation est `LuaLaTeX`, ne pas oublier de le modifier sous peine d'erreur.**
