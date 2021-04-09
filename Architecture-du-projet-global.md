La rédaction de supports pédagogiques nécessite une structure logicielle : 
- claire pour que toute l'équipe s'y retrouve
- supervisée par deux ou trois programmeurs à l'écoute dans une approche d'amélioration continue
- segmentée pour que les mises à jours puissent s'effectuer de la manière la plus fluide possible, grâce au versionnage Git.

Cette structure logicielle sera pilotée par une équipe de programmeurs issues normalement principalement du Corps des métiers des Technologies Associées. Cela rentrera dans le cadre de la formation des itinérants, qui doivent aborder les tenants et aboutissants de la programmation, et cela permettra également à ce Corps de métier de se mettre au service de l'AOCDTF.

Pour aboutir à bien à cette mission, il est nécessaire d'articuler le projet sur deux dépôts Github initiaux : 
- [AOCDTF-package](https://github.com/aocdtf-mta/AOCDTF-package) : dépôt qui contient le code la charte graphique voulue par l'AOCDTF et l'appel de toutes les extensions utilisées. Son emplacement spécifique (consulter cette [page](https://fr.wikibooks.org/wiki/LaTeX/Installer_LaTeX), section _Installer des extensions supplémentaires_) permettra aux plus expérimentés de mettre à jour la charte graphique **après consultation** de tous les supports de formations en un minimum d'instructions. Ce dépôt verra probablement ses mises à jours s'espacer dans le temps au fur et à mesure.

Le contenu du code de ce package doit couvrir un maximum de paramètres communs à tous les documents pour faciliter la mise à jour de tous les documents rédigés en un seul jeu d'instruction. 

- [AOCDTF-template](https://github.com/aocdtf-mta/AOCDTF-template) : dépôt qui contient l'arborescence type de tout le contenu pédagogique **d'une** formation ainsi que le recueil d'un _maximum_ de code spécifique (schémas, tableaux, nouvelles macro-commandes..). Celui-ci est décrypté dans ce [chapitre](https://github.com/aocdtf-mta/AOCDTF-template/wiki/Architecture-du-template).

Contrairement au dépôt AOCDTF-package, le template doit contenir le minimum de paramètres communs à tous les documents car toutes les structures de document seront rédigées à partir d'un `copié/collé` depuis ce template. En cas de mise à jours du template (tout du moins du code `master.tex`), il sera nécessaire de mettre à jour **chaque** support pédagogique rédigé. Il s'agit donc de rationaliser au maximum le contenu de ce dépôt et de le mettre à jours le moins souvent possible.
