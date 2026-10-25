# Patching

Mods can change constants and engine modules. Modules are addressed by their require path, e.g. `src/engine/simulation/Simulator`, and constants by a dotted path, e.g. `background.logo`.

## Constants

`api.merge(path, values)` deep-merges values into a constants table.

```lua
api.merge("background.logo", { textures = { "mymod/thing" } })
```

## Modules

| Function | Use |
| --- | --- |
| `api.patch(path, fn)` | Runs `fn(module)` when the module first loads, or immediately if it already has. Modify the module in place. |
| `api.wrap(path, method, wrapper)` | Replaces a method with `wrapper(original, ...)`. |
| `api.replace(path, value)` | Swaps a module for another value. The module must not have loaded yet. |

```lua
api.wrap("src/engine/simulation/Simulator", "push", function(original, self, ...)
    -- before
    local result = original(self, ...)
    -- after
    return result
end)
```

Patching an already loaded module only works in place. Returning a different value from `api.patch` for a loaded module errors.

## Conflicts

Every patch, wrap, replace, merged constant and hotkey is claimed by the first mod that touches it. If a second mod touches the same thing, both mods get a conflict warning in the Mods scene. The mods still load, but the result depends on load order, so avoid overlapping.

## Reloading

Changing the active mods in the Mods scene reloads the game's modules, and every mod's `main.lua` runs again. Register everything from `main.lua` and don't rely on state surviving a reload.
