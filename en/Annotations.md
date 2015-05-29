DiBL relies on conventions and annotations in a template to replace stitches for a new diagram.
First of all a stitch can only be replaced with one that has endpoints at the same position. 
So a cloth stitch (ctc) oriented as an X can't be replaced with a cloth stitch oriented as a K or with a tctc that is larger.
Thus a '[pile]' is used with all types of stitches with all variations of orientations.
The base tile clones a selection of stitches from the pile and the base tile in turn is cloned into the full diagram.

[pile]: https://github.com/jo-pol/DiBL/wiki/Create-New-Stitches

The patchwork of screen-shots illustrates how the grounds are generated.
The required annotations in a template are surrounded with purple rectangles
and explained after the screen-shot.

On the web form (at the left bottom of the screen-shot) you select
a template (svg) and matrix (txt) from the input folder of the unzipped files,
indicated with red lines. The web form has another matrix were you can choose stitches.
The matrices are surrounded by green boxes.
The orange circles and rectangles indicate a single cell of these matrices,
it was changed from `ctpct` in the template into `ct` for the generated diagram.

The algorithm concatenates the values of corresponding cells in both matrices and
looks it up in the pile of stitches. The found id becomes the new value 
of the "`xlink:href`" of the corresponding cells in the "`base tile`".
This is indicated with the light blue lines. 

![](https://cdn.rawgit.com/wiki/jo-pol/DiBL/images/Annotations.png)


# Annotations

Annotations define which stitches can be replaced with which. 
Currently annotations are implemented as XML-attributes `inkscape:label`. 
These labels appear in the tree view of the XML editor. 
When selecting an element from the tree, 
the corresponding element is selected on the canvas and the other way around. 

Stitches to be replaced are direct members of a group annotated with "base tile". 
Possible replacements are direct members of a group annotated with "pile". 
The stitches in turn are also annotated. 

## Stitch Annotations

Stitches in the base tile are clones in inkscape terminology or use-elements in SVG terminology. 
Annotations of these  clones correspond to a cell in the matrix of the text file of a pair traversal pattern. 
Hence a capital letter for the columns (like the common practice for spreadsheets) and a digit for the row. 
Though other templates are not related to matrices, 
the application needs the same notation of one capital followed by one digit.

Stitches in the pile have annotations with two parts. 
The first part is an identifier for the type of stitch, 
such as tc, tcptc, ctc and tctc. 
Note that not all of these stitches are available in all templates. 
The second part matches the orientation, 
they match the [tuples] in the matrix of a text file.
[tuples]: https://github.com/jo-pol/DiBL/wiki/Input-Files#Nodes__Tuples
