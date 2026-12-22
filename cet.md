# CET

`wu.CET` opens and closes CET's own windows (Console, Bindings, Settings and the rest) and handles its top bar. It presses the buttons on that bar for you, the same as a click, so CET's bar, WindowUtils' themed one and every mod that asks see the same thing. It works with the bar hidden too.

It needs WindowUtils 1.4.0, so check for it first: `if wu.CET then ... end`.

## Quick Start

```lua
local CET = GetMod("WindowUtils").CET

if CET and CET.Available() then
    CET.Open("Console")
end
```

## Things to know

- `Available()` is false while the overlay is closed, without [WindowUtilsNative](native)'s live reader, and on CET 1.38 and older, which has no top bar. Nothing opens or closes while it's false, and calls made then aren't saved up for later.
- A press lands on the next frame, and `IsOpen()` catches up the frame after. Calling `Open` every frame until then is harmless, it only presses once.
- Closing Bindings or Settings with unsaved changes brings up CET's own prompt, so the window can stay open.
- A window that's minimized by Window Switcher, or docked into another, still counts as open.

## API

### `CET.Available()`

**Returns:** `boolean` - true when Open, Close and ReloadMods will land

### `CET.Names()`

The windows on CET's bar, in order: `Console`, `Bindings`, `Settings`, `TweakDB Editor`, `Game Log`, `ImGui Debug`. Every function that takes a `name` wants one of these.

**Returns:** `table` - WindowUtils' own array, so don't change it

### `CET.WindowName(name)`

The name to use with [`wu.Windows`](windows). It's the same as `name` except for `ImGui Debug`, which opens `Dear ImGui Debug Log` along with a few more of ImGui's windows.

**Returns:** `string|nil`

### `CET.IsOpen(name)`

**Returns:** `boolean`

### `CET.Open(name)`, `CET.Close(name)`, `CET.Toggle(name)`

`Open` and `Close` do nothing when the window is already that way.

**Returns:** `boolean` - false when it can't press right now, or for a name it doesn't know

### `CET.ReloadMods()`

Presses Reload Mods.

**Returns:** `boolean`

### `CET.CloseOverlay()`

Closes the overlay by pressing the player's overlay key.

**Returns:** `boolean` - false when it's already closed, or the key isn't on the keyboard

### `CET.TopBar()`, `CET.SetTopBar(mode)`

The player's Top Bar setting: `"shown"`, `"autohide"` or `"hidden"`. Setting it saves it, so only do that when the player asked for it.

**Returns:** `TopBar` gives the mode, `SetTopBar` false for a mode it doesn't know

### `CET.TopBarBottom()`

The y to put a window at so it sits right under the bar, whichever one is in use. It's the top of the screen when the bar is set to hidden.

**Returns:** `number|nil` - nil when there's no bar
