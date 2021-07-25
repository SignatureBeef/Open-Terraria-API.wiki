Creating a OTAPI.dll or OTAPI.exe is totally built into the new OTAPI.Patcher CLI program as a set of questions.
Simply clone the upcoming branch, restore nuget packages and run the OTAPI.Patcher.

[![Travis (.com) branch](https://img.shields.io/travis/com/DeathCradle/Open-Terraria-API/upcoming?label=build&logo=travis)](https://travis-ci.com/DeathCradle/Open-Terraria-API) [![AppVeyor branch](https://img.shields.io/appveyor/build/DeathCradle/Open-Terraria-API/upcoming?label=build&logo=appveyor)](https://ci.appveyor.com/project/DeathCradle/open-terraria-api)

<!--
var arr = []; 
document.querySelector('.preview-content,.markdown-body').querySelectorAll('h1,h2,h3,h4,h5,h6').forEach(e => arr.push({type: e.tagName, value: e.innerText.trim() }));
var md = '| Contents |\n| -- |\n' + (arr.map(i => ({
    ...i,
    indent: parseInt(i.type.replace('H', '')) - 1,
    href: '#' + i.value.toLowerCase().split(' ').join('-').split('.').join('').split(',').join('')
})).map((i, ix) => ({
    ...i,
    line: `| ${Array.from(Array(i.indent)).map(_ => '&nbsp;&nbsp;').join('')}${i.indent > 0 ? '&#8627;' : ''}[${i.indent == 0 ? `${ix + 1}.` : ''} ${i.value}](${i.href}) |`
})).map(i => i.line).join('\n'));
window.prompt('Markdown', md)
-->
| Contents |
| -- |
| [1. Prerequisites](#prerequisites) |
| [2. Producing a patched server OTAPI.dll](#producing-a-patched-server-otapidll) |
| &nbsp;&nbsp;&#8627;[ Patcher options](#patcher-options) |
| &nbsp;&nbsp;&#8627;[ Running the server](#running-the-server) |
| [5. Producing the launcher, a patched OTAPI.exe](#producing-the-launcher-a-patched-otapiexe) |

# Prerequisites
* [.NET5 SDK](https://dotnet.microsoft.com/download/dotnet/5.0)
* Terminal or powershell, with git and dotnet working

# Producing a patched server OTAPI.dll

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

## Patcher options
The patcher will currently present you the following options, depending on what you wish to do will also determine how you later run the output assembly.

* [p] - OTAPI PC Server

This will download TerrariaServer for PC, patch it and produce a OTAPI.dll

* [m] - OTAPI Mobile Server

This will download TerrariaServer for Mobile, patch it and produce a OTAPI.dll.

* [c] - OTAPI Client

This will search for a pre-installed Terraria directory as part of known Steam or GOG locations.
<br/>
It will produce a OTAPI.exe that can be installed back to the source directory in a later step.

## Running the server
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

# Producing the launcher, a patched OTAPI.exe
The patching process is quite similar to the server, however since this is not a server it requires basically a self-dependent .net5 framework and all the game files that will still require the base game to extract data and patch. To do this you can usually run the launcher in debug mode, or in a published x64 folder.

1. Open a terminal or powershell window clone OTAPI's upcoming branch

`git clone -b upcoming https://github.com/DeathCradle/Open-Terraria-API.git`

2. Move into the checked-out project root

`cd Open-Terraria-API`

3. Restore submodules

`git submodule update --init --recursive`

4. Restore NuGet packages

```
dotnet restore OTAPI.Client.Launcher.sln
```
5. Open OTAPI.Client.Launcher.sln in Visual Studio/Code.

6. Clean and build the `OTAPI.Client.Launcher` solution. Rebuilding will ensure any changes to external scripts are copied during project building.

7. Debug the `OTAPI.Client.Launcher` project. This will show the OTAPI Launcher GUI, and you can continue to use it while debugging.