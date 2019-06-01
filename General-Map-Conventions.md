# Terrain
### The 4 Physical Terrain Layers:
[Ground](https://github.com/RustMapMaking/Rust-Map-Editor-Unity/wiki/General-Map-Conventions/_edit#ground)

[Biome](https://github.com/RustMapMaking/Rust-Map-Editor-Unity/wiki/General-Map-Conventions/_edit#biome)

[Alpha](https://github.com/RustMapMaking/Rust-Map-Editor-Unity/wiki/General-Map-Conventions/_edit#alpha)

[Topology](https://github.com/RustMapMaking/Rust-Map-Editor-Unity/wiki/General-Map-Conventions/_edit#topology)
## Ground
The Ground Layer handles cosmetic textures. This is the flat texture painted onto the terrain. This also includes foliage type displayed on the terrain such as grass, flowers, etc.

Ground Types:
* Dirt
* Forest
* Grass
* Gravel
* Rock
* Sand
* Snow
* Stones

## Biome
Biomes handle a variety of attributes including:
* Character Temperature
* Tree type/model
* Foliage type/model
* Ore Type Spawning
* Collectable Resource Spawning
* Collectable Food Spawning

Although some changes are purely cosmetic, biomes have influence on the gameplay of your map. Having your whole map "Arctic" biome will result in no food/hemp spawns on your map. Keep this in mind when working with your Biome layer. You should try and include all types of Biomes in your map.

Biomes:
* Arid
* Temperate
* Tundra
* Arctic

All Biomes are painted onto the same layer and therefore cannot be combined/stacked.

## Alpha
The "Alpha Layer" is the transparency layer that determines if the cosmetics of the terrain layer are switched On or Off. Meaning the texture on the terrain layer is made transparent to allow for entry/exits through this layer for circumstances such as Caves and Monuments. This does not impact the physical properties of the terrain layer.

Example: Gas Station has an underground ditch inside the monument with an underground cave. Instead of modelling the terrain layer to fit around this ditch you apply the Alpha layer to just erase the terrain within the area that the intrusion covers.

If you do not apply the Alpha layer you will end up falling through the terrain into the ditch and be under the terrain.
 
Monuments/Prefabs handle the physical collision for the terrain layer. So adding Alpha to an area without one of these prefabs will result in a see-through hole that you can stand on and not fall through.

## Topology
Topologies represent the zones where a map will autospawn items, vehicles, loot and resources. There is 31 different topology layers that you can edit.

Topologies:
* Field 
* Cliff      
* Summit     
* Beachside  
* Beach    
* Forest     
* Forestside 
* Ocean      
* Oceanside  
* Decor      
* Monument   
* Road       
* Roadside   
* Swamp      
* River      
* Riverside  
* Lake       
* Lakeside   
* Offshore   
* Powerline  
* Runway     
* Building   
* Cliffside  
* Mountain   
* Clutter    
* Alt        
* Tier0      
* Tier1      
* Tier2      
* Mainland   
* Hilltop    