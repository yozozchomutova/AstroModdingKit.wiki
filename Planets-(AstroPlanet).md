**Actor/SolarBody/AstroPlanet** - Actor that represents planet. All planets Terran, TerranMoon, ..., Radiated inherits from this (Files such as: /Content/Planets/PlanetAssets/T2_Planet_XXX). You can also create your custom planet from this.

## AstroPlanet properties


## [1] Create new AstroPlanet actor


## [2] Planet Spawner
AstroPlanet actors are always serialized during saving game. This is important to know, since you need to

## Hard UE limits
When it comes to generating terrain/caves/objects, this becomes very limited. Generating such stuff works through C++ code in .exe game, which we can't get access through. So, another a bit ugly way to do this is by manually sculping terrain using **"Do Deform**" blueprint node. Luckily this is one time process (for new save), game remembers sculped terrain afterwards. But this greatly increases save game file (bigger planet = bigger changes = bigger file size), because game takes this as "player modified" terrain and not generated through their C++ code.

## Fog, atmosphere, clouds
TBA

## Adding hills
First you have to understand Voxel Editing.

## Painting hills
TBA

## Natural landing spots
TBA */Game/Exploration/NaturalLandinPad_C is used inside ??SurfaceModifier??*

## Adding resource ores
TBA - *Yet to discover. AstroFoliageType - , AstroFoliageActor - One for every planet, has array of AstroFoliageType and its probably responsive for all the ore/grass spawning except puzzles and hazards. AstroInstancedStaticMeshComponent - Actor gradually spawning and despawning as players moves around. Represents multiple meshes (e.g. ores) on one place.*