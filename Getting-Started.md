# Getting Started

## Folder layout

A mod is a folder inside `mods/`. It can also be installed as a `.zip` from the Mods scene.

```
mods/
  mymod/
    mod.lua        required, metadata
    main.lua       optional, runs when the mod loads
    icon.png       optional
    cells/         optional, every .lua file here is registered as a cell
```

The folder name can't contain dots.

## mod.lua

Returns a table describing the mod.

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

| Field | Description |
| --- | --- |
| `id` | Required. Lowercase letters, digits and underscores only. `cellove` is reserved. |
| `name`, `description`, `author`, `version` | Shown in the Mods scene. |
| `texturepack` | Name of a texture pack in `texturepacks/` that ships with the mod. |
| `icon` | Path to an image, relative to the mod folder. |
| `dependencies` | Mod ids that must load first. If one is missing or failed, this mod fails too. |

## main.lua

Returns a function that receives the [`api`](API-Reference) object.

```lua
return function(api)
    api.categories.add({
        id = "mymod",
        title = "My Mod",
        icon = "mymod/thing"
    })
end
```

Everything you register is prefixed with the mod id, so `api.categories.add({ id = "mymod" })` in the mod `mymod` creates the category `mymod:mymod`.

## Enabling and load order

Mods are enabled by dragging them into the **Active** list in the Mods scene. They load in that order, with dependencies started first. A mod that errors is skipped and listed as failed, with the file and line of the error.

If two mods touch the same thing (a constants path, a patched module, a hotkey), both get a conflict warning. See [Patching](Patching).

## Textures

Textures live in a texture pack, not in the mod folder. A cell with the id `mymod:thing` uses the texture `mymod/thing`, so it's looked up at:

```
texturepacks/mymod/cells/mymod/thing.png
```

Markers use the `markers` folder instead of `cells`. `texturepacks/bluetooth` is a working example.

## Next steps

- [Creating Cells](Creating-Cells)
- [Events](Events)
