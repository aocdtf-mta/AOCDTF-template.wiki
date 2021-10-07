# Configuration

Pour bien utiliser Texmaker, il convient de le paramètrer correctement. Pour commencer, il est nécessaire de remplacer la commande de compilation PDFLaTeX dans `Préférences -> Commandes -> PDFLaTeX` par : 

```bash
"pdflatex" -synctex=1 -interaction=nonstopmode -shell-escape %.tex
``` 

Si la compilation produit une erreur de type `Fichiers Log non trouvé` , remplacer la commande compilation PDFLaTeX par : 
```bash
"C:/texlive/2021/bin/win32/pdflatex.exe" -interaction=nonstopmode --shell-escape %.tex
```

Pour plus de confort visuel, je suggère d'externaliser l'afficheur PDF sur l'application [Acrobat Reader](https://get2.adobe.com/fr/reader/?cgen=QBWYPM5G&mv=other), qui affiche toutes les fonctions interactives du document.


![](https://github.com/aocdtf-mta/AOCDTF-template/blob/main/fichiers_github/build_pygment.png)


Ensuite, il convient de configurer la compilation rapide `Préférences -> Compilation rapide` sur : 
```bash 
PdfLaTeX + Bib(la)tex + LaTeX (x2) + View PDF
```

![](https://github.com/aocdtf-mta/AOCDTF-template/blob/main/fichiers_github/texmaker_configuration.png)

# Trucs et astuces

Voici quelques trucs et astuces pour faciliter grandement la programmation : 

![](https://github.com/aocdtf-mta/AOCDTF-template/blob/main/fichiers_github/texmaker_recherche.png)

=> la recherche permet de naviguer dans la programmation très rapidement

![](https://github.com/aocdtf-mta/AOCDTF-template/blob/main/fichiers_github/texmaker_remplacement.png)

=> l'outil de recherche s'accompagne d'un outil très pratique pour remplacer tous les termes identiques d'une programmation par un autre

![](https://github.com/aocdtf-mta/AOCDTF-template/blob/main/fichiers_github/texmaker_langue.png)

=> Texmaker supporte la rédaction de divers alphabets et d'encodage différents.

![](https://github.com/aocdtf-mta/AOCDTF-template/blob/main/fichiers_github/texmaker_auto-completion.png)

=> Texmaker permet d'insérer de nouvelles instructions en auto-complétion, il s'agit là d'une fonctionnalité qui permet de gagner beaucoup de temps.


![](https://github.com/aocdtf-mta/AOCDTF-template/blob/main/fichiers_github/texmaker_bibliotheque.png)
=> Texmaker présente diverses palettes de symboles par thèmes pour éviter de devoir retenir toutes leurs instructions

![](https://github.com/aocdtf-mta/AOCDTF-template/blob/main/fichiers_github/texmaker_dictionnaire.png)

=> Texmaker contient un dictionnaire permettant la correction rapide de fautes de frappe

![](https://github.com/aocdtf-mta/AOCDTF-template/blob/main/fichiers_github/texmaker_log.png)

=> le log d'erreur de Texmaker contient divers indices sur la localisation des erreurs dans le programme

![](https://github.com/aocdtf-mta/AOCDTF-template/blob/main/fichiers_github/texmaker_masquage.png)

=> il est possible de masquer des pans de codes pour faciliter la navigation dans celui-ci

![](https://github.com/aocdtf-mta/AOCDTF-template/blob/main/fichiers_github/texmaker_master.png)

=> Texmaker permet de définir le fichier `master.tex` comme tel pour faciliter la navigation entre lui et ses sous-programmations

![](https://github.com/aocdtf-mta/AOCDTF-template/blob/main/fichiers_github/texmaker_tableau.png)

=> lors de la rédaction de tableaux simples, il est possible de sélectionner des colonnes de code avec la souris en maintenant `alt`

![](https://github.com/aocdtf-mta/AOCDTF-template/blob/main/fichiers_github/texmaker_dictionnaire.png)

=> Texmaker prévoit une fenêtre pour naviguer dans la structure de la programmation en cours

Il existe une fonction `Source Viewer` située en bas à gauche permettant d'afficher un code sur une fenêtre à droite de l'interface permettant de s'en inspirer pour la rédaction de sa programmation.