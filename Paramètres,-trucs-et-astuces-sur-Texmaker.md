Pour bien utiliser Texmaker, il convient de le paramètrer correctement. Pour commencer, il est nécessaire de remplacer la commande de compilation PDFLaTeX dans `Préférences -> Commandes -> PDFLaTeX` par : 

```bash
"pdflatex" -synctex=1 -interaction=nonstopmode -shell-escape %.tex
``` 

![](https://github.com/aocdtf-mta/AOCDTF-template/blob/main/fichiers_github/build_pygments.png)

Ensuite, l'ensemble des trucs et astuces sont à retrouver sur cette page