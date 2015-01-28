*[Traduction] français par [Guy]*
[Traduction]: http://laceioli.ning.com/group/contemporary-bobbin-lace/forum/attachment/download?id=6475898%3AUploadedFile%3A42493
[Guy]: https://github.com/Guy-Dentelle-Neupre

<img src="https://cdn.rawgit.com/wiki/jo-pol/DiBL/images/logo-big.png" align="right">
Le logo de projet illustre comment les modèles créent des diagrammes de tuiles. Chaque tuile
dépeint un point. Chaque modèle a "une pile" de tuiles. l'application utilise les fichiers texte de
modèles de traversée de paire pour réunir un ensemble approprié de tuiles.
Pour prouver le concept, les tuiles sont créés manuellement pour un ensemble limité de points.


``*`` : *des instructions détaillées sont écrites pour des utilisateurs Inkscape, d'autres éditeurs SVG
pourraient avoir la fonctionnalité semblable.*


# Anatomie des points ``*``

Chaque croisement et torsion consistent en trois objets : deux lignes et un cercle entre eux. Le cercle
crée une interruption de la ligne qui se trouve à l'arrière-plan. Ces trois objets sont groupés. Les
groupes donnent des possibilités de pliages logiques dans la vue d'arbre XML, cela pourrait devenir
une exigence technique dans l'avenir.

Pour ajuster les lignes vous pouvez utiliser l'[outil](http://tavmjong.free.fr/INKSCAPE/MANUAL/html/Anatomy.html) "d'édition du chemin par des noeuds (F2)". 
Pour déplacer un point vers une nouvelle intersection choisissez-le avec l'outil "d'édition du chemin par
des noeuds (F2)" mais déplacez-le avec l'outil de "Sélection et transformation des objets (F1)". "

L'option « S'aligner sur les noeuds" est utile pour joindre les deux extrémités de tracés, autrement
l'aimantation aux noeuds est contre-productif : maintenez la touche des majuscules enfoncée
pendant le déplacement du noeud pour mettre l'aimantation au noeuds temporairement hors service.

Les points sont annotés avec le type du point, par exemple ``tcptc`` pour "croiser, tordre, épingle,
croiser, tordre" et avec un tableau de valeurs ([[tuple | Des-tuiles-et-la-matrice-dans-des-fichiers-de-saisie]]), par exemple (1,1,0,0,-1,-1,0,0).
Ensemble cela donne "``tcptc (1,1,0,0,-1,-1,0,0)``".

Vous pouvez définir l'annotation avec l'Éditeur XML : ajoutez ou
changez l'attribut ``inkscape:label``, l'annotation apparaîtra dans
l'arbre XML.


# Types de modèles

