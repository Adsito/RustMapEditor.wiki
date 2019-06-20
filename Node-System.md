### Table of Contents:
* ### [Basics](#basics-1)     

* ### [Nodes](#nodes-1) 

# Basics
### Creating/Opening
Node Graphs can be created, and opened in the Tools/Generation tab of the Rust Map Editor window.
To create a new graph, click the + button on the list, and a new graph will be created and populate the list.

To open a graph, in the same list click the open button. You can also run a graph from here if desired.

![Node Preset Menu](http://puu.sh/DHAKM/7893907739.png)
### Renaming/Deleting
Renaming and deleting graphs is handled inside the graph window, in the graph's toolbar. You can also run a graph from this toolbar.

![Graph Toolbar](http://puu.sh/DHB4M/e1f0986d7f.png)

### Graph Preferences
The Node Graphs have preferences the user can change, including autosave. To navigate to the preference menu, simply right click anywhere on the graph, and click preferences.

![Preferences](http://puu.sh/DHAQr/6902f96774.png)

![PreferenceMenu](http://puu.sh/DHAR3/6c84306f97.png)

# Nodes
## Core Nodes
### Start Node
![StartNode](http://puu.sh/DHAMK/6cf6caf0ce.png)

The StartNode handles the drop in for the functions in the Node System.

If no StartNode is found in the graph, when the graph is run nothing will happen as it cannot find a StartNode.

The StartNode needs to be connected to a node, which then becomes the first node in the series to be run.

### Textures Node
![TexturesNode](http://puu.sh/DHANL/571d3119d1.png)

The TexturesNode handles the Texture to be painted by any of the Paint Nodes. 

The TexturesNode needs to be connected to a Paint Node, else when it is run it will not paint, and skip to the next node in the graph.

## Paint Nodes
### Paint Height Node
![PaintHeightNode](http://puu.sh/DHAUE/5542cc0707.png)

The PaintHeightNode will paint the terrain within the height range selected with the texture inputted in by the TexturesNode. 
It also has the option to blend the texture out gradually, based on how close it is to the solid height range.

### Paint Slope Node
![PaintSlopeNode](http://puu.sh/DIpgi/452b998b84.png)

The PaintSlopeNodewill paint the terrain within the slope range selected with the texture inputted in by the TexturesNode. 
It also has the option to blend the texture out gradually, based on how close it is to the solid slope range.