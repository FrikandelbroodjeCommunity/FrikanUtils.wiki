The hint system allows developers to more easily display hints that are visible continuously. Server owners can add lobby hints in the config, when adding additional lobby hints these will be added on top of the message from the config.

For both lobby and game hints a function which takes the player as a parameter, and return the string that should be displayed for the player. If a function returns the empty string or `null`, it will be ignored.

## Showing lobby hints

Use `HintHandler.AddLobbyText` and `HintHandler.RemoveLobbyText` to add and remove functions to the generation process.

## Showing game hints

Use `HintHandler.AddGameText` and `HintHandler.RemoveGameText` to add and remove functions to the generation process.

## Disabling lobby hints using code

Sometimes you may want to disable the lobby hints to show your own. You can temporarily disable the lobby hints using `HintHandler.ForceDisableLobby`, it will automatically be reset the next round.

## Rainbow colors

The lobby and game hints allow for rainbow hints, to use these use the `<color=rainbow>` tag, this will be replaced by a color tag which changes color.

##  Examples

```csharp
// Example that shows the position of the player while in-game
public static string PositionHint(Player player)
{
    return $"Current position: {player.Position}";
}

HintHandler.AddGameText(PositionHint);
```