Every cell inherits from `BaseCell` (`content/cells/abstract/BaseCell`). It cannot be instantiated directly.

## Class fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `string` | | Required. Lowercase letters, digits and `_`. Must be set on the class itself. |
| `title` | `string` | `"Base"` | Name in the library. |
| `description` | `string` | `""` | Description in the library. |
| `categories` | `table` | | Required. List of [category ids](Creating-Cells#categories). |
| `properties` | `table` | `{}` | [Property definitions](Creating-Cells#properties). |
| `subtick` | `table` | `{}` | Subticks `update` runs in. Empty means never. |
| `directional` | `boolean` | | Calls `update` once per entry in `outputs`. |
| `outputs` | `table` | `{ 0 }` | Output directions relative to rotation: `0` forward, `1` right, `2` back, `3` left. |
| `drive` | `table` | | Actions that move the cell forward, like `{ push = true, pull = true }`. A cell moved that way skips its update that tick. |
| `rear` | `boolean` | | Scans from the back of the pass direction instead of the front. |
| `hostile` | `boolean` | `false` | Counts as an enemy. A puzzle is solved when none remain. |

## Instance fields

| Field | Type | Description |
| --- | --- | --- |
| `rotation` | `number` | `0` right, `1` down, `2` left, `3` up. |
| `props` | `table` | Property values by id. |
| `x`, `y` | `number` | Grid position. |
| `simulator` | `Simulator` | Set while the cell updates. |

## Behavior

Override these to define how a cell acts.

### `BaseCell:update(subtick, direction)`

Runs during the cell's `subtick`s. Directional cells run once per output, with that output's direction.

| Parameter | Type |
| --- | --- |
| `subtick` | `number` |
| `direction` | `number` |

### `BaseCell:pushable(dx, dy)`

Whether the cell can be pushed. Default `true`.

| Parameter | Type |
| --- | --- |
| `dx` | `number` |
| `dy` | `number` |

Returns `boolean`.

### `BaseCell:eats(dx, dy)`

Whether cells moving into this one are deleted. Default `false`.

| Parameter | Type |
| --- | --- |
| `dx` | `number` |
| `dy` | `number` |

Returns `boolean`.

### `BaseCell:absorb(cell, dx, dy)`

Called after this cell eats `cell`.

| Parameter | Type |
| --- | --- |
| `cell` | `BaseCell` |
| `dx` | `number` |
| `dy` | `number` |

### `BaseCell:generatable()`

Whether generators can copy the cell. Default `true`.

Returns `boolean`.

### `BaseCell:force(dx, dy, action)`

Force added to a push or pull. The move fails if the total is 0 or less. Default `0`.

| Parameter | Type |
| --- | --- |
| `dx` | `number` |
| `dy` | `number` |
| `action` | `"push"\|"pull"` |

Returns `number`.

### `BaseCell:divert(dx, dy, reverse)`

Called by divergers. Does nothing by default.

| Parameter | Type |
| --- | --- |
| `dx` | `number` |
| `dy` | `number` |
| `reverse` | `boolean` |

### `BaseCell:draw(renderer, x, y, angle, scale, offset)`

Draws the cell. Call `BaseCell.draw` to keep the default sprite.

| Parameter | Type |
| --- | --- |
| `renderer` | `Renderer` |
| `x` | `number` |
| `y` | `number` |
| `angle` | `number` |
| `scale` | `number` |
| `offset` | `number` |

## Actions

Call these from your own methods.

### `BaseCell:push(dx, dy, force)`

Pushes the cell one tile, moving whatever is in the way. `dx` and `dy` default to the facing direction.

| Parameter | Type |
| --- | --- |
| `dx` | `number?` |
| `dy` | `number?` |
| `force` | `number?` |

Returns `boolean`, true if it moved.

### `BaseCell:pull(dx, dy, force)`

Moves the cell one tile and drags the cells behind it. `dx` and `dy` default to the facing direction.

| Parameter | Type |
| --- | --- |
| `dx` | `number?` |
| `dy` | `number?` |
| `force` | `number?` |

Returns `boolean`, true if it moved.

### `BaseCell:nudge(dx, dy)`

Moves the cell one tile without pushing. Fails if the tile is occupied. `dx` and `dy` default to the facing direction.

| Parameter | Type |
| --- | --- |
| `dx` | `number?` |
| `dy` | `number?` |

Returns `boolean`, true if it moved.

### `BaseCell:generate(direction, options)`

Copies the cell behind this one into the tile in front, pushing out what is there. `direction` defaults to the facing direction.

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

Rotates the four adjacent cells. With `predicate`, only cells it returns true for are rotated.

| Parameter | Type |
| --- | --- |
| `amount` | `number` |
| `predicate` | `function?` |

### `BaseCell:neighbors(distance, callback)`

Calls `callback(cell, x, y, dx, dy)` for each tile within `distance` steps, without diagonals. `cell` is nil for empty tiles.

| Parameter | Type |
| --- | --- |
| `distance` | `number` |
| `callback` | `function` |

### `BaseCell:surrounding(distance, callback)`

Same as `neighbors`, but covers the full square around the cell, diagonals included.

| Parameter | Type |
| --- | --- |
| `distance` | `number` |
| `callback` | `function` |

### `BaseCell:kill(exploded)`

Removes the cell from the grid.

| Parameter | Type |
| --- | --- |
| `exploded` | `boolean?` |
