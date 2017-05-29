## Modifications
Assembly/Modification | Description
---- | -----------
[ChangeArchitecture/ChangeArchitecture](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.ChangeArchitecture) | Changes the architecture of the server assembly from x86 to match OTAPI
[Chest.Item.Add/QuickStack](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Chest.Item.Add) | 
[Chest.Item.Add/ServerPlace](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Chest.Item.Add) | 
[Collision.GetEntityEdgeTiles/GetEntityEdgeTilesPoint](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Collision.GetEntityEdgeTiles) | 
[Collision.PressurePlate/PlayerPressurePlate](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Collision.PressurePlate) | 
[Collision.PressurePlate/SwitchTiles](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Collision.PressurePlate) | This mod we will replace the HitSwitch calls with our own custom version, as the SendData<br/>method will also be ripped out as it's quicker and easier to do this than hacking ourselves<br/>into the if blocks.
[Collision.SwitchTilesEntity/SwitchTilesEntitiy](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Collision.SwitchTilesEntity) | This patch adds an extra parameter to SwitchTiles to allow the entity to be passed by callers.
[Console/ConsoleWrites](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Console) | 
[Core/AssemblyModification](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Core) | 
[Core/PlatformModification](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Core) | 
[Input.Command/Command](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Input.Command) | This modification will add a command hook to the vanilla command thread.<br/>Typically consumers will just run their own command thread, but this one allows<br/>me to keep vanilla functionality in my test app.
[Input.Command/StartCommandThread](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Input.Command) | This modification will allow the hook for starting a custom command thread to function.
[Item.CheckMaterial/CheckMaterial](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Item.CheckMaterial) | 
[Item.NetDefaults/NetDefaults](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Item.NetDefaults) | 
[Item.SetDefaultsById/SetDefaultsById](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Item.SetDefaultsById) | 
[Item.Update/Update](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Item.Update) | 
[Json/PatchJson](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Json) | Vanilla Terraria uses Newtonsoft.JSON 7.0.0.0. We rather a higher version, and we also rather use<br/>NuGet.
[Main.Christmas/Christmas](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Main.Christmas) | Adds a hook for checking if it's christmas
[Main.GameInitialize/GameInitialize](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Main.GameInitialize) | This modification is to allow the Game.Initialize hooks to be ran by injecting callbacks into<br/>the start and end of the vanilla method.
[Main.GameStarted/GameStarted](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Main.GameStarted) | 
[Main.GameUpdate/GameUpdate](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Main.GameUpdate) | This modification is to allow the Game.Update hooks to be ran by injecting callbacks into<br/>the start and end of the vanilla method.
[Main.Halloween/Halloween](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Main.Halloween) | Adds a hook for checking if it's halloween
[Main.StatusText/DedServModification](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Main.StatusText) | The purpose of this modification is to remove all Console.WriteLines*<br/>from a Main.statusText change.<br/>Instead, this will be handled by our SetStatusText callback.
[Main.StatusText/StatusTextModification](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Main.StatusText) | The purpose of this modification is to capture writes to Main.statusText and to mark<br/>it as internal so no one else can use it as it's a terrible field to use in the first place.
[MakeTypesPublic/MakeTypesPublic](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.MakeTypesPublic) | Makes all types public in the OTAPI assembly dll.
[MessageBuffer.NameCollision/NameCollision](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.MessageBuffer.NameCollision) | Injects a hook into the if statement that surrounds the name collision kick.
[MessageBuffer.ReceiveData.Exception/ReceiveDataException](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.MessageBuffer.ReceiveData.Exception) | 
[MessageBuffer.ReceiveData/ReceiveData](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.MessageBuffer.ReceiveData) | 
[Mono/HandlePlatformIO](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Mono) | Since we use the Windows TerrariaServer.exe we need to handle windows specific code<br/>In this case we need to replace all calls to 'FileOperationAPIWrapper.MoveToRecycleBin'<br/>and redirect them to our own callback that will handle mono+.net
[Mono/RemoveConsoleCtrlCheck](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Mono) | Mono does not like the SetConsoleCtrlHandler method that terraria uses for its server.<br/>This modification will remove the call to this method, allowing mono to continue.<br/><br/>Alternatively we could have used , but we would then<br/>have to implement the assembly resolving (at least while terraria still contains<br/>embedded assemblies)
[Mono/RemoveNatFromNetplay](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Mono) | 
[Net.CheckBytes/CheckBytes](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Net.CheckBytes) | 
[Net.NetworkText/BroadcastChatMessageModification](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Net.NetworkText) | 
[Net.NetworkText/SendChatMessageToClientModification](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Net.NetworkText) | 
[Net.RemoteClient.Reset/RemoteClientReset](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Net.RemoteClient.Reset) | 
[Net.SendBytes/SendBytes](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Net.SendBytes) | 
[Net.SendData.Locking/AvoidLocking](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Net.SendData.Locking) | this modification will remove the locking in the NetMessage.SendData method as it<br/>frequently conflicts with the CheckBytes lock, causing heavy lag
[Net.SendData.Locking/ReplaceWriter](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Net.SendData.Locking) | 
[Net.SendData/SendData](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Net.SendData) | 
[Net.SendUnknownPacket/SendUnknownPacket](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Net.SendUnknownPacket) | In this modification we add the "default" statement to the SendData switch statement.<br/>This is so I can also add a hook to allow custom packets to be sent so we don't have to<br/>replicate SendData code.
[Net.Socket.Accepted/ServerSocketAccepted](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Net.Socket.Accepted) | 
[Net.Socket.Create/ServerSocketCreate](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Net.Socket.Create) | In this modification we will replace the "new TcpSocket" call in ServerLoop<br/>to allow a custom implementations.
[Npc.AI/AI](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Npc.AI) | 
[Npc.BossBagItem/BossBagItem](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Npc.BossBagItem) | In this patch we will replace the server code to use a custom Item.NewItem method named "BossBagItem".<br/>We then insert some IL to check the result variable for the int -1. If they match<br/>then we cancel the vanilla function by returning.
[Npc.Create/Create](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Npc.Create) | 
[Npc.DropLoot/DropLoot_1_DropLoot](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Npc.DropLoot) | 
[Npc.DropLoot/DropLoot_1_NetDrop](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Npc.DropLoot) | 
[Npc.DropLoot/DropLoot_1_SwapItemCalls](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Npc.DropLoot) | 
[Npc.Killed/Killed](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Npc.Killed) | 
[Npc.NetDefaults/NetDefaults](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Npc.NetDefaults) | 
[Npc.SetDefaultsById/SetDefaultsById](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Npc.SetDefaultsById) | 
[Npc.Spawn/Spawn](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Npc.Spawn) | 
[Npc.Strike/Args](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Npc.Strike) | 
[Npc.Strike/Strike](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Npc.Strike) | 
[Npc.Transform/Transform](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Npc.Transform) | 
[Npc.Update/Update](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Npc.Update) | 
[Player.Greet/Announce](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Player.Greet) | This modification is to allow the NetMessage.greetPlayer hooks to be ran by injecting callbacks into<br/>the start and end of the vanilla method.
[Player.Greet/Greet](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Player.Greet) | This modification is to allow the NetMessage.greetPlayer hooks to be ran by injecting callbacks into<br/>the start and end of the vanilla method.
[Player.Update/Update](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Player.Update) | 
[Projectile.AI/AI](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Projectile.AI) | 
[Projectile.Kill/Kill](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Projectile.Kill) | 
[Projectile.SetDefaultsById/SetDefaultsById](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Projectile.SetDefaultsById) | 
[Projectile.Update/Update](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Projectile.Update) | 
[Sockets/Modification](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Sockets) | 
[Tile/ITileModification](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Tile) | 
[Tile/TileCollectionAccessorModification](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Tile) | 
[Tile/TileCollectionModification](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Tile) | 
[Tile/TileConstructor](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Tile) | This modification is used to move all tile property/field updates<br/>from the constructor out into a virtual Initialise method.<br/>This gives consumers more control over the default tile mechanism.
[Tile/TileReplacementModification](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Tile) | 
[Wiring.AnnouncementBox/AnnouncementBox](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Wiring.AnnouncementBox) | 
[World.DropMeteor/DropMeteor](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.World.DropMeteor) | This modification will insert a callback right before the 'stopDrops = true`<br/>in the WorldGen.meteor method so we can create a hook for when meteors drop.
[World.Generate/Generate](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.World.Generate) | 
[World.HardMode.TileUpdate/TilePlace](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.World.HardMode.TileUpdate) | 
[World.HardMode.TileUpdate/TileUpdate](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.World.HardMode.TileUpdate) | 
[World.Hardmode/Hardmode](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.World.Hardmode) | 
[World.Load/Load](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.World.Load) | 
[World.RemoveMap/RemoveMap](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.World.RemoveMap) | 
[World.Save/Save](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.World.Save) | 
[World.Save/SaveAndPlay](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.World.Save) | Adds a Terraria.WorldGen.autoSave check in saveAndPlay
[World.SpawnNpc/SpawnNpc](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.World.SpawnNpc) | 
[World.SpreadGrass/SpreadGrass](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.World.SpreadGrass) | 
[World.Statue/Statue](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.World.Statue) | In this modification we will insert our callback to be the return value<br/>of the MechSpawn function in both NPC and Item.<br/>Additionally we also append all the arguments and some local variables so we have<br/>more data to work with.
[Xna/RemoveXna](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/OTAPI.Modifications.Xna) | Replaces all Xna references to use OTAPI.Xna.dll

