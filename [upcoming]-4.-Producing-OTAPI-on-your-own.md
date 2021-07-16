Creating a OTAPI.dll or OTAPI.exe is totally built into the new OTAPI.Patcher CLI program as a set of questions.
Simply clone the upcoming branch, restore nuget packages and run the OTAPI.Patcher.

[![Travis (.com) branch](https://img.shields.io/travis/com/DeathCradle/Open-Terraria-API/upcoming?label=build&logo=travis)](https://travis-ci.com/DeathCradle/Open-Terraria-API) [![AppVeyor branch](https://img.shields.io/appveyor/build/DeathCradle/Open-Terraria-API/upcoming?label=build&logo=appveyor)](https://ci.appveyor.com/project/DeathCradle/open-terraria-api)

# Prerequisites
* [.NET5 SDK](https://dotnet.microsoft.com/download/dotnet/5.0)
* Terminal or powershell, with git and dotnet working

# Producing a patched OTAPI.dll or OTAPI.exe assembly

1. Open a terminal or powershell window clone OTAPI's upcoming branch

`git clone -b upcoming https://github.com/DeathCradle/Open-Terraria-API.git`

2. Move into the checked-out project root

`cd Open-Terraria-API`

3. Restore submodules

`git submodule update --init --recursive`

4. Restore NuGet packages

```
dotnet restore OTAPI.Mods.sln
dotnet restore OTAPI.Server.Launcher.sln
dotnet restore OTAPI.Client.Installer.sln
```
5. Clean and build the mod patching solution. Rebuilding will ensure any changes to external scripts are copied during project building.

```
dotnet clean OTAPI.Mods.sln
dotnet build OTAPI.Mods.sln
```

6. Move to the output directory, where all the assemblies are located

`cd OTAPI.Patcher/bin/Debug/net5.0`

7. Run the project and wait for it to ask what you wish to patch.

`dotnet run --project ../../../OTAPI.Patcher.csproj --framework net5.0`

# Patcher options
The patcher will currently present you the following options, depending on what you wish to do will also determine how you later run the output assembly.

* [p] - OTAPI PC Server

This will download TerrariaServer for PC, patch it and produce a OTAPI.dll

* [m] - OTAPI Mobile Server

This will download TerrariaServer for Mobile, patch it and produce a OTAPI.dll.

* [c] - OTAPI Client

This will search for a pre-installed Terraria directory as part of known Steam or GOG locations.
<br/>
It will produce a OTAPI.exe that can be installed back to the source directory in a later step.

# Running the server
To run the server there is an example [OTAPI.Server.Launcher](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Server.Launcher) project that demos that you can compile and register to events provided by OTAPI.dll and OTAPI.Runtime.dll.

1. Ensure you patched a server, not client

2. Move back to the root of the OTAPI folder you cloned via get (if you are still in the patcher's output directory)

`cd ../../../../`

3. Build the Server launcher project

`dotnet build OTAPI.Server.Launcher.sln`

4. Move to the output assemblies

`cd OTAPI.Server.Launcher/bin/Debug/net5.0`

5. Start the example server!

`dotnet OTAPI.Server.Launcher.dll`

# Installing and running the client
Running the client usually needs to take place back in the same place you have installed the original/vanilla Terraria game when you first installed it. The [OTAPI.Client.Installer](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Client.Installer) project is designed to automate this process, however it lacks windows and linux support in its current state.

MacOS install options:

1. Ensure you patched a client, not server

2. Move back to the root of the OTAPI folder you cloned via get (if you are still in the patcher's output directory)

`cd ../../../../`

3. Build the client installer solution

`dotnet build OTAPI.Client.Installer.sln`

4. Move to the output assemblies

`cd OTAPI.Client.Installer/bin/Debug/net5.0`

5. Start the installer

`dotnet run --project ../../../OTAPI.Client.Installer.csproj --framework net5.0`

6. Start the game using your normal launcher

7. GOG edition allows you to alternatively start with a console window. 

```
cd /Applications/Terraria.app/Contents/MacOS
./Terraria
```

Windows install options: TODO. Windows installer is not completed in code yet. Steamworks .dll also needs downloading for x64.
<br/>
Linux install options: Not supported even by patching yet, is planned however.