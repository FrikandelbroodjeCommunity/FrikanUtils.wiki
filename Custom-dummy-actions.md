This system can add custom actions to the Dummy tab of the Remote Admin. It allows an action provider to determine which actions to display for a user, which can then be used by an admin in the game.

![image](https://raw.githubusercontent.com/FrikandelbroodjeCommunity/FrikanUtils/refs/heads/master/Images/CustomDummyActions.png)

## Creating a module

As shown above a module can contain multiple actions. To create a new module, create a class that extends the `DummyModuleBase` as shown below. The `Name` given is the name that will be displayed to the user for the module.

Make sure your module name does not match any of the names from the base game, as this may cause unexpected behaviour.

```cs
public class ExampleModule : DummyModuleBase
{
    public override string Name => "Example Module";

    public override IEnumerable<ModuleAction> GetActions(Player executor, Player target)
    {
    }
}
```

### Adding buttons

The module above is an empty module without any actions. For adding actions we implement the `GetActions` function. This method uses an enumerable to make it easier to determine which actions should be visible using code. The person that will view the button in their RA is given as the executor, and the target player is the player which the action will be executed on.

The most basic way of adding a button is by using (multiple) `yield return` statements.

```cs
public override IEnumerable<ModuleAction> GetActions(Player executor, Player target)
{
    yield return new ModuleAction("Action A", (_, _) => "Pressed action A");
    yield return new ModuleAction("Action B", (_, _) => "Pressed action B");
    yield return new ModuleAction("Action C", (_, _) => "Pressed action C");
    yield return new ModuleAction("Action D", (_, _) => "Pressed action D");
}
```

Additionally, we can also restrict the options the executor can view, based on who the executor is, or who the target is.

```cs
public override IEnumerable<ModuleAction> GetActions(Player executor, Player target)
{
    // Always visible
    yield return new ModuleAction("Action A", (_, _) => "Pressed action A");

    // This requires the executor to have the "example" permission
    if (executor.HasPermissions("example"))
    {
        yield return new ModuleAction("Action B", (_, _) => "Pressed action B");
    }

    // This is only visible when selecting a 106
    if (target.Role == RoleTypeId.Scp106)
    {
        yield return new ModuleAction("Action C", (_, _) => "Pressed action C");
    }
}
```

### Actions

In the examples above we have mostly been ignoring the action for each of the `ModuleAction`s. Each action receives 2 arguments, the executor (`Player`) and the selected players (`List<Player>`). The selected players only includes the players for which the action was shown, users for which the action is not available will be automatically filtered from this list.

So, if you only show an action when selecting SCP-106 such as in the example above, the selected players will only include players who are SCP-106 even when the underlying command is given other players.

Each action function _must_ return a string value. This is shown to the executor in the Remote Admin, this functions the same as with command responses.

```cs
public string ExampleAction(Player executor, List<Player> targets)
{
    return $"Executor: {executor.LogName}, Selected: {string.Join(", ", targets.Select(x => x.LogName))}";
}
```

### Permissions

We have already shown how you can prevent a player from seeing certain actions depending on their permissions. But it may sometimes be preferable to hide the entire module if a player has no permission for any of the actions. This can be done by overriding the `HasPermission(Player player)` method. For example, requiring the `example` permission from before, it may look something like:

```cs
public override bool HasPermission(Player player)
{
    return base.HasPermission(player) && player.HasPermissions("example");
}
```

> [!IMPORTANT]
> The executor will always require the `FacilityManagement` permission as they won't have access to the Dummy system otherwise.

### Registering and unregistering

After creating your module, you will need to let the system know to include your module. This can be done by passing an instance to `CustomDummyHandler.RegisterModule(DummyModuleBase module)`. You can later unregister the module by using `CustomDummyHandler.UnregisterModule(DummyModuleBase module)`, this will cause the module to no longer be shown. Unregistering should always be done when your plugin is unloaded.

> [!WARNING]
> When registering a module with the same name as a module which is already registered, the new module will override the old module. A warning is shown in the console to indicate a module was overwritten.

## Example module

The example below shows a very simple jail system where a moderator can move a player into the jail, setting the targeted players to tutorial, and remove them from the jail, setting the targeted players to spectator.

For moderators to use the jail system, we require them to have the `jail` permission.

Additionally, only show the button that can actually be used for a player (e.g. a player already in the jail cannot be added again, so the add button needs to be hidden).

```cs
public class JailModule : DummyModuleBase
{
    public override string Name => "Jail System";

    internal static readonly List<Player> JailedPlayers = [];

    public override bool HasPermission(Player player)
    {
        // Require the "jail" permission to even see the menu
        return base.HasPermission(player) && player.HasPermissions("jail");
    }

    public override IEnumerable<ModuleAction> GetActions(Player executor, Player target)
    {
        if (CanAdd(target))
        {
            yield return new ModuleAction("Add player to jail", AddJail);
        }

        if (CanDelete(target))
        {
            yield return new ModuleAction("Remove player from jail", DeleteJail);
        }
    }

    private static bool CanAdd(Player target) => !JailedPlayers.contains(target);
    private static bool CanDelete(Player target) => JailedPlayers.contains(target);

    private static string AddJail(Player executor, List<Player> targets)
    {
        // We get ALL selected players, but only want to add the ones we can
        var count = 0;
        foreach (var target in targets.Where(CanAdd)) {
            JailedPlayers.Add(target);
            target.SetRole(RoleTypeId.Tutorial);
            count++;
        }

        return $"Added {count} players to your jail";
    }

    private static string DeleteJail(Player executor, List<Player> targets)
    {
        // We get ALL selected players, but only want to add the ones we can
        var count = 0;
        foreach (var target in targets.Where(CanDelete)) {
            JailedPlayers.Remove(target);
            target.SetRole(RoleTypeId.Spectator);
            count++;
        }

        return $"Deleted {count} players from your jail";
    }
}
```