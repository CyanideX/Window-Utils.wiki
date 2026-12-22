# Windows

`wu.Windows` lists every CET window WindowUtils can see, with where it is, how big, and whether it's collapsed. It can also hide, lock and move other mods' windows for you. Window Switcher builds its window list from it.

It needs WindowUtils 1.2.0, so check for it first: `if wu.Windows then ... end`.

The list comes from [WindowUtilsNative](native), the RED4ext plugin that ships with WindowUtils. Without RED4ext, `Available()` is false and the list is empty. The rest of WindowUtils works fine without it.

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
- A window titled `"Title###id"` is listed as `"###id"`, because that's all ImGui saves for it. Every function on this page takes either spelling for it.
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

**Returns:** `boolean` - true when WindowUtilsNative is loaded

### `Windows.Backend()`

**Returns:** `string|nil` - `"native"`, or nil without the plugin

### `Windows.List()`

Every window in the layout.

**Returns:** `table` - an array of `{ name, posX, posY, sizeX, sizeY, collapsed }`

### `Windows.Fresh()`

The same list, but it asks the plugin to look at `layout.ini` right now instead of using this frame's read. Only worth it when you need a change from earlier this frame.

**Returns:** `table` - same shape as `List()`

### `Windows.Get(name)`

**Returns:** `table|nil` - one window's entry, or nil if it isn't in the list

### `Windows.NamesVersion()`

**Returns:** `number` - moves when windows appear or disappear

### `Windows.LayoutVersion()`

**Returns:** `number` - moves when any window's position, size or collapsed state changes

### `Windows.IsActive(name)`

Whether the window's mod is drawing it right now, docked windows included. This needs WindowUtilsNative's live reader. Without it there's no way to tell.

**Returns:** `boolean|nil` - true or false with the reader, nil without it

### `Windows.LastSeen(name)`

When the window was last drawn, as a clock time in seconds. While it's being drawn you get the current time.

**Returns:** `number|nil` - nil if the reader hasn't seen it stop

### `Windows.ExpandedSize(name)`

**Returns:** `number|nil, number|nil` - the window's open size, also while it's collapsed

### `Windows.Rect(name)`

Where the window is right now. With the live reader that's exact. Without it, it comes from `layout.ini` and runs a few seconds behind. A collapsed window gives its open size. A hidden window gives its parked spot, so check `IsHidden` first if that matters.

**Returns:** `number|nil, number|nil, number|nil, number|nil, boolean|nil` - x, y, w, h and collapsed, or nil if WindowUtils doesn't know the window

### `Windows.IsHeld(name)`

Whether the mouse is holding the window: dragging it, or holding something inside it down. This needs WindowUtilsNative's live reader.

**Returns:** `boolean|nil` - true or false with the reader, nil without it

## Hiding, locking and moving windows

These move windows by name. WindowUtils never opens another mod's window to move it, since that would change how the window looks for a frame.

Hiding and locking take an **owner**: your mod's name. A window stays hidden while anyone still hides it, so two mods hiding the same window never undo each other. If Window Switcher hides a window and a tutorial hides it too, the tutorial ending doesn't bring it back. [`API.HideWindow`](api#apihidewindowwindowname) uses the same list with the owner `"API"`.

```lua
local W = GetMod("WindowUtils").Windows

W.Hide("Some Window", "MyMod")
W.Show("Some Window", "MyMod")   -- back where it was, unless someone else still hides it

W.Lock("Some Window", "MyMod", { x = 100, y = 100, w = 400, h = 300 })
W.Unlock("Some Window", "MyMod")
```

Things to know:

- Hiding parks the window at 10000, 10000 and collapses it, which is as close to hidden as ImGui allows. ImGui keeps a sliver of a parked window in the bottom-right corner if its mod still draws it. WindowUtils tracks hidden windows by name, so that sliver never counts as shown.
- ImGui can't move a window it hasn't made yet. With the live reader, a hide, show or place for a window that isn't open yet happens the moment it opens. Without the reader it doesn't happen at all.
- WindowUtils forgets all of this when the game closes. Save your own choices and hide again next session.
- Windows WindowUtils manages (drawn with `wu.Begin` or run through `wu.Update`) get moved on their own next frame instead of by name.
- [Override All Windows](guide#override-all-windows) leaves hidden and locked windows alone.
- A window docked into another one can't be moved by itself. Anything you ask for waits until the player pulls it out, and locks don't fight the dock.
- A `rect` is `{ x, y, w, h, collapsed }`. Leave out any part you don't want changed.

### `Windows.Hide(name, owner, rect)`

Parks the window and collapses it. If someone already hides it, you're just added as an owner.

| Parameter | Type | Description |
|-----------|------|-------------|
| name | string | Window name |
| owner | string | Your mod's name |
| rect | table\|nil | Where `Show` should put it back. Defaults to where it is now |

**Returns:** `boolean` - false for a bad name or owner

### `Windows.Show(name, owner, rect)`

Drops your hide. When the last owner shows it, it goes back to `rect`, or where it was hidden from, or the middle of the screen if neither is known. Calling it on a window nobody hid just moves it to `rect`, if you give one, and an empty `{}` centres it.

**Returns:** `boolean` - false while another owner still hides it, or for a bad name or owner

### `Windows.IsHidden(name)`

**Returns:** `boolean`

### `Windows.HiddenBy(name)`

**Returns:** `string[]|nil` - the owners hiding it, as a new list

### `Windows.Lock(name, owner, rect)`

Keeps the window at `rect`. It can still be dragged, and it snaps back when you let go of the mouse. `w` and `h` are optional. If several owners lock it, the most recent `Lock` wins. Hidden windows aren't held, and locks are only checked while the overlay is open. If the window's own limits won't allow the size, it only gets the position.

**Returns:** `boolean` - false for a bad name, owner or rect (it needs at least `x` and `y`)

### `Windows.Unlock(name, owner)`

**Returns:** `boolean` - false if that owner hadn't locked it

### `Windows.LockedBy(name)`

**Returns:** `string[]|nil` - the owners locking it, as a new list

### `Windows.Place(name, rect)`

Moves the window once.

**Returns:** `boolean` - false for a bad name or rect

### `Windows.Focus(name)`

Brings the window to the front.

**Returns:** `boolean` - false for a bad name

### `Windows.Rescue(name)`

If less than half the window is on screen, or it's parked without being hidden through here, it's moved to the middle of the screen at its size, shrunk to fit if it's bigger than the display.

**Returns:** `boolean` - true if it moved. Hidden windows aren't rescued, so show them first.
