Every `.lua` file in a mod's `cells` folder is registered as a cell. Folders named `abstract` are skipped, so they can hold base classes. Classes can also be registered from code with [`api.cells.add`](API-Reference#apicellsaddclass).

## Contents

- [A minimal cell](#a-minimal-cell)
- [Categories](#categories)
- [Properties](#properties)
- [Common patterns](#common-patterns)
- [Inheriting](#inheriting)
- [Talking to other cells](#talking-to-other-cells)

## A minimal cell

`mods/mymod/cells/Spinner.lua`

```lua
local BaseCell = require("content/cells/abstract/BaseCell")

local Spinner = setmetatable({
    name = "spinner",
    title = "Spinner",
    description = "Rotates the cells around it.",
    categories = { "machines" },
    subtick = { 1 }
}, { __index = BaseCell })
Spinner.__index = Spinner

function Spinner:update()
    self:rotateNeighbors(1)
end

return Spinner
```

This registers `mymod:spinner`. It updates in subtick `1` and rotates the four cells around it a quarter turn clockwise.

> [!TIP]
> Everything a cell can define is listed on the [BaseCell](BaseCell) page.

## Categories

`categories` takes one or more IDs. A category can be named anything. It does not have to match the mod ID.

| ID | resolves to |
| --- | --- |
| `"movers"` | built-in category |
| `"machines"` | `mymod:machines`, added by this mod with `api.categories.add` |
| `"bluetooth:bluetooth"` | another mod's category, by full ID |

> [!IMPORTANT]
> A category that does not exist is an error, and the mod fails to load.

## Properties

Properties show up in the property panel and are saved with contraptions. The type of `default` sets the kind.

```lua
properties = {
    { id = "range", title = "Range", default = 8, min = 1, max = 32 },
    { id = "loud", title = "Loud", default = false },
    { id = "label", title = "Label", default = "hi", limit = 16 }
}
```

| type of `default` | input | requires |
| --- | --- | --- |
| `number` | stepper | `min` and `max`. `min` is at least 0 and `default` is between them |
| `boolean` | toggle | nothing |
| `string` | text field | `limit`, the maximum length |

Read values from `self.props`:

```lua
function Spinner:update()
    if self.props.loud then print(self.props.label) end
end
```

## Common patterns

Most cells override one or two methods. These are the usual ones, taken from the built-in cells.

| you want a cell that | use |
| --- | --- |
| acts every tick | `subtick` and `update` |
| moves on its own | `drive`, `directional` and `update` with `push` |
| deletes what moves into it | `eats` |
| can only be pushed in some directions | `pushable` |
| helps or resists pushes | `force` |

**Deletes cells that move into it**, like Trash:

```lua
function Trash:eats()
    return true
end
```

**Pushes itself forward every tick**, like Mover:

```lua
local Mover = setmetatable({
    name = "mover",
    subtick = { 3 },
    drive = { push = true, pull = true },
    directional = true
}, { __index = BaseCell })
Mover.__index = Mover

function Mover:update()
    self:push()
end
```

**Resists being pushed**, like Weight:

```lua
function Weight:force()
    return -1
end
```

## Inheriting

A cell can inherit from any cell. The bluetooth Receiver inherits from the Generator and only overrides what it needs.

```lua
local Generator = require("content/cells/generators/Generator")

local Receiver = setmetatable({ ... }, { __index = Generator })
Receiver.__index = Receiver

function Receiver:draw(renderer, ...)
    Generator.draw(self, renderer, ...)
    renderer:drawTag(self.props.channel, ...)
end
```

Call the parent's method directly, like `Generator.draw` above, to keep its behavior and add to it.

## Talking to other cells

Cells are plain tables. Check that a method exists before calling it.

```lua
self:surrounding(self.props.range, function(cell)
    if cell and cell.receive then cell:receive(self.props.channel) end
end)
```

> [!NOTE]
> `surrounding` calls the callback with `nil` for empty tiles, so always check `cell` first.
