# Publishing your mod
* Open `mod.json` file of your mod
* Change `false` in field called `ShouldPublish` to `true`
* Launch the game

After that you can go to WorldBox workshop page and check your uploaded mods, your mod should pop up there. Also field called `ModID` should change to a bunch of numbers

Here is an example of the file that should result in the end:
```json
{
  "ModName": "Sample mod",
  "Author": "DipCrai",
  "Description": "Just sample mod",
  "Version": "1.0",
  "Scripts": [ "Mod.cs", "Debugger.cs", "Utils.cs" ],
  "EntryPoint": "SampleMod.Mod",
  "Enabled": true,
  "ShouldPublish": true
}
```
# Updating your mod
* Open `mod.json` file of your mod
* Change `false` in field called `ShouldUpdate` to `true`
* Launch the game

Here is an example of the file that should result in the end:
```json
{
  "ModName": "Sample mod",
  "Author": "DipCrai",
  "Description": "Just sample mod",
  "Version": "1.0",
  "Scripts": [ "Mod.cs", "Debugger.cs", "Utils.cs" ],
  "EntryPoint": "SampleMod.Mod",
  "Enabled": true,
  "ModID": 1234567890,
  "ShouldPublish": false,
  "ShouldUpdate": true
}
```