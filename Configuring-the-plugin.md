This page provides an overview of all config settings, their default values and a short description for reference.

For more information about what each system or module does, view their overview pages.

# Main module

For the main  module, the [Server Specific Settings](), [Custom Dummy Actions]() and [Hint System]() may cause conflicts.
In those cases disable the system in the config.

| Config                      | Default | Description                                                                                                                                                                                                                                                                                                   |
|-----------------------------|---------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `Debug`                     | `false` | When set to true, debug logs will be included in the console. These logs may contain useful information when developing plugins that use FrikanUtils.                                                                                                                                                         |
| `UseCustomDummyActions`     | `true`  | Whether the Custom Dummy Actions system is enabled. Disable this if there are conflicts.                                                                                                                                                                                             |
| `UseHintSystem`             | `true`  | Whether the Hint System is enabled. Disable this if there are conflicts.                                                                                                                                                                                                                      |
| `UseKeycardImprovements`    | `true`  | Whether the thrown keycard improvements are enabled. Disable this if there are conflicts.                                                                                                                                                                                                        |
| `UseServerSpecificSettings` | `true`  | Whether the Server Specific Settings system are enabled. Disable this if there are conflicts.                                                                                                                                                                                    |
| `UseLastAlive`              | `true`  | Whether the last alive patch should be active. Disable this if there are conflicts.                                                                                                                                                                                                                           |
| `RainbowTextColors`         | ...     | The colors the rainbow tag (`<color=rainbow>`) cycles through.                                                                                                                                                                                                                                                |
| `RainbowColorTicks`         | `2`     | Each time the hints get updated it will attempt to move to the next color, because the time between each update is determined by the refresh rate, this can be used to make sure the colors don't update too often. This indicates how many updates need to happen before the color can continue to the next. |
| `HintRefreshTime`           | `0.5`   | The time between the updates of the hint. Decreasing the time will update the hint contents more frequently, but increases network traffic.                                                                                                                                                                   |
| `ServerSettingsMenus`       | ...     | This is an automatically generated property and should not be changed.                                                                                                                                                                                                                                        |
| `GlobalClientSettings`      | ...     | This is an automatically generated property and should not be changed.                                                                                                                                                                                                                                        |
| `NoSettingsText`            | ...     | Displayed when the user has at least 1 menu in the Server Specific Settings, but does not have any static menus.                                                                                                                                                                                              |
| `OverrideHoliday`           | `None`  | The holiday override the server currently uses. Can be `None`, `Christmas`, `Halloween`, or `AprilFools`. Can also be set using its Global Setting.                                                                                                                                                           |
| `LobbyText`                 | ...     | The text that is displayed in the lobby for all players. If you want to disable this text, leave it empty.                                                                                                                                                                                                    |
| `RemoteFileProviderUrl`     | Nothing | For instructions on how to use the remote file provider, check the [wiki](./Using-the-File-System).                                                                                                                                               |
| `RemoteFileProviderUsesHolidays`     | `false` | Whether the remote file provider should attempt to find holiday files. Enabling this may cause additional requests to be made each time a plugin attempts to find a file. |

# Audio module

| Config                  | Default        | Description                                                                                                 |
|-------------------------|----------------|-------------------------------------------------------------------------------------------------------------|
| `IsEnabled`           | `true`    | Whether the audio module can be enabled. |
| `DefaultName`           | `Music Bot`    | The default name the bot uses, if the plugin does not specify a name, and no holiday is active. |
| `DefaultHalloweenName`  | `Ghost`        | The default name the bot uses, if the plugin does not specify a name, and the Halloween holiday is active.  |
| `DefaultChristmasName`  | `Santa's elve` | The default name the bot uses, if the plugin does not specify a name, and the Christmas holiday is active.  |
| `DefaultAprilFoolsName` | `Herobrine`    | The default name the bot uses, if the plugin does not specify a name, and the AprilFools holiday is active. |
| `Volume` | `5` | Default volume of the music bot. |
| `VolumeSpeaker` | `50` | Default volume of the speakers. |