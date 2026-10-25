Every `.lua` file in a mod's `cells` folder is registered as a cell. Subfolders are included, except folders named `abstract`, which are meant for base classes. A class can also be registered from code with `api.cells.add`.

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

This registers the cell `mymod:spinner`. The class fields and methods that can be used are listed on the [BaseCell](BaseCell) page.

## Categories

`categories` needs at least one entry. Built-in ids such as `"movers"` are used as they are. A category added by your own mod is written without the prefix, and must have been added with `api.categories.add`.

## Properties

Properties are shown in the property panel and saved with contraptions. The type of `default` decides what kind of property it is.

```lua
properties = {
    { id = "range", title = "Range", default = 8, min = 1, max = 32 },
    { id = "loud", title = "Loud", default = false },
    { id = "label", title = "Label", default = "hi", limit = 16 }
}
```

| Type of `default` | Input | Requirements |
| --- | --- | --- |
| `number` | Stepper | `min` and `max` are required. `min` must be at least 0 and `default` must be between them. |
| `boolean` | Toggle | None. |
| `string` | Text field | `limit` (maximum length) is required. |

Values are available on `self.props`, for example `self.props.range`.

## Inheriting from other cells

A cell can inherit from any other cell instead of `BaseCell`. The bluetooth Receiver inherits from the Generator:

```lua
local Generator = require("content/cells/generators/Generator")

local Receiver = setmetatable({ ... }, { __index = Generator })
Receiver.__index = Receiver
```

## Interacting with other cells

Cells are plain tables, so a method should be checked for before it is called. The bluetooth Transmitter signals every Receiver in range this way:

```lua
self:surrounding(self.props.range, function(cell)
    if cell and cell.receive then cell:receive(self.props.channel) end
end)
```
