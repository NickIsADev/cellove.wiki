Everything on the `api` object that `main.lua` receives. This page is generated from `src/engine/modding/API.lua`, so edit the doc comments there instead of this file.

```lua
return function(api)
    api.categories.add({ id = "machines", title = "Machines", icon = "mymod/thing" })
    api.on("puzzle:solved", function() print("solved") end)
    api.on("puzzle:failed", function() print("failed") end)
end
```

> [!NOTE]
> IDs you pass to the `add` functions are prefixed with your mod ID. See [Getting Started](Getting-Started#mainlua).

<!-- api:start -->
## Contents

- [`api`](#api)
- [`api.settings`](#apisettings)
- [`api.mods`](#apimods)
- [`api.codecs`](#apicodecs)
- [`api.categories`](#apicategories)
- [`api.cells`](#apicells)
- [`api.markers`](#apimarkers)
- [`api.tools`](#apitools)
- [`api.scenes`](#apiscenes)
- [`api.menu`](#apimenu)
- [`api.pause`](#apipause)
- [`api.options`](#apioptions)
- [Types](#types)

## `api`

| function | description |
| --- | --- |
| [`api.merge`](#apimergepath-values) | deep-merges values into a constants path such as `background.logo` |
| [`api.overwrite`](#apioverwritepath-values) | replaces a constants table, like the splash list at `menu.splash.list` |
| [`api.patch`](#apipatchpath-patch) | runs patch(module) when the module first loads, or at once if it already has |
| [`api.replace`](#apireplacepath-replacement) | swaps a module that has not loaded yet for another value |
| [`api.wrap`](#apiwrappath-method-wrapper) | wraps a method; wrapper receives the original function first |
| [`api.require`](#apirequirepath) | requires a file relative to the mod folder |
| [`api.emit`](#apiemitname-) | emits `<modId>:<name>` to listeners |

### `api.merge(path, values)`

Deep-merges values into a constants path such as `background.logo`.

| parameter | type | description |
| --- | --- | --- |
| `path` | `string` | dotted path into the constants |
| `values` | `table` | keys to merge in |

```lua
api.merge("background.logo", { textures = { "mymod/thing" } })
```

### `api.overwrite(path, values)`

Replaces a constants table, like the splash list at `menu.splash.list`. Unlike `api.merge`, entries missing from values are removed.

| parameter | type | description |
| --- | --- | --- |
| `path` | `string` | dotted path into the constants |
| `values` | `table` | the new contents of the table |

```lua
api.overwrite("menu.splash.list", { "hello!", "goodbye!" })
```

### `api.patch(path, patch)`

Runs patch(module) when the module first loads, or at once if it already has. The module is changed in place.

| parameter | type | description |
| --- | --- | --- |
| `path` | `string` | module require path |
| `patch` | `function(module: table)` | edits the module |

```lua
api.patch("src/engine/simulation/Simulator", function(Simulator)
    function Simulator:hello()
        print("hello")
    end
end)
```

### `api.replace(path, replacement)`

Swaps a module that has not loaded yet for another value.

| parameter | type | description |
| --- | --- | --- |
| `path` | `string` | module require path |
| `replacement` | `any` | value `require` returns instead |

```lua
api.replace("src/engine/audio/Audio", api.require("audio"))
```

### `api.wrap(path, method, wrapper)`

Wraps a method; wrapper receives the original function first.

| parameter | type | description |
| --- | --- | --- |
| `path` | `string` | module require path |
| `method` | `string` | name of the method to wrap |
| `wrapper` | `function(original: function, ...): ...` | runs in place of the method |

```lua
api.wrap("src/engine/simulation/Simulator", "push", function(original, self, ...)
    print("pushing")
    return original(self, ...)
end)
```

### `api.require(path)`

Requires a file relative to the mod folder.

| parameter | type | description |
| --- | --- | --- |
| `path` | `string` | file path without the extension |

**Returns** `any`

```lua
local util = api.require("util")
```

### `api.emit(name, ...)`

Emits `<modId>:<name>` to listeners.

| parameter | type | description |
| --- | --- | --- |
| `name` | `string` | event name without the mod prefix |
| `...` | `any` | arguments passed to each listener |

```lua
api.emit("powered", cell)
```

## `api.settings`

| function | description |
| --- | --- |
| [`api.settings.define`](#apisettingsdefinename-default) | registers a setting under the mod namespace with a default |
| [`api.settings.get`](#apisettingsgetname) | returns the setting's current value |
| [`api.settings.set`](#apisettingssetname-value) | changes a setting and saves it |
| [`api.settings.listen`](#apisettingslistenname-callback) | calls callback with the new value when the setting changes |

### `api.settings.define(name, default)`

Registers a setting under the mod namespace with a default. Its type is set by the default and the value is saved between sessions.

| parameter | type | description |
| --- | --- | --- |
| `name` | `string` |  |
| `default` | `any` | value used until the setting is changed |

```lua
api.settings.define("volume", 5)
```

### `api.settings.get(name)`

Returns the setting's current value.

| parameter | type | description |
| --- | --- | --- |
| `name` | `string` |  |

**Returns** `any`

```lua
local volume = api.settings.get("volume")
```

### `api.settings.set(name, value)`

Changes a setting and saves it. The setting has to be defined first.

| parameter | type | description |
| --- | --- | --- |
| `name` | `string` |  |
| `value` | `any` |  |

```lua
api.settings.set("volume", 8)
```

### `api.settings.listen(name, callback)`

Calls callback with the new value when the setting changes.

| parameter | type | description |
| --- | --- | --- |
| `name` | `string` |  |
| `callback` | `function(value: any)` |  |

```lua
api.settings.listen("volume", function(value)
    print("volume is now", value)
end)
```

## `api.mods`

| function | description |
| --- | --- |
| [`api.mods.has`](#apimodshasname) | true if the mod is loaded without errors |
| [`api.mods.get`](#apimodsgetname) | returns the other mod's exports table, if it loaded |

### `api.mods.has(name)`

True if the mod is loaded without errors.

| parameter | type | description |
| --- | --- | --- |
| `name` | `string` | mod ID |

**Returns** `boolean`

```lua
if api.mods.has("othermod") then
    print("othermod is loaded")
end
```

### `api.mods.get(name)`

Returns the other mod's exports table, if it loaded.

| parameter | type | description |
| --- | --- | --- |
| `name` | `string` | mod ID |

**Returns** `table?`

```lua
local other = api.mods.get("othermod")
if other then other.hello() end
```

## `api.codecs`

| function | description |
| --- | --- |
| [`api.codecs.add`](#apicodecsaddcodec) | adds a contraption codec; it needs new(data), decode and encode |

### `api.codecs.add(Codec)`

Adds a contraption codec; it needs new(data), decode and encode.

| parameter | type | description |
| --- | --- | --- |
| `Codec` | `table` | codec class |

```lua
api.codecs.add(api.require("MyCodec"))
```

## `api.categories`

| function | description |
| --- | --- |
| [`api.categories.add`](#apicategoriesaddspec) | adds a cell library category, ID gets the mod prefix |

### `api.categories.add(spec)`

Adds a cell library category, ID gets the mod prefix.

| parameter | type | description |
| --- | --- | --- |
| `spec` | `ModCategory` |  |

```lua
api.categories.add({
    id = "machines",
    title = "Machines",
    icon = "mymod/thing"
})
```

## `api.cells`

| function | description |
| --- | --- |
| [`api.cells.add`](#apicellsaddclass) | registers a cell class defined in code instead of the cells folder |

### `api.cells.add(class)`

Registers a cell class defined in code instead of the cells folder.

| parameter | type | description |
| --- | --- | --- |
| `class` | `table` | cell class built from BaseCell |

```lua
api.cells.add(api.require("Eraser"))
```

## `api.markers`

| function | description |
| --- | --- |
| [`api.markers.add`](#apimarkersaddspec) | adds an editor marker button |

### `api.markers.add(spec)`

Adds an editor marker button.

| parameter | type | description |
| --- | --- | --- |
| `spec` | `ModMarker` |  |

```lua
api.markers.add({
    id = "flag",
    title = "Flag"
})
```

## `api.tools`

| function | description |
| --- | --- |
| [`api.tools.add`](#apitoolsaddspec) | adds an editor tool |

### `api.tools.add(spec)`

Adds an editor tool.

| parameter | type | description |
| --- | --- | --- |
| `spec` | `ModTool` |  |

```lua
api.tools.add({
    id = "stamp",
    key = "x",
    texture = "mymod/stamp",
    title = "Stamp",
    description = "Places a stamp.",
    class = api.require("Stamp")
})
```

## `api.scenes`

| function | description |
| --- | --- |
| [`api.scenes.add`](#apiscenesaddname-scene) | registers a scene and returns its prefixed name |

### `api.scenes.add(name, Scene)`

Registers a scene and returns its prefixed name.

| parameter | type | description |
| --- | --- | --- |
| `name` | `string` |  |
| `Scene` | `table` | scene class |

**Returns** `string`

```lua
local name = api.scenes.add("gallery", api.require("Gallery"))
```

## `api.menu`

| function | description |
| --- | --- |
| [`api.menu.add`](#apimenuaddspec) | adds a button to the main menu |

### `api.menu.add(spec)`

Adds a button to the main menu.

| parameter | type | description |
| --- | --- | --- |
| `spec` | `ModMenuButton` |  |

```lua
api.menu.add({
    id = "gallery",
    texture = "mymod/gallery",
    title = "Gallery",
    scene = api.scenes.add("gallery", api.require("Gallery"))
})
```

## `api.pause`

| function | description |
| --- | --- |
| [`api.pause.add`](#apipauseaddlayout-spec) | adds an entry above "back" in the "editor" or "puzzle" pause menu |

### `api.pause.add(layout, spec)`

Adds an entry above "back" in the "editor" or "puzzle" pause menu.

| parameter | type | description |
| --- | --- | --- |
| `layout` | `"editor"\|"puzzle"` | menu the entry goes in |
| `spec` | `ModPauseButton` |  |

```lua
api.pause.add("editor", {
    id = "export",
    texture = "mymod/export",
    title = "Export",
    action = function() print("exported") end
})
```

## `api.options`

| function | description |
| --- | --- |
| [`api.options.add`](#apioptionsaddspec) | adds a row to the options menu |

### `api.options.add(spec)`

Adds a row to the options menu. A default also defines the setting.

| parameter | type | description |
| --- | --- | --- |
| `spec` | `ModOption` |  |

```lua
api.options.add({
    key = "volume",
    title = "Volume",
    kind = "slider",
    default = 5,
    min = 0,
    max = 10
})
```

## Types

Tables passed to the `add` functions. A trailing `?` marks an optional field.

### `ModAPI`

| field | type | description |
| --- | --- | --- |
| `id` | `string` | the mod's ID |
| `path` | `string` | the mod's folder |
| `constants` | `table` | the game's constants, change them with `api.merge` |
| `exports` | `table` | shared with other mods through `api.mods.get` |
| `on` | `function(name: string, callback: function)` | listens to an event |
| `off` | `function(name: string, callback: function)` | removes a listener added with `api.on` |

### `ModCategory`

| field | type | description |
| --- | --- | --- |
| `id` | `string` | unique within the mod, gets the mod prefix |
| `title` | `string` | name shown in the cell library |
| `icon` | `string` | texture shown for the category |
| `parent?` | `string` | full ID of the category it is listed under |

### `ModMarker`

| field | type | description |
| --- | --- | --- |
| `id` | `string` | unique within the mod, gets the mod prefix |
| `title` | `string` | name shown on the button |
| `description?` | `string` | tooltip, generated from the title by default |

### `ModTool`

| field | type | description |
| --- | --- | --- |
| `id` | `string` | unique within the mod, gets the mod prefix |
| `key?` | `string` | hotkey, claimed so conflicts are reported |
| `texture` | `string` | icon shown on the toolbar |
| `title` | `string` | name shown in the tooltip |
| `description` | `string` | text shown in the tooltip |
| `class` | `table` | tool class built from BaseTool |

### `ModMenuButton`

| field | type | description |
| --- | --- | --- |
| `id` | `string` | unique within the mod, gets the mod prefix |
| `folder?` | `string` | texture folder, defaults to "cells" |
| `texture` | `string` | icon shown on the button |
| `title` | `string` | name shown in the tooltip |
| `scene?` | `string` | scene opened on click |
| `action?` | `function` | runs on click |

### `ModPauseButton`

| field | type | description |
| --- | --- | --- |
| `id` | `string` | unique within the mod, gets the mod prefix |
| `folder?` | `string` | texture folder, defaults to "cells" |
| `texture` | `string` | icon shown on the button |
| `title` | `string` | name shown on the button |
| `action` | `function` | runs on click |

### `ModOption`

| field | type | description |
| --- | --- | --- |
| `key` | `string` | setting name, gets the mod prefix |
| `title` | `string` | name shown in the options menu |
| `kind` | `"slider"\|"toggle"` | input type |
| `default?` | `any` | value used until the player changes it |
| `min?` | `number` | lowest slider value |
| `max?` | `number` | highest slider value |
| `format?` | `function(value: any): string` | turns the value into the text shown beside the slider |
| `deferred?` | `boolean` | applies on restart instead of live |

<!-- api:end -->
