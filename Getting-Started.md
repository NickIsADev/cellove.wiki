Mods live in the `mods` folder. A mod is a folder with a `mod.lua` and, usually, a `main.lua`. A `.zip` of the folder can be installed from the Mods scene.

```
mods/mymod/
  mod.lua
  main.lua
  icon.png
  cells/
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

`id` is the only required field. It can use lowercase letters, digits and underscores, and `cellove` is reserved. `name`, `description`, `author` and `version` are shown in the Mods scene. `texturepack` links a pack from `texturepacks/` to the mod. `icon` is an image path relative to the mod folder.

`dependencies` lists mod ids that have to load first. If one is missing or failed to load, the mod fails too.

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

Everything you register gets your mod id as a prefix. The category above is `mymod:mymod`, and a cell named `thing` is `mymod:thing`.

## Loading

Mods are enabled by dragging them into the Active list in the Mods scene, and they load in that order. A mod that errors is skipped and shown as failed, with the file and line of the error.

If two mods touch the same constant, module or hotkey, both get a conflict warning. See [Patching](Patching).

## Textures

Textures come from texture packs, not from the mod folder. The cell `mymod:thing` uses the texture `mymod/thing`, which is looked up in each active pack at:

```
texturepacks/<pack>/cells/mymod/thing.png
```

Markers use a `markers` folder instead of `cells`. `texturepacks/bluetooth` is a working example.
