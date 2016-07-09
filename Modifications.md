Note: This page is a *work in progress*.

Modifications
=============
Modifications are C# projects which implement classes inheriting from [`ModificationBase`](https://github.com/DeathCradle/Open-Terraria-API/blob/v2/OTAPI.Patcher.Engine/Modification/ModificationBase.cs). Modifications are automatically applied to the target assembly by the patcher. Modifications are typically used to insert hooks into the Terraria assembly. Hooks are simply callbacks which are invoked when their hook point is called. Typically hooks will be present before and after their hook point. That means that a hook may have a `Begin` variant which is called before its hook point. It also includes the possibility of an `End` variant which is called after its hook point has finished invocation.

Currently implemented modifications are:

Name | Description
---- | -----------
[ChangeArchitecture](https://github.com/DeathCradle/Open-Terraria-API/tree/v2/OTAPI.Modifications/OTAPI.Modifications.ChangeArchitecture) | Changes the assembly architecture to x86.
[Collision.PressurePlate](https://github.com/DeathCradle/Open-Terraria-API/tree/v2/OTAPI.Modifications/OTAPI.Modifications.Collision.PressurePlate) | Implements the pressure plate collision hooks.
[Collision.SwitchTilesEntity](https://github.com/DeathCradle/Open-Terraria-API/tree/v2/OTAPI.Modifications/OTAPI.Modifications.Collision.SwitchTilesEntity) | Changes the `SwitchTiles` function to include an extra parameter to allow an entity to be passed by callers.
[Item.NetDefaults](https://github.com/DeathCradle/Open-Terraria-API/tree/v2/OTAPI.Modifications/OTAPI.Modifications.Item.NetDefaults) | Implements hooks before and after the game calls `NetDefaults` for items.
[Item.SetDefaultsById](https://github.com/DeathCradle/Open-Terraria-API/tree/v2/OTAPI.Modifications/OTAPI.Modifications.Item.SetDefaultsById) | Implements hooks before and after the game calls `SetDefaults` with the overload that takes in an item ID.
[Item.SetDefaultsByName](https://github.com/DeathCradle/Open-Terraria-API/tree/v2/OTAPI.Modifications/OTAPI.Modifications.Item.SetDefaultsByName) | Implements hooks before and after the game calls `SetDefaults` with the overload that takes in an item name.
[Main.Christmas](https://github.com/DeathCradle/Open-Terraria-API/tree/v2/OTAPI.Modifications/OTAPI.Modifications.Main.Christmas) | Implements a hook making it possible to cancel xmas checks before they go through.
[Main.Command](https://github.com/DeathCradle/Open-Terraria-API/tree/v2/OTAPI.Modifications/OTAPI.Modifications.Main.Command) | Implements a hook allowing for the cancellation of the console command listener thread.
[Main.GameInitialize](https://github.com/DeathCradle/Open-Terraria-API/tree/v2/OTAPI.Modifications/OTAPI.Modifications.Main.GameInitialize) | Implements hooks before and after the game's `Initialize` function.
[Main.GameUpdate](https://github.com/DeathCradle/Open-Terraria-API/tree/v2/OTAPI.Modifications/OTAPI.Modifications.Main.GameUpdate) | Implements hooks before and after the game's `Update` function.