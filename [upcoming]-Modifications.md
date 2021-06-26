## What are modifications?
Modifications are plugins that can alter the assembly at either runtime or at patch time, and can be written in various languages.

**Patch modifications** are small plugins that each can modify parts of the source assembly before it is saved to disk and later used to produce a NuGet package. They can add extra meta data such as IL, Members, C# code via MonoMod patching or by manual use of Mono.Cecil.

OTAPI's NuGet package is primarily built using a collection of patch time modifications that can be found entirely in the [OTAPI.Scripts directory](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Scripts).

**Runtime modifications** are also small plugins that modify the runtime experience of the assembly, but are unable to easily alter the source assembly on disk (outside of MonoMod runtime IL hooks).
<br/>
These scripts are loaded into the AppDomain when Terraria starts, and can alter the runtime experience by subscribing to [ModFramework events](https://github.com/DeathCradle/Open-Terraria-API/blob/upcoming/ModFramework/ModificationAttribute.cs#L30), OTAPI patch time-injected callbacks, or Terraria runtime events (generated dynamically from the Terraria assembly, as OTAPI.Runtime.dll).


OTAPI has a few small runtime examples that can be found in the [Client Installer](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Client.Installer), [Server Launcher](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Server.Launcher), or in the [Runtime examples](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/examples).

## What languages can I use, and what limitations are there?

### C# Top Level Scripts
Supports: Declaratively define meta data, Patch time events, One file format

Top Level Scripts are one file scripts with minimal C# which can be used to hook in to the patch events, and/or even define extra C# members and have them merged into the final assembly.
<br/>
[See OTAPI's patch examples here](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Scripts/TopLevelScripts).
<br/>
Read more from [Microsoft about top level scripts](https://docs.microsoft.com/en-us/dotnet/csharp/whats-new/tutorials/top-level-statements).

### C# Patches
Supports: Declaratively define meta data, One file format

The patches directory provides a wrapper around MonoMod patches, while only needing to write a single .cs file. These script can only add or alter the assembly as per MonoMod documentation. They are essentially compiled on the fly to a C# library dll.
<br/>
[See OTAPI's patch examples here](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Scripts/Patches).

### C# Shims
Supports: Declaratively define meta data, Patch time events, Runtime events, One file format

The shim directory is essentially just a folder based structure, each that can contain one or more files that will be compiled into a single assembly and then loaded as a normal C# dll/assembly through MonoMod.
<br/>
[See OTAPI's shim examples here](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Scripts/Shims).

### Javascript
Supports: Defining metadata using Mono.Cecil, Patch time events, Runtime events, One file format, ES6 modules

Use javascript for creating patch or runtime modifications. These scripts can import CLR assemblies using the AddHostObject import, and is also able to attach to most .NET events using [ClearScript's event connections](https://microsoft.github.io/ClearScript/Tutorial/FAQtorial.html).
<br/>
ModFramework.Modules.ClearScript is used to load these modules and is built using [Microsoft.ClearScript](https://github.com/microsoft/ClearScript).

[Patch scripts examples](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Scripts/JavaScript)
<br/>
[Server runtime example](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Server.Launcher/clearscript)
<br/>
[Client runtime example](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Client.Installer/clearscript)

### Lua

*WIP