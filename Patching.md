Modules are addressed by require path, like `src/engine/simulation/Simulator`. Constants are addressed by dotted path, like `background.logo`.

## Constants

### `api.merge(path, values)`

Deep-merges `values` into the constants table at `path`.

```lua
api.merge("background.logo", { textures = { "mymod/thing" } })
```

## Modules

### `api.patch(path, patch)`

Calls `patch(module)` when the module loads, or at once if it already has. Change the module in place.

### `api.wrap(path, method, wrapper)`

Replaces a method with `wrapper(original, ...)`.

```lua
api.wrap("src/engine/simulation/Simulator", "push", function(original, self, ...)
    local result = original(self, ...)
    return result
end)
```

### `api.replace(path, replacement)`

Swaps a module for another value.

> [!IMPORTANT]
> `api.replace` only works before the module loads. A loaded module can only be patched in place.

## Conflicts

> [!WARNING]
> The first mod to change a constant, patch a module, wrap a method or claim a hotkey owns it. If another mod changes the same thing, both get a conflict warning in the Mods scene. Both still load, and load order decides the result.

## Reloading

Changing the active mods reloads the game's modules and runs every `main.lua` again. Register everything from `main.lua`, since nothing persists across a reload.
