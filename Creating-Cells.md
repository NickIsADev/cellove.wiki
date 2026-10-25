Every `.lua` file under your mod's `cells` folder is registered as a cell. Subfolders are scanned too, except ones named `abstract`, which are meant for base classes. You can also register a class from code with `api.cells.add`.

```lua
local BaseCell = require("content/cells/abstract/BaseCell")

local Spinner = setmetatable({
    name = "spinner",
    title = "Spinner",
    description = "Rotates the cells around it.",
    categories = { "mymod" }
}, { __index = BaseCell })
Spinner.__index = Spinner

function Spinner:update()
    self:rotateNeighbors(1)
end

return Spinner
```

This registers `mymod:spinner`.

## Fields

`name` is required and has to be set on the class itself, not inherited. It can use lowercase letters, digits and underscores.

`categories` needs at least one entry. Built-in ids like `"movers"` work as they are. A category from your own mod is written without the prefix, and has to exist from `api.categories.add`.

`title` and `description` are shown in the library. `properties` is covered below. `subtick` is a list of the subticks that `update` runs on.

## Properties

Properties appear in the property panel and are saved with contraptions. The type of `default` decides the kind.

```lua
properties = {
    { id = "range", title = "Range", default = 8, min = 1, max = 32 },
    { id = "loud", title = "Loud", default = false },
    { id = "label", title = "Label", default = "hi", limit = 16 }
}
```

Numbers need `min` and `max`, with `min` at least 0 and `default` between them. Booleans need nothing extra. Strings need a `limit` for their maximum length.

At runtime they're on `self.props`, for example `self.props.range`.

## Methods

These come from `BaseCell` and are all optional to override.

- `update(subtick, direction)` runs every tick on the cell's subticks
- `pushable(dx, dy)` whether the cell can be pushed
- `eats(dx, dy)` whether cells moving into this one are deleted
- `absorb(cell, dx, dy)` called when this cell eats another
- `generatable()` whether generators can copy it
- `force(dx, dy, action)` the force it applies to a push or pull
- `divert(dx, dy, reverse)` called by divergers
- `draw(renderer, x, y, angle, scale, offset)` custom drawing, call `BaseCell.draw` to keep the default sprite

And these are for calling from your own methods.

- `push`, `pull` and `nudge` move the cell
- `generate(direction, options)` copies the cell behind it
- `rotate(amount)` turns it in quarter turns
- `rotateNeighbors(amount, predicate)` turns the cells around it
- `neighbors(distance, callback)` visits the adjacent cells
- `surrounding(distance, callback)` visits every cell in range
- `kill(exploded)` destroys it

## Inheriting

Inherit from a built-in cell instead of `BaseCell` to reuse what it does. The bluetooth Receiver builds on the Generator:

```lua
local Generator = require("content/cells/generators/Generator")

local Receiver = setmetatable({ ... }, { __index = Generator })
Receiver.__index = Receiver
```

## Talking to other cells

Cells are plain tables, so check for a method before calling it. This is how the bluetooth Transmitter signals every Receiver in range:

```lua
self:surrounding(self.props.range, function(cell)
    if cell and cell.receive then cell:receive(self.props.channel) end
end)
```
