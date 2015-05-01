Polar grids generate patterns of dots that are more dense near the middle of the circle and less dense near the outer edge.
The diameter of the concentric circles in common polar grids increases at a constant rate,
causing inconsistent shapes of high stitches:

![https://raw.githubusercontent.com/wiki/jo-pol/DiBL/polar-images/distorted.png](https://raw.githubusercontent.com/wiki/jo-pol/DiBL/polar-images/distorted.png)

This InkScape extension generates grids with a consistent shape of the stitches:
the diameter of the circles increases in proportion with the distance between dots along each circle.


# Basic Usage

Once the extensions are properly [installed],
you can select polar grids from the menu.
A dialog allows to configure the grid.
Within the choice list of grid patterns, a tiny cheat sheet
helps to prevent irregular or weird results.
Note that traditional Binche snow flakes require an angle of 60 degrees.

[installed]: https://github.com/jo-pol/DiBL/wiki/Install-Inkscape-Extensions
![https://raw.githubusercontent.com/wiki/jo-pol/DiBL/polar-images/menu.png](https://raw.githubusercontent.com/wiki/jo-pol/DiBL/polar-images/menu.png)

![https://raw.githubusercontent.com/wiki/jo-pol/DiBL/polar-images/dialog-thumb.png](https://raw.githubusercontent.com/wiki/jo-pol/DiBL/polar-images/dialog.png)
![https://raw.githubusercontent.com/wiki/jo-pol/DiBL/polar-images/cheatsheet-thumb.png](https://raw.githubusercontent.com/wiki/jo-pol/DiBL/polar-images/cheatsheet.png)


# Pin distances

Pin distances should more or less match the [thread size].
Multiply the desired radius by three and divide the result with the desired distance
to get a rough estimation of the required number of dots.
The value however changes from the inside to the outside.
The measurement tool of InkScape (available since release 0.91) can tell you any distance you want to know.

![https://raw.githubusercontent.com/wiki/jo-pol/DiBL/polar-images/pin-distance.png](https://raw.githubusercontent.com/wiki/jo-pol/DiBL/polar-images/pin-distance.png)

[thread size]: http://bobbin-lace.wikispaces.com/Thread+width+and+pattern+size


# Repeats and number of dots

Keep repeats in mind to choose the number of dots. 
For the fans shown below the number of dots should be a multitude of three as indicated by the red dots.
The style of grids however may also have a repeat, which is indicated by the selected grid pattern.

![https://raw.githubusercontent.com/wiki/jo-pol/DiBL/polar-images/fan.png](https://raw.githubusercontent.com/wiki/jo-pol/DiBL/polar-images/fan.png)

![https://raw.githubusercontent.com/wiki/jo-pol/DiBL/polar-images/repeats.png](https://raw.githubusercontent.com/wiki/jo-pol/DiBL/polar-images/repeats.png)


# Advanced Usage

The generated dots are grouped per circle.

Want to keep just a section (a pie) of the grid? 
First select all circles of dots and ungroup,
then you can select and delete what you want.

Select the circles with:
* the [rubber band] selection
* or the [find] function of InkScape release 0.91: 
  * search for "mm per dot",
  * check the radio button for ''attributes'',
  * under ''options'' uncheck ''all types'' and check ''groups''.

[find]: https://raw.githubusercontent.com/wiki/jo-pol/DiBL/polar-images/find.png
[rubber band]: http://tavmjong.free.fr/INKSCAPE/MANUAL/html/Glossary.html#rubberband
![https://raw.githubusercontent.com/wiki/jo-pol/DiBL/polar-images/find-thumb.png](https://raw.githubusercontent.com/wiki/jo-pol/DiBL/polar-images/find.png)

Forgotten the specifications of a certai grid?
The properties of a group of dots has a label with the diameter.
The number of dots on a circle is shown by the status bar of InkScape.

![https://raw.githubusercontent.com/wiki/jo-pol/DiBL/polar-images/properties.png](https://raw.githubusercontent.com/wiki/jo-pol/DiBL/polar-images/properties.png)


# Concentric grids

Seamless multiple concentric grids needs more explanation.
The inner diameter is not an exact value,
therefore you should start with generating the outer grid.
The screenshot has the second inner circle of red dots selected.
The dialog on the right shows the properties of the group.
The status line at the bottom shows the number of dots on the circle, 
annotated with a red circle.
The diameter of the selected circle of red dots
(annotated with a red circle at the right of the screen shot)
is used as outer diameter 
(annotated with a red circle at the left of the screen shot) 
for the green grid with less dots per circle.
![https://raw.githubusercontent.com/wiki/jo-pol/DiBL/polar-images/example.png](https://raw.githubusercontent.com/wiki/jo-pol/DiBL/polar-images/example.png)

The ratio of dots between the green and red grid in the example is 2:3.
This difference could for example be bridged with asymmetrical spiders,
in this case four legs on the inside, six on the outside.

![https://raw.githubusercontent.com/wiki/jo-pol/DiBL/polar-images/asym-spider.png](https://cdn.rawgit.com/wiki/jo-pol/DiBL/polar-images/asym-spider.png)


# Merge grids

The [math] is an approximation, so you might see tiny inaccuracies.

[math]: https://github.com/jo-pol/DiBL/pull/5/files#diff-326bb6c119212f45e228f5e0516187e3

For a grid with a 90° angle, you can merge two grids with 45°. 
Generate the same grid twice, the second time with a slightly smaller outer diameter.
The diameter of the second circle from the outside is the new outer diameter.
The screenshot uses different colors to show the effect.

Click the screenshot to zoom in.  
![https://raw.githubusercontent.com/wiki/jo-pol/DiBL/polar-images/90degrees.png](https://raw.githubusercontent.com/wiki/jo-pol/DiBL/polar-images/90degrees.png)

For a honeycomb grid you can cover one grid, with a similar one in white.
We have at least two variants:
*  both 30° and divide the number of dots by two for the second grid
*  first 60°, second 30° and divide the number of dots by three
![https://raw.githubusercontent.com/wiki/jo-pol/DiBL/polar-images/honeycomb.png](https://cdn.rawgit.com/wiki/jo-pol/DiBL/polar-images/honeycomb.png)


# Java based versions

The Java [proof of concept] in DiBL is a stripped version of the stand alone Java version
in the [BobbinWork] project, the interface of this [old] generator might be challenging.

[proof of concept]: https://github.com/jo-pol/DiBL/tree/master/standalone/grids/dibl-polar
[BobbinWork]: https://github.com/jo-pol/bobbinwork
[old]: http://web.archive.org/web/*/https://bobbinwork.googlecode.com/files/bwpGrid-rel-2.0.115.jar
