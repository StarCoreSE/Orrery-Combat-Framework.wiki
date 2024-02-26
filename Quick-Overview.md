## Basic Idea
A fixed weapon consists of:
1. a Sorter CubeBlock.sbc
   - No WeaponDefinition.sbc, Ammodefinitions.sbc are required, except for cases in which you want certain stuff added to the assembler menu's "ammo" tab.


## Prerequisites
1. Basic knowledge of Space Engineers mod file structure
2. [Visual Studio 2022 Community Edition](https://visualstudio.microsoft.com/vs/community/)
   - [Malware's SDK](https://github.com/malware-dev/MDK-SE/wiki/Getting-Started-with-MDK) for the Space Engineers ModAPI
   - premade solution files will be provided for you to let you skip adding space engineers' .dlls
   - do NOT use notepad or notepad++ for anything but tiny edits. If you do something wrong while setting up your mod, you have to rely on the shitty in-game error log to find out what broke.
3. [Blender](https://www.blender.org/thanks/) 4.0.2+ (latest version as of 2/21/2024)
   - [Space Engineers Utilities](https://semref.atlassian.net/wiki/spaces/tutorials/pages/131411/SEUT+Installation+Guide)
   - This is for creating your own weapon models. You won't need it if you already have some, or want to use the demo models.


## Addon File Structure
```
Mod Folder
└── Data
    ├── Scripts/OrreryFrameworkDemo
    │           ├── Communications
    │           │   └──[misc files that talk to the HeartMod]        
    │           ├── ExampleAmmos.cs
    │           ├── ExampleWeapon.cs
    │           └── HeartDefinitions.cs
    └── [SBC files]
```

Note: everything except for HeartDefinitions.cs is loosely named - meaning they can be named whatever you want, for organizations sake.



### Updating You Addon
