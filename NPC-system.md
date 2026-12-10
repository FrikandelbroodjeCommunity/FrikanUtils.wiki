The NPC system allows to more easily create NPCs, keep track of them, and even add basic AI to them. The solution provides a fake connection, so you don't have to provide it in your own.

## Creating NPCs

There are 2 ways of creating an NPC, getting the player for this NPC as the result.

### Dummy

The `NpcSystem.CreateDummy(string name)` creates a dummy with the given name using the `DummyUtils.SpawnDummy(string name)`, but instead of returning the `ReferenceHub` it is automatically converted to a `Player`.

### Hidden dummy

`NpcSystem.CreateHiddenDummy(string name, bool giveUserId = false)` creates a new dummy without the `Dummy` badge. When `giveUserId` is set to false, the dummy will not be given a user id, dummies without a user id will not show up in the Remote Admin or on the player list.

## Registering and unregistering NPCs

It is possible to indicate that a player is an NPC. Players that are known to be NPCs will not be included in the `PlayerUtilities.GetPlayers()` enumerable.

You can register a player as an npc using `NpcSystem.RegisterNpc(Player npc)` and unregister them using `NpcSystem.UnregisterNpc(Player npc)` if needed.

## AI

There is already a basic AI provided, the `FollowingNpc`. It is also possible to create your own AI when extending the `BaseNpc`.

### Base NPC settings

By default, each AI will have various settings about how the NPC can interact with the world (e.g. can it look at SCP-173/SCP-096, can it escape). The NPC can be destroyed using the `BaseNpc.Destroy(DestroyReason reason)` function, where the reason should be given. If you destroy an NPC from your code, it usually is considered a `DestroyReason.Cleanup`.

Whenever the SCP is destroyed the `BaseNpc.OnDestroy` action is run, and the destroy reason given. This allows you to react to the NPC dying or being cleaned up in different ways.

### Following NPC

You can create a new following npc from scratch, or add it to an already existing dummy.

To create one from scratch create a new instance using `new FollowingNpc(Player target, string name)`, this will make the NPC follow the given player (or stand still if no player is given). The name will be used to name the newly spawned dummy.

To add one on top of an already existing dummy use `new FollowingNpc(Player dummy, Player target)`.

The NPC has 2 different speeds, the `WalkSpeed` and `SprintSpeed`, which is used depends on the distance to the target.

If the player is within the `IdleDistance` the NPC will not move`. The `ReachTargetAction` will change the dummy's behaviour after reaching its target.

 - `ReachTargetAction.Pause` - The dummy pauses not moving until the player goes outside of the range again.
 - `ReachTargetAction.Destroy` - The dummy is destroyed when reaching the target.
 - `ReachTargetAction.CustomAction` - The `ReachedTarget` action is triggered.

Otherwise, if the player is between the `IdleDistance` and `SprintDistance`, it will use the walking speed. After exceeding the `SprintDistance` the NPC will start using the `SprintSpeed`.

When the player goes so far out of range as to exceed the `MaxDistance` the `OutOfRangeAction` will determine what happens.

 - `OutOfRangeAction.Pause` - The dummy pauses not moving until the player comes back into range.
 - `OutOfRangeAction.StopFollowing` - The dummy stops following the player, setting its target to `null`. Similar to pause if no new player is ever given.
 - `OutOfRangeAction.Destroy` - The dummy is destroyed when going out of range.
 - `OutOfRangeAction.Teleport` - The dummy gets teleported to the player to close the gap.
 - `OutOfRangeAction.CustomAction` - The `ReachedTarget` action is triggered.