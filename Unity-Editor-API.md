# Table of Contents
* [Accessing Map Data]()
* [Saving Map Data]()

## Accessing Map Data
* [Texture Maps]()
* [HeightMaps]()
* [WaterMaps]()
 
### Splat Maps
Splatmaps are split up into 4 different types. These types are:

     Ground, Biome, Alpha and Topology

The Splatmaps are stored as 3 Dimensional float arrays, located in the LandData class. The first two dimensions are the x and y coordinate, the third dimension contains the texture integer. The sum of all of the textures should equal 1f.

The texture integer represents a texture, the texture it equals can be found in the corresponding TerrainSplat/TerrainBiomeclass. The Alpha and Topology textures simply equal active or inactive, and should only have one of the textures set to 1f.


     
**Ground Textures**

Ground Textures are stored in the LandData class, named as groundArray.