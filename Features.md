The features for the plugin will be split per module.

# Main module

The features below are always available, unless disabled in the [config](./Configuring-the-plugin).

## Custom Dummy Actions

Allows custom menus within the Dummies section of the Remote Admin menu. The image below is an example of how a jail
system could look, allowing moderators to select players in their RA and add/remove them from the jail.

<img width="512" height="209" alt="CustomDummyActions" src="https://github.com/user-attachments/assets/bb17eb1d-b188-42c0-98ea-4d29d6127669" >

> [!WARNING]
> This will cause issues with plugins that use other Dummy Action implementations. In the future ways to
> mitigate the conflicts may be created.

## File System

The file system allows all files accessed using this system to be placed in the same folder. Additionally, plugin
developers can create their own extensions to this system, allowing for custom search functions. Searching in other
locations, or another method.

The default implementation searches the following path depending on the given folder and file name:
```/LabAPI/configs/{port|global}/FrikanUtils/{folder}/{filename}```

> [!TIP]
> Using a custom extension it is possible to download file from a central server. Useful for when you have multiple
> servers which require the same files.

## Hint System

The hint system allows server owners to show a configurable message in the lobby to all their players. Additionally,
plugins can add information to this message shown in the message, or show messages that need to be constantly updated
during the game more easily.

To use rainbow text, you can use `<color=rainbow>`. This will only work for hints sent using this hint system.

<img width="1170" height="507" alt="HintSystem" src="https://github.com/user-attachments/assets/d7d3c66e-41e5-4dd1-9895-367b42944632" />

## Keycards

FrikanUtils makes some small improvements into how keycards work when thrown. When hitting a doorbutton which requires a
certain keycard level, custom keycards that are made using the [custom keycard system](#custom-keycards) will now work.

Additionally, when a keycard is thrown on a doorbutton, but does not have the permissions required, the door will show
the same error as if a player was interacting with it (turning the button red and beeping).

### Custom Keycards

Developers can use the Custom Keycard wrapper to create custom keycards more easily. The wrapper allows the keycard to
be updated even after it has been given to a player. These custom keycards can also be linked to an actual keycard type,
allowing them to behave like this linked keycard in SCP-914.

## Npc

There are some additional helpers to create dummies and get the player for the spawned dummy. One of these helpers also
uses a custom connection, this way the dummy does not show up in the Remote Admin or on the player list.

## Server Specific Settings

A custom system for server specific settings is provided, with the goal of allowing multiple developers to easily create
menus. With this implementation the developer is given full control over how their menu is rendered and which actions
are taken when a value is changed.

> [!WARNING]
> This will cause issues with plugins that use other Server Specific Settings implementations. In the future ways to
> mitigate the conflicts may be created.

### Global Settings

When multiple plugins have menus with only 1-2 settings, it may cause unnecessary cluttering. Because of this a global
settings system was made. The settings registered to the global settings system are automatically combined into a single
menu.

By default, there is 1 global setting, the holiday override. With this, plugins that use the holiday utility in order to
check which holiday is active, will think the override holiday is active, allowing developers to more easily debug
things that only trigger during holidays. The `frikanutils.debug` permission is required to use this setting.

# Audio module

The features below will only be available if [NVorbis](https://github.com/NVorbis/NVorbis/releases/tag/v0.10.5) is installed and the module is enabled.

For instructions on how to add audio files, view [adding audio files](./Adding-audio-files)

> [!WARNING]
> For the Audio API to use an audio file, it needs to be in a <code>.ogg</code> file with <code>mono</code> audio and
> a refresh rate of <code>48000hz</code>.

## Speaker Audio Player

Allows a plugin to play audio from a file through a speaker. This does not require an NPC, instead playing the audio
from an invisible point.

## Hub Audio Player

Allows a plugin to player audio through a dummy. If no name for the dummy is provided, a default name will be used,
which can be set in the config.

## Player Speaker Audio Player

Attaches a speaker to a player or dummy. The audio will be played through the speaker, which follows the player,
allowing audio to be played in proximity chat even for roles that normally don't allow that.

## Global Settings

The mute setting allows each player to determine whether they want to mute the audio played through the speaker and hub
audio players. A plugin can override this if the audio has its own requirements.

The volume setting allows server staff to set the default value audio is played at. This is automatically synced with
the config. A plugin can override this if the audio needs its own volume.