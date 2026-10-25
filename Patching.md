Mods can change constants and engine modules. Modules are addressed by their require path, such as `src/engine/simulation/Simulator`, and constants by a dotted path, such as `background.logo`.

## Constants

### `api.merge(path, values)`

Deep-merges `values` into the constants table at `path`.

```lua
api.merge("background.logo", { textures = { "mymod/thing" } })
```

## Modules

### `api.patch(path, patch)`

Calls `patch(module)` when the module first loads, or immediately if it has already loaded. The module should be changed in place.

### `api.wrap(path, method, wrapper)`

Replaces a method with `wrapper(original, ...)`, where `original` is the function being replaced.

```lua
api.wrap("src/engine/simulation/Simulator", "push", function(original, self, ...)
    local result = original(self, ...)
    return result
end)
```

### `api.replace(path, replacement)`

Swaps a module for another value. This only works before the module has loaded. A module that has already loaded can only be patched in place, and returning a different value from `api.patch` for one is an error.

## Conflicts

The first mod to change a constant, patch a module, wrap a method or claim a hotkey owns it. If another mod changes the same thing, both mods get a conflict warning in the Mods scene. They still load, and the result depends on load order.

## Reloading

Changing the active mods reloads the game's modules and runs every `main.lua` again. Everything should be registered from `main.lua`, since state does not persist across a reload.
