Voxel Functions are C++ scripts calculating and defining placements of biomes, resources, puzzles, items, etc. Also they calculate height of the terrain and generate caves. They aren't Unreal blueprints, they're just a code in .exe file. You can see them using tools like x64dbg (in symbols tab -> Astro64... -> Search: "_BiomeWeight" or "_Heights". Each biome on each planet has their own function doing it's calculations and decisions.

As you may've guessed, this requires some kind of deeper knowledge of C++ and Assembler. Modifying those functions can be done only in C++. Luckily there's UE4SS (or it can be done in pure C++ DLL project too).
Good starting point (with UE4SS): https://docs.ue4ss.com/dev/guides/creating-a-c++-mod.html

## BiomeWeight
Function gets fired repeatedly as player moves around. You receive posiion of point (Xmm4,Xmm5,Xmm6), seed (*unknown*) and your goal is weight of that point (Xmm0).

- XMM0 - Vector4(float) - Final weight that you'll set. Ranging 0.0f-1.0f. Ideally set same value equally in all 4 XYZW.
- XMM4 - Vector4(float) - Normal Vector Z
- XMM5 - Vector4(float) - Normal Vector Y
- XMM6 - Vector4(float) - Normal Vector X
- XMM10 - Vector4(float) - *? Biome priority over others maybe ?*
- Other XMMs - *Not figured out yet*

## Heights (Biome)
Function gets fired repeatedly as player moves around. You receive posiion of point (*unknown but probably its xmm4,xmm5,xmm6 too*), seed (*unknown*) and your goal is height of that point (Xmm0).

- XMM0 - Vector4(float) - Final height that you'll set. Distance from GlobalBiome ground. Ideally set same value equally in all 4 XYZW.
- Other XMMs - *Not figured out yet*

# Example: Modifying Terran mountains and forests biome weights
*Assuming, you already have working mod project and works/runs.*<br>
So first we have to get offset address of our targetted voxel function. x64dbg is ideal for this, where you find entry address in symbols and then click right -> Copy -> RVA. Paste RVA into your C++ code. Optionally, you can either print in console or print a few bytes from there to confirm you're on correct address.

```CPP
// Don't forget to add libraries
#include <stdio.h>
#include <Mod/CppUserModBase.hpp>
#include <Windows.h>
#include <cinttypes>

public:
// Launches once on UE4SS start
auto on_unreal_init() -> void override
{
    Output::send<LogLevel::Verbose>(STR("HorizontalTerranBiomes init.\n"));

    // Get addresses of functions (___ModuleEntryPoint_...)
    uintptr_t base = (uintptr_t)GetModuleHandleW(nullptr);
    entry_forests_biome_weight = base + 0x96B480;
    entry_mountains_biome_weight = base + 0x9673A0;

    // Print addresses in console
    wchar_t formatted[256];
    swprintf(formatted, 256, L"Forests: 0x%" PRIxPTR " | Mountains: 0x%" PRIXPTR "\n", entry_forests_biome_weight, entry_mountains_biome_weight);
    Output::send<LogLevel::Verbose>(STR("{}\n"), formatted);
}
```

Before we write ASM code, we need function that will take our bytes and overwrite instructions at our given address. This will be enough:
```CPP
void PatchASM(uintptr_t address, BYTE patchBytes[], int patchSize) {
    DWORD oldProtect;
    VirtualProtect((void*)address, patchSize, PAGE_EXECUTE_READWRITE, &oldProtect);

    memcpy((void*)address, patchBytes, patchSize);
    VirtualProtect((void*)address, patchSize, oldProtect, &oldProtect);
    FlushInstructionCache(GetCurrentProcess(), (void*)address, patchSize);
}
```

And now the fun part, where you write your own math. For this example, I've chosen very simple one: Put mountains biome on one side of the planet, forests biome on the other side. This can be easily achieved by taking XMM6 (which tells us position of point on X axis) and assign it directly to XMM0. For forest do the same, but invert/negate number. And then multiply by 4, to make final weight stronger near equator.

<img width="521" height="386" alt="image" src="https://github.com/user-attachments/assets/b04832d0-5eec-4952-bc84-b29ae4732073" />

I know there are better ways to write this, but this is one of straightforward options. You can use online code converters, AI, ytb videos to help you generate byte array.
```CPP
// Inside on_unreal_init():
// ...
// Patch Mountains biome weight function
const int patchSize = 256;
BYTE patchBytes_mountains[patchSize] = {
    0x0F, 0x28, 0xC6,   // movasp xmm0, xmm6 (writes xmm6 (planet X vector) to the xmm0 (final weight value))
    0x0F, 0x58, 0xC0,   // addps xmm0, xmm0 (multiply by 2)
    0x0F, 0x58, 0xC0,   // addps xmm0, xmm0 (multiply by anoter 2 (4 in total))
    0xC3                // ret (Ends here, always write this)
};
PatchASM(entry_mountains_biome_weight, patchBytes_mountains, patchSize);

// Patch Forests biome weight function
BYTE patchBytes_forests[patchSize] = {
    0x0F, 0x28, 0xC6,               // movasp xmm0, xmm6  (writes xmm6 (planet X vector) to the xmm0 (final weight value))
    0x66, 0x0F, 0x76, 0xC9,         // pcmpeqd xmm1, xmm1 (generates all 1s (0xFFFFFFFF) in XMM1)
    0x66, 0x0F, 0x72, 0xF1, 0x1F,   // pslld   xmm1, 31   (Shift left to get sign bit mask (0x80000000)
    0x0F, 0x57, 0xC1,               // xorps   xmm0, xmm1 (XOR to flip the sign bits)
    0x0F, 0x58, 0xC0,               // addps xmm0, xmm0 (multiply by 2)
    0x0F, 0x58, 0xC0,               // addps xmm0, xmm0 (multiply by anoter 2 (4 in total))
    0xC3                            // ret (Ends here, always write this)
};
PatchASM(entry_forests_biome_weight, patchBytes_forests, patchSize);

// Finish notice
Output::send<LogLevel::Verbose>(STR("Patching finished\n"));
```

## Example: Making usefull mod (HorizontalTerranBiomes Mod)
Concept:

<img width="488" height="364" alt="image" src="https://github.com/user-attachments/assets/022010ec-324f-42c2-88ce-8f41b6b89e23" />

Gateway's can be easily removed under "Default__..._C -> X -> GatewayObjectPlacementProperties -> *remove all except those who have vector Y=1 and Y=-1, which are poles*" in **/Game/Planets/PlanetAssets/T2_Planet_Terran** using UAssetGUI. 

Colors can be easily changed too in **/Game/Planets/Palettes/Terran_Palette_02a** and look at all paletteEntries containing Mountains or Forest in name. Change Forest colors to brown and Mountain colors more whitish.

Voxel Function: We'll be using XMM6 (Vector X) again. Since we want them equally on both sides, you can do something like ABS(xmm0). Both functions will be same, except Forests will have additionally multiply by 2 (so its closer to the equator). This math should result in pattern shown above.<br>
Forest:    `XMM0 = ABS(XMM6)*2.0f;`<br>
Mountains: `XMM0 = ABS(XMM6);`

In the end we end up with code:
```Cpp
// Patch Mountains biome weight function
const int patchSize = 256;
BYTE patchBytes_mountains[patchSize] = {
    0x0F, 0x28, 0xC6,               // movasp xmm0, xmm6 (writes xmm6 (planet X vector) to the xmm0 (final weight value))

    0x66, 0x0f, 0x76, 0xc9,         // pcmpeqd xmm1,xmm1 (fill Xmm1 with 1's)
    0x66, 0x0f, 0x72, 0xd1, 0x01,   // psrld  xmm1,0x1 (bit shift right)
    0x0f, 0x54, 0xc1,               // andps  xmm0,xmm1 (something like ABS())

    0xC3                            // return
};
PatchASM(entry_mountains_biome_weight, patchBytes_mountains, patchSize);

// Patch Forests biome weight function
BYTE patchBytes_forests[patchSize] = {
    0x0F, 0x28, 0xC6,               // movasp xmm0, xmm6 (writes xmm6 (planet X vector) to the xmm0 (final weight value))

    0x66, 0x0f, 0x76, 0xc9,         // pcmpeqd xmm1,xmm1 (fill Xmm1 with 1's)
    0x66, 0x0f, 0x72, 0xd1, 0x01,   // psrld  xmm1,0x1 (byte shift)
    0x0f, 0x54, 0xc1,               // andps  xmm0,xmm1 (something like ABS())

    0xb8, 0x00, 0x00, 0x00, 0x40,   // mov    eax,0x40000000
    0x66, 0x0f, 0x6e, 0xc8,         // movd   xmm1,eax
    0x0f, 0xc6, 0xc9, 0x00,         // shufps xmm1,xmm1,0x0
    0x0f, 0x59, 0xc1,               // divps  xmm0,xmm1 (multiply by 2)

    0xC3                            // return
};
PatchASM(entry_forests_biome_weight, patchBytes_forests, patchSize);
```

Final result:

<img width="764" height="431" alt="image" src="https://github.com/user-attachments/assets/635d4d92-d014-4d5a-a652-cda9d8739b14" />

## Source codes
- Script from **HorizontalTerranBiomes Mod**: https://github.com/yozozchomutova/AstroModdingKit/blob/master/RawAssets/HorizontalTerranBiomes_dllmain.cpp
- Script for adding GUI tab to experiment with voxel function registries: https://github.com/yozozchomutova/AstroModdingKit/blob/master/RawAssets/VoxelFunc_dllmain.cpp

## (WIP) Adding custom biomes

## (WIP) Material functions

| Function name | Description | Address |
| - | - | - |
| ___ModuleEntryPoint_Plains_Terran_01 | Controls painting/materials | rdi+0x82 |
| ___ModuleEntryPoint_Plains_Terran_01_BiomeWeight | Controls biome weight values | rdi+0x90 |
| ___ModuleEntryPoint_Plains_Terran_01_Heights | Controls terrain heights | rdi+0x98 |

**movaps [rax+10],xmm2** - Changes biome color, hardness and properties defined in material palette. Xmm2 represents index of item in material palette.<br>*Xmm? = Vector4(float) all values equally.*
