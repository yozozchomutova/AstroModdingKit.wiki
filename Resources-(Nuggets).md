# Creating new resource
I'll be creating **dirt** resource as an example. It will be obtainable using **Soil Centrifuge**.

Create new blueprint using **CanisterResource** (there is also **BoxedResource**, I don't know what are differences, smelted/composited resources are using this parent).

You will need to create/import these files:
- Resource Item Type (**Dirt**) - Uses **.../ItemType/CanisterResource** parent blueprint.
- Resource Physical Item (**ResourceNugget_Dirt**) - Uses **.../** parent blueprint.
- Resource icon (**ui_icon_nug_dirt**) - Use reference or create & import your 256x256 image (white/transparent only).
- Resource Nugget (**ResourceNugget_Dirt_Mesh**  + **MI_) - ...

![image](https://github.com/user-attachments/assets/4a2267f4-c988-4eaf-9355-7f2cc32dbe85)



# Creating new resource (Gas)
*TODO*

# Creating new ore deposit
| NOTE: Currently there's no simple way for spawning deposits on your own locations with own settings. You can only replace already existing deposits. |
| - |

*TODO*

# Creating new nugget
3 things to create new nugget:
- Material instance
- Mesh

![image](https://github.com/user-attachments/assets/4c4a1ca9-910d-4b92-b5c8-298e6ea034ad)

*TODO*