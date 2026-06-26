Voxel Functions are C++ scripts calculating and defining placements of biomes, resources, puzzles, items, etc. Also they calculate height of the terrain and generate caves. They aren't Unreal blueprints, they're just a code in .exe file. You can see them using tools like x64dbg (in symbols tab -> Astro64... -> Search: "_BiomeWeight" or "_Heights". Each biome on each planet has their own function doing it's calculations and decisions.

As you may've guessed, this requires some kind of deeper knowledge of C++ and Assembler. Modifying those functions can be done only in C++. Luckily there's UE4SS (or it can be done in pure C++ DLL project too).
Good starting point (with UE4SS): https://docs.ue4ss.com/dev/guides/creating-a-c++-mod.html

## BiomeWeight
Function gets fired repeatedly as player moves around. 

- XMM0 - Vector4(float) - Final weight that you'll set. Ranging 0.0f-1.0f. Ideally set same value in all 4 XYZW.
- XMM4 - Vector4(float) - Normal Vector Z
- XMM5 - Vector4(float) - Normal Vector Y
- XMM6 - Vector4(float) - Normal Vector X
- XMM10 - Vector4(float) - *? Biome priority over others maybe ?*
- Other XMMs - *Not figured out yet*

## Heights (Biome)
- XMM0 - Vector4(float) - Final height that you'll set. Distance from GlobalBiome ground. Ideally set same value in all 4 XYZW.
- Other XMMs - *Not figured out yet*

# Example: Modifying Terran mountains and forests biome weights
*Assuming, you already have working mod project and works/runs.*


```CPP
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

...