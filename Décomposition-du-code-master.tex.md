Pour plus de clarté, le code est subdivisé en plusieurs parties, elles-même composées de plusieurs sous-parties.
 
# Préambule 

Partie du document dans laquelle seront paramétrés : 
- classe du document : en l'occurence la classe [`memoir`](http://www.ctan.org/tex-archive/macros/latex/contrib/memoir/memman.pdf), sélectionnée car il s'agit de la classe la plus adaptée au format de document en terme de divisions, de disposition, d'agencement ou encore du paramètrage de la mise en page (nous n'allions par utiliser la classe `letter` pour rédiger un document de 80 pages).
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

## Données du document

Dans cette partie sont à renseigner les différents données nécessaire à l'identification d'un cours.

### True/false

Comme l'indique le commentaire de l'instruction `\formationtrue`, si celle-ci est laissée en l'état, la formation indiquée dans l'instruction `\formation{Formation}` quelques lignes plus loin apparait sur la page de titre et de couverture. Si on remplace cette instruction par `\formationfalse`, l'instruction n'apparait plus dans la page de titre et de couverture.

Les instructions type '\xxxtrue' et '\xxxfalse' sont des macro-commandes booléennes supprimant généralement l'intitulé apparaissant dans l'instruction dans le document final et elles apparaitront tout au long du document.

### Corps de métier

Chaque corps de métier aura transmis son blason "transparent", ainsi que son sigle, listés comme suit (à mettre à jour) : 

| Corps de métier	| Sigle 	| Blason 	| Corps de métier	| Sigle 	| Blason 	|
| ------------- 	| ------------- | ------------- | ------------- 	| ------------- | ------------- |
| Technologies Associées  			| MTA  			| <img src="https://github.com/aocdtf-mta/AOCDTF-package/blob/main/fichiers_multimedias/blason_MTA.png" width="75"/>	| aucun 					|  nul			| <img src="https://github.com/aocdtf-mta/AOCDTF-package/blob/main/fichiers_multimedias/blason_nul.png" width="75"/>	|
| Serruriers Métalliers Du Devoir 		| SMDD  		| <img src="https://github.com/aocdtf-mta/AOCDTF-package/blob/main/fichiers_multimedias/blason_SMDD.png" width="75"/>	| à choisir 					|  choix		| <img src="https://github.com/aocdtf-mta/AOCDTF-package/blob/main/fichiers_multimedias/blason_choix.png" width="75"/>	|

Il s'agira d'indiquer dans les instructions correspondantes `\siglemetier{}` et `\siglemetierauteura/b/c/d{}` le sigle du corps de métier choisi dans le tableau ci-dessus. Cela appellera l'affichage du blason du corps de métier correspondant.

### Auteur(s) du document

L'instruction `\nombreauteur{}` permet de renseigner le nombre d'auteurs sur le document rédigé (auteur/co-auteur/correcteur) allant de 0 à 4. Il s'agit ensuite d'indiquer le nom et prénom des auteurs dans les blocs indiqués, ainsi que le sigle de son métier si il est affilié à un corps de métier. S'il n'en est affilié à aucun de référencé dans le tableau ci-dessus, contacter l'équipe pour y rajouter un blason ou, y indiquer le bloc `{nul}` à la place de `{choix}`

### Type de média et découpage chapitre

L'instruction `\typemedia{}` permet de déterminer si le document compilé est destiné à un usage multimédia, bloc `{screen}`, ou à des fins d'impression, bloc `{paper}`. Cette instruction réorganise le document au niveau de la disposition des pages. Aussi, durant la rédaction pourront être insérés des éléments graphiques ou multimédias avec des versions statique/animé et image/vidéo selon la déclinaison du document déterminé par cette instruction.

L'instruction `\decoupagechapitre{}` a une incidence sur les marqueurs de chapitre apparaissant sur les côtés des chapitres du corps de document. Cette commande donne l'espace en centimètres entre les différents marqueurs de chapitre, à réajuster selon le nombre de chapitre.

<img src="https://github.com/aocdtf-mta/AOCDTF-template/blob/main/fichiers_github/master_exemple_marqueur.png" width="600"/>

### Index

L'instruction `\makeindex` appelle un index classique et l'instruction générique `\makeindex[name=theme_X,title=Index des noms du appelle un index sur une thématique particulière au choix.

# Corps du document

Le corps du document débute systématiquement par l'instruction `\begin{document}` et se clôture systématiquement par `\end{document}`. Il ne peut y avoir qu'une seule instruction `\begin{document}` par document sous peine d'erreur. S'il subsiste plusieurs instructions `\end{document}` dans le code, cela conduira l'arrêt de la compilation à la première instruction `\end{document}` appelée dans le code sans pour autant créer d'erreur.

La classe `memoir` segmente le document en trois parties distinctes : 
- frontmatter : préambule du document (introduction, page de couverture...)
- mainmatter : corps du document (chapitre et annexe)
- backmatter : conclusion, bibliographie et index

## Frontmatter

Dans cette sous-partie se retrouvent les différents éléments du document ne faisant pas partie du corps de document. Elle contient le chapitre d'introduction non numéroté et sa pagination apparait en chiffres romains minuscules.

- pas de marqueur de chapitre (`\Framefalse`) : le frontmatter ne présente pas de signets (appelés à l'aide de l'instruction `\Frametrue`)
- page de couverture (`\pagecouverture`) : édition d'une page de couverture selon la trame graphique voulue par l'AOCDTF contenant les données du document renseignée auparavant. Elle peut être désactivée par l'ajout d'un `%` en début de ligne
- page titre (`\pagetitre`) : édition d'une page de titre selon la trame graphique voulue par l'AOCDTF contenant les données du document renseignées auparavant. Elle peut être désactivée par l'ajout d'un `%` en début de ligne
- marqueur chapitre (`\marqueurchapitre`) : édition de signets sur les bords du document dans son ensemble selon la trame graphique voulue par l'AOCDTF contenant les données du document renseignée auparavant. Ils peut être désactivés par l'ajout d'un `%` en début de ligne
- déclinaison de sortie (`\media`) : l'instruction `\typemedia` renseignée ci-dessus permet justement de modifier la disposition du document selon le format voulu (papier ou multimédia) avec l'instruction `\media`. Le format papier `{paper}` va produire un document PDF suivant une disposition double face avec début de chapitre sur la page de gauche imprimable en livre, tandis que le format écran `{screen}` produira un document PDF avec une disposition simple et début de chapitre sur n'importe quelle page.

```bash
\media{\thetypemedia}{}{
	\makeatletter
	\setboolean{@twoside}{false}
	\makeatother}
