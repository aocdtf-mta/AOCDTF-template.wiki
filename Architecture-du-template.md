Pour entamer la rédaction de tous les supports pédagogiques _d'une_ formation, template AOCDTF doit être `copier/collé` et renommée : 
```bash 
AOCDTF-corpsdemetier-formation
```
. Ce dossier présente une arborescence s'articulant autour de trois documents :
- bibliographies : ce dossier regroupe les bibliographies thématiques (mathématique, physiques...) des sources et références utilisées pour l'élaboration des supports pédagogiques. Ces bibliographies thématiques sont des fichiers de code LaTeX un peu particulières sous format `.bib` qui contiendront les _métadonnées_ de chaque référence. Plus de détails concernant l'usage de la bibliographie au chapitre...
- matière_exemple : ce dossier regroupe l'exemple d'arborescence type des  




 dite _master/slave_. Pour aérer le code initial d'un document conséquent, il convient de le _subdiviser_ en _sous-programmations_ (voir ce [chapitre](https://github.com/aocdtf-mta/AOCDTF-template/wiki/Paramètres,-trucs-et-astuces-sur-Texmaker), elles-mêmes pouvant être divisées en "sous-sous-programmations" et ainsi de suite. 
![](https://www.xm1math.net/texmaker/assets/portfolio/master.png) 

Ces sous-programmations peuvent s'apparenter à des chapitres, des tableaux complexes, des animations... En procédant ainsi, la navigation dans le code est d'autant plus facilitée qu'il ne faut ouvrir que le code `master.tex` pour avoir accès à tous les codes imbriqués dedans. 

 ## Détail sur `master.tex`

