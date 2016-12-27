Note: This page is a *work in progress*.

Currently Implemented Modifications
===================================

Name | Description
---- | -----------
[ChangeArchitecture](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.ChangeArchitecture) | Changes the assembly architecture to x86.
[Chest.Item.Add](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Chest.Item.Add) | Implements a hook on the check quick stacking functionality.
[Collision.PressurePlate](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Collision.PressurePlate) | Implements the pressure plate collision hooks.
[Collision.SwitchTilesEntity](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Collision.SwitchTilesEntity) | Changes the `SwitchTiles` function to include an extra parameter to allow an entity to be passed by callers.
[Console](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Console) | Hooks all `Console.Write` and `Console.WriteLine` calls.
[Core](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Core) | Edits the assembly info of the EXE to change its Assembly name.
[HardMode.TileUpdate](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.HardMode.TileUpdate) | N/A
[Input.ChatText](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Input.ChatText) | Hooks chat messages.
[Input.Command](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Input.Command) | Hooks console commands and the creation of the dedicated console input thread in Vanilla.
[Input.Filter](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Input.Filter) | <>
[Input.Text](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Input.Text) | <>
[Item.CheckMaterial](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Item.CheckMaterial) | Hooks `Item.checkMat()` calls.
[Item.NetDefaults](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Item.NetDefaults) | Implements hooks before and after the game calls `NetDefaults` for items.
[Item.SetDefaultsById](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Item.SetDefaultsById) | Implements hooks before and after the game calls `SetDefaults` with the overload that takes in an item ID.
[Item.SetDefaultsByName](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Item.SetDefaultsByName) | Implements hooks before and after the game calls `SetDefaults` with the overload that takes in an item name.
[Item.Update](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Item.Update) | Hooks `Item.UpdateItem()` calls.
[Json](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Json) | Updates the version of `Newtonsoft.Json` which is referenced in order to match the OTAPI version.
[Lighting.Swipe](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Lighting.Swipe) | <>
[Main.Christmas](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Main.Christmas) | Implements a hook making it possible to cancel xmas checks before they go through.
[Main.GameInitialize](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Main.GameInitialize) | Implements hooks before and after the game's `Initialize` function.
[Main.GameStarted](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Main.GameStarted) | Implements a hook before the game starts the server update loop. Hooks before `Game.DedServ`.
[Main.GameUpdate](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Main.GameUpdate) | Implements hooks before and after the game's `Update` function.
[Main.Halloween](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Main.Halloween) | Implements a hook which allows for the cancellation of the `checkHalloween` function.
[Main.LoadContent](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Main.LoadContent) | Hooks before and after the game calls `Main.LoadContent`.
[Main.StatusText](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Main.StatusText) | Hooks changes to `Main.statusText`.
[MakeTypesPublic](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.MakeTypesPublic) | Makes all types in the Terraria assembly public types.
[MessageBuffer.NameCollision](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.MessageBuffer.NameCollision) | Hooks around the name collision auto-kick. 
[MessageBuffer.ReadData.Exception](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.MessageBuffer.ReceiveData.Exception) | Inserts a `Console.WriteLine` around any exceptions which have occured in the `CheckBytes` try-catch loop.
[MessageBuffer.ReceiveData](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.MessageBuffer.ReceiveData) | Hooks around `NetMessage.GetData`
[Mono](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Mono) | Removes the UPnP integration and the `Ctrl+C` checking from the console in order to provide compatibility with Mono.
[Net.RemoteClient.Reset](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Net.RemoteClient.Reset) | Hooks both begin and end around `RemoteClient.Reset`.
[Net.SendBytes](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Net.SendBytes) | Hooks into `NetMessage.SendData` and `NetMessage.AsyncSend`.
[Net.SendData.Locking](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Net.SendData.Locking) | Changes the internals of `NetMessage.SendData` in an attempt to reduce lag.
[Net.SendData](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Net.SendData) | Hooks `NetMessage.SendData`.
[Net.SendUnknownPacket](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Net.SendUnknownPacket) | Adds a `default` statement to the `NetMessage.SendData` switch allowing for the sending of packets ids unknown to vanilla Terraria.
[Net.Socket.Accepted](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Net.Socket.Accepted) | Hooks into `Netplay.OnConnectionAccepted`.
[Net.Socket.Create](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Net.Socket.Create) | Replaces the `new TcpSocket` call in the server loop to allow for custom implementations.