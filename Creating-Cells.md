# Creating Cells

Every `.lua` file under your mod's `cells/` folder is loaded and registered as a cell. Subfolders are scanned too, except folders named `abstract`, which are for base classes you inherit from. A cell can also be registered from code with `api.cells.add(class)`.

## A minimal cell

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

This registers the cell `mymod:spinner`.

## Class fields

| Field | Description |
| --- | --- |
| `name` | Required, and must be defined on the class itself. Lowercase letters, digits and underscores. |
| `title`, `description` | Shown in the library. |
| `categories` | Required, at least one. Built-in ids like `"movers"` work as they are. Your own categories are written without the prefix, since they're added with `api.categories.add`. |
| `properties` | List of editable properties, see below. |
| `subtick` | List of subticks the cell's `update` runs on. |

## Properties

Properties show up in the property panel and are saved with contraptions. The type of `default` decides the kind of property.

```lua
properties = {
    { id = "range", title = "Range", default = 8, min = 1, max = 32 },
    { id = "loud", title = "Loud", default = false },
    { id = "label", title = "Label", default = "hi", limit = 16 }
}
```

| Type of `default` | Input | Requirements |
| --- | --- | --- |
| `number` | stepper | `min` and `max` are required, `min >= 0`, and `default` must be between them. |
| `boolean` | toggle | none |
| `string` | text field | `limit` (max length) is required. |

Read them at runtime from `self.props`, e.g. `self.props.range`.

## Overridable methods

All of these are inherited from `BaseCell` and are optional to override.

| Method | Purpose |
| --- | --- |
| `update(subtick, direction)` | Runs each tick on the subticks listed in `subtick`. |
| `pushable(dx, dy)` | Whether the cell can be pushed. |
| `eats(dx, dy)` | Whether cells moving into this one are deleted. |
| `absorb(cell, dx, dy)` | Called when this cell eats another. |
| `generatable()` | Whether generators can copy this cell. |
| `force(dx, dy, action)` | Force this cell applies to a push or pull. |
| `divert(dx, dy, reverse)` | Called by divergers. |
| `draw(renderer, x, y, angle, scale, offset)` | Custom rendering. Call `BaseCell.draw` to keep the default sprite. |

## Helpers you can call

| Method | Purpose |
| --- | --- |
| `push`, `pull`, `nudge` | Move this cell. |
| `generate(direction, options)` | Copy the cell behind this one. |
| `rotate(amount)` | Rotate this cell by quarter turns. |
| `rotateNeighbors(amount, predicate)` | Rotate the cells around this one. |
| `neighbors(distance, callback)` | Visit the four adjacent cells. |
| `surrounding(distance, callback)` | Visit every cell within range. |
| `kill(exploded)` | Destroy this cell. |

## Inheriting from other cells

Inherit from any built-in cell instead of `BaseCell` to reuse its behavior. The bluetooth `Receiver` inherits from `Generator`:

```lua
local Generator = require("content/cells/generators/Generator")

local Receiver = setmetatable({ ... }, { __index = Generator })
Receiver.__index = Receiver
```

## Talking to other cells

Cells are plain tables, so check for a method before calling it. The bluetooth `Transmitter` signals every `Receiver` in range this way:

```lua
self:surrounding(self.props.range, function(cell)
    if cell and cell.receive then cell:receive(self.props.channel) end
end)
```

## Textures

The cell `mymod:spinner` uses `texturepacks/<pack>/cells/mymod/spinner.png`. See [Getting Started](Getting-Started#textures).
