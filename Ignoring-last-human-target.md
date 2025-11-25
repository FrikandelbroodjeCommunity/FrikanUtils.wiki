The NPC system allows you to ignore a player when checking for the last human target. By default NPCs will be ignored (unless you configure it otherwise), however dummies spawned using the `NpcSystem` are not ignored by default and need to be manually added.

**Ignoring human classes:**

When ignoring a player that is a human class, that player will not be skipped when checking whether there is a last player alive. This means that, if there are 3 humans alive, of which 2 are ignored. The remaining human, who is not ignored, will be detected as the last player alive.

This is done to allow NPCs to exist in the game while not interfering with the last human alive check.

**Ignoring SCPs:**

It is also possible that an ignored player is an SCP. Because the detection requires at least 1 SCP alive to detect someone as the last player, it may cause issue if you ignore all SCPs. E.g. if there are 2 SCPs, who are both ignored, the detection will never detect a last player alive, as there are no SCPs according to the system.

### Registering and unregistering

When you want to ignore a player from being detected, you can add them to the ignored list using: `NpcSystem.AddIgnoreHumanTarget`. If the player was already ignored, it will not be added again.

If you want the player to be detected again, you can remove them from the ignored list using: `NpcSystem.RemoveIgnoreHumanTarget`.

### Checking whether someone is ignored

You can check whether someone is ignored when detecting the last target by using `NpcSystem.IsIgnoredHumanTarget`.