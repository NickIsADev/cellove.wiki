Mods can change constants and engine modules. Modules are addressed by their require path, like `src/engine/simulation/Simulator`, and constants by a dotted path, like `background.logo`.

## Constants

`api.merge(path, values)` deep-merges values into a constants table.

```lua
api.merge("background.logo", { textures = { "mymod/thing" } })
```

## Modules

`api.patch(path, fn)` runs `fn(module)` when the module first loads, or right away if it already has. Change the module in place.

`api.wrap(path, method, wrapper)` replaces a method with `wrapper(original, ...)`.

```lua
api.wrap("src/engine/simulation/Simulator", "push", function(original, self, ...)
    local result = original(self, ...)
    return result
end)
```

`api.replace(path, value)` swaps a module for another value. This only works before the module has loaded. A module that's already loaded can only be patched in place, and returning a different value from `api.patch` for one is an error.

## Conflicts

The first mod to touch a constant, patched module, wrapped method or hotkey claims it. If another mod touches the same thing, both get a conflict warning in the Mods scene. They still load, but the result depends on load order.

## Reloading

Changing the active mods reloads the game's modules and runs every `main.lua` again. Register everything from `main.lua` and don't expect state to survive a reload.
