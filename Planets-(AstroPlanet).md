**Actor/SolarBody/AstroPlanet** - Actor that represents planet. All planets Terran, TerranMoon, ..., Radiated inherits from this (Files such as: /Content/Planets/PlanetAssets/T2_Planet_XXX). You can also create your custom planet from this.

## AstroPlanet properties
- **Center Origin** - Check this.

### SolarBoddy subproperties
- **Orbiting Body Name** - Sun, T2_Planet_Terran, ...
- **Name** - Your planet name
- **Tooltip subtitle** - 
- **Tooltip description** - 
- **World size** - Maximum size/border of planet.
- **Gravity** - 10.0 seems reasonable.
- **Day Length** - 
- **Seconds per skybox revolution** - *? idk, I just set -180 there like some other planets do ?*
- **Orbit distance** - 

## Default Voxel Volume component properties
- **Volume radius** - *? Should be = World Size * 2 ?*
- **Highest detail radius** - Rendering/performance stuff from distance.
- **LODCascade scale** - Rendering/performance stuff from distance. 
- **Material Palette** - Assign your own created Material Palette object.
- **Global Biome -> Base Volume Radius** - Radius of base spherical voxel terrain.
- **Global Biome -> Topsoil depth** - *? Idk, just put 0,08 here ?*
- **Global Biome -> Bounded Modifiers** - 
- **Surface Biomes -> ** - 
- **Crust Biomes -> ** - 
- **Mantle Biomes -> ** - 
- **Core Biomes -> ** - 

Surface, Crust, Mantle, Core biomes currently won't work because they require Voxel Functions (telling where and how to spawn biomes and terrain height) defined in the .exe file. Currently not possible, unless you do some reverse engineering.

## [1] Create new AstroPlanet actor
Create new actor and define values as mentioned above. Create also new Material Palette (which is UObject, you can create it from script or you can directly copy mine: https://github.com/yozozchomutova/AstroModdingKit/blob/master/Content/Mods/Yzch/PlanetTest/NewPlanet_Palette.uasset) and create your palette entries. First one should be named "Base01", which defines material of your Global Biome voxels/terrain. Assign your Material Palette into your AstroPlanet actor.

## [2] Planet Spawner
AstroPlanet actors are always serialized during saving game. This is important to know, since you need to spawn planet only once (when new game is created). Otherwise you'll end up with multiple planet instances every time you load existing save. Add your PlanetSpawner actor to PersistentActors metadata.

<img width="1270" height="300" alt="image" src="https://github.com/user-attachments/assets/c15d8370-555d-4443-a303-dcf4c6b8f48d" />

## Hard UE limits
When it comes to generating terrain/caves/objects, this becomes very limited. Generating such stuff works through C++ code in .exe game, which we can't get access through. So, another a bit ugly way to do this is by manually sculping terrain using **"Do Deform**" blueprint node. This can be used as one time process (for new save), game remembers sculped terrain afterwards. But this greatly increases save game file (bigger planet = bigger changes = bigger file size), because game takes this as "player modified" terrain and not generated through their C++ code.

## Fog, atmosphere, clouds
TBA

## Adding hills
TBA

## Painting hills
TBA

## Natural landing spots
TBA */Game/Exploration/NaturalLandinPad_C is used inside ??SurfaceModifier??*

## Adding resource ores
TBA - *Yet to discover. AstroFoliageType - defines ItemType, mesh and other properties for ore deposit. 1 instance for every resource/deposit type, AstroFoliageActor - One for every planet, has array of AstroFoliageType and its probably responsive for all the ore/grass spawning except puzzles and hazards. AstroInstancedStaticMeshComponent - Actor gradually spawning and despawning as players moves around. Represents multiple meshes (e.g. ores) on one place.*