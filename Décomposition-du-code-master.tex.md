Pour plus de clarté, le code est subdivisé en plusieurs parties, elles-même composées de plusieurs sous-parties.
 
# Appel de la classe de document et de ses options 

Partie du préambule dans laquelle seront paramètrés : 
- classe du document : en l'occurence la classe (`memoir`)[http://www.ctan.org/tex-archive/macros/latex/contrib/memoir/memman.pdf], sélectionnée car il s'agit de la classe la plus adaptée au format de document en terme de divisions, de disposition, d'agencement ou encore du paramètrage de la mise en page (nous n'allions par utiliser la classe `letter` pour rédiger un document de 80 pages).
- package : il ne subsiste dans ce document que le package `ACODTF` qui contiendra toutes les autres packages utilisés lors de la rédaction des documents. La bonne pratique voudrait que l'on appelle que les packages utilisés pour alléger la compilation du code mais cela impliquerai une liste de package longue comme le bras pour la rédaction de documents "complexes". Je vous invite à aller consulter le fichier [AOCDTF.STY](https://github.com/aocdtf-mta/AOCDTF-package/blob/main/AOCDTF.sty) pour y constater la liste de packages invoqués pour faire face au plus grand nombre de cas de figure.
- bibliographie : sont appelés dans cette partie les différents fichiers `.bib` classés par _matière_ (physique, gestion...) enseignée dans la formation. Ces fichiers de code sont appelés dans le document sitôt que le cours fait appel à une référence enregistrée contenu dans le fichier se référant à la matière. 
Par exemple, un ouvrage de référence sur la résistance des matériaux sera référencé dans le fichier de code `physique.bib` et sera appelé dans le fichier `master.tex` du *cours* de résistance des matériaux - de la *matière* de physique via l'instruction : 

``` bash
\addbibresource{../../bibliographies/physique.bib}
```

Petite astuce : 
Pour retrouver (ou vérifier) le chemin d'accès d'un fichier `.bib` sous forme d'instruction, il existe deux solutions :
- soit vous vous aidez du fichier de code `/AOCDTF-template/bibliographies/INDICATEUR_ARBORESCENCE.tex` que est appelé dans le code avec `LaTeX > \includegraphics{file}`. Cela produira une instruction avec un bloc contenant le chemin d'accès pour le fichier `.tex` susmentionné qui sera identique au chemin d'accès vers le fichier `.bib`, qu'il suffira de `copier/coller` dans l'instruction, en remplaçant bien le fichier `INDICATEUR_ARBORESCENCE.tex` par le fichier souhaité en `.bib`.

- soit vous cliquez sur l'intitulé du code `physique.bib` apparaissant sur l'espace de navigation et cela ouvre effectivement le code choisi. Dans le cas contraire, cette action n'aboutit à rien (et cela prévaut pour toutes les programmations et sous-programmations présentes dans cet espace de navigation

![](https://github.com/aocdtf-mta/AOCDTF-template/blob/main/fichiers_github/texmaker_structure.png)

# Données du document

Dans cette partie sont à renseigner les différents données nécessaire à l'identification d'un cours.

## True/false

Comme l'indique le commentaire de l'instruction `\formationtrue`, si celle-ci est laissée en l'état, la formation indiquée dans l'instruction `\formation{Formation}` quelques lignes plus loin apparait sur la page de titre et de couverture. Si on remplace cette instruction par `\formationfalse`, l'instruction n'apparait plus dans la page de titre et de couverture.

Les instructions type '\xxxtrue' et '\xxxfalse' sont des macro-commandes booléennes supprimant généralement l'intitulé apparaissant dans l'instruction dans le document final et elles apparaitront tout au long du document.

## Corps de métier

Chaque corps de métier aura transmis son blason "transparent", ainsi que son sigle, listés comme suit (à mettre à jour) : 

| Corps de métier  				| Sigle 		| Blason 	|
| ------------- 				| ------------- 	| ------------- |
| Technologies Associées  			| MTA  			| <img src="https://github.com/aocdtf-mta/AOCDTF-package/blob/main/fichiers_multimedias/blason_MTA.png" width="75"/>	|
| Serruriers Métalliers Du Devoir 		| SMDD  		| <img src="https://github.com/aocdtf-mta/AOCDTF-package/blob/main/fichiers_multimedias/blason_SMDD.png" width="75"/>	|
| aucun 					|  nul			| <img src="https://github.com/aocdtf-mta/AOCDTF-package/blob/main/fichiers_multimedias/blason_nul.png" width="75"/>	|
| à choisir 					|  choix		| <img src="https://github.com/aocdtf-mta/AOCDTF-package/blob/main/fichiers_multimedias/blason_choix.png" width="75"/>	|

Il s'agira d'indiquer dans les instructions correspondantes `\siglemetier{}` et `\siglemetierauteura/b/c/d{}` le sigle du corps de métier choisi dans le tableau ci-dessus. Cela appellera l'affichage du blason du corps de métier correspondant.

## Auteur(s) du document

L'instruction `\nombreauteur{}` permet de renseigner le nombre d'auteurs sur le document rédigé (auteur/co-auteur/correcteur) allant de 0 à 4. Il s'agit ensuite d'indiquer le nom et prénom des auteurs dans les blocs indiqués, ainsi que le sigle de son métier si il est affilié à un corps de métier. S'il n'en est affilié à aucun de référencé dans le tableau ci-dessus, contacter l'équipe pour y rajouter un blason ou, y indiquer le bloc `{nul}` à la place de `{choix}`

## Type de média et découpage chapitre

L'instruction `\typemedia{}` permet de déterminer si le document compilé est destiné à un usage multimédia, bloc `{screen}`, ou à des fins d'impression, bloc `{paper}`. Cette instruction réorganise le document au niveau de la disposition des page. Aussi, durant la rédaction pourront être insérés des éléments graphiques ou multimédias avec des versions statique/animé et image/vidéo selon la déclinaison du document déterminé par cette instruction.

L'instruction `\decoupagechapitre{}` a une incidence sur les marqueurs de chapitre apparaissant sur les côtés des chapitres du corps de document. Cette commande donne l'espace en centimètres entre les différents marqueurs de chapitre, à réajuster selon le nombre de chapitre.