```
et 
```bash
	\media{\thetypemedia}{\openright}{}
```

- style de page (`\pagestyle{plain}`) : style de page avec en-tête et pied-de-page
- disposition des page (`\openany`) : nouveau chapitre sur les pages gauches ou droites

### Listes de contenus

Le _frontmatter_ présente également les différentes listes de contenus référencés dans le document (table des matières, liste de figures, d'équation...). Selon les besoins, chaque liste peut être désactivée par l'ajout d'un `%` en début de ligne.

### Chapitre d'introduction

L'inclusion d'un chapitre d'introduction s'effectue avec l'instruction `\include{}`. Cette instruction est à initier dans `LaTeX > \include{file}` et elle permet d'inclure du code venant d'une sous-programmation (ici un chapitre) qui sera repris en bloc tel quel à l'emplacement où cette instruction est appelée dans le code `master.tex`.
Le chapitre d'introduction, s'il est nécessaire, peut prendre le nom qui se prête le mieux au contexte du document (préface, avant-propos...) mais l'intitulé du fichier inclus dans le fichier `master.tex` doit présenter la structure d'un fichier de chapitre : 

`chap_x_mot-clé-général_mot-clé-précis(_mot-clé-plus-précis)` => chapitre

## Mainmatter

Dans cette sous-partie se retrouvent les différents éléments du document faisant partie intégrante du corps de document. Elle contient les chapitre numérotés en nombre arabe, entouré d'un carré de la couleur du signet selon l'instruction `\Frametrue` en début de mainmatter et selon les instructions `\ChapFrame` en début de chaque chapitre, et les annexes numérotées en lettres romaines majuscules.

L'inclusion d'un chapitre s'effectue avec l'instruction `\include{}`. Cette instruction est à initier dans `LaTeX > \include{file}` et elle permet d'inclure du code venant d'une sous-programmation (ici un chapitre) qui sera repris en bloc tel quel à l'emplacement où cette instruction est appelée dans le code `master.tex`.
Le chapitre d'introduction, s'il est nécessaire, peut prendre le nom qui se prête le mieux au contexte du document (préface, avant-propos...) mais l'intitulé du fichier inclus dans le fichier `master.tex` doit présenter la structure d'un fichier de chapitre : 

`chap_x_mot-clé-général_mot-clé-précis(_mot-clé-plus-précis)` => chapitre

Pour les annexes, suite à l'instruction `\Framefalse` qui supprimera les signets de chapitre dans l'annexe. L'instruction `\appendix` appelle la partie Annexes du mainmatter, dont les chapitres seront numérotés en lettre romaine majuscule. L'instruction `\appendixpage` produira une page de séparation précédant les annexes.

L'inclusion de chapitre d'annexe s'effectue de la même manière que l'inclusion d'un chapitre classique. Toutefois, l'intitulé du fichier inclus dans le fichier `master.tex` doit présenter la structure d'un fichier d'annexe : 

`ann_A_mot-clé-général_mot-clé-précis(_mot-clé-plus-précis)` => chapitre

## Backmatter

Dans cette sous-partie se retrouvent les différents éléments du document faisant partie de la fin d'un document (bibliographie, conclusion...). Elle est numérotée en nombre arabe. 

- apparition de l'index classique (`\printindex`) : appelle l'insertion de l'index à l'endroit de l'instruction suite au référencement effectué durant la rédaction
- apparition de l'index personnalisé (`\printindex[theme_X]`) : appelle l'insertion d'un index, personnalisé dans le préambule, à l'endroit de l'instruction suite au référencement effectué durant la rédaction
- appel des clés de références (`\nocite{}`) : les blocs de cette instruction seront des clés d'appel de références situées dans les fichiers de code `.bib` appelé dans le préambule, qui n'auront pas été référencées durant la rédaction du document. Ces clés seront associées à une source bibliographique de provenance diverse qu'on identifiera avec une _clé_ choisie selon une nomenclature détaillée dans le chapitre XY. Cette clé est associée à toutes les informations concernant la source utilisée.
- apparition de la bibliographie (`\printbibliography`) : appelle l'insertion de l'index à l'endroit de l'instruction suite au référencement effectué durant la rédaction et dans l'instruction `\nocite{}`

# Programmations type

Les différents chapitres inclus dans le code `master.tex` contiennent l'ensemble (se voulant exhaustif) des codes spécifiques à certains éléments du document. Ces codes seront décryptés dans le chapitre XY de ce wiki.


