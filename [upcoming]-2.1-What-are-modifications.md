<!--
var arr = []; 
document.querySelector('.preview-content,.markdown-body').querySelectorAll('h1,h2,h3,h4,h5,h6').forEach(e => arr.push({type: e.tagName, value: e.innerText.trim() }));
var md = '| Contents |\n| -- |\n' + (arr.map(i => ({
    ...i,
    indent: parseInt(i.type.replace('H', '')) - 1,
    href: '#' + i.value.toLowerCase().replace(/[^a-z\ ]/gi, '').replace(/[\ ]/gi, '-')
})).map((i, ix) => ({
    ...i,
    line: `| ${Array.from(Array(i.indent)).map(_ => '&nbsp;&nbsp;').join('')}${i.indent > 0 ? '&#8627;' : ''}[${i.indent == 0 ? `${ix + 1}.` : ''} ${i.value}](${i.href}) |`
})).map(i => i.line).join('\n'));
window.prompt('Markdown', md)
-->
| Contents |
| -- |
| &nbsp;&nbsp;&#8627;[ What are modifications?](#what-are-modifications) |
| &nbsp;&nbsp;&#8627;[ What languages can I use, and what limitations are there?](#what-languages-can-i-use-and-what-limitations-are-there) |
| &nbsp;&nbsp;&#8627;[ Compiled .NET modifications (.dll's)](#compiled-net-modifications-dlls) |
| &nbsp;&nbsp;&nbsp;&nbsp;&#8627;[ C# Top Level Scripts](#c-top-level-scripts) |
| &nbsp;&nbsp;&nbsp;&nbsp;&#8627;[ C# Patches](#c-patches) |
| &nbsp;&nbsp;&nbsp;&nbsp;&#8627;[ C# Shims](#c-shims) |
| &nbsp;&nbsp;&nbsp;&nbsp;&#8627;[ C# Scripting](#c-scripting) |
| &nbsp;&nbsp;&nbsp;&nbsp;&#8627;[ Javascript](#javascript) |
| &nbsp;&nbsp;&nbsp;&nbsp;&#8627;[ Lua](#lua) |

## What are modifications?
Modifications are plugins that can alter the assembly at either runtime or at patch time, and can be written in various languages.

**Patch modifications** are small plugins that each can modify parts of the source assembly before it is saved to disk and later used to produce a NuGet package. They can add extra meta data such as IL, Members, C# code via MonoMod patching or by manual use of Mono.Cecil.

OTAPI's NuGet package is primarily built using a collection of patch time modifications that can be found entirely in the [OTAPI.Scripts directory](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Scripts).