<img align="right" src="https://cdn.rawgit.com/wiki/jo-pol/DiBL/images/FlandersBackground.png"/>
* Personnalisé : [Flandre](https://cdn.rawgit.com/jo-pol/DiBL/standalone/tiles/dibl-tiles/src/main/assembly/input/flanders.svg)
* Modèles de paires transversales (Délivrés avec le téléchargement également disponible là.
  * Tuile de style diamant avec des courts [[tuple | Des-tuiles-et-la-matrice-dans-des-fichiers-de-saisie]].
  * Tuiles de style brique avec longs tuples (tableaux de valeurs).
    * Modèles diagonaux (remplissage, rotation et codage couleur des tuiles – peut-être bogué).
    * Modèles entrelacés (actuellement composé seulement avec des tuiles codées en couleur).


## Diagrammes personnalisés

Les points sont conçus dans des diagrammes de paire gris. Comme indiqué ici à droite, ces
diagrammes sont divisés dans des formes par points. Les noeuds des formes fournissent des points
d'aimantation aux noeuds pour les versions filaires des points. Les formes révèlent aussi les points
qui créent les écarts dans les fils qui vont derrière d'autres fils.

## Modèles de paires transversales
<img align="right" src="https://cdn.rawgit.com/wiki/jo-pol/DiBL/images/stitch.png"/>
La copie d'écran à droite fait un zoom sur un seul
point : une version codée en couleur et une version
de fil.

L'arrière-plan pour un point codé en couleur fournit
des points d'aimantation pour les points de début et
de fin des paires. Les étiquettes des points pour les
diagrammes codés en couleur sont préfixé par un
"-".

Les diagrammes de fil sont dessinés à l'extérieur de
la boîte. Ceci donne un résultat plus agréable que
de conserver les frontières des points aux frontières de la tuile. La grille fournit des points
d'aimantation pour les points de fin des fils : à l'extérieur de l'arrière-plan pour les fils entrants
(d'habitude tordus), à l'intérieur de l'arrière-plan pour fils sortants. L'arrière-plan révèle les points
qui créent les écarts dans les fils qui passent derrière d'autres fils.


# Points pour modèles de traversée diagonale de paire

Les points pour les modèles diagonaux sont conçus dans un fichier SVG séparé, montré ci-dessous
et copié-collé dans les modèles. Pour des diagrammes de fils, moins de points sont disponibles
actuellement pour les diagrammes codés en couleur.
Notez que les points sont annotés avec des longs tableaux de valeurs invariables (tuples), par
exemple : (1,1,**0**,0,-1,-1,**0**,0) sont habituellement utilisés comme suit : (1,1,0,-1,-1,0).


[[https://cdn.rawgit.com/wiki/jo-pol/DiBL/images/NewStitches.svg]]

## Ajout de points à un modèle``*``

* Copier les nouveaux points sans leur arrière-plan (ne pas les cloner)
* Faites un clic droit sur la pile d'éléments pour entrer dans le groupe
* collez les nouveaux points
* assurez-vous que l'aimantation aux points de rebroussement est activée
* déplacez les points à leur emplacement exact
* Enregistrez le nouveau modèle et exécutez le générateur avec le seul nouveau point.
Quelques anciens points restent inchangés ? Vous pourriez avoir fait une erreur dans les annotations.
Aucun des points n'a changé ? Peut-être vous mettez les nouveaux points dans un sous-groupe "de
la pile d'éléments dessinés", dé-groupez le sous-groupe.


# Points pour modèles de traversée de paire entrelacées

Pour les modèles entrelacés, les « membres » des points peuvent choisir entre huit positions de
départ au lieu de six précédemment. Cela augmente le nombre de tuiles exigées exponentiellement.
La création des points manuellement protégés peut être générateur d'erreur. Aussi, laissez-nous
essayer de les produire.

<a href="https://cdn.rawgit.com/wiki/jo-pol/DiBL/images/automated.svg"><img align="right" src="https://cdn.rawgit.com/wiki/jo-pol/DiBL/images/automated.png"/></a>

Les réflexions pour la production de pavages de points pour des
diagrammes de fils sont explorées [[ici | Draw-Stitches]].

## Tuile pour diagrammes codés en couleur

Produire des tuiles pour tc, tct et tctc est tout à fait simple :
dessinez deux lignes commençant aux noeuds de grille a1-a5 et
finissez aux noeuds a5-a1, l'étoile noire fournit des points
d'aimantation pour les points de contrôle des courbes de Bézier.
(Figure A)

Pour des fonds de Torchon comme tcptc, cela devient plus
compliqué, les lignes devraient tourner autour de l'épingle. Une
manière de faire serait simplement de déplacer le point de contrôle
existant légèrement au-delà de l'épingle (la figue B). Les tuiles
individuelles peuvent avoir l'air agréables mais elles causent des
courbes serrées aux bords des tuiles. Ajouter un noeud au milieu
de la ligne puis le déplacer au-delà de l'épingle donne un meilleur
aspect au tracé. En ajoutant le noeud, les points de contrôle
originaux se déplaceront vers les extrémités de la courbe.
Déplacez-les en arrière de la position originale (la figue C). Le
noeud supplémentaire est posé sur un cercle imaginaire autour de
l'épingle, sur une ligne traversant l'épingle et perpendiculaire à la
ligne reliant les points terminaux (la figue D).

Une approche pragmatique pour produire les points avec les classes 
[DiagonalColorCodedTile](https://github.com/jo-pol/DiBL/blob/master/standalone/tiles/dibl-tools/src/main/java/dibl/tools/DiagonalColorCodedTile.java)
et [InterleavedColorCodedTile](https://github.com/jo-pol/DiBL/blob/master/standalone/tiles/dibl-tools/src/main/java/dibl/tools/InterleavedColorCodedTile.java)
est dessinée ci-dessous, vous pouvez examiner les points de
contrôle avec les coordonnées indiquées avec la
[variable svg](https://cdn.rawgit.com/wiki/jo-pol/DiBL/images/automated.svg) 
dans un éditeur approprié. L'algorithme a quelques résultats imprécis
pour des points de torchon : des fils le long du mauvais côté de l'épingle, des fils passant l'épingle
respectivement avec trop de croisements. Tous les exemples [ici](https://cdn.rawgit.com/jo-pol/DiBL/master/standalone/tiles/dibl-tools/src/test/resources/tiles.svg).

[[https://cdn.rawgit.com/wiki/jo-pol/DiBL/images/automated-skecth.png]]


## Ajouter les points générés au modèle

Vérifiez d'abord à quoi ressemblent les nouvelles versions.
* Ouvrez un fichier svg vide avec un éditeur de texte simple
* collez le code de HTML produit juste avant la balise "``</g ></svg >``" à la fin du document.
* Enregistrez, fermez puis rouvrez le fichier avec InkScape
* sélectionnez tous les objets
* menu : « Objet –> Lignes et colonnes ... » puis le bouton : « Arranger »

Tout ok ?
* Défaites (la dernière action - undo) pour régler tout sur la position produite
* copiez
* ouvrez le modèle avec InkScape
* un clic droit sur le groupe contenant les points pour y entrer
* enlevez les anciennes versions
* menu : « Édition –> Tout sélectionner »
* dé-sélectionnez l'arrière-plan grisé (Maj + clic)
* vérifiez, dans la ligne de statut en bas de la fenêtre de travail, que le nombre d'objets sélectionnés qui est affiché a bien diminué d'une unité
* supprimez la sélection restante
* collez les points générés dans le groupe que vous venez de nettoyer