When creating a menu for the Server Specific Settings system, you may want to reuse certain parts of your menu, or maybe even repeat them multiple times within the same menu. Using submenus it is possible to reuse the same submenu in multiple menus.

## Creating a submenu

Create a new class which extends `SubMenu`. The only required method you need to make is the method that provides the settings. After creating your submenu it can be returned as a normal field within a menu, or within another submenu.

```csharp
public class ExampleSubMenu : SubMenu
{
    public override IEnumerable<IServerSpecificSetting> GetSettings(Player player)
    {
        yield return new TextArea(null, "This was generated from a submenu");
    }
}

public class ExampleMenu : MenuBase
{
    public override string Name => "Example Menu";
    public override MenuType Type => MenuType.Static;

    public override IEnumerable<IServerSpecificSetting> GetSettings(Player player)
    {
        yield return new ExampleSubMenu();
    }
}
```

### Using IDs in submenus

When using field IDs within a submenu it is important to keep in mind that every `ushort` ID given to a field must be unique within the _menu_, not _submenu_. So in the following example, both text areas share the same ID, so changes to one will be copied to the other (e.g. when changing the text of one from the server, the text for both will be changed on the client).

```csharp
public class ExampleSubMenu : SubMenu
{
    public override IEnumerable<IServerSpecificSetting> GetSettings(Player player)
    {
        yield return new TextArea(0, "This was generated from a submenu", isServerOnly: ServerOnlyType.ServerOnly);
    }
}

public class ExampleMenu : MenuBase
{
    public override string Name => "Example Menu";
    public override MenuType Type => MenuType.Static;

    public override IEnumerable<IServerSpecificSetting> GetSettings(Player player)
    {
        yield return new ExampleSubMenu();
        yield return new ExampleSubMenu();
    }
}
```

In these cases it may help to create a constructor and pass a value in there to ensure each gets a unique ID as shown below:

```csharp
public class ExampleSubMenu : SubMenu
{
    private ushort _id;

    public ExampleSubMenu(ushort id) {
        _id = id;
    }

    public override IEnumerable<IServerSpecificSetting> GetSettings(Player player)
    {
        yield return new TextArea(_id, "This was generated from a submenu", isServerOnly: ServerOnlyType.ServerOnly);
    }
}

public class ExampleMenu : MenuBase
{
    public override string Name => "Example Menu";
    public override MenuType Type => MenuType.Static;

    public override IEnumerable<IServerSpecificSetting> GetSettings(Player player)
    {
        yield return new ExampleSubMenu(0);
        yield return new ExampleSubMenu(1);
    }
}
```

With this change, it is also possible to create a lot of duplicates very quickly as shown below. Here we use the same `ExampleSubMenu` as shown above.

```csharp
public class ExampleMenu : MenuBase
{
    public override string Name => "Example Menu";
    public override MenuType Type => MenuType.Static;

    public override IEnumerable<IServerSpecificSetting> GetSettings(Player player)
    {
        for (var i = 0; i < 10; i++) {
            yield return new ExampleSubMenu(i);
        }
    }
}
```

### Permissions

You can make submenus depend on permissions, this way it may be easier to have large sets of settings require the same permission. You can change the required permissions by overriding the `HasPermission` function.

```csharp
public class ExampleSubMenu : SubMenu
{
    public override IEnumerable<IServerSpecificSetting> GetSettings(Player player)
    {
        yield return new TextArea(null, "This was generated from a submenu");
    }

    public override bool HasPermission(Player player) {
        return player.HasPermissions("test.permission");
    }
}
```

### Custom renderer

Some submenus may require more complex logic. In these cases you can override the way the menu is rendered using the `RenderContents` function. By default, this function just calls the `RenderForMenu` function on all `IServerSpecificSetting` fields returned by `GetSettings`.

## Provided submenus

With the submenus, you can also make your own types of submenu. A couple of different submenus are already provided by default.

### `CollapsableSubMenu`

A collapsable submenu allows the user to show/collapse all settings within the submenu. This can help if you have a lot of settings and it causes clutter in the Server Specific Settings view.

To create a collapsable submenu, you need to create a new class which extends `CollapsableSubMenu`. The `Label` and `CollapseSelectorServerType` will determine the way the `TwoButtonSetting` that determines whether the menu is collapsed will look and behave.

The `DefaultCollapsed` determines whether the player will have the menu collapsed by default or not.

A more important option is the `FirstRenderCollapsed`, this determines whether the menu is collapsed the first time it is rendered (when we don't know the setting of the user yet). If you set this value to `true`, the values within this submenu will only become available _after_ the user has uncollapsed the submenu. If it is set to `false` the settings will become available immediately after rendering the menu.

The `settingId` parameter in the constructor is used to determine the ID for the `TwoButtonSetting`.

### `TabsSubMenu`

The tabs submenu allows the player to chose which of the given tabs they want to view. For this a list of submenus, that represent the different tabs, is needed.

Similarly to the `CollapsableSubMenu` the `Label`, `DefaultIndex`, `DropdownType` and `DropdownServerType` determine how to dropdown the player can choose the tab from looks and behaves.

Again a setting ID is needed in the constructor, this will be used by the dropdown.

The `GetSubMenus` should provide which submenus are available to the player. The settingId given in the constructor is given again here as it is then possible to use this to determine IDs within the menu.