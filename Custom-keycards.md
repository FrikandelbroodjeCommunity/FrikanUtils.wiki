With the custom keycard wrapper it is easier to create and change custom keycards after the keycard has been given to a player.
The wrapper keeps track of the settings shown on the keycard, making it possible to update only a single value if needed.

## Creating a custom keycard

There are 3 different ways of creating a custom keycard, you can create a new keycard, or convert a keycard a player already has.

### Existing keycard

Using the `CustomKeycard.Create(KeycardItem keycard)` you can convert the given keycard into a custom keycard. This will also automatically convert non-customizable keycards into their customizable equivalent.

It will attempt to load the settings the keycard already has at that point, however some data may be lost here. When using this, the representative type will be set to the type of the original keycard that was given. (See [representative type](#representative-type))

### New keycard

Using the `CustomKeycard.Create(Player player, ItemType newItem)` you can add a new custom keycard of the given type to the player. This will also automatically convert non-customizable keycards into their customizable equivalent.
None of the values will be loaded if the card had any. When using this, the representative type will be set to the type of the original keycard that was given. (See [representative type](#representative-type))

### Cloning keycard

Using the `CustomKeycard.CopyData(CustomKeycard keycard, Player player, ItemType targetKeycard)` you can clone a keycard, which will be given to the player.

## Representative type

Because custom keycard have their own `ItemType` they will not be recognized in SCP-914. When setting the `RepresentativeType` the keycard will behave as the given `RepresentativeType` in SCP-914.
