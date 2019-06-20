# Table of Contents:
* ## [Basics](#basics-1)     

* ## [Nodes](#nodes-1)
     * ### [Core Nodes](#core-nodes-1) 
     * ### [Paint Nodes](#paint-nodes-1)
     * ### [Function Nodes](#function-nodes-1) 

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

Paint nodes are nodes that can be used to directly paint the terrain.

**Paint Nodes can be identified by their purple tints.**

### Paint Height Node
![PaintHeightNode](http://puu.sh/DHAUE/5542cc0707.png)

The PaintHeightNode will paint the terrain within the height range selected with the texture inputted by the TexturesNode. 

**A solid texture is applied in the range highlighted in bold.**

It also has the option to blend the texture out gradually, based on how close it is to the solid height range.

### Paint Slope Node
![PaintSlopeNode](http://puu.sh/DIpgi/452b998b84.png)

The PaintSlopeNode will paint the terrain within the slope range selected with the texture inputted by the TexturesNode.

**A solid texture is applied in the range highlighted in bold.**
 
It also has the option to blend the texture out gradually, based on how close it is to the solid slope range.

### Paint Layer Node
![PaintLayerNode](http://puu.sh/DIpja/8314aef039.png)

The PaintLayerNode paints the entire layer with the selected texture inputted by the TexturesNode.

### Copy Texture Node
![CopyTextureNode](http://puu.sh/DIpl4/1068d87b1d.png)

The CopyTextureNode will copy the texture selected in the nodes dropdown menus, and paints the texture inputted by the TexturesNode wherever the copied texture is located.

### Paint River Node
![PaintRiverNode](http://puu.sh/DIppF/6313a9bba3.png)

The PaintRiverNode paints the terrain wherever the water layer is above 500 in height. If the above terrain box is ticked, it will only paint wherever the water layer is above 500 in height and above the terrain in height.


### Conditional Paint Node
![PaintConditionalNode](http://puu.sh/DIt2K/ea3c3b6ec5.png)

The PaintConditionalNode paints the terrain if all the conditions that are set below are met. If not all conditions are met, it will move on to the next position on the terrain.

Note: The more conditions set especially on maps 4k in size and up take longer to process.

## Function Nodes

**Function Nodes can be identified by their cyan tints.**

### Clear Nodes
![ClearNodes](http://puu.sh/DIpx3/6e4b33e4ed.png)

The 2 ClearNodes clear the inputted Alpha or Topology layer, wiping over them and painting with the inactive texture.

ClearLayer will only clear the Topology layer currently selected, if you need to clear all the topology layers then use ClearAllLayers. ClearAllLayers will also work for the Alpha layer, although it is redundant due to the Alpha layer not having any sublayers.

### Invert Nodes
![InvertNodes](http://puu.sh/DIpAK/1524d83352.png)

The 2 normal InvertNodes invert the inputted Alpha or Topology layer, swapping the active and inactive textures around.

InvertLayer will only clear the Topology layer currently selected, if you need to invert all the topology layers then use InvertAllLayers. InvertAllLayers will also work for the Alpha layer, although it is redundant due to the Alpha layer not having any sublayers.

![InvertHeightmapNode](http://puu.sh/DIpDd/ece43d67e3.png)

The InvertHeightMapNode simply flips the heightmap in on itself.
