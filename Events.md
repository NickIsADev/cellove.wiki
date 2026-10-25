## Listening

Events are listened to with `api.on(name, callback)` and removed with `api.off(name, callback)`. If a listener errors, the error is printed to the console and the remaining listeners still run.

```lua
return function(api)
    api.on("puzzle:solved", function(info)
        print("solved", info)
    end)
end
```

## Built-in events

| Event | Arguments | Fired when |
| --- | --- | --- |
| `game:ready` | `context` | The game has finished loading. |
| `game:update` | `dt` | Every frame, before drawing. |
| `game:draw` | | Every frame, after update. |
| `scene:enter` | `name, data` | A scene is entered. |
| `simulator:tick` | `simulator` | The simulation has finished a tick. |
| `editor:commit` | `editor` | An edit is committed in the editor. |
| `contraption:imported` | `data` | A contraption is imported. |
| `puzzle:solved` | `info` | A puzzle is solved. |

## Custom events

`api.emit(name, ...)` fires the event `<modId>:<name>`, which other mods can listen to.

```lua
-- in mymod
api.emit("powered", cell)

-- in any other mod
api.on("mymod:powered", function(cell) end)
```

Functions and data can also be shared directly through `api.exports`. Another mod reads them with `api.mods.get("mymod")`, and `api.mods.has("mymod")` checks that the mod loaded without errors.
