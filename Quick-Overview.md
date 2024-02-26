## Basic Idea
A weapon consists of:
1. a Sorter `CubeBlock.sbc`
   - No vanilla WeaponDefinition.sbc or Ammodefinitions.sbc are required, except for cases in which you want certain stuff added to the assembler menu's "ammo" tab.
2. An `ExampleWeapon.cs` in the Data/Scripts folder
   - Contains the properties of your weapon
   - This can be named whatever, the important part is the layout of the definitions inside the file. 
3. An `ExampleAmmo.cs` in the Data/Scripts folder
   - Contains the properties of your ammo
   - This can be named whatever, the important part is the layout of the definitions inside the file. 
4. An entry in `HeartDefinitions.sbc` to "activate" your weapon and ammo definitions
![image](https://github.com/StarCoreSE/Orrery-Combat-Framework/assets/51190031/849afb9b-b90a-4295-85c7-d768ce19109b)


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
    │           ├── Communication
    │           │   └──[misc files that talk to the HeartMod]        
    │           ├── ExampleAmmos.cs
    │           ├── ExampleWeapon.cs
    │           └── HeartDefinitions.cs
    └── [SBC files]
```

Note: everything except for HeartDefinitions.cs is loosely named - meaning they can be named whatever you want, for organizations sake.



## Updating Your Addon
In the event the HeartMod updates to add new features, your addon will be unaffected unless you grab a new `Communication` folder from the Demo Mod and replace the one in your addon with it. You will then need to add new entries to your respective Ammo.cs and Weapon.cs to make use of new features.

In the unlikely event of an addon-breaking deletion or renaming of a definition entry, Visual Studio will tell you what changed once you add the new Communication folder. We want to avoid this as much as possible because it's a pain for modders.