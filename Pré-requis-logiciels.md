Pour l'installation de LaTeX et de son environnement de programmation, il convient d'installer une série d'outils informatiques et de pré-requis : 

1. Maitriser les bases de la programmation sous l'environnement LaTeX. Je ne vais pas refaire son historique complet, je vous invite à consulter les différentes documentations ci-dessous :
- [documentation](https://vigou3.github.io/formation-latex-ul/) ultra-complète de l'université de Laval
- initiation à LaTeX par [Adrien Bouzigues](http://mirrors.ibiblio.org/CTAN/info/guide-latex-fr/guide-latex-fr.pdf) en français
- [wiki](https://fr.wikibooks.org/wiki/LaTeX) très bien structuré pour l'élaboration de document sous LaTeX
- [wiki](https://www.xm1math.net/doculatex/index.html) de l'éditeur de texte Texmaker


2. Cette [documentation](https://vigou3.github.io/formation-latex-ul/) de l'université de Laval peut également servir pour la mise en route des outils suivants avec des vidéos explicatives sur macOS et Windows :
 - LaTeX avec la distribution [TexLive](https://www.tug.org/texlive/)
 - Editeur [Texmaker](https://www.xm1math.net/texmaker/index_fr.html)
 - Gestionnaire de dépôt Git [GitKraken](https://www.gitkraken.com)
 - S'inscrire sur le site d'éditeur de dessin SVG (dessin vectoriel importable dans LaTeX) [Draw](https://www.draw.io)
 - Programme de gestion des bibliographie [Biber](http://biblatex-biber.sourceforge.net)
 - Editeur d'image en format vectoriel [Inkscape](https://inkscape.org/fr/)
 - Extracteur de données issues de graphiques [WebPlotDigitzer](https://automeris.io/WebPlotDigitizer/)
 - S'inscrire sur le site d'éditeur de dessin Tikz (code de dessin LaTeX) [Mathcha](https://www.mathcha.io/editor)
 - Installer [Python](https://www.python.org/downloads/)
- Utiliser le lecteur de PDF [Acrobat Reader](https://get2.adobe.com/fr/reader/?cgen=QBWYPM5G&mv=other) pour l'affichage des PDFs sortis

3. Se référer au dépôt [AOCDTF-package](https://github.com/aocdtf-mta/AOCDTF-package) pour l'installation du package permettant d'initialiser sans accroc la compilation du canevas.

4. Ouvrir une invite de commande en tant qu'administrateur - `cmd` dans la barre de recherche - pour y renseigner l'instruction : 

```py -m ensurepip -- default-pip``` 

Une fois `pip` installé, y renseigner l'instruction : 

```py -m pip install Pygments``` 

Redémarrer ensuite l'ordinateur.

5. Cloner ce [dépôt](https://github.com/aocdtf-mta/AOCDTF-template), les dépôts des formations sur lesquelles vous travaillez ainsi que le dépôt [package-AOCDTF](https://github.com/aocdtf-mta/AOCDTF-package) à l'aide de l'application GitKraken au préalablement installée, importer le dépôt et créer une nouvelle branche nommée "prenomnom".

Ainsi, chaque programmeur possède une version _locale_ de chaque dépôt sur son ordinateur :
- dossier `github` pour les formations et le template-AOCDTF
- à l'emplacement spécifié dans son [.readme](https://github.com/aocdtf-mta/AOCDTF-package/blob/main/README.md) pour le [package-AOCDTF](https://github.com/aocdtf-mta/AOCDTF-package).

Pour mettre à jour la base de données de Texlive via Texmaker, il ne faut pas oublier de passer par `Outils > Ouvrir un terminal` dans Texmaker et de suivre les instructions sur cette [page](https://fr.wikibooks.org/wiki/LaTeX/Installer_LaTeX), section _Installer des extensions supplémentaires_ .
Il sera dès lors possible de mettre à jour sa branche en local pour ensuite l'exporter sur Github et ensuite l'injecter dans les versions locales de chaque programmeur si les modifications sont approuvées par tous. C'est le but de Git après tout.