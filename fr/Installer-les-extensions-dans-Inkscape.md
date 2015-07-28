Cet article explique comment ajouter des extensions DiBL à une version installée d'Inkscape. Inkscape est un outil libre de dessin vectoriel, open source qui fonctionne sous Windows, Mac OS X et Linux. Il est semblable à Illustrator de chez Adobe. Après l'achèvement réussi de la procédure d'installation, vous devriez avoir accès au menu et aux dialogues montrés dans la copie d'écran ci-dessous. La vue d'ensemble des extensions vous renvoie au manuel de l'utilisateur de Inkscape.

![Inkscape](https://camo.githubusercontent.com/7227388b9f79a5b0f53b5daf63cde1af2360ad6b/687474703a2f2f6a6f2d706f6c2e6769746875622e696f2f4469424c2f696e6b73636170652d706c7567696e732e706e67)

#<a id="ancre1"></a> Télécharger les extensions dentellières

Trouvez puis [Téléchargez](https://github.com/jo-pol/DiBL/releases) la dernière version du fichier dibl-inkscape correspondant à votre système : l'archive .bin.zip pour Windows, l'archive .bin.tar.gz pour les autres systèmes. Chacun des téléchargements contient le même ensemble de fichiers : une licence d'utilisation et un ensemble de fichiers XXX correspondant aux sous-menus de l'extension "Bobbin lace".

|Ficher(s)		|Objet                                                                           |
|:----------------------|:-------------------------------------------------------------------------------|
|GPL_3.0_LICENSE.txt 	|le contrat                                                                      |
|lace_XXX.inx 		|définit le dialogue d'une extension                                             |
|lace_XXX.py 		|exécute la commande en utilisant les paramètres définis depuis le dialogue      |
|input/XXX/* 		|le dialogue peut demander le nom de l'un de ces fichiers                        |

Pour obtenir la toute dernière version, vous pouvez télécharger les fichiers bruts directement depuis les [les fichiers de code](https://github.com/jo-pol/DiBL/tree/master/inkscape/src/main/assembly/dist). Consultez les guides de l'utilisateur listés ci-dessous pour des extensions individuelles. Pour des extensions dans Inkscape en général : [wiki](http://wiki.inkscape.org/wiki/index.php/Script_extensions#Installing); [dépôt](http://wiki.inkscape.org/wiki/index.php/Extension_repository)

|XXX          |Guide de l'utilisateur                                      |
|:------------|:-----------------------------------------------------------|
|grille       |Générateur de grilles orthogonales                          |
|polaire      |Générateur de grilles polaires                              |
|style de fils|	Modifie la couleur et la largeur des fils individuellement |
|ground       |Génère des diagrammes de paires transversales               |

#<a id="ancre1"></a> Installer les extensions

* Si ce n'est pas encore fait, [téléchargez](http://www.inkscape.org/en/download/) puis installez Inkscape
* Extrayez les fichiers depuis le fichier d'archive contenant les extensions
* Placez votre dossier d'extraction où vous pouvez le retrouver facilement
* Placez ensuite les paires de fichiers inx/py dans le dossier des extensions dans Inkscape

Vous aurez besoin des droit d'administrateur pour déposer les paires de fichiers inx/py dans le dossier des extensions de Inkscape. Votre système peut ou pas avoir configuré un administrateur particulier. Localisez le fichier des extensions :

|OS                 |Emplacement                                              |
|:------------------|:--------------------------------------------------------|
|**Windows** 	    |C:\Program Files\Inkscape\share\extensions               |
|**Windows 64 bit** |C:\Program Files (x86)\Inkscape\share\extensions         | 
|**Linux** 	    |/usr/share/inkscape/extensions                           | 
|**Mac OS X** 	    |/Applications/Inkscape.app/Contents/Resources/extensions | 

Sous Mac OS X, l'explorateur de fichiers ne montrera pas le dossier sans une astuce :

* Sélectionnez "applications" dans le panneau latéral de gauche
* Cliquez droit sur "Inkscape"
* Depuis le menu contextuel, sélectionnez "montrer le contenu"
* Déroulez vers le bas jusque Ressources/Extensions

