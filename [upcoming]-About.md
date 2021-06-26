The Open Terraria API, known as OTAPI, is a low-level API for Terraria that rewrites and hooks into the official binaries for others to use.

It is primarily a server modification for the PC edition of Terraria, however v3 has seen additional support for the mobile and client variants as well.

The [upcoming branch](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming) is a ground up redesign and will take the place of the [master branch](https://github.com/DeathCradle/Open-Terraria-API/tree/master) when fully complete over in [projects](https://github.com/DeathCradle/Open-Terraria-API/projects).

Significant changes this redesign brings are...
* Modular script system, allowing single file patches using csharp([net5](https://www.nuget.org/packages/ModFramework.Modules.CSharp/)), javascript([clearscript](https://www.nuget.org/packages/ModFramework.Modules.ClearScript/)) and lua([nlua](https://www.nuget.org/packages/ModFramework.Modules.Lua/))
* A strong set of libraries with methods and extensions for use in extending or contributing back
* .NET5 projects for all without Terraria's dependency to net4.

The stack consists upon:
* [OTAPI Scripts](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Scripts), a directory containing all the scripts used to patch the pc, mobile & client assemblies.
* [OTAPI Patcher](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Patcher), a program to process all OTAPI Scripts and produce the final OTAPI assemblies for all variants and also supports creating the NuGet packages.
* [ModFramework](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/ModFramework), a library that extends MonoMod and provides higher level patching methods and extensions, such as remapping fields to properties and arrays to collections
* ModFramework Modules, additional plugins to add [c#](https://www.nuget.org/packages/ModFramework.Modules.CSharp/), [javascript](https://www.nuget.org/packages/ModFramework.Modules.ClearScript/) and [lua](https://www.nuget.org/packages/ModFramework.Modules.Lua/) scripts, for both patching and runtime.
* [FNA](https://github.com/FNA-XNA/FNA/) for use on the client variants, for a consistent codebase on all platforms. Servers use the [Xna shims](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Scripts/Shims/Xna) instead.
* [MonoMod](https://github.com/MonoMod/MonoMod) for applying patches and generating runtime events/hooks.
