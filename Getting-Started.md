A mod is a folder in `mods/`, or a `.zip` of one installed from the Mods scene.

```
mods/mymod/
├─ mod.lua      required
├─ main.lua     runs when the mod loads
├─ icon.png
└─ cells/       one .lua file per cell
```

## mod.lua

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
| `id` | `string` | Required. Lowercase letters, digits and `_`. `cellove` is reserved. |
| `name` | `string` | Display name. |
| `description` | `string` | Shown in the Mods scene. |
| `author` | `string` | Shown in the Mods scene. |
| `version` | `string` | Shown in the Mods scene. |
| `texturepack` | `string` | Pack in `texturepacks/` linked to the mod. |
| `icon` | `string` | Image path inside the mod folder. |
| `dependencies` | `table` | Mod ids that load first. The mod fails if one is missing or failed. |

> [!NOTE]
> Folder names cannot contain dots.

## main.lua

Returns a function that receives the [api](API-Reference) object.

```lua
return function(api)
    api.categories.add({
        id = "machines",
        title = "Machines",
        icon = "mymod/thing"
    })
end
```

> [!NOTE]
> Ids are prefixed with the mod id. `machines` is registered as `mymod:machines`, and a cell named `thing` as `mymod:thing`.

## Loading

Mods load in the order of the Active list in the Mods scene. A mod that errors is skipped and shown as failed, with the file and line.

> [!WARNING]
> If two mods change the same constant, module or hotkey, both get a conflict warning. See [Patching](Patching#conflicts).

## Textures

Textures come from texture packs, not the mod folder. The cell `mymod:thing` uses:

```
texturepacks/<pack>/cells/mymod/thing.png
```

Markers use a `markers` folder instead of `cells`.
