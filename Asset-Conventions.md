# Taal en Casing

Alle assets zijn in het Engels


## Generieke Assets

Mappen zijn altijd PascalCased, dit is ook het geval voor alle andere Unity gerelateerde bestanden die niet art zijn. (bijvoorbeeld alles can URP, ScriptableObjects, etc.)

Scenes also follow PascalCasing, but are required to be in the root `Scenes` folder, test scene and art scenes need to be in `Scenes/Tests` and `Scenes/Art` respectively
Scenes zijn ook altijd PascalCased, maar vereisen dat ze in de `Assets/Scenes` map staan. Test en art scenes moeten in de `Scenes/Tests` of `Scenes/Art` folder staan.


## Development Specifieke Assets

Alle C# scripts gebruiken PascalCasing, bijvoorbeeld `PartDisplayExample.cs`

Ieder systeem en zijn scripts moeten in een aparte folder, als je een grid systeem maakt, moeten alle scripts in een `Grid` map

## Art Specifieke Assets

Alle art gerelateerde assets houden zich aan `Prefix_BaseAssetName_Type_Suffix`, behalve voor Shader Graphs, die gebruiken PascalCasing. Bijvoorbeeld een blockout voor de arena scene zou `ArenaBlockout_Model` heten. Textures voor dit model zouden bijvoorbeeld `ArenaBlockout_Texture_Diffuse` en `ArenaBlockout_Texture_Roughness` heten.

In het geval dat er test assets zijn, prefix deze met `Test_`, bijvoorbeeld `Test_ArenaBlockout_Material_InverseColors`

Om bestanden niet een te lange naam te geven, houden wij ons niet aan de asset name modifiers als beschreven in de [Unity Style Guide](https://github.com/justinwasilenko/Unity-Style-Guide#42-asset-name-modifiers)
