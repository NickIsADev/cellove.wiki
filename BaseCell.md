All cells inherit from `BaseCell`, found at `content/cells/abstract/BaseCell`. It cannot be instantiated directly.

## Class fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `string` | | Required, and must be set on the class itself. Lowercase letters, digits and underscores. |
| `title` | `string` | `"Base"` | Name shown in the library. |
| `description` | `string` | `""` | Description shown in the library. |
| `categories` | `table` | | Required. List of category ids. |
| `properties` | `table` | `{}` | List of property definitions. See [Creating Cells](Creating-Cells#properties). |
| `subtick` | `table` | `{}` | Subticks during which `update` is called. A cell with an empty list is never updated. |
| `directional` | `boolean` | | If true, `update` is called once for each entry in `outputs` instead of once per subtick. |
| `outputs` | `table` | `{ 0 }` | Directions a directional cell acts in, relative to its rotation. `0` is forward, `1` a clockwise quarter turn, `2` backward and `3` counterclockwise. |
| `drive` | `table` | | Actions that move the cell in the direction it faces, such as `{ push = true, pull = true }`. When another cell moves it that way, it skips its own update for that tick. |
| `rear` | `boolean` | | If true, cells are scanned starting from the back of the pass direction instead of the front. |
| `hostile` | `boolean` | `false` | Hostile cells count as enemies. A puzzle is solved when none are left. |

## Instance fields

| Field | Type | Description |
| --- | --- | --- |
| `rotation` | `number` | Direction the cell faces: `0` right, `1` down, `2` left, `3` up. |
| `props` | `table` | Property values, keyed by property id. |
| `x`, `y` | `number` | Position on the grid. |
| `simulator` | `Simulator` | The simulator the cell belongs to. Set while the cell is updating. |

## Behavior

These methods define how a cell acts and are meant to be overridden.

### `BaseCell:update(subtick, direction)`

Called every tick during the subticks listed in the class's `subtick` field. For a directional cell it is called once for each output, with `direction` set to that output's absolute direction. Otherwise it is called once per subtick.

| Parameter | Type |
| --- | --- |
| `subtick` | `number` |
| `direction` | `number` |

### `BaseCell:pushable(dx, dy)`

Returns whether the cell can be pushed in the given direction. Defaults to `true`.

| Parameter | Type |
| --- | --- |
| `dx` | `number` |
| `dy` | `number` |

Returns `boolean`.

### `BaseCell:eats(dx, dy)`

Returns whether a cell moving into this one is deleted. Defaults to `false`.

| Parameter | Type |
| --- | --- |
| `dx` | `number` |
| `dy` | `number` |

Returns `boolean`.

### `BaseCell:absorb(cell, dx, dy)`

Called when this cell eats another cell. `dx` and `dy` are the direction the other cell was moving in.

| Parameter | Type |
| --- | --- |
| `cell` | `BaseCell` |
| `dx` | `number` |
| `dy` | `number` |

### `BaseCell:generatable()`

Returns whether a generator can copy this cell. Defaults to `true`.

Returns `boolean`.

### `BaseCell:force(dx, dy, action)`

Returns the force this cell adds to a push or pull in the given direction. A push or pull fails if the total force reaches 0. Defaults to `0`.

| Parameter | Type |
| --- | --- |
| `dx` | `number` |
| `dy` | `number` |
| `action` | `"push"\|"pull"` |

Returns `number`.

### `BaseCell:divert(dx, dy, reverse)`

Called by divergers to redirect a moving cell. Does nothing by default.

| Parameter | Type |
| --- | --- |
| `dx` | `number` |
| `dy` | `number` |
| `reverse` | `boolean` |

### `BaseCell:draw(renderer, x, y, angle, scale, offset)`

Draws the cell. The default draws the cell's texture, so call `BaseCell.draw(self, renderer, ...)` first when adding to it.

| Parameter | Type |
| --- | --- |
| `renderer` | `Renderer` |
| `x` | `number` |
| `y` | `number` |
| `angle` | `number` |
| `scale` | `number` |
| `offset` | `number` |

## Actions

These methods are called from your own methods. They are not meant to be overridden.

### `BaseCell:push(dx, dy, force)`

Pushes the cell, and anything in its way, one tile. `dx` and `dy` default to the direction the cell faces.

| Parameter | Type |
| --- | --- |
| `dx` | `number?` |
| `dy` | `number?` |
| `force` | `number?` |

Returns `boolean`, whether the move happened.

### `BaseCell:pull(dx, dy, force)`

Moves the cell one tile and drags the cells behind it along. `dx` and `dy` default to the direction the cell faces.

| Parameter | Type |
| --- | --- |
| `dx` | `number?` |
| `dy` | `number?` |
| `force` | `number?` |

Returns `boolean`, whether the move happened.

### `BaseCell:nudge(dx, dy)`

Moves the cell one tile without pushing anything. Fails if the tile is occupied. `dx` and `dy` default to the direction the cell faces.

| Parameter | Type |
| --- | --- |
| `dx` | `number?` |
| `dy` | `number?` |

Returns `boolean`, whether the move happened.

### `BaseCell:generate(direction, options)`

Copies the cell behind this one into the tile in front, pushing out whatever is there. `direction` defaults to the direction the cell faces.

| Parameter | Type |
| --- | --- |
| `direction` | `number?` |
| `options` | `table?` |

Returns `boolean`.

### `BaseCell:rotate(amount)`

Rotates the cell by `amount` clockwise quarter turns.

| Parameter | Type |
| --- | --- |
| `amount` | `number` |

### `BaseCell:rotateNeighbors(amount, predicate)`

Rotates the four adjacent cells by `amount` clockwise quarter turns. If `predicate` is given, only cells it returns true for are rotated.

| Parameter | Type |
| --- | --- |
| `amount` | `number` |
| `predicate` | `function?` |

### `BaseCell:neighbors(distance, callback)`

Calls `callback(cell, x, y, dx, dy)` for every tile within `distance` steps, counted without diagonals. A distance of 1 gives the four adjacent tiles. `cell` is nil for an empty tile. Tiles outside the grid are skipped.

| Parameter | Type |
| --- | --- |
| `distance` | `number` |
| `callback` | `function` |

### `BaseCell:surrounding(distance, callback)`

Like `neighbors`, but covers the full square around the cell, diagonals included. A distance of 1 gives the eight surrounding tiles.

| Parameter | Type |
| --- | --- |
| `distance` | `number` |
| `callback` | `function` |

### `BaseCell:kill(exploded)`

Removes the cell from the grid.

| Parameter | Type |
| --- | --- |
| `exploded` | `boolean?` |
