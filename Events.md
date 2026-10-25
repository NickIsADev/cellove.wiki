## Listening

```lua
return function(api)
    api.on("puzzle:solved", function(info)
        print("solved", info)
    end)
end
```

Remove a listener with `api.off(name, callback)`.

> [!NOTE]
> An error in a listener is printed to the console. The other listeners still run.

## Built-in events

| Event | Arguments | Fired when |
| --- | --- | --- |
| `game:ready` | `context` | The game has finished loading |
| `game:update` | `dt` | Every frame, before drawing |
| `game:draw` | | Every frame, after update |
| `scene:enter` | `name, data` | A scene is entered |
| `simulator:tick` | `simulator` | The simulation finished a tick |
| `editor:commit` | `editor` | An edit is committed |
| `contraption:imported` | `data` | A contraption is imported |
| `puzzle:solved` | `info` | A puzzle is solved |

## Custom events

`api.emit(name, ...)` fires `<modId>:<name>`.

```lua
-- in mymod
api.emit("powered", cell)

-- in any other mod
api.on("mymod:powered", function(cell) end)
```

> [!TIP]
> To share functions or data, put them in `api.exports`. Other mods read them with `api.mods.get("mymod")`. `api.mods.has("mymod")` checks that the mod loaded.
