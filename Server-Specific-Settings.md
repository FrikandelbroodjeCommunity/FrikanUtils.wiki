The server specific settings system allows for full control over how the settings are displayed and your code interacts with it. Each plugin can introduce its own menus which group multiple settings together.

> [!TIP]
> If you only have a couple of settings, it might be better to use [Global Settings]().

## Creating a menu

In order to create a menu, you will need to create a new class which extends `MenuBase`. The name is used to prevent duplicates and shown as the header for the menu.

```cs
public class ExampleMenu : MenuBase
{
    public override string Name => "Example Menu";
    public override MenuType Type => MenuType.Static;

    public override IEnumerable<IServerSpecificSetting> GetSettings(Player player)
    {
    }
}
```

### Menu types

There are 3 different types of menus, each with differing use cases.

 - `Static` - A static menu is the "normal" way that SSS works. This is used for values that are configured by the player and may be needed at any moment.
 - `Dynamic` - A dynamic menu will be added to the dynamic menu system. This allows the player to view 1 dynamic menu at a time, intended to reduce cluttering. It may not be possible to retrieve values from this if the player does not have it open, it is only intended for interactive menus.
 - `Forced` - A forced menu is shown at the top of the SSS, intended to show information to the player or allow for interactive menus.

### Adding fields

The menu shown above is an empty menu without any settings. In order to add settings we need to implement the `GetSettings` function. This method uses an enumerable to make it easier to determine which fields should be visible using code. The person that the settings will be send to is given as an argument to the function.

The most basic way of adding a field is by using (multiple) `yield return` statements.

```cs
public override IEnumerable<IServerSpecificSetting> GetSettings(Player player)
{
    yield return new TextArea(null, "This is an example");
    yield return new TextInput(null, "Text input");
    yield return new Button(null, "Example button", "Click here");
}
```

Additionally we can also restrict the fields that the player can view, based on who the menu is rendered for.

```cs
public override IEnumerable<IServerSpecificSetting> GetSettings(Player player)
{
    // Always visible
    yield return new TextArea(null, "This is an example");

    // This requires the player to have the "example" permission
    if (executor.HasPermissions("example"))
    {
        yield return new TextInput(null, "Text input");
    }

    // This is only visible for SCP-106
    if (target.Role == RoleTypeId.Scp106)
    {
        yield return new Button(null, "Example button", "Click here");
    }
}
```

### Permissions

We have already shown how you can prevent a player from seeing certain fields depending on their permissions. But it may sometimes be preferable to hide the entire menu if a player has no permission for any of the fields. This can be done by overriding the `HasPermission(Player player)` method. For example, requiring the `example` permission from before, it may look something like:

```cs
public override bool HasPermission(Player player)
{
    return base.HasPermission(player) && player.HasPermissions("example");
}
```

### Registering and unregistering

After creating your menu, you will need to let the system know to include your menu. This can be done by passing an instance to `SSSHandler.RegisterMenu(MenuBase menu)`. You can later unregister the menu by using `SSSHandler.unregisterMenu(MenuBase menu)`, this will cause the menu to no longer be shown. Unregistering should always be done when your plugin is unloaded.

> [!Warning]
> When registering a menu with the same name as a menu which is already registered, the new menu will override the old menu. A warning is shown in the console to indicate a menu was overwritten.

## Fields

## Getting fields

## Updating menus