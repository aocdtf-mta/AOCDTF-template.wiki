# Généralités

Pour les besoins pédagogiques, il est pertinent de pouvoir uniformiser des contenus théoriques complets ainsi que des diaporamas de présentations type Powerpoint. L'usage de LaTeX pour des présentation est un peu moins répandu mais tout aussi intéressant dans cet usage-là.

Dans la pratique, les documents répondent aux mêmes exigences d'uniformité et de normalisations mais leurs usages sont complémentaires. 
- cours théorique : support théorique complet balayant l'entièreté théorique du cours qu'il contient, séparé en un chapitres pour l'essentiel et annexes pour les précisions. Il pourra être 
- diaporama : support d'enseignement projeté servant à aider le formateur lors de cours plutôt théoriques. Sa trame normalisée ne permet que d'inscrire sur chaque _diapositive_ un nombre limité de mots-clés, mais aussi une voir deux images, des schémas ou encore des vidéos.

## Cours

Un document PDF de _cours_ est un document qui doit compter un nombre variable de pages (d'une dizaine à une petite centaine tout compris) selon le sujet. Son objectif est de balayer tout le contenu théorique qu'on souhaite diffuser du cours dans ses chapitres et de donner des précisions techniques supplémentaires en annexes. Son contenu sera agrémenté de schémas, graphiques, figures, tableaux... dont l'unité graphique sera respectée à travers toutes les publications grâce au package AOCDTF et aux différents exemples de programmations-type détaillés dans le chapitre XY.

Il peut être décliné en deux version selon que l'on complète l'instruction `\typemedia{}` avec `screen` ou `paper`. Comme expliqué dans ce [chapitre](https://github.com/aocdtf-mta/AOCDTF-template/wiki/Décomposition-du-code-master.tex), le _cours_ peut être compilé à des fins d'impression papier ou d'usage sur plateformes multimédia.

*Son moteur de compilation est `PDFLaTeX` pour une compilation simple ou `Compilation rapide` correctement paramétré pour une compilation complète avec extraction de la bibliographie.

<img src="https://github.com/aocdtf-mta/AOCDTF-package/blob/main/fichiers_github/set2.png" width="400"/>

