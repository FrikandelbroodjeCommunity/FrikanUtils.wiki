When you only want to have 1 or 2 settings in a menu, you can also use a "Global Setting" to prevent clutter. All global settings will be combined into 2 menus, a static menu and a dynamic menu.

## Creating a Global Setting

To create a new global setting, create a new class that extends `IGlobalSetting`. This new class is a factory to create a single setting, within the global settings menu. An example class is shown below.

The `Label` field is used to sort the values in the menu. Because of this it is recommended to give this field to the create setting to reduce the chance of mistakes.

When setting the setting to `ServerOnly`, it will appear within the dynamic menu, meaning the value for this setting may not always be available, as it is intended to change the value on the server. If it is set to `false`, it will appear in the static menu, and the value is always available, as long as the user has the required permissions. The name of the field is a bit misleading as the `ServerOnlyType` of the generated setting does not need to match the value of the `ServerOnly` field, _but_ when set to `ServerOnly` there is no guarantee the same `settingId` will be given each time the menu is rendered.

The `Get` function should generate the setting that needs to be shown. A `settingId` is given, this should be the setting ID of the generated setting. If this is not given, you would not know which IDs have already been used.

`HasPermissions` should determine whether a player has the required permissions. This can be done by using `Player.HasPermissions` or, if you want all players to see the setting, simply returning `true`.

### Registering Global Settings

To let the Global Settings System know it should use a setting, you need to register it. For this use the `GlobalSettingsHandler.RegisterSetting` method. If you later want to unregister a setting, this can be done using the `GlobalSettingsHandler.UnregisterSetting` method.

## Getting the global setting field

To get a generated settings field use the `GlobalSettingsHandler.GetSettings<T>` or `GlobalSettingsHandler.GetSetting<T>` as shown below. It uses the setting from the example below.

```csharp
// Create and register the settings
var setting = new ExampleSetting();
GlobalSettingsHandler.RegisterSetting(setting);

// At a later time you can retrieve the settings, some may be unavailable due to them not being shown on the screen for the user

// Get the field for all players as an enumerator
var btns = GlobalSettingsHandler.GetSettings<Button>(setting);

// Get the field for a specific player
var btn = GlobalSettingsHandler.GetSetting<Button>(player, setting);
```

## Example
```csharp
// An example that shows a button to the user
public class ExampleSetting : IGlobalSetting
{
    public string Label => "Example Setting";
    public bool ServerOnly => false;
    
    public SettingsBase Get(ushort settingId)
    {
        return new Button(settingId, Label, "Click me!")
            .RegisterClickAction(ply => Logger.Info($"{ply.LogName} clicked me"));
    }

    public bool HasPermissions(Player player) => true;
}

// An example of a value that is synced on the server, all users will view the same value
internal class HolidayOverrideSetting : IGlobalSetting
{
    public string Label => "Volume";
    public bool ServerOnly => true;

    public SettingsBase Get(ushort settingId)
    {
        return new Slider(
            settingId,
            Label,
            0,
            200,
            UtilitiesPlugin.PluginConfig.AudioConfig.Volume,
            isServerOnly: ServerOnlyType.GlobalServerOnly
        ).RegisterChangedAction(UpdateValue);
    }

    public bool HasPermissions(Player player) => player.HasPermissions("frikanutils.audio");

    private void UpdateValue(Player player, float _, float value)
    {
        if (!HasPermissions(player))
        {
            return;
        }
        
        UtilitiesPlugin.PluginConfig.AudioConfig.Volume = value;
        UtilitiesPlugin.SavePluginConfig();
    }
}
```