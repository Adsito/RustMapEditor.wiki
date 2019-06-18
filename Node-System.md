# Node System

### Table of Contents:
* ### [Basics](https://github.com/RustMapMaking/Rust-Map-Editor-Unity/wiki/Node-System/_edit#basics-1)     

* ### [Nodes](https://github.com/RustMapMaking/Rust-Map-Editor-Unity/wiki/Node-System#nodes-1) 

## Basics

## Nodes
### Start Node
The StartNode handles the drop in for the functions in the Node System.

If no StartNode is found in the graph, when the graph is run nothing will happen as it cannot find a StartNode.

The StartNode needs to be connected to a node, which then becomes the first node in the series to be run.

### Textures Node
The TexturesNode handles the Texture to be painted by any of the Paint Nodes. 

The TexturesNode needs to be connected to a Paint Node, else when it is run it will not paint, and skip to the next node in the graph.