# Events

Listen to events with `api.on(name, callback)` and stop with `api.off(name, callback)`. A listener that errors is caught and printed to the console, and the other listeners still run.

```lua
return function(api)
    api.on("puzzle:solved", function(info)
        print("solved!", info)
    end)
end
```

## Built-in events

| Event | Arguments | Fired when |
| --- | --- | --- |
| `game:ready` | `context` | The game has finished loading. |
| `game:update` | `dt` | Every frame, before drawing. |
| `game:draw` | none | Every frame, after update. |
| `scene:enter` | `name, data` | A scene is entered. |
| `simulator:tick` | `simulator` | The simulation finished a tick. |
| `editor:commit` | `editor` | An edit is committed in the editor. |
| `contraption:imported` | `data` | A contraption is imported. |
| `puzzle:solved` | `info` | A puzzle is solved. |

## Your own events

`api.emit(name, ...)` fires `<modId>:<name>`, so other mods can listen to it.

```lua
-- in mod "mymod"
api.emit("powered", cell)

-- in any other mod
api.on("mymod:powered", function(cell) end)
```

To share functions and data instead, put them in `api.exports`. Other mods read them with `api.mods.get("mymod")`, and `api.mods.has("mymod")` checks that the mod loaded without errors.