**Runtime modifications** are also small plugins that modify the runtime experience of the assembly, but are unable to easily alter the source assembly on disk (outside of MonoMod runtime IL hooks).
<br/>
These scripts are loaded into the AppDomain when Terraria starts, and can alter the runtime experience by subscribing to [ModFramework events](https://github.com/DeathCradle/ModFramework.NET/blob/default/ModFramework/ModificationAttribute.cs#L30), OTAPI patch time-injected callbacks, or Terraria runtime events (generated dynamically from the Terraria assembly, as OTAPI.Runtime.dll).


OTAPI has a few small runtime examples that can be found in the [Client Launcher](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Client.Launcher), [Server Launcher](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Server.Launcher), or in the [Runtime examples](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/examples).

## What languages can I use, and what limitations are there?

## Compiled .NET modifications (.dll's)
Supports: Declaratively define meta data, Patch time events, Runtime events
<br/>
Plugin Directory: /modifications

ModFramework uses the modifications directory to look for .dll plugins to load upon startup of patch and runtime events. 
Your assembly will then be piped to both ModFramework and MonoMod.

ModFramework will allow your plugin to register a static method decorated with a [ModificationAttribute](https://github.com/DeathCradle/ModFramework.NET/blob/default/ModFramework/ModificationAttribute.cs#L93) which can be used to hook into [ModFramework events](https://github.com/DeathCradle/ModFramework.NET/blob/default/ModFramework/ModificationAttribute.cs#L30).
<br/>
MonoMod will allow you to declare C# to be merged into the final assembly, or to describe [MonoMod patches](https://github.com/MonoMod/MonoMod#example-patch) to rework the Terraria assembly.

[See OTAPI C# Library examples here](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/examples)
<br/>
[See ModFramework plugin for CSharp Scripts(Roslyn) here](https://github.com/DeathCradle/ModFramework.NET/tree/default/ModFramework.Modules.CSharp)
<br/>
[See ModFramework plugin for JavaScript here](https://github.com/DeathCradle/ModFramework.NET/tree/default/ModFramework.Modules.ClearScript)
<br/>
[See ModFramework plugin for Lua here](https://github.com/DeathCradle/ModFramework.NET/tree/default/ModFramework.Modules.Lua)


### C# Top Level Scripts
Supports: Declaratively define meta data, Patch time events, One file format
<br/>
Plugin Directory: /csharp/plugins/toplevel

Top Level Scripts are one file scripts with minimal C# which can be used to hook in to the patch events, and/or even define extra C# members and have them merged into the final assembly.
<br/>
[See OTAPI's patch examples here](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Scripts/TopLevelScripts).
<br/>
Read more from [Microsoft about top level scripts](https://docs.microsoft.com/en-us/dotnet/csharp/whats-new/tutorials/top-level-statements).

### C# Patches
Supports: Declaratively define meta data, One file format
<br/>
Plugin Directory: /csharp/plugins/patches

The patches directory provides a wrapper around MonoMod patches, while only needing to write a single .cs file. They are essentially compiled on load to a C# dll and loaded into MonoMod.
<br/>
[See OTAPI's patch examples here](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Scripts/Patches).

### C# Shims
Supports: Declaratively define meta data, Patch time events, Runtime events, One file format
<br/>
Plugin Directory: /csharp/plugins/shims

The shim directory is essentially just a folder based structure, each that can contain one or more files that will be compiled into a single assembly and then loaded as a normal C# dll/assembly through MonoMod.

[See OTAPI's shim examples here](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Scripts/Shims).

### C# Scripting
Supports: Runtime events, One file format
<br/>
Plugin Directory: /csharp/plugins/scripts

Scripts are csharp (.cs) files that are loaded at runtime and can attach to the runtime hooks. These files have hot reload support which can speed up your development.

[See OTAPI's Script examples here](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Client.Launcher/csharp/plugins/scripts).

### Javascript
Supports: Defining metadata using Mono.Cecil, Patch time events, Runtime events, One file format, ES6 modules
<br/>
Plugin Directory: /clearscript
<br/>
Warning: Runtime & patch api may not be fully completed.

Use javascript for creating patch or runtime modifications. These scripts can import CLR assemblies using the AddHostObject import, and is also able to attach to most .NET events using [ClearScript's event connections](https://microsoft.github.io/ClearScript/Tutorial/FAQtorial.html).
<br/>
[ModFramework.Modules.ClearScript](https://github.com/DeathCradle/ModFramework.NET/tree/default/ModFramework.Modules.ClearScript) is used to load these modules and is built using [Microsoft.ClearScript](https://github.com/microsoft/ClearScript).

[Patch scripts examples](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Scripts/JavaScript)
<br/>
[Server runtime example](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Server.Launcher/clearscript)
<br/>
[Client runtime example](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Client.Launcher/clearscript)

### Lua
Supports: Defining metadata using Mono.Cecil, Patch time events, Runtime events, One file format, ES6 modules
<br/>
Plugin Directory: /lua
<br/>
Warning: Runtime & patch api may not be fully completed.

Use .lua files to create a patch or runtime modifications. The [ModFramework.Modules.Lua](https://github.com/DeathCradle/ModFramework.NET/tree/default/ModFramework.Modules.Lua) module is built on [NLua](https://github.com/NLua/NLua) and is still early on in its development.

[Patch scripts examples](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Scripts/Lua)
<br/>
[Server runtime example](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Server.Launcher/lua)
<br/>
[Client runtime example](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Client.Launcher/lua)