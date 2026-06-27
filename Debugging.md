Since astroneer is built as "production" and not "development" variant, you can't use **Print String** and other unreal's debug tools. 

# DebugConsole (by localcc)
Luckily localcc made DebugConsole mod, which works very similarly as engine's Print String node and It's really simple to use.

### Installation

Take all files from here and put them into your project (and exact path: /Content/Mods/localcc/DebugConsole/)<br>
https://github.com/yozozchomutova/AstroModdingKit/tree/master/Content/Mods/localcc/DebugConsole

And drag this mod into your mod loader: (I hope she doesn't mind posting it here, I couldn't find it on discord anymore)<br>
https://github.com/yozozchomutova/AstroModdingKit/blob/master/RawAssets/000-DebugConsole-0.1.0_P.pak

### Usage

<img width="811" height="271" alt="image" src="https://github.com/user-attachments/assets/8e7d6a24-ab0e-4fe0-b8ba-4535fcaae98b" />

that's it. Once you launch game and press [Insert] key, you will see all messages that have been logged through this node.

Before releasing mod, don't forget to put away all log messages, otherwise game might be crashing for others.

# x64dbg

Powerfull tool used for viewing ASM code, memory, breakpointing, etc... You can't directly launch game through it, but you can attach It's process to it once loaded.

# UE4SS
https://github.com/UE4SS-RE/RE-UE4SS

Allows you to view objects live in scene, can be used for debugging, loads DLL C++ mods and lua mods.