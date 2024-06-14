# Setting up your project
- Open WorldBox directory
- Open folder named "Mods"
- Create folder with your project name
- Create "mod.json" file and paste this template into it
```
{
  "ModName": "",
  "Author": "",
  "Description": "",
  "Version": "",
  "Scripts": [],
  "EntryPoint": ""
}
```
- In field called "ModName" enter the name of your mod
- In field called "Author" enter author name of your mod
- In field called "Description" enter description of your mod
- In field called "Version" enter version of your mod
- In field called "Scripts" list all files in your mod directory with extension ".cs"

Example: `"Scripts": [ "AAA.cs", "BBB.cs", "CCC.cs", "Folder name\ScriptName.cs" ]`
- In filed called "EntryPoint" enter name of class that contains method called "Main"

Example `"EntryPoint": "NamespaceName.ClassName"`

**You can also create folder called "dependencies" that contains your mod dependencies (dll files)**

Here is an example of the file that should result in the end
```
{
  "ModName": "Sample mod",
  "Author": "DipCrai",
  "Description": "Just sample mod",
  "Version": "1.0",
  "Scripts": [ "Mod.cs", "Debugger.cs", "Utils.cs" ],
  "EntryPoint": "SampleMod.Mod"
}
```
# Coding your mod