OTAPI is built using a collection of small scripts written in various languages that each can modify parts of the source assembly, and/or add extra meta data such as IL, Members, C# code via MonoMod patching etc. 

## What languages can I use, and what limitations are there?

### C# Top Level Scripts
Supports: Declaratively define meta data, Patch time events, One file format

Top Level Scripts are one file scripts with minimal C# which can be used to hook in to the patch events, and/or even define extra C# members and have them merged into the final assembly. [See OTAPI's patch examples here](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Scripts/TopLevelScripts).
Read more from [Microsoft about top level scripts](https://docs.microsoft.com/en-us/dotnet/csharp/whats-new/tutorials/top-level-statements).

### C# Patches
Supports: Declaratively define meta data, One file format

The patches directory provides a wrapper around MonoMod patches, while only needing to write a single .cs file. These script can only add or alter the assembly as per MonoMod documentation. They are essentially compiled on the fly to a C# library dll.

### C# Shims
Supports: Declaratively define meta data, Patch time events, Runtime events, One file format

The shim directory is essentially just a folder based structure, each that can contain one or more files that will be compiled into a single assembly and then loaded as a normal C# dll/assembly through MonoMod.

### Javascript
Supports: Define metadata using cecil, Patch time events, Runtime events, One file format

* WIP