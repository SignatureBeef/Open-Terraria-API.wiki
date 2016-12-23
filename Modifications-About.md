Note: This page is a *work in progress*.

Modifications
=============
Modifications are C# projects which implement classes inheriting from [`ModificationBase`](https://github.com/DeathCradle/Open-Terraria-API/blob/master/OTAPI.Patcher.Engine/Modification/ModificationBase.cs). Modifications are automatically applied to the target assembly by the patcher. Modifications are typically used to insert hooks into the Terraria assembly. Hooks are simply callbacks which are invoked when their hook point is called. Typically hooks will be present before and after their hook point. That means that a hook may have a `Begin` variant which is called before its hook point. It also includes the possibility of an `End` variant which is called after its hook point has finished invocation.