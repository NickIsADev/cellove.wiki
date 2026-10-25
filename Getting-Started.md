Mods live in the `mods` folder. A mod is a folder containing a `mod.lua` and usually a `main.lua`. A `.zip` of the folder can also be installed from the Mods scene.

```
mods/mymod/
  mod.lua
  main.lua
  icon.png
  cells/
```

Folder names cannot contain dots.

## mod.lua

Returns a table that describes the mod.

```lua
return {
    id = "mymod",
    name = "My Mod",
    description = "Adds things",
    author = "you",
    version = "1.0.0",
    texturepack = "mymod",
    icon = "icon.png",
    dependencies = { "othermod" }
}
```

| Field | Type | Description |
| --- | --- | --- |
| `id` | `string` | Required. Lowercase letters, digits and underscores. `cellove` is reserved. |
| `name` | `string` | Display name. |
| `description` | `string` | Shown in the Mods scene. |
| `author` | `string` | Shown in the Mods scene. |
| `version` | `string` | Shown in the Mods scene. |
| `texturepack` | `string` | Name of a pack in `texturepacks` to link to the mod. |
| `icon` | `string` | Image path, relative to the mod folder. |
| `dependencies` | `table` | Ids of mods that must load first. If one is missing or failed to load, this mod fails as well. |

## main.lua

Returns a function that receives the [api](API-Reference) object.

```lua
return function(api)
    api.categories.add({
        id = "mymod",
        title = "My Mod",
        icon = "mymod/thing"
    })
end
```

Ids passed to the api are prefixed with the mod id. The category above is registered as `mymod:mymod`, and a cell named `thing` is registered as `mymod:thing`.

## Loading

Mods are enabled by dragging them into the Active list in the Mods scene, and they load in the order of that list. A mod that errors is skipped and listed as failed, along with the file and line of the error.

When two mods change the same constant, module or hotkey, both get a conflict warning. See [Patching](Patching).

## Textures

Textures are loaded from texture packs, not from the mod folder. The cell `mymod:thing` uses the texture `mymod/thing`, which is looked up in the active packs at:

```
texturepacks/<pack>/cells/mymod/thing.png
```

Markers use a `markers` folder instead of `cells`. `texturepacks/bluetooth` is a working example.
