This page tells you settings & notes for importing stuff into UE + How to export stuff from blender to make it work in UE.<br>

# Blender Workspace
- If you are making item, you may want to use <a href="https://github.com/yozozchomutova/AstroModdingKit/blob/master/RawAssets/palette_exo_modern_diffuse.png">main game texture<a/> for later UV mapping.
- If you are making resource or any kind of simple item and you want that slot model, you can take it from <a href="https://github.com/yozozchomutova/AstroModdingKit/blob/master/RawAssets/resource_nugget_compound_mesh.glb">compound model</a> or <a href="https://github.com/yozozchomutova/AstroModdingKit/blob/master/RawAssets/empty_t1_resource.blend">slot alone</a>.
- If you want get power slot and platform slot models, you can get it from <a href="https://github.com/yozozchomutova/AstroModdingKit/blob/master/RawAssets/base_platform_t3_a.glb">platform model</a>.

# Simple Mesh (Blender -> UE)
## Blender Export
Select you mesh/es you want to export.

File -> Export -> As .FBX:
- **Include**
  - **Selected Only** - True

## Unreal Engine Import
Simply import .FBX.<br>
**Very Important:** Once imported, open that mesh in UE and scroll down, you have to uncheck those parameters:
- **Navigation**
  - **Gather Convex Geometry** - False
  - **Create on Client** - False
  - **Is Dynamic Obstacle** - False

Otherwise, it will result in game crashes during loading.

# Skeletal Rigged Mesh (Blender -> UE)
## Blender Export
Select Armature.

File -> Export -> As .FBX:
- **Include**
  - **Selected Only** - True
- **Geometry**
  - **Apply Modifiers** - False
- **Armature**
  - **Add Leaf Bones** - False
- **Bake Animation** - False

## Unreal Engine Import
<TODO>

# Animation (Blender -> UE)
It's a bit tricky here and even I don't if this is the best solution (probably not), but it works.<br>

## Making animations
In your layout switch window to **Animation -> Dope Sheet** and there switch it to **Action Editor**. From there you will create actions and make animations based on keyframes (every action = animation sequence file in UE).

![image](https://github.com/user-attachments/assets/e360d8d6-8542-4609-86aa-8c6f01e4bb54)

## Blender Export
In blender you deselect everything. If you want to export single action animation, you must have it selected in your **Dope Sheet Action Editor**.

File -> Export -> As .FBX:
- **Include**
  - **Selected Only** - True
- **Bake Animation** - True
  - **NLA Strips** - False
  - **All Actions** - Depends if you want to export one current selected animation or all animations at once.

## Unreal Engine Import
Just simply import .FBX and all animation sequences contained in FBX should appear.

# Image (___ -> UE)
No special settings needed. Just import it in file format UE supports.

# Sound (___ -> UE)
For importing and using your custom sound, you don't need **WWise**. Just use corret sound file format that UE supports.