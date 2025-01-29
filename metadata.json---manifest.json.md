## metadata.json (For Mod Loader)
Metadata file is something like configuration of your mod. You set some basic information about it and also you are integrating/inserting your stuff to main game.<br>
For now visit <a href="https://astroneermodding.readthedocs.io/en/latest/standards/metadatav2.html">original metadata documentation</a> for further information.

## manifest.json (For Thunderstore)
Manifest file contains data for uploading on <a href="https://thunderstore.io/c/astroneer/">Thunderstore webiste</a>. There's not much information to fill, so It's really simple to write one. You can use their <a href="https://thunderstore.io/tools/manifest-v1-validator/">validator</a> to check your manifest file.

Structure:
``` json
{
    "name": "YourModName",
    "version_number": "X.X.X",
    "website_url": "https://thunderstore.io/c/astroneer/p/TeamName/YourModName",
    "description": "This is a description for a mod. 250 characters max",
    "dependencies": [
        "Author-DependencyModName-Version"
    ]
}
```

Few additional notes:
- **"website_url"** -> You can put there anything you want, some people put there link to their github mod repository.
- **"dependencies"** -> Most mods won't be dependant on other mod. In that case, always write atleast **"dependencies": [ ]**.