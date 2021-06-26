This page is a manually updated list of modifications that are currently used to produce OTAPI. They are generated during a patch using the OTAPI.Patcher project.
<br/>
Note: Documentation is still being written

# Client mods

# Server mods

| Type | Module | Platforms | Comment |
| ---- | ---- | ---- | ---- |
| toplevel | [PatchNewtonsoftjson.Server.cs](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Scripts/TopLevelScripts/PatchNewtonsoftjson.Server.cs) | Server |  A mod to update Newtonsoft.Json assembly references. |
| toplevel | [HookHardModeTilePlacement.Server.cs](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Scripts/TopLevelScripts/HookHardModeTilePlacement.Server.cs) | Server |  Creates Hooks.WorldGen.HardmodeTilePlace. Allows plugins to intercept hard mode tile placements. |
| toplevel | [PatchClientUUID.Server.cs](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Scripts/TopLevelScripts/PatchClientUUID.Server.cs) | Server |  Patch in a custom Terraria.RemoteClient.ClientUUID property, and hooks it up into the network protocol. |
| toplevel | [ModifyVanillaTile.Server.cs](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Scripts/TopLevelScripts/ModifyVanillaTile.Server.cs) | Server |  Implements Terraria.Tile.Initialise in place of Terraria.Tile.ctor. This allows the port to an interface work much easier. |
| toplevel | [HookMechSpawn.Server.cs](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Scripts/TopLevelScripts/HookMechSpawn.Server.cs) | Server |  Creates Hooks.NPC.MechSpawn & Hooks.Item.MechSpawn. Allows plugins to react to Mech spawn events. |
| toplevel | [HookNpcSpawn.Server.cs](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Scripts/TopLevelScripts/HookNpcSpawn.Server.cs) | Server |  Creates Hooks.NPC.Spawn. Allows plugins to cancel NPC spawns. |
| toplevel | [PatchNetplayBroadcast.Server.cs](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Scripts/TopLevelScripts/PatchNetplayBroadcast.Server.cs) | Server |  Fix Terraria.Netplay.BroadcastThread infinite loop. |
| toplevel | [ITileProperties.Server.cs](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Scripts/TopLevelScripts/ITileProperties.Server.cs) | Server |  Transforms the fields of Terraria.Tile into properties |
| toplevel | [HookClientSendBytes.Server.cs](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Scripts/TopLevelScripts/HookClientSendBytes.Server.cs) | Server |  Creates Hooks.NetMessage.SendBytes. Allows plugins to intercept the sending of data. |
| toplevel | [EnableServerSideCharacters.Server.cs](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Scripts/TopLevelScripts/EnableServerSideCharacters.Server.cs) | Server |  Attaches newtwork packets to the Terraria.Main.ServerSideCharacter variable. This allows sub projects like TShock to activate SSC. |
| toplevel | [HookNpcLoot.Server.cs](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Scripts/TopLevelScripts/HookNpcLoot.Server.cs) | Server |  Creates Hooks.NPC.DropLoot. Allows plugins to alter or cancel NPC loot drops. |
| toplevel | [HookNpcKilled.Server.cs](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Scripts/TopLevelScripts/HookNpcKilled.Server.cs) | Server |  Creates Hooks.NPC.Killed. Allows plugins to cancel NPC killed events. |
| toplevel | [HookCommandProcessing.Server.cs](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Scripts/TopLevelScripts/HookCommandProcessing.Server.cs) | Server |  Creates Hooks.Main.CommandProcess. Allows plugins to intercept issued commands. |
| toplevel | [HookHardModeTileUpdates.Server.cs](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Scripts/TopLevelScripts/HookHardModeTileUpdates.Server.cs) | Server |  Creates Hooks.WorldGen.HardmodeTileUpdate. Allows plugins to intercept hard mode tile updates. |
| toplevel | [ChangeAssemblyName.Both.cs](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Scripts/TopLevelScripts/ChangeAssemblyName.Both.cs) | Client & Server |  A mod to change the Terraria or TerrariaServer name to OTAPI so cross platform plugins only need to reference one assembly name |
| toplevel | [HookWiringAnnouncementBox.Server.cs](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Scripts/TopLevelScripts/HookWiringAnnouncementBox.Server.cs) | Server |  Creates Hooks.Wiring.AnnouncementBox. Allows plu |
| toplevel | [HookPlayerNameCollision.Server.cs](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Scripts/TopLevelScripts/HookPlayerNameCollision.Server.cs) | Server |  Creates Hooks.MessageBuffer.NameCollision. Allows plugins to control and cancel name collisions when 2 players join with the same name. |
| toplevel | [ITileCollection.Server.cs](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Scripts/TopLevelScripts/ITileCollection.Server.cs) | Server |  Transforms Terraria.Tile[] types to ModFramework.DefaultCollection |
| toplevel | [PatchSendDataLocks.Server.cs](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Scripts/TopLevelScripts/PatchSendDataLocks.Server.cs) | Server |  Removes sync lock functionality in Terraria.NetMessage.SendData, used in conjunction with the SendDataWriter patch. |
| toplevel | [ITile.Server.cs](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Scripts/TopLevelScripts/ITile.Server.cs) | Server |  Transforms Terraria.Tile into Terraria.ITile |
| toplevel | [HookClientSockets.Server.cs](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Scripts/TopLevelScripts/HookClientSockets.Server.cs) | Server |  Creates Hooks.Netplay.CreateTcpListener. Allows custom TCP implementations to be used. |
| toplevel | [HookPlayerAnnouncements.Server.cs](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Scripts/TopLevelScripts/HookPlayerAnnouncements.Server.cs) | Server |  Creates Hooks.NetMessage.PlayerAnnounce. Allows plugins to intercept the vanilla join message. |
| toplevel | [HookNpcBossBag.Server.cs](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Scripts/TopLevelScripts/HookNpcBossBag.Server.cs) | Server |  Creates Hooks.NPC.BossBag. Allows plugins to cancel boss bag items. |
| toplevel | [HookClientGetData.Both.cs](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Scripts/TopLevelScripts/HookClientGetData.Both.cs) | Client & Server |  A mod to create Hooks.MessageBuffer.GetData. Allows plugins to process received packet data. |
| toplevel | [PatchSendDataWriter.Server.cs](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Scripts/TopLevelScripts/PatchSendDataWriter.Server.cs) | Server |  Replaces a global write buffer to a local variable buffer, used in conjunction of the SendDataLocks patch |
| toplevel | [ClientGetDataExceptions.Server.cs](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Scripts/TopLevelScripts/ClientGetDataExceptions.Server.cs) | Server |  A mod to insert Hooks.NetMessage.CheckBytesException and will default to printing to the console |
| toplevel | [HookMeteors.Server.cs](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Scripts/TopLevelScripts/HookMeteors.Server.cs) | Server |  Creates Hooks.WorldGen.Meteor. Allows plugins to cancel meteors. |



