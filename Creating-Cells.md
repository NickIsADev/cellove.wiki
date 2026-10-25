Every `.lua` file in a mod's `cells` folder is registered as a cell. Folders named `abstract` are skipped, so they can hold base classes. Classes can also be registered from code with `api.cells.add`.

```lua
local BaseCell = require("content/cells/abstract/BaseCell")

local Spinner = setmetatable({
    name = "spinner",
    title = "Spinner",
    description = "Rotates the cells around it.",
    categories = { "machines" }
}, { __index = BaseCell })
Spinner.__index = Spinner

function Spinner:update()
    self:rotateNeighbors(1)
end

return Spinner
```

Registers `mymod:spinner`. Everything a cell can define is on the [BaseCell](BaseCell) page.

## Categories

`categories` takes one or more ids. A category can be named anything. It does not have to match the mod id.

| Id | Resolves to |
| --- | --- |
| `"movers"` | Built-in category |
| `"machines"` | `mymod:machines`, added by this mod with `api.categories.add` |
| `"bluetooth:bluetooth"` | Another mod's category, by full id |

> [!IMPORTANT]
> A category that does not exist is an error, and the mod fails to load.

## Properties

Shown in the property panel and saved with contraptions. The type of `default` sets the kind.

```lua
properties = {
    { id = "range", title = "Range", default = 8, min = 1, max = 32 },
    { id = "loud", title = "Loud", default = false },
    { id = "label", title = "Label", default = "hi", limit = 16 }
}
```

| Type of `default` | Input | Requires |
| --- | --- | --- |
| `number` | Stepper | `min` and `max`. `min` is at least 0, `default` is between them. |
| `boolean` | Toggle | |
| `string` | Text field | `limit`, the maximum length. |

Read values from `self.props`, for example `self.props.range`.

## Inheriting

A cell can inherit from any cell. The bluetooth Receiver inherits from the Generator.

```lua
local Generator = require("content/cells/generators/Generator")

local Receiver = setmetatable({ ... }, { __index = Generator })
Receiver.__index = Receiver
```

## Talking to other cells

Cells are plain tables. Check that a method exists before calling it.

```lua
self:surrounding(self.props.range, function(cell)
    if cell and cell.receive then cell:receive(self.props.channel) end
end)
```
