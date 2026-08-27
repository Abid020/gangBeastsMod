# gangBeastsMod

Heres how to get up to speed:

Step 1 - Setup MelonLoader
- Download the MelonLoader Installer from melonwiki.xyz / the official GitHub releases (LavaGang/MelonLoader).
- Open it, browse to your Gang Beasts install:
    Steam: ...\Steam\steamapps\common\Gang Beasts\Gang Beasts.exe
- Select version 0.7.1 and click Install.
- Launch Gang Beasts once - MelonLoader will create a Mods and Plugins folder in the game directory. You should see a MelonLoader console window pop up.

Step 2 - Install build tools
- .NET 6.0 SDK (from dotnet.microsoft.com)
- Optional: Visual Studio 2022 (Community is fine) if you'd rather build via IDE than command line.

Step 3 - hook up steam install
- Open game_dir.txt in the repo and put your Gang Beasts install path in it, path: C:\Program Files (x86)\Steam\steamapps\common\Gang Beasts
- This makes the build automatically copy the compiled mod DLL straight into <above path>\Mods.

Step 4 — Build
- From the root folder (or open sandbox.sln in Visual Studio and hit Build).
- First build will restore NuGet packages including the Gang Beasts game libs, HarmonyX, Il2CppInterop, etc.\
