Everything on the `api` object that `main.lua` receives. This page is generated from `src/engine/modding/API.lua`.

<!-- api:start -->
## Contents

- [api](#api)
- [api.settings](#apisettings)
- [api.mods](#apimods)
- [api.codecs](#apicodecs)
- [api.categories](#apicategories)
- [api.cells](#apicells)
- [api.markers](#apimarkers)
- [api.tools](#apitools)
- [api.scenes](#apiscenes)
- [api.menu](#apimenu)
- [api.pause](#apipause)
- [api.options](#apioptions)
- [Types](#types)

## api

### `api.merge(path, values)`

Deep-merges values into a constants path such as `background.logo`.

| Parameter | Type |
| --- | --- |
| `path` | `string` |
| `values` | `table` |

### `api.patch(path, patch)`

Runs patch(module) when the module first loads, or at once if it already has.

| Parameter | Type |
| --- | --- |
| `path` | `string` |
| `patch` | `function(module: table)` |

### `api.replace(path, replacement)`

Swaps a module that has not loaded yet for another value.

| Parameter | Type |
| --- | --- |
| `path` | `string` |
| `replacement` | `any` |

### `api.wrap(path, method, wrapper)`

Wraps a method; wrapper receives the original function first.

| Parameter | Type |
| --- | --- |
| `path` | `string` |
| `method` | `string` |
| `wrapper` | `function(original: function, ...): ...` |

### `api.require(path)`

Requires a file relative to the mod folder.

| Parameter | Type |
| --- | --- |
| `path` | `string` |

### `api.emit(name, ...)`

Emits `<modId>:<name>` to listeners.

| Parameter | Type |
| --- | --- |
| `name` | `string` |
| `...` | `any` |

## api.settings

### `api.settings.define(name, default)`

Registers a setting under the mod namespace with a default.

| Parameter | Type |
| --- | --- |
| `name` | `string` |
| `default` | `any` |

### `api.settings.listen(name, callback)`

Calls callback when the setting changes.

| Parameter | Type |
| --- | --- |
| `name` | `string` |
| `callback` | `function` |

## api.mods

### `api.mods.has(name)`

True if the mod is loaded without errors.

| Parameter | Type |
| --- | --- |
| `name` | `string` |

Returns `boolean`.

### `api.mods.get(name)`

Returns the other mod's exports table, if it loaded.

| Parameter | Type |
| --- | --- |
| `name` | `string` |

Returns `table?`.

## api.codecs

### `api.codecs.add(Codec)`

Adds a contraption codec; it needs new(data), decode and encode.

| Parameter | Type |
| --- | --- |
| `Codec` | `table` |

## api.categories

### `api.categories.add(spec)`

Adds a cell library category, id gets the mod prefix.

| Parameter | Type |
| --- | --- |
| `spec` | `ModCategory` |

## api.cells

### `api.cells.add(class)`

Registers a cell class defined in code instead of the cells folder.

| Parameter | Type |
| --- | --- |
| `class` | `table` |

## api.markers

### `api.markers.add(spec)`

Adds an editor marker button.

| Parameter | Type |
| --- | --- |
| `spec` | `ModMarker` |

## api.tools

### `api.tools.add(spec)`

Adds an editor tool.

| Parameter | Type |
| --- | --- |
| `spec` | `ModTool` |

## api.scenes

### `api.scenes.add(name, Scene)`

Registers a scene and returns its prefixed name.

| Parameter | Type |
| --- | --- |
| `name` | `string` |
| `Scene` | `table` |

Returns `string`.

## api.menu

### `api.menu.add(spec)`

Adds a button to the main menu.

| Parameter | Type |
| --- | --- |
| `spec` | `ModMenuButton` |

## api.pause

### `api.pause.add(layout, spec)`

Adds an entry above "back" in the "editor" or "puzzle" pause menu.

| Parameter | Type |
| --- | --- |
| `layout` | `"editor"\|"puzzle"` |
| `spec` | `ModPauseButton` |

## api.options

### `api.options.add(spec)`

Adds a row to the options scene.

| Parameter | Type |
| --- | --- |
| `spec` | `ModOption` |

## Types

### ModCategory

| Field | Type | Description |
| --- | --- | --- |
| `id` | `string` |  |
| `title` | `string` |  |
| `icon` | `string` | texture shown for the category |

### ModMarker

| Field | Type | Description |
| --- | --- | --- |
| `id` | `string` |  |
| `title` | `string` |  |
| `description?` | `string` |  |
| `rotates?` | `boolean` |  |

### ModTool

| Field | Type | Description |
| --- | --- | --- |
| `id` | `string` |  |
| `key?` | `string` | hotkey, claimed so conflicts are reported |
| `texture` | `string` |  |
| `title` | `string` |  |
| `description` | `string` |  |
| `class` | `table` | tool class built from BaseTool |

### ModMenuButton

| Field | Type | Description |
| --- | --- | --- |
| `id` | `string` |  |
| `folder?` | `string` | texture folder, defaults to "cells" |
| `texture` | `string` |  |
| `title` | `string` |  |
| `scene?` | `string` | scene opened on click |
| `action?` | `function` | runs on click |

### ModPauseButton

| Field | Type | Description |
| --- | --- | --- |
| `id` | `string` |  |
| `folder?` | `string` | texture folder, defaults to "cells" |
| `texture` | `string` |  |
| `title` | `string` |  |
| `action` | `function` |  |

### ModOption

| Field | Type | Description |
| --- | --- | --- |
| `key` | `string` |  |
| `title` | `string` |  |
| `kind` | `"slider"\|"toggle"` |  |
| `default?` | `any` |  |
| `min?` | `number` |  |
| `max?` | `number` |  |
| `format?` | `function(value: any): string` |  |
| `deferred?` | `boolean` | applies on restart instead of live |

<!-- api:end -->
