# Creating new resource
I'll be creating **dirt** resource as an example. It will be obtainable using **Soil Centrifuge**.

Create new blueprint using **CanisterResource** (there is also **BoxedResource**, I don't know what are differences, smelted/composited resources are using this parent).

You will need to create/import these files:
- Resource Item Type (**Dirt**) - Uses **.../ItemType/CanisterResource** parent blueprint.
- Resource icon (**ui_icon_nug_dirt**) - Use reference or create & import your 256x256 image (white/transparent only).
- Resource Nugget (**ResourceNugget_DirtMesh**  + **MI_Resource_Nugget_Build_Dirt**) - Use reference or <a href="https://github.com/yozozchomutova/AstroModdingKit/wiki/Resources-(Nuggets)#creating-new-nugget">create your own nugget mesh</a>.
- Resource Physical Form (**ResourceNugget_Dirt**, this one is actually placed in **.../Items/Nuggets/**, not in my mod folder) - Currently there's no way to create this through new blueprint in UE, rather take already existing nugget resource. (in my case this was **".../Items/Nuggets/NewResourcesPlaceholder/ResourceNugget_Wolframite.uasset + .uexp"**, that I've copied to my mod folder inside **/Content/Items/Nuggets/**. I've also created blueprint in UE (using **ResourceNuggetFlecks** as parent) in the same path location to create reference to resource). 

Your files should be set like that:

image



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