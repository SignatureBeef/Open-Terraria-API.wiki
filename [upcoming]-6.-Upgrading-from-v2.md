Even though OTAPI3 is a complete re-write, most of the hooks still exist in one form or another - they have either been rewritten or renamed to align better with Terraria conventions.

The OTAPI.Hooks class still exists in OTAPI.dll, but is only provided for manual IL reworked hooks.
OTAPI.Runtime.dll is used for most traditional before/after wrapped hooks and can be subscribed to at runtime without the need of pre-compilation or custom IL/wrapping.

Examples of TShock being ported from v2 to v3:
* [TSAPI](https://github.com/DeathCradle/TerrariaAPI-Server/tree/otapi3/TerrariaApi.Server/Hooking)
* [TShock](https://github.com/DeathCradle/TShock/blob/otapi3/TShockAPI/TShock.cs#L200)