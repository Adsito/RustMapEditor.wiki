### Table of Contents:
* [Installation](https://github.com/RustMapMaking/Rust-Map-Editor-Unity/wiki/Unity-Editor-Guide#installation)
* [Navigating Unity](https://github.com/RustMapMaking/Rust-Map-Editor-Unity/wiki/Unity-Editor-Guide#navigating-unity)
* [Navigating the Editor](https://github.com/RustMapMaking/Rust-Map-Editor-Unity/wiki/Unity-Editor-Guide#navigating-the-editor)
* [Terrain Tools](https://github.com/RustMapMaking/Rust-Map-Editor-Unity/wiki/Unity-Editor-Guide#terrain-tools)
* [Prefab Tools](https://github.com/RustMapMaking/Rust-Map-Editor-Unity/wiki/Unity-Editor-Guide#prefab-tools)


## Installation:
1. [Download Unity Hub](https://public-cdn.cloud.unity3d.com/hub/prod/UnityHubSetup.exe)
2. Download the latest version of the Unity Editor in UnityHub. Inside of UnityHub, navigate to the Installs tab, and click add. The latest version of Unity will be located at the top of the list. Once selected, click next and then done. You do not need to add any packages.

![UnityHubMenu](http://puu.sh/DHBrz/6a31bfd03b.png)
![Versions](http://puu.sh/DHBpS/5613e9ef1a.png)
![Packages](http://puu.sh/DHBqf/8be49d05e1.png)

3. [Download the Editor](https://github.com/RustMapMaking/Rust-Map-Editor-Unity/releases)
4. Unzip the file to a place on your PC.
5. In Unity Hub, click open in the top right and select the Rust-Map-Editor-Unity-master folder.

![Hub](http://puu.sh/DHBtT/061cd673f5.png)

6. Open the project from the projects tab in Unity Hub.
7. If you are updating a previous install of the editor, simply delete the old editor folder and re-export the zip file to the same location.

## Navigating Unity:
* [Editor Basics Manual](https://docs.unity3d.com/Manual/LearningtheInterface.html)
* [Terrain Tools Manual](https://docs.unity3d.com/Packages/com.unity.terrain-tools@1.1/manual/)
* [Prefab Tools Manual](https://docs.unity3d.com/Manual/Transforms.html)

## Navigating the Editor:

### 1) Opening the Project
Open Unity Hub, and click the project name to launch Unity and into the project.

### 2) Loading a Map
![RustMapEditor](http://puu.sh/DHBvg/4fe59f05ff.png)

On the top of the screen you will see a button called Rust Map Editor, this will open up a dropdown. All editor tools will be found in either the main menu, or terrain tools for the terrain brushes. To load a map open the main menu and click load map.

### 3) Editing Map Features
Again with Menu selected you can switch between editing different map features. The dropdown list will contain Ground, Biome, Alpha, and Topology. Simply select a feature you would like to edit and then click on `Land` in the Hierarchy. From there you will see the Terrain component on the right side in the Inspector. Changing the terrain height will change the heightmap no matter which feature you are editing. To change features go to the texture painting tool on the terrain options. Depending on which feature you are editing there will be different textures available to use.

<b>What are the different features you can edit?</b>
- <b>Ground</b>: The ground textures you see when walking around in game. (Sand, dirt, rock, grass, etc.)
- <b>Biome</b>: Affects how the ground textures are coloured and what type of foilage spawns. (Arid, Arctic, Tundra, Temperate)
- <b>Alpha</b>: Makes parts of the map invisible. This is used for cave entrances and underground tunnels. Basically anything you need to punch a hole in the map for.
- <b>Topology</b>: One of the most fun features to mess with. This controls quite a few things and I haven't messed around with all of them yet. With this you're able to flag certain areas and control what happens there. For instance areas marked beach will spawn boats and count as spawn points for naked. Setting areas to `RoadSide` will make them spawn road loot.
	- <b>List of Topologies</b>: `Field`, `Cliff`, `Summit`, `Beachside`, `Beach`, `Forest`, `Forestside`, `Ocean`, `Oceanside`, `Decor`, `Monument`, `Road`, `Roadside`, `Swamp`, `River`, `Riverside`, `Lake`, `Lakeside`, `Offshore`, `Powerline`, `Runway`, `Building`, `Cliffside`, `Mountain`, `Clutter`, `Alt`, `Tier0`, `Tier1`, `Tier2`, `Mainland`, `Hilltop`


### 4) Using Prefabs
Prefabs are shown in the editor as white cubes. Prefabs also have an option to load them from the game files if required.

#Note: 
- Warning: Unity will use a lot RAM if you load prefabs from the game files. So don't attempt to load prefabs with any unsaved changes.
	
### 5) Rotating Maps
	- Rotate Clockwise or Counterclockwise.
	- Rotate All Splatmaps (Ground, Biome, Alpha, Topology), Prefabs, Paths and Heightmaps (Land and Water).
	- To rotate map, select MapIO and select either 'Rotate 90° or Rotate 270°'
	
### 6) Generating Layers
	- Generate certain Ground, Biome and Topology layers based on certain rules.
	
	Ground: 
	Sand = 0 - 502
	Rock = Slopes of 45° or higher
	
	Biome:	
	Arctic = 750 - 1000
	
	Topology: 
	Cliff = Slopes of 50° or higher
	Ocean = 0 - 498
	Offshore = 0 - 475
	Beach = 500 - 502
	Oceanside = 500 - 502
	Mainland = 500 - 1000
	Tier 0 = Bottom third of map
	Tier 1 = Middle third of map
	Tier 2 = Top third of map
	
### 7) Painting Layers
	- Paint layers based on height, slope, area and clear layers.
	- Paint any areas where the alpha is active with rock texture, to remove floating grass ingame.
	- Paint topologies, ground and biome layers if another layer has a selected texture.
		eg: Paint all snow textures with arctic or snow biomes.
	- Toggle blending within certain parameters in the Slope and Height tools.
	- Invert Topology and Alpha layers.

### 8) Copying Layers
	- Copy a texture from one layer, and paint it to another.
	  eg: For every Grass texture on the Ground map, paint the biome to be Temperate.
	- For topologies, copying and pasting will reference the active texture (The Green Texture)
	- You cannot currently copy the inactive topology layer, this will be fixed soon.
### Notes
- Maps need to be hosted on websites in order for other players to download them (You can use a local path if just testing on your own network)
- If you get a FileMismatch error that means you already have the file but it doesn't match the one on the server. To delete the copy of the map on your PC just open console in game by hitting F1 and look for the map file name it was trying to download. Then find it in this directory "C:\Program Files (x86)\Steam\steamapps\common\Rust\maps" and delete it. If you're still getting this error that means the server already has the map but it doesn't match the one being downloaded from the website. 
- Moving terrains around won't do anything. The editor will only export the heightmap.
- !Important! Water needs to be at 500. It can go over but if it's under 500 it will still count as water but look like land. Use the flatten option from the terrain editor to set it to 500.
- If you get a `NullReferenceException: Object reference not set to an instance of an object` error message you probably have water disabled. Select the `Water` object from the Hierarchy and in the Inspector select the checkbox by its name to enable it.
- Rust's alphamaps resolution can only go up to 2048, so maps made over 4096 in size will have less detail per tile as the heightmap will be twice the resolution.
- If the scene view camera clips through the terrain when too close, click on the terrain with Middle Mouse Button to have Unity refocus on the terrain and turn off clipping of the terrain.

## Terrain Tools:
[Terrain Manual](https://docs.unity3d.com/Packages/com.unity.terrain-tools@1.1/manual/)

## Prefab Tools:

[Prefab Tools Manual](https://docs.unity3d.com/Manual/Transforms.html)
