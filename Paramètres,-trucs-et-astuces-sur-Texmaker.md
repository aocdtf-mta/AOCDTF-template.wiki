Une fois l'environnement LaTeX bien pris en main suite à l'installation de TeXlive et Texmaker, il convient de s'assurer que la compilation du template AOCDTF s'effectue sans erreur.

Pour utiliser de manière efficace et gagner du temps avec l'éditeur de texte [Texmaker](https://www.xm1math.net/texmaker/index_fr.html),
quelques petites subtilités sont à connaître : 

<p align="center">
	<img src="fichiers_github/texmaker_langue.png" width="600" />
</p>

L'éditeur de code peut encoder les caractères d'une large variété de langues
***

<p align="center">
	<img src="fichiers_github/texmaker_dictionnaire.png" width="600" />
</p>

L'éditeur de code possède un dictionnaire de correction automatique, il convient de paramétrer celui-ci en français dans
`Préférences > Editeur > dictionnaire`
***

<p align="center">
	<img src="fichiers_github/texmaker_masquage.png" width="600" />
</p>
 

Il est possible de masquer une partie du code pour faciliter la navigation dans celui-ci
***

<p align="center">
	<img src="fichiers_github/texmaker_auto-completion.png" width="600" />
</p>

L'éditeur de code auto-complète les instructions génériques et il est possible de personnaliser celles-ci avec les commandes nouvellement crées
`Utilisateur > Personnaliser completion`
***

<p align="center">
	<img src="fichiers_github/texmaker_bibliotheque.png" width="600" />
</p>

Une bibliothèque de symboles mathématiques est intégrée à l'éditeur, ainsi que des commandes rapides pour la mise en forme du texte
***

<p align="center">
	<img src="fichiers_github/texmaker_structure.png" width="600" />
</p>

L'éditeur permet d'afficher la structure du code pour faciliter la navigation entre plusieurs codes
***

<p align="center">
	<img src="fichiers_github/texmaker_master.png" width="600" />
</p>

L'éditeur facilite un travail en mode "master" avec un code contenant plusieurs "sous-code", permettant d'alléger grandement les différentes programmations (ce mode est détaillé dans ce [chapitre](https://github.com/aocdtf-mta/AOCDTF-template/wiki/Architecture-du-template))
***

<p align="center">
	<img src="fichiers_github/texmaker_configuration.png" width="600" />
</p>

Il faut paramétrer dans les préférences une compilation multiple afin de produire un PDF contenant une bibliographie mise à jour
`Préférences > Compil rapide > PDFLaTeX + Bib(la)TeX + PDFLaTeX (x2) + Voir Pdf`
***

<p align="center">
	<img src="fichiers_github/texmaker_log.png" width="600" />
</p>

Le _log_ d'erreur est dans la plupart des cas bien détaillé sur l'origine de l'erreur, cela peut éviter de s'arracher les cheveux sur une erreur introuvable
***

<p align="center">
	<img src="fichiers_github/texmaker_tableau.png" width="600" />
</p>

Lors du codage d'un tableau (détaillé au chapitre XY), si celui est bien aligné, il est possible de sélectionner une colonne à la fois
`sélection avec la souris + Alt key`. Le gain de temps lors de la modification de tableau peut être important.
***

<p align="center">
	<img src="fichiers_github/texmaker_recherche.png" width="600" />
</p>

La recherche peut s'effectuer dans les codes et sous-codes, rechercher par mot-clés pour naviguer dans le code permet un gain de temps appréciable
`control + f` 
***

<p align="center">
	<img src="fichiers_github/texmaker_remplacement.png" width="600" />
</p>

Lors d'une recherche, on peut aisément remplacer les termes recherchés par d'autres termes, cela permet de remplacer rapidement une série de termes identiques par d'autres dans un même code
***

Au rayon des autres petits tuyaux : 

- la commande "Source Viewer" (`Affichage > Source viewer`) permet de comparer son code à un code exemple dans une deuxième fenêtre
- je recommanderai d'externaliser la vue PDF sur l'application [Adobe Acrobat Reader](https://get.adobe.com/fr/reader/) car elle lit les PDFs avec les fichiers multimédias intégrés, et cela libère de l'espace pour l'interface de programmation
`Préférences > Commandes > Afficheur PDF > External Viewer`
- l'onglet `Aide` permet d'accéder facilement à la documentation relative à toutes les instructions présentent dans la distribution TexLive.


