# Creating new resource
| **Before you start** you have to download and replace first <br>1. https://github.com/yozozchomutova/AstroModdingKit/blob/master/Content/Items/ResourceBundleNuggets.uasset and then<br>2. https://github.com/yozozchomutova/AstroModdingKit/blob/master/Content/Items/Nuggets/ResourceNuggetFlecks.uasset. In original modding kit has incorrect AssetGUID, which makes game crash/or resource not work when using from it, this one is fixed. |
| - |
### Create assets
I'll be creating **Uranium** resource as an example. It will be obtainable using **Soil Centrifuge**.

Create new blueprint using **CanisterResource** (there is also **BoxedResource**, I don't know what are differences, smelted/composited resources are using this parent).

| File type | File name | Description |
| :---: | :---: | --- |
| BP: /ItemType/CanisterResource | Uranium | Just a basic item type for your resource. |
| BP: /Nuggets/ResourceNuggetFlecks | ResourceNugget_Uranium | Physical representation of your resource. |
| Image Asset | ui_icon_nug_uranium | OPTIONAL - Icon for your uranium. (.png, 256x256, use only transparent/white colors) |
| 3D model Asset | ResourceNugget_UraniumMesh | OPTIONAL - 3D mesh for your resource. |
| Material: /M_Nugget_DualColor_Gradient_Build | MI_resource_nugget_build_uranium | OPTIONAL - Material/coloring for your resource nugget. |

**CanisterResource, ResourceNuggetFlecks** has to be created new. On the other hand you don't have to create your own: **Image icon, 3D model, maaterial** are optional, but you have to use references to already existing ones.<br>
For creating 3D model nugget asset, scroll a bit down for guide - **"Creating new nugget model"**.

### Configuring
Open **Uranium** (<a href="https://github.com/yozozchomutova/AstroModdingKit/wiki/Item-Type-(Blueprint)">Item Type</a> blueprint) and set:
- **Is Unrepackeable**: True
- **Pickkup Actor**: Resource physical form. (In my case It's **ResourceNugget_Uranium**)
- **Catalog Data**: Item Catalog Data (Is Creative only -> True, Base Item Type -> Compound)

and other variables are up to you, don't forget to set:
- **Widget Icon**
- **Control Symbols -> Name**
- **Control Symbols -> All Caps Name**
- **Control Symbols -> Tooltip Subtitle**

Open **ResourceNugget_Uranium** (<a href="https://github.com/yozozchomutova/AstroModdingKit/wiki/Physical-Item-(Blueprint)">PhysicalItem/Canister Resource</a> blueprint) and set:
- **StaticMesh (Inherited) -> Static Mesh**: Your model (e.g. "ResourceNugget_UraniumMesh") or reference (e.g. "ResourceNugget07_static")
- **StaticMesh (Inherited) -> Materials -> Element (0)**: Your model (e.g. "MI_resource_nugget_build_uranium") or reference (e.g. "...")

(If you created your own Material) Open **MI_resource_nugget_build_uranium** is simple task aswell. You will just play with the values. (You should leave Fullness and Fill Offset on 1 by default)

![image](https://github.com/user-attachments/assets/850d0fae-00ec-4e1d-8dba-d09e7aa9b4a4)

### Integrating and testing
Don't forget to integrate your resource (**Uranium** into **.../MasterItemList**) to game. For spawning I recommend **AstroControl** by **GDutch** to spawn your resource, if you don't have any other way.

Now it's up to you how resource will be obtainable.

*Yes It's dirt, since this guide was written with Dirt resource first. But normally there would be Uranium.*
![image](https://github.com/user-attachments/assets/05e8627f-bbb4-4344-bedd-2d99e7af71ff)

# Creating new resource (Gas)
*TODO*

# Creating new ore deposit
| NOTE: Currently there's no simple way for spawning deposits on your own locations with own settings. You can only replace already existing deposits. |
| - |

*TODO*

# Creating new nugget model

## Model preparation
Using FModel export for example compound 3D model (located **/Content/Items/Nuggets/Buildable/ResourcNugget08_static**) as starting point. Then import it to the blender or any other program you are using for modelling. As material assign texture image - evo modern.

Go to edit mode and remove all compound nuggets/cells or separate them from slot vertices. (You can use compound nuggets to help you with sizing)<br>
Everything you make will be inside that slot mesh, don't create any new meshes.

![image](https://github.com/user-attachments/assets/914b426b-f564-43c4-9960-8d3ab63c1a16)

And you're ready for creating new nuggets, but before that It's important to understand how nuggets work generally.

## How nuggets works
Visibility of every single nugget is controlled by item **Fullness** item property (you can see that parameter in nugget material instance aswell).<br>
Fullness in material is something like vertical position of color/transparency border, 1 = full up/color/all nuggets visible, 0 = full down/transparency/all nuggets invisible. (Fullness of 0.8 will give bottom 80% of color and 20% in upper part will be transparency).<br>
All nuggets/cells have their own individual UV map and all of their vertices are flattened. They are sorted, so the top one is first bit (dssappears as first) and bottom is last bit (disappears as last).

![image](https://github.com/user-attachments/assets/6b7f3685-46ba-4959-a045-68cda2b281f6)

Example: Once you put resource into Smelting Furnace, **Fullness** will gradually go down (from 1 to 0) and in texture transparency will go from top to bottom. Here's image of how **Fullness** of 0.8 would look like:

![image](https://github.com/user-attachments/assets/1bf45cc0-dae4-4236-83fe-613cc042bd3b)

## Assembling new nuggets
Now you make your first nugget shape (in my case It's cone) and once you're done, you generate UV maps, flatten It's UV vertices and place it somewhere at the bottom. (Also don't make it too wide, fit it inside the borders)

![image](https://github.com/user-attachments/assets/c14479ac-09cf-49e9-9ae8-12db01587734)

Duplicate nugget shape and always move their UV maps (make space between them by +0.01 for example)<br>
Repeat until you're done.

![image](https://github.com/user-attachments/assets/4986f5fd-6dc7-4710-90ec-d3a167b6b7cb)

![image](https://github.com/user-attachments/assets/458961b5-f3e7-452d-9816-5f9492729283)

Now, last thing that needs to be done, is to take all UV maps from our nuggets and scale them on Y axis to cover whole fullness area.

![image](https://github.com/user-attachments/assets/423aaa3d-bd03-40f5-a772-49756949d414)

If you are done like this, you can now export your model (for Blender users, select your mesh and then export as .FBX with **Selected Only** box checked) and import it to unreal engine.

You can use that to <a href="https://github.com/yozozchomutova/AstroModdingKit/wiki/Resources-(Nuggets)#creating-new-resource">create resource</a> or any other item as you wish.