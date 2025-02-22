As mentioned before UAssetGUI allows you to read ***.uasset** files, but also it can write in it.<br>
Workspace is prepared, time to create some mods.

# Your first Mod folder
Each mod you are creating will have It's own folder. The main idea of our first mod, is to play with smelting furnace recipes. You'll learn how to work with UAssetGUI, add/remove/modify elements and It's structure.

Firstly, create new mod folder and name it in this format.

# Mod Folder Naming Format
Naming your main mod folder is important, it can result in error, if you name it incorrectly and try it to put into mod loader.<br>
`000-<mod_name>.<optional_author>-<version>_P`<br>
| Tag | Description |
| - | - |
| <mod_name> | Put your mod name, can be anything, just don't put space anywhere there. |
|<optional_author> | If you want to put your author name there, don't forget to put '**.**' character before. |
| \<version> | I highly recommend to use `X.X.X` format. As this is your first version of your mod, I recommend you to put `0.1.0` for now. Every time you want to publish update to your mod, you will just increase version number. If your mod is working reliably, I would recommend you set version to 1.0.0 and go on... |

In our case, we'll name our first mod "**000-SmelterRecipes-0.1.0_P**".

# Add metadata.json
Inside your mod folder create file "**metadata.json**". Take a look at <a href="https://github.com/yozozchomutova/AstroModdingKit/wiki/metadata.json---manifest.json#metadatajson-for-mod-loader">metadata explanation</a>, you don't have to read it now. Just copy **metadata content** below.

| IMPORTANT: Make sure you have file extensions enabled/visible in your file explorer. Otherwise your metadata might be named `metadata.json.txt` and result in error. |
| - |

**metadata.json content:**
``` JSON
{
    "schema_version": 2,
    "name": "Smelter Recipes",
    "mod_id": "SmelterRecipes",
    "author": "YourNickname",
    "description": "Mod changing some smelting furnace recipes.",
    "version": "0.1.0",
    "sync": "serverclient"
}
```
Save and close.

# Testing your blank Mod
Now you can pick whole mod folder (000-YourModName...) and drag it into **repack.bat**. It will generate ***.pak** file that can be dragged right into the Mod Loader.

