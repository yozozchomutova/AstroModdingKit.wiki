As mentioned before UAssetGUI allows you to read ***.uasset** files, but also it can write in it.<br>
Workspace is prepared, time to create some mods.

# Your first Mod
Each mod you are creating will have It's own folder. The main idea of our first mod, is to play with smelting furnace recipes. You'll learn how to work with UAssetGUI, add/remove/modify elements and structure.

Firstly, create new mod folder and name it in this format.

# Mod Folder Naming Format
Naming your main mod folder is important, it can result in error, if you name it incorrectly and try it to put into mod loader.<br>
`000-<mod_name>.<optional_author>-<version>_P`<br>
| Tag | Description |
| - | - |
| <mod_name> | Put your mod name, can be anything, just don't put space anywhere there. |
|<optional_author> | If you want to put your author name there, don't forget to put **dot** before. |
| \<version> | Use `X.X.X` format. As this is your first version of your mod, I recommend you to put `0.1.0` for now. Every time you want to publish update to your mod, you will just increase version number. If your mod is working reliably, I would recommend you set version to 1.0.0 and go on... |

In our case, we'll name our first mod "**000-SmelterRecipes-0.1.0_P**".

# Add metadata.json
Inside your mod folder create file "**metadata.json**". Take a look at <a href="https://github.com/yozozchomutova/AstroModdingKit/wiki/metadata.json---manifest.json#metadatajson-for-mod-loader">metadata explanation</a>, you don't have to read it now. Just copy **metadata content** below.

| IMPORTANT: Make sure you have file extensions enabled/visible in your file explorer. Otherwise your metadata might be named `metadata.json.txt`. This is unacceptable for mod loader and will result in error. |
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

# Exploring & Overwriting game files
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
Found anything? Do you have that "**ActorSmeltingFurnace.uasset**" coming from **Astro/Content/Items/DestructionItems/**? If no, then

| **TIP:** You can use <a href="https://github.com/yozozchomutova/AstroModdingKit/wiki#other-tools">FModel</a> to export folder and all items in it into **.json** files. Then you can use **Visual Code** or something similar, open that folder and then search for words/string **in all files**. It's great way how to search for references and can save you lot of time. |
| - |



# Understanding UAssetGUI Structuring
