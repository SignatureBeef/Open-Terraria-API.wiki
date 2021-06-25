The Open Terraria API, known as OTAPI, is a low-level API for Terraria that rewrites and hooks into the official binaries for others to use.

It is primarily a server modification for the PC edition of Terraria, however v3 has seen additional support for the mobile and client variants as well.

The [upcoming branch](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming) is a ground up redesign and will take the place of the [master branch](https://github.com/DeathCradle/Open-Terraria-API/tree/master) when fully complete over in [projects](https://github.com/DeathCradle/Open-Terraria-API/projects).

Significant changes this redesign brings are...
* Modular script system, allowing single file patches using csharp([net5](https://www.nuget.org/packages/ModFramework.Modules.CSharp/)), javascript([clearscript](https://www.nuget.org/packages/ModFramework.Modules.ClearScript/)) and lua([nlua](https://www.nuget.org/packages/ModFramework.Modules.Lua/))
* A strong set of libraries with methods and extensions for use in extending or contributing back
* .NET5 projects for all without Terraria's dependency to net4.

*WIP