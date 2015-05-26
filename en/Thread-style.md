[Inkscape](http://inkscape.org/) has or refers to plenty of user guides and tutorials.
This page describes one of the DiBL plug-ins that changes the color and/or width of a thread in a diagram.

# Preparations

Install [InkScape](http://www.inkscape.org/en/download/ ), add the DiBL [extensions](../Install-Inkscape-Extensions) and [generate](http://jo-pol.github.io/DiBL/grounds/)
a diagram or download one of the samples.

##  Get rid of the background


<a href="https://cdn.rawgit.com/wiki/jo-pol/DiBL/images/base-tile-background.png"><img align="right" src="https://cdn.rawgit.com/wiki/jo-pol/DiBL/images/base-tile-background-thumb.png" ></a>

Though faint, the background shows how gaps in threads are created:
a dot sits between thread in the background and the thread in the foreground. 
Without the background it is easier to select a thread segment in the diagram.

Use the node tool to select the background in the base tile and delete it.

##  Get rid of the clones and groups

<img align="right" src="https://cdn.rawgit.com/wiki/jo-pol/DiBL/images/TilesUngrouped.png">

The generated diagrams makes heavy use of clones and groups, these cause unexpected effects, so get rid of them.
Select everything on the page: CTRL-A or _edit - select all_.
The status bar shows the number of selected groups, clones and other things.
Unlink (SHIFT-ALT-D or _edit - clone - unlink_) and ungroup (SHIFT-CTRL-G or _object - ungroup_)
until the status bar only shows other things.
The clutter of bounding boxes shows that each dot and line segment is selected as an individual object.

![](https://cdn.rawgit.com/wiki/jo-pol/DiBL/images/ungroup-toolbar.png)



# Apply color to the threads


In the crowded diagram, selecting a segment of a thread is easier with the node tool (F2), 
it briefly highlights the segment under the mouse.
The screen-shot below shows two changed threads and 
a segment prepared to paint the rest of the thread green.
The opened menu shows in the title bar how to get the dialog. 
You can keep the dialog open while selecting another segment.

![](https://cdn.rawgit.com/wiki/jo-pol/DiBL/images/ColorTiledThread.png)

