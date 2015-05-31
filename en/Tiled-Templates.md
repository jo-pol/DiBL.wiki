# Ground variations

Color coded pair diagrams contain all information required to reproduce a piece of lace. 
But only thread diagrams or the real lace reveal how individual threads run through a section. 
Subtle changes in stitches may have a minor impact on the texture 
when working with a single type of thread, but may have a mayor impact when working with multiple colors or mutiple thread sizes. 

Generating ground variations facilitates the study of the flow of threads. Templates with certain [conventions] are the basis of a generator that replaces stitches. [Matrices] defining "two-in two-out directed graphs" alias "pair traversal patterns" help to not only replace the types of stitches, but also change their arrangement. 
The concept of pair traversal patterns is introduced by:

> [Veronika Irvine]. Broadening the Palette for Bobbin Lace: A Combinatorial Approach. _[Bridges 2012]: Mathematics, Music, Art, Architecture, Culture, pages 191-198. Tessellations Publishing, 2012_.

[conventions]: ../Annotations
[Matrices]: ../Input-files
[Veronika Irvine]:  http://web.uvic.ca/~vmi/
[Bridges 2012]: http://www.bridgesmathart.org/


# Project status

Each template requires a set of tiles with all subtle variations of stitches.
Only a limited set is available yet as shown by the possible choices in the [forms].
More stitches would allow more variations of paths for individual threads through a ground.
Extending the palete of stitches by hand is quite error prone.
Implementation of automatically [generated stitches] 
Can help to complete the palette of stitches to choose from. In theory this code needs to run just once. Therefore a perfect algorithm is not required, once the bulk of the error prone work is done, manual adjustment can improve the aesthetic aspects and correct a few exceptions to the rules.

[forms]: http://jo-pol.github.io/DiBL/grounds/
[generated stitches]: ../Draw-Stitches