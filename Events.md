Listen with `api.on(name, callback)` and stop with `api.off(name, callback)`. If a listener errors, the error is printed and the other listeners still run.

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
| `game:ready` | `context` | the game has finished loading |
| `game:update` | `dt` | every frame, before drawing |
| `game:draw` | | every frame, after update |
| `scene:enter` | `name, data` | a scene is entered |
| `simulator:tick` | `simulator` | the simulation finished a tick |
| `editor:commit` | `editor` | an edit is committed in the editor |
| `contraption:imported` | `data` | a contraption is imported |
| `puzzle:solved` | `info` | a puzzle is solved |

## Your own events

`api.emit(name, ...)` fires `<modId>:<name>`, so other mods can listen for it.

```lua
-- in mymod
api.emit("powered", cell)

-- in any other mod
api.on("mymod:powered", function(cell) end)
```

To share functions or data directly, put them in `api.exports`. Other mods get them with `api.mods.get("mymod")`, and `api.mods.has("mymod")` tells them whether it loaded without errors.