![image](https://github.com/user-attachments/assets/6e145319-cb34-406c-bf88-fb63ea3f1b7d)

If you get error while adding mod, check your mod folder name and metadata.json or just ask for help on the discord server.<br>
Currently mod does nothing, so let's focus on that.

# Exploring game files
Go back to your modding workspace folder and you have that **/Astro-WindowsNoEditor/** folder that was already created in <a href="https://github.com/yozozchomutova/AstroModdingKit/wiki/00-Create-Workspace---*.pak-files#game-data-pak">previous tutorial</a>. Most of the time, you'll be interested in **/Astro/Content/**, it contains all game data. Textures, 3D Models, Sounds, Blueprints, etc.. But it doesn't contain components, those are in shipping executable, you can only access that by reverse engineering. Files you can find:
| Extension | Description |
| - | - |
| *.uasset, *.uexp | Actors, Bleuprints, Objects, Assets (Images, 3D Models, etc...) |
| *.umap | Levels, Scenes |
| *.uplugin | Unreal Engine plugins |

| **TIP:** Use <a href="https://github.com/yozozchomutova/AstroModdingKit/wiki#other-tools">FModel</a> for viewing textures, 3D models, etc. You can also export them. |
| - |

But because we want to modify smelting furnace recipe, let's search inside **.../Astro/Content/** folder for "**smelting**" word (FModel is better for searching, but file explorer is still good enough).<br>
If you're using file explorer, search for "**\*smelting**" instead. Without that '**\***' character you won't get all results.

Found anything? Do you see that "**ActorSmeltingFurnace.uasset**" coming from **Astro/Content/Items/DestructionItems/**?<br>
*(If no, then you've probably made mistake somewhere. Check again your typing and folder you're in or come ask for help on discord.)*

But as we all know, smelter is not destruction item, so that's not what we are looking for. Let's search different word now, for example "**smelt**". Now a lot more files should appear and uassets **SmelterOutputListItem.uasset**, **Smelter_Large.uasset** may fall into your eyes (from **/Astro/Content/Components_Large/**).

Now you know that file we are searching for is **SmelterOutputListItem**. 

| Some stuff are just not named as you may think at first. Another example is **Atrox**. In game files It's named as **Radiated**, if you search for **atrox** keyword, you'll probably find something that you're not really looking for. Another example: **Chemistry Lab** -> **Resource Combiner** in game files. Your best bet is to search for different keywords or look for references in files/assets that you think, your searched asset uses. Searching can be sometimes hard and time consuming proccess. You can also ask on discord, there can be people that already discovered the thing you are looking for and thus saving you lot of time and headeache. |
| - |

| You can use <a href="https://github.com/yozozchomutova/AstroModdingKit/wiki#other-tools">FModel</a> to export folder and all items in it into **.json** files. Then you can use **Visual Code** or something similar, open that folder and then search for words/string **in all files**. It's great way how to search for references and can save you lot of time. |
| - |

Great, now let's launch **UAssetGUI** and open **/Astro/Content/Components_Large/SmelterOutputListItem.uasset**. Since this is small file, go to topbar **View -> Expand All**, that will open all properties in **Export Data**. By clicking trough all items in there you will definitely see that list with 10 lements. (It's in **Export Data -> Default__SmelterOutputItemList_C -> 1 (1) -> ItemTypes (10)**). Now you're definitely familiar with these names. Before modifying, you can take a look on **UAssetStructuring**, otherwise there's one more important thing to do.

# Understanding UAssetGUI Structuring
![image](https://github.com/user-attachments/assets/2e2615b7-d647-4c79-bcd7-8931491b9234)

Every ***.uasset** will have same root structure (General Information, ..., Export Data). The most important ones are:
| Property | Description |
| - | - |
| Name Map | Containst list of all strings/texts that asset contains. |
| Import Data | Imports classes/scripts/other objects. |
| Export Information | List of all elements that are in Export Data. |
| Export Data | The most used one. You'll be modifying values in there. |

| WARNING: Currently I'm probably not good enough to explain you UAssetGUI that much, I would recommend to look for different guides on UAssetGUI (for example https://unofficial-modding-guide.com/posts/uassetmodding/), there are other guides on the internet. |
| - |

- Searching for texts can take long depending on file size. I would recommend **FModel** more for searching texts.

**Name Map:**
- In **Name Map**, once you change any string, changes will appear everywhere. It's better to rename strings in **Name Map** rather than anywhere else.
- If you type new string anywhere and hit **Save**, it gets generated inside **Name Map** automatically.
- Don't remove middle elements inside **Name Map**, it may ruin offsets and thus breaking whole file. Remove only last ones.
- **/Game/ = /Astro/Content/**. It's completely same folder, but under different name. Any string that starts with "/Game/..." means path and It's only mentioned in **Import Data**.

**Export Data:**
- **Export XXX (Default__**.. ..**_C)** is root component, you will find there components and their properties connected to it.
- Component variables that are **NOT** changed to something else than default, will **NOT** be visible. However you can simply add them and change value as you wish. You just need to know exact variable name and type.

# Overwriting game files
| Mod loader takes all your files and folders (except **metadata.json**) inside your mod folder and directly integrates/paste them into game's **.pak** file. You have to pay attention to file pathing. Files that already exist, will get overwritten and other files will just sit there, ignored if they are not referenced somewhere. As we know, game's **.pak** contains **/Astro/Content/** with game assets and **/Engine/...** (not important for us, but if you want to modify something in there, go for it). |
| - |

Some example for better undestanding:<br>
1. File will be overwritten:<br>
`/<GameFolder>/Astro/Content/Components_Large/SmelterOutputItemList.uasset`<br>
\+<br>
`/000-SmelterRecipes-0.1.0_P/Astro/Content/Components_Large/SmelterOutputItemList.uasset`

2. File **WON'T** be overwritten and will be ignored:<br>
`/<GameFolder>/Astro/Content/Components_Large/SmelterOutputItemList.uasset`<br>
\+<br>
`/000-SmelterRecipes-0.1.0_P/SmelterOutputItemList.uasset`

2. Folder **WON'T** be overwritten/cleared, mod loader only overwrittes files, but not folders:<br>
`/<GameFolder>/Astro/Content/Components_Large/SmelterOutputItemList.uasset`<br>
\+<br>
`/000-SmelterRecipes-0.1.0_P/Astro/Content/Components_Large/`

We found exact file and we found exact spot we want to modify. Now you can close UAssetGUI and create folders **pathing** like this:<br>
`/000-SmelterRecipes-0.1.0_P/Astro/Content/Components_Large/`

Now you copy (not move) that file (**SmelterOutputItemList.uasset AND ALSO SmelterOutputItemList.uexp**) into your newly created folder:<br>
`/000-SmelterRecipes-0.1.0_P/Astro/Content/Components_Large/SmelterOutputItemList.uasset` + `/SmelterOutputItemList.uexp`

Open **UAssetGUI** once again, now open **SmelterOutputItemList** SITTING INSIDE YOUR MOD (not from extracted astro .pak) and you'll head to **Export Data -> ItemTypes(10)** again.

| Now you can play with asset as you wish. Anytime you mess up, you can always copy same file from extracted .pak and paste it again to your mod. |
| - |

# UAssetGUI: Removing elements
| Removing elements is really simple. Just click on item and press **[DEL]** on your keyboard. Row will dissapear immediately. If there are no elements, whole property object may dissapear. Press **File -> Save** and changes should be visible immediately. |
| - |

In our case, simply remove some elements as you can see:
![image](https://github.com/user-attachments/assets/58384357-9f0d-45e0-8947-619817afe53a)

# UAssetGUI: Modifying elements
| Modifying elements is simple aswell, but it also depends what exactly you are modifying. Double click on window and type anything you want. If you Save asset, you should check row again. If you typed correctly, changes should stay there, otherwise row will dissapear. If double click doesn't do anything, It's because It's most likely "ObjectProperty" and not simple value like text, number, etc... In that case, you are changing "Variant". Variant corresponds according to the "Import Data" table. |
| - |

I want to change first 2 rows (Copper_C, Aluminium_C) to (Iron_C, Carbon_C). Unfortunately it's object, so we have to change It's **Variant**. Head to the **Import Data** and look **IDs** (First column) of Iron_C and Carbon_C. Once you find them, go back to **ItemTypes (4)** and replace **Variant** in first 2 rows. Picture below may help you understand:

![image](https://github.com/user-attachments/assets/52d8f9e0-7de1-4da8-806f-1973a7fe4447)

# UAssetGUI: Adding elements
**[ This section needs to be written better! ]**
| There are 2 ways to add item. |
| - |
| First method is to fill information (some of them are not required) in blank row and hit enter. Save to see if element was really added / or dissapeared. |
| Second method is to use metadata.json integrator. Instead replacing whole file with your modification, you will tell Mod integrator what and where to put element in something. This is better, because it won't conflict with other mods. For example there can be multiple mods that will add smeltable items to the list. (Something that first method cannot do, because all mods will overwrite that single file. |

I want to add here **Glass_C** and **Zin_C**. By looking at **Import Data** table, we can see that Glass_C ID is -6 and Zin_C ID = -11. Back in **ItemTypes (4)** look at last blank row, fill in there:
- **Name** -> Fill with unique number.
- **Type** -> Fill "**ObjectType**".
- **Variant** -> -6 (because we want to reference it to **Glass_C**)
- **Value** -> Don't fill anything, it gets autogenerated.
- **DupIndex** -> 0
- **Is Zero** -> False

Now again, but now **Variant** will be **-11** (Zin_C)<br>
Final version:

![image](https://github.com/user-attachments/assets/9deb60c7-55e2-40b1-89cc-19c1dc4205ec)

Save, Repack, Import, Test...

# First Mod: Smelting Diamond
Time to make something more interesting that can change gameplay a little bit. The goal of this section is to make, that Carbon smeltable into Diamond (And thus remove Diamond from Chemistry Lab recipes).

First thing to do, is to find files, which we will modify. We already have **.../SmelterOutputItemList.uasset** (reset that to original state, by copying it from exttraced game .pak).<br>
We also will be working **Diamond** crafting recipe. Definitely not found in smelter files, but can be found inside **/Content/Items/ItemTypes/Composites/Diamond.uasset** (copy that file along with .uexp to your mod, don't forget to create same paths inside your mod folder.)<br>
Carbon or Graphene doesn't contain any usefull information about crafting Diamond, ignore them.<br>
We also don't want Diamond to appear in Chemistry Lab. And as said some time before, in game files It's called **ResourceCombiner** (from **/Content/Components_Large/ResourceCombiner**). Through UAssetGUI you can see that it uses **CombinerOutputItemList** (same folder as **ResourceCombiner**). And there we can see Diamond that we don't want to be there. **CombinerOutputItemList** is third and last item we add to our mod.

So now we have 3 files to work with:
- **/000-SmelterRecipes-0.1.0_P/Astro/Content/Components_Large/CombinerOutputItemList**
- **/000-SmelterRecipes-0.1.0_P/Astro/Content/Components_Large/SmelterOutputItemList**
- **/000-SmelterRecipes-0.1.0_P/Astro/Content/Items/ItemTypes/Composites/Diamond**

**CombinerOutputItemlist.uasset**<br>
Simply remove **Diamond** in **Item Types**. And you're done.

**Diamond.uasset**<br>
Find **ConstructionRecipe (1)** and change... nothing... Because we have to change stuff inside **Name Map**:
- **/Game/Items/ItemTypes/Composites/Graphene** -> **/Game/Items/ItemTypes/Composites/Carbon**
- **Graphene_C** -> **Carbon_C**
- **Default__Graphene_C** -> **Default__Carbon_C**

Now there shouldn't be any mention of **Graphene**. Also you can go to **Export Data -> Export 2 (Default__Diamond_C) -> 1 (10) -> ConstructionRecipe -> Ingredients -> Ingredients** and change **Count** to **3** (Yes, it means, that you have to put 3 carbons to make single diamond).

![image](https://github.com/user-attachments/assets/fd9daf1b-c7f0-4028-93af-9b2a55cf8b7a)

**SmelterOutputItemList.uasset**<br>
We could theoretically change one of the already existing resource. But let's make it more interesting and integrate Diamond as new object.<br>
There are 2 ways to do it: Use mod loader/integrator to do it for you or you can do it manually (If you want to understand UAssetGUI more in-depth).
Use <a href="https://github.com/yozozchomutova/AstroModdingKit/wiki/01-Mod-File-Structure,-Data-Mining,-Using-UAssetGUI#bonus-integrate-with-metedatajson">first method</a> for easier implementation.

# UAssetGUI: Importing Classes (Optional)
| Ignore this section, If you are adding stuff through METADATA.JSON integrator |
| - |
| Sometimes you may want to completely new reference. In that case, you have to import package and class. Head to the Import Data section and create new rows:  |
| 1. Row - Import Package - ClassPackage: /Script/CoreUObject, ClassName: Package, ObjectName: <path_to_class> |
| 2. Row - Import class from package - ClassPackage: <path_to_class>, ClassName: \<class>_C, ObjectName: Default__\<class>_C |
| 3. Row - Import blueprint - ClassPackage: /Script/Engine, ClassName: BlueprintGeneratedClass, ObjectName: <class> |
| Linking through OuterIndex - 1. (Package) Packages are always 0 - 2. (Class from package) ID of Package/1.Row - 3. (Blueprint) ID of Package/1.Row |

We will use **Carbon_C** for inspiration:

![image](https://github.com/user-attachments/assets/f5cbf5e9-65b8-42ae-99a1-5c7580fde12f)

If we follow template listed above, you should end up with creating these 3 new lines inside **Import Data**:

![image](https://github.com/user-attachments/assets/3812eee1-be59-4607-9961-7ce2344c6543)

Now don't forget to add our implemented **Diamond** in **ItemTypes**.

Congrats! You can now smelt 3 carbons into single diamond using smelting furnace. + Diamond option won't be visible in Chemistry Lab.

![image](https://github.com/user-attachments/assets/a7156163-fecd-462b-a72f-51ea4bd5da39)

# Integrate with metedata.json

You can skip whole **UAssetGUI: Importing classes** process and just write this inside your mod **metadata.json**. I'll explain more details later in different tutorial or you can check <a href="https://astroneermodding.readthedocs.io/en/latest/standards/metadatav2.html">official docs</a>:

``` JSON
{
    "schema_version": 2,
    "name": "Smelter Recipes",
    "mod_id": "SmelterRecipes",
    "author": "YourNickname",
    "description": "Mod changing some smelting furnace recipes.",
    "version": "0.1.0",
    "sync": "serverclient",
    "integrator": {
        "item_list_entries": {
             "/Game/Components_Large/SmelterOutputItemList": {
                 "ItemTypes": [
                     "/Game/Items/ItemTypes/Composites/Diamond"
                 ]
             }
        }
    }
}
```
