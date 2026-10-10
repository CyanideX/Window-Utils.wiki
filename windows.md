# Windows

`wu.Windows` lists every CET window WindowUtils can see, with where it is, how big, and whether it's collapsed. It's read-only. Window Switcher builds its window list from it.

It needs a window list plugin: [WindowUtilsNative](native), which comes with WindowUtils, or Window Manager's RedCetWM. Without either, `Available()` is false and the list is empty.

## Quick Start

```lua
local W = GetMod("WindowUtils").Windows

if W.Available() then
    for _, w in ipairs(W.List()) do
        print(w.name, w.posX, w.posY, w.sizeX, w.sizeY, w.collapsed)
    end
end
```

## Things to know

- The list comes from CET's `layout.ini`. ImGui saves that a few seconds after a window moves, so positions run a little behind, and it keeps every window ImGui has ever seen, including ones from mods that aren't installed any more.
- A collapsed window's `sizeX` and `sizeY` are its open size, not its title bar.
- `List()` hands you WindowUtils' own table. It's read at most once a frame and updated in place, so read it but don't change it, and copy anything you want to keep past this frame.
- If you build something from the list (a sorted copy, a lookup by name), rebuild it only when `NamesVersion()` or `LayoutVersion()` moves:

```lua
local builtFor = -1

local function refresh()
    local v = W.NamesVersion()
    if v == builtFor then return end
    builtFor = v
    rebuildMyList(W.List())
end
```

## API

### `Windows.Available()`

**Returns:** `boolean` - true when there's a window list (WindowUtilsNative or RedCetWM)

### `Windows.Backend()`

**Returns:** `string|nil` - `"native"`, `"redcetwm"` or nil

### `Windows.List()`

Every window in the layout.

**Returns:** `table` - an array of `{ name, posX, posY, sizeX, sizeY, collapsed }`

### `Windows.Fresh()`

The same list, read again right now instead of once a frame. With WindowUtilsNative it also asks the plugin to look at `layout.ini` straight away. Only worth it when you need a change from earlier this frame.

**Returns:** `table` - same shape as `List()`

### `Windows.Get(name)`

**Returns:** `table|nil` - one window's entry, or nil if it isn't in the list

### `Windows.NamesVersion()`

**Returns:** `number` - moves when windows appear or disappear

### `Windows.LayoutVersion()`

**Returns:** `number` - moves when any window's position, size or collapsed state changes
