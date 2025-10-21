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

With this you can not use the normal fields provided by the base game implementation. But for each field there is a corresponding wrapper:

 - `SSButton` -> `Button`
 - `SSDropdownSetting` -> `Dropdown`
 - `SSGroupHeader` -> `GroupHeader`
 - `SSKeybindSetting` -> `Keybind`
 - `SSSLiderSetting` -> `Slider`
 - `SSTextArea` -> `TextArea`
 - `SSPlaintextSetting` -> `TextInput`
 - `SSTwoButtonSetting` -> `TwoButtonSetting`

For each of these wrappers, the constructor is (almost) the same as for the base game setting. There are a couple of small differences. 

The ID is no longer an `int?`, instead it is changed to an `ushort?`. This is because a part of the actual integer ID is taken up to encode the menu ID the setting belongs to, allowing multiple menus to use the same `ushort` ID values. 

> [!NOTE]
> If no ID is given, one will be automatically generated. 
> Keep in mind settings without a given ID can not be retrieved later, although callback actions will still work.

The other difference is in the `isServerOnly` property some of the settings have. The base game uses a `boolean`, however the settings wrapper uses the `ServerOnlyType` enum. Giving the value `ServerOnlyType.Client` is the same as passing a `false` value to the original constructor, and `ServerOnlyType.ServerOnly` the same as passing a `true` value.

The `ServerOnlyType.GlobalServerOnly` represents a server only field which synchronises its value between all clients. So, if one player changes the value, all players will see the new value entered by this player. This is useful if you want certain players (e.g. moderators) to change values globally. An example of this is the volume for the audio module.

### Custom fields

Outside of the default fields, custom fields are possible. Currently there exists only 1, the `TypedDropdown`. The `TypedDropdown` helps making dropdowns for values that are not strings. This is done by extending the `Dropdown` class and converting the given types values to strings (using `ToString()` or a custom method) and using that for the actual dropdown. Then, when getting the value, instead of looking up the value in the string array, it looks it up in the typed array.

An example could be a `TypedDropdown` to select a `HolidayType`:

```csharp
var values = Enum.GetValues(typeof(HolidayType)).ToArray<HolidayType>();
var typedDropdown = new TypedDropdown<HolidayType>(
    settingId,
    Label,
    values,
    values.IndexOf(UtilitiesPlugin.PluginConfig.OverrideHoliday),
    isServerOnly: ServerOnlyType.Client
);

// Get the value that is currently selected by the user
var currentVal = typedDropdown.TypedValue;

// Get the value that is currently selected by the user as string
var currentValStr = typedDropdown.Value;

// Get all available options
var currentOptions = typedDropdown.TypedOptions;

// Get all available options as strings
var currentOptionsStr = typedDropdown.Options;
```

## Field callbacks

When using fields it is possible to register callbacks that will trigger when the player interacts with the fields. Which actions are available differ per setting. As an example, a `Button` has an action for when the player presses the button, whereas a `Keybind` has an action for when the player presses the keybind.

## Getting fields

There are 2 main ways of getting fields after rendering the menu. This can be done from the `SSSHandler` and from a `MenuBase` instance.

```csharp
// Change the name of all buttons that belong to the ExampleMenu and have ID=0 regardless of player
foreach (var field in SSSHandler.GetAllFields<Button>("ExampleMenu", 0)) {
    field.Label = "New Label";
}

// Change the name of the button, only for the first player in the list
SSSHandler.GetField<Button>(Player.List[0], "ExampleMenu", 0).Label = "New Label";

// Change the name of the button, only for the first player in the list
// But make sure the button actually exists
if (SSSHandler.TryGetField<Button>(Player.List[0], "ExampleMenu", 0, out var btn)) {
    btn.Label = "New Label";
}

// Create a new ExampleMenu instance
// This will not work as the menu is not registered, nor shown to any players
// but is only to show which methods are available
var exampleMenu = new ExampleMenu();

// Change the name of all buttons that belong to the ExampleMenu and have ID=0 regardless of player
foreach (var field in exampleMenu.GetAllFields<Button>(0)) {
    field.Label = "New Label";
}

// Change the name of the button, only for the first player in the list
exampleMenu.GetField<Button>(Player.List[0], 0).Label = "New Label";

// Change the name of the button, only for the first player in the list
// But make sure the button actually exists
if (exampleMenu.TryGetField<Button>(Player.List[0], 0, out var btn)) {
    btn.Label = "New Label";
}
```

## Server only fields

For server only fields it is possible to change several properties after already having rendered the setting. When a setting can be changed the property on the field will have a setter, which automatically synchronises the value with the client. If you attempt to use this setter on a field that is not a server only field, it will not work.

> [!NOTE]
> Whenever updating a property it will only update the property for the player the field belongs to. To update for all players use `SSSHandler.GetAllFields` or `MenuBase.GetAllFields` to iterate over all instances.

## Updating menus

It is possible that, after rendering the menus for the first time, you might want to change what is visible within your menu. To do this you can use the `SSSHandler.UpdateAll` or `SSSHandler.UpdatePlayer` function. The `UpdateAll` function will update the Server Specific Settings view for any player that can see the menu. Whereas the `UpdatePlayer` will update the Server Specific Settings view for the given player, _if_ they can see the menu.

The update can be forced, or not, indicated by the `force` boolean. When an update is not forced, the player will only be sent their new settings when they open the Server Specific Settings view. Until then both the client and server will still keep the old settings, meaning anything new that should be rendered is not yet available.

When using force while updating, the settings are immediately updated on the server and client, making any changes available immediately.

In normal use of the system, forcing the update is not necessary.