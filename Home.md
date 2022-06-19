## Getting Started

Open the `build.txt` file in your mod's folder and add `modReferences = ModDifficultyLibrary`.
For the mod itself to work, that's technically all you need.

In order for Visual Studio to recognize the dependency, however, you need to download ModDifficultyLibrary.dll
You can find it in the releases.

Once you've downloaded it, right-click on `Dependencies` in Visual Studio.
(It's on the right, in the `Solution Explorer`)
Then `Add Reference...` then `Browse...` and navigate to `ModDifficultyLibrary.dll`. Click `OK`.

## Creating a Difficulty

Classes derived from `ModDifficulty` are registered as difficulties automatically.
All of the below *should* be overridden by your `ModDifficulty` class.
They aren't required to.

| Name | Label | Type | Description |
| --- | --- | --- | --- |
| `DisplayName` | Expression | `string` | The name displayed on the World Select and World Creation screens. |
| `Description` | Expression | `string` | The description displayed on the World Creation screens. |
| `GameModeData` | Field | `GameModeData` | The `GameModeData` struct which controls enemy scaling and other vanilla difficulty flags. |
| `DifficultyColor` | Expression | `Color` | The text color used for the `DisplayName`. |
| `WorldCreationButtonIcon` | Expression | `Color` | The icon used for the button on the World Creation screen.  |
| `WorldCreationPreviewBunny` | Expression | `Asset<Texture2D>` | The image of the bunny layered on the World Creation screen's top-right preview. |
| `WorldCreationPreviewSky` | Expression | `Asset<Texture2D>` | The image of the sky layered behind the World Creation screen's top-right preview. |
| `WorldCreationPreviewTint` | Expression | `Color` | The color tint of the World Creation screen's top-right preview. |
| `Name` | Expression | `string` | The internal name of this `ModDifficulty` |
| `FullName` | Expression | `string` | The default is `=>$"{Mod.Name}/{Name}"`|
| `Mod` | Expression | `Mod` | Replace with your `Mod` class |