## Stats
Info | Count
---- | -----------
Total modifications in OTAPI v2 | 137

### Page generated using LINQPad 5 + Jolt.NET
```C#
void Main()
{
	var patcher = new CustomPatcher();
	var modifications = patcher.ModificationAssemblies
			.Select(x => new { AssemblyPath = x, Assembly = Assembly.LoadFile(x), CommentsPath = Path.ChangeExtension(x, "xml") })
			.Select(x => new
			{
				Assembly = x.Assembly,
				Reader = File.Exists(x.CommentsPath) ? new Jolt.XmlDocCommentReader(Path.ChangeExtension(x.AssemblyPath, "xml")) : null,
				Modifications = GetTypesLoaded(x.Assembly).Where(t => typeof(OTAPI.Patcher.Engine.Modification.ModificationBase).IsAssignableFrom(t))
			});
	(
		"## Modifications\n" +
		"Assembly/Modification | Description\n" +
		"---- | -----------\n" + 
		String.Join("\n", modifications
			.SelectMany(x => x.Modifications.Select(y => new {
				Assembly = x.Assembly.GetName().Name,
				Modification = y,
				Reader = x.Reader
			}))
			.OrderBy(x => x.Assembly + '/' + x.Modification.Name)
			.Select(x => $"[{x.Assembly.Replace("OTAPI.Modifications.", "") + '/' + x.Modification.Name}](https://github.com/DeathCradle/Open-Terraria-API/tree/master/OTAPI.Modifications/{x.Assembly})" + " | " + String.Join("<br/>", x.Reader?
														.GetComments(x.Modification)?
														.Value?
														.Trim()
														.Split(new [] {'\n'}, StringSplitOptions.RemoveEmptyEntries)
														.Select(l => l.Trim())
														?? new string[] {}
													)
			)
			.Distinct()
		)
		+ "\n\n## Stats\n" +
		(
			"Info | Count\n" +
			"---- | -----------\n" + 
			"Total modifications in OTAPI v2 | " + modifications.Count()
		)
		+ "\n\n### Page generated using LINQPad 5 + Jolt.NET\n```C#\n```"
	)
		.Dump()
	;
}

public static Type[] GetTypesLoaded(System.Reflection.Assembly assembly)
{
    try
    {
        return assembly.GetTypes();
    }
    catch (System.Reflection.ReflectionTypeLoadException e)
    {
        return e.Types.Where(t => t != null).ToArray();
    } 
}

class CustomPatcher : OTAPI.Patcher.Engine.Patcher
{
	const String OTAPI_BASE = "C:/Backup/Git/Open-Terraria-API/";

	public CustomPatcher()
		: base(
			$"{OTAPI_BASE}wrap/TerrariaServer/TerrariaServer.exe",
			new[] {$"{OTAPI_BASE}OTAPI.Modifications/OTAPI.**/bin/Debug/OTAPI.Modification**.dll"},
			$"{OTAPI_BASE}OTAPI.dll"
		)
	{
		Assembly.LoadFile(this.SourceAssemblyPath);
	}
	
	public IEnumerable<string> ModificationAssemblies => this.GlobModificationAssemblies();
}
```