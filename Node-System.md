### Table of Contents:
* ### [Basics](https://github.com/RustMapMaking/Rust-Map-Editor-Unity/wiki/Node-System/#basics-1)     

* ### [Nodes](https://github.com/RustMapMaking/Rust-Map-Editor-Unity/wiki/Node-System#nodes-1) 

## Basics
### Opening a graph
The Node Graphs can be found in the Assets directory of Unity, in the NodePresets folder.
To open one, simply double click.

Alternatively a Node Graph can be opened through the Tool/Generation tab of Rust Map Editor window.

![Node Preset Menu](http://puu.sh/DHAKM/7893907739.png)

### Graph Preferences
The Node Graphs have preferences the user can change, including autosave. To navigate to the preference menu, simply right click anywhere on the graph, and click preferences.

![Preferences](http://puu.sh/DHAQr/6902f96774.png)

![PreferenceMenu](http://puu.sh/DHAR3/6c84306f97.png)

## Nodes
### Start Node
![StartNode](http://puu.sh/DHAMK/6cf6caf0ce.png)

The StartNode handles the drop in for the functions in the Node System.

If no StartNode is found in the graph, when the graph is run nothing will happen as it cannot find a StartNode.

The StartNode needs to be connected to a node, which then becomes the first node in the series to be run.

### Textures Node
![TexturesNode](http://puu.sh/DHANL/571d3119d1.png)

The TexturesNode handles the Texture to be painted by any of the Paint Nodes. 

The TexturesNode needs to be connected to a Paint Node, else when it is run it will not paint, and skip to the next node in the graph.

### Paint Height Node
![PaintHeightNode](http://puu.sh/DHAUE/5542cc0707.png)

The PaintHeightNode will paint the terrain within the range selected with the texture inputted in by the TexturesNode. 
It also has the option to blend the texture out gradually, based on how close it is to the solid height range.