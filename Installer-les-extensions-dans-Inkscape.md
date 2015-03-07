Cette page explique comment installer les extensions DiBL dans Inkscape.

## Table des matières
[Installation de Inkscape](#ancre1)

[Télécharger les extension dentellières](#ancre2)

[Installer les extensions](#ancre3)

[Lancer les outils](#ancre4)

#<a id="ancre1"></a> Installation de Inkscape

Inkscape est un logiciel de dessin vectoriel open-source (code source libre) très connu tournant aussi bien sous Linux que Mac OS X ou Windows. 

Il a un fonctionnement qui se rapproche d'Adobe Illustrator. 

Il est possible de télécharger le programme sur son site Web : http://www.inkscape.org/en/download/ www.inkscape.org

Note : Si vous utilisez Mac OS X Mountain Lion (10.8) ou supérieur, vous aurez besoin de pratiquer quelques [étapes supplémentaires](http://wiki.inkscape.org/wiki/index.php/Installing_Inkscape#Installing_on_a_Mac) pour pouvoir utiliser Inkscape.

#<a id="ancre2"></a> Télécharger les extensions dentellières

[Téléchargez](http://download.dibl.googlecode.com/git/ Download) la dernière version du fichier dibl-inkscape correspondant à votre système :

- pour windows, le fichier .zip
- pour les autres systèmes, le fichier .tar.gz

Le fichier téléchargé contient un dossier dans lequel se trouvent un dossier (input) contenant tous les fichiers textes des motifs qui ont été calculés, un fichier contenant la déclaration de licence GPL (en anglais) et deux paires de fichiers de même nom et des types suivants :

    * Lace_XXX.inx
    * Lace_XXX.py

## Pourquoi ces deux fichiers ?

Pour qu'une extension fonctionne, elle doit _recevoir de la matière à traiter_ : des informations à propos du dessin à modifier. Il lui faut également _des outils_ : du code informatique permettant ces modifications.

### La _matière_ (le fichier **.inx**) : sélection d'éléments de dessin et paramètres en vue du traitement.
Pour qu'une extension puisse fonctionner dans Inkscape, ce dernier a besoin d'un premier fichier .inx, écrit en **langage XML**, qui lui permet d'extraire les informations concernant les éléments de dessin sélectionnés. Une fenêtre est alors habituellement montrée lorsque l'utilisateur clique sur l'extension dans le menu des extensions dans Inkscape. Cette fenêtre montre alors les paramètres que l'utilisateur peut adapter à ses besoins dans les limites fixées par l'auteur de l'extension. Lorsque les paramètres sont correctement réglés selon les besoins de l'utilisateur, le code du fichier appelle le code Python (fichier **.py**) de l'extension en lui fournissant tous les paramètres nécessaires.

### Les outils (le fichier **.py**) : fonction de traitement des données.
Le fichier écrit en **langage Python** correspondant à l'extension (il porte le même nom que le fichier .inx à l'extension près) contient toutes les fonctions, les outils nécessaires à l'exécution de l'extension.

Toutes les opérations que l'ordinateur doit exécuter pour répondre aux demandes de l'utilisateur se retrouvent dans ce fichier. 

Le code Python va exécuter toutes les transformations en utilisant les paramètres qui lui ont été fournis par le code du fichier .inx.

Le code Python ne travaille pas directement dans la fenêtre de dessin. L'application travaille sur une "copie" du dessin (elle a reçu les références aux éléments sélectionnés par l'utilisateur lorsque ce dernier a appelé l'application (le code Python de l'extension) puis, une fois toutes les opérations terminées, et s'il n'y a pas eu d'erreur dans le traitement des données, elle applique toutes les transformations dans la copie du dessin puis transfert le dessin modifié dans le dans Inkscape.

Les fenêtres encore ouvertes par le code du fichier .inx sont alors fermées et le dessin modifié est montré.

En fonction de la complexité des opération et la puissance de la machine hôte, l'affichage peut se faire attendre un temps relativement long.

#<a id="ancre3"></a> Installer les extensions

Extrayez les fichiers de l'archive .zip, placez le dossier extrait dans un endroit où vous pourrez le retrouver facilement et placez les paires de fichiers inx/py dans le dossier des extensions de Inkscape.

Vous devez avoir les pouvoirs d'administrateur pour cette dernière opération sous Linux.

La localisation de ces dossiers est :

| Votre OS                  | Dossier dans votre ordinateur
| ------------------------- | -------------------------------------------------------- |
| Sous Windows 32 bits =>   | C:\Program Files\Inkscape\share\extensions               |
| Sous Windows 64 bits =>   | C:\Program Files (x86)\Inkscape\share\extensions         |
| Sous Linux =>             | /usr/share/inkscape/extensions                           |
| Sous Mac OS X =>          | /Applications/Inkscape.app/Contents/Resources/extensions |

Pour actualiser les nouvelles extensions, il faut redémarrer Inkscape.

Avec l'outil de recherche de votre OS :
- applications
- un clic droit sur Inkscape
- montrer le contenu
- dérouler vers Ressources/Extensions

Pour plus d'explications, consultez la [page Wiki de Inkscape](http://wiki.inkscape.org/wiki/index.php/Script_extensions#Installing). Pour plus d'extensions consultez [la page du dépôt](http://wiki.inkscape.org/wiki/index.php/Extension_repository).

#<a id="ancre4"></a> Lancez les outils

Lorsque vous démarrez Inkscape, si les extensions d'outil de dentelle ont été installées correctement, vous devriez voir un menu appelé "Dentelle aux fuseaux" sous le menu principal "Extensions". Sous le menu "Dentelle aux fuseaux" vous verrez une option pour chaque paire des fichiers inx/py installées. Consultez les liens au-dessous de la copie d'écran pour obtenir des explications par extension d'Inkscape.

![Copie d'écran](https://camo.githubusercontent.com/294f8acf833d48f2da52af5f04cac3862d9cdc0b/68747470733a2f2f63646e2e7261776769742e636f6d2f77696b692f6a6f2d706f6c2f4469424c2f696d616765732f4c61756e6368496e6b7363617065457874656e73696f6e732e706e67)

Futurs détails :

- [Le style de fil](https://github.com/jo-pol/DiBL/wiki/Edit-Diagrams#Apply_color_to_the_threads) : un outil ajoute la couleur aux fils dans [la diagonale](https://cdn.rawgit.com/jo-pol/DiBL/standalone/tiles/dibl-tiles/src/main/assembly/web/diagonal.html) produite / les diagrammes [entrelacés](https://cdn.rawgit.com/jo-pol/DiBL/standalone/tiles/dibl-tiles/src/main/assembly/web/interleaved.html)
- [Grilles Polaires](https://github.com/jo-pol/DiBL/wiki/Polar-Grids)
- [Grilles de dentelle (rectangulaires) et des fonds](http://web.uvic.ca/~vmi/laceTools/Inkscape1/inkscape1.html)
