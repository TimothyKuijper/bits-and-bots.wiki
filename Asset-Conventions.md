# Language and Casing
All assets are typed in English as it's the primary language used across assets and the engine itself.


## General Assets

Folders are always PascalCased, same for all other Unity related files that are not art (for example everything from URP, Prefabs, ScriptableObjects, etc.)

Scenes also follow PascalCasing, but are required to be in the root `Scenes` folder, test scene and art scenes need to be in `Scenes/Tests` and `Scenes/Art` respectively


## Development Specific Assets

All .cs (C#) files are typed in PascalCase, for example a part display example will be called `PartDisplayExample.cs`

Every system and its associated scripts need to be in a seperate folder, when making a grid system, all scripts need to be in a `Grid` folder


## Art Specific Assets

All art related hold to `Prefix_BaseAssetName_Type_Suffix`, except for ShaderGraphs, which use PascalCasing. For example a blockout for the arena would be called `ArenaBlockout_Model`, textures for this model could be called `ArenaBlockout_Texture_Diffuse` and `ArenaBlockout_Texture_Roughness`

In the case of testing materials or duplicates, prefix the asset name with `Test_`, for example `Test_ArenaBlockout_Material_InverseColors`

As to not clutter filenames, we will not use asset name modifiers as described in the [Unity Style Guide](https://github.com/justinwasilenko/Unity-Style-Guide#42-asset-name-modifiers)
