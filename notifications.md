# Notifications

Toasts in a corner of the screen, with their own entry and exit animations, pulsing borders, pinned toasts and per-toast overrides.

They show whether the CET overlay is open or not. They're drawn on ImGui's foreground layer, so they sit above every window, and they aren't windows themselves.

The module is exposed as `wu.Notify`.

## Quick Start

```lua
local wu = GetMod("WindowUtils")
local notify = wu.Notify

notify.info("Settings loaded")
notify.success("Preset saved!")
notify.warn("Missing configuration key")
notify.error("Failed to connect")
```

## API Reference

### `info(message, opts?)`

Info toast, blue border. Returns the toast id from `show()`.

### `success(message, opts?)`

Success toast, green border. Returns the toast id.

### `warn(message, opts?)`

Warning toast, yellow border. Returns the toast id.

### `error(message, opts?)`

Error toast, red border. Returns the toast id.

### `pulse(message, opts?)`

Info toast with a pulsing border. Returns the toast id.

Fills in these unless `opts` already has them: `pulse = { speed = 4.0, strokeMin = 0, strokeMax = 1.5, easing = "easeInOut" }`, `borderColor = { 0.8, 0.2, 1.0, 0.9 }` and `icon = IconGlyphs.LightningBoltCircle`. It copies `opts` first, so your table isn't touched.

### `show(message, level?, opts?)`

Show a toast with a level or a registered type.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| message | string | - | Toast text. Anything else goes through `tostring` |
| level | string | "info" | Level name or registered type name |
| opts.ttl | number | config.ttl | Seconds on screen before the exit animation starts |
| opts.pinned | boolean | false | Stays until dismissed |
| opts.borderColor | table | nil | RGBA border color |
| opts.pulse | table | nil | Pulse config: {speed, strokeMin, strokeMax, easing} |
| opts.padding | number | config.toastPadding | Inner padding |
| opts.rounding | number | config.windowRounding | Corner radius |
| opts.borderSize | number | config.windowBorderSize | Border thickness |
| opts.width | number\|"auto" | config.toastWidth | Width |
| opts.height | number\|"auto" | config.toastHeight | Height |
| opts.icon | string\|false\|nil | nil | Your own glyph, `false` for none, nil for the level's |
| opts.category | string\|nil | nil | Category for `clearCategory()` |
| opts.onDismiss | function\|nil | nil | Called with the toast id when it's removed, however that happens (see Callback Timing) |

Those are the only keys `show()` reads. A registered type's defaults get merged in first (see `registerType`), and anything else is ignored.

What it accepts:
- `opts.icon` has to be a string or `false`. Anything else counts as nil.
- `opts.borderColor` has to be a table starting with a number, or the level color is used.
- `opts.pulse` has to be a table.
- `opts.category` has to be a string.
- `opts.pinned` has to be exactly `true`. A pinned toast ignores `opts.ttl`.

A level that isn't `info`, `success`, `warn`, `error` or a registered type gets the info glyph and the palette's dark blue. Register it with `registerType` or pass `icon` and `borderColor` to style it.

Too many toasts: only the first `maxVisible` draw. The rest wait in the queue, and their ttl only starts once they get a spot, so each one gets its full time on screen. Once the queue passes `maxVisible * 2`, the oldest unpinned toast is dropped (its `onDismiss` fires). Pinned toasts are never dropped, and they don't block the drop either.

**Returns:** `number`, the toast id (for `dismiss()`, `getPulseConfig()`, `setPulseConfig()`, `setBorderColor()`)

### `dismiss(id)`

Remove one toast by id. Handy for pinned ones.

It's pulled out of the queue straight away, so there's no exit animation, but `onDismiss` still fires.

**Returns:** `boolean`, true if it was found

### `getPulseConfig(id)`

The toast's actual pulse table, not a copy. Change it and the toast picks it up next frame.

**Returns:** `table|nil`, nil if there's no such toast or it doesn't pulse

```lua
local pulse = notify.getPulseConfig(toastId)
if pulse then
    pulse.speed = 8.0
    pulse.strokeMax = 3.0
    pulse.easing = "bounce"
end
```

The toast keeps whatever table you gave it. If several toasts got the same table, from one `registerType` preset or a table you reused, editing it changes all of them, and future toasts from that preset too. Give a toast its own table, or use `setPulseConfig`, if you only want to change one.

### `setPulseConfig(id, pulse)`

Turn a toast's pulse on, swap it, or turn it off, without dismissing it.

| Parameter | Type | Description |
|-----------|------|-------------|
| id | number | Toast id |
| pulse | table\|nil | Pulse config, or nil to stop pulsing |

**Returns:** `boolean`, false if the toast isn't there or `pulse` isn't a table or nil

```lua
-- Start pulsing
notify.setPulseConfig(toastId, { speed = 6.0, strokeMin = 0, strokeMax = 2.0, easing = "bounce" })

-- Stop
notify.setPulseConfig(toastId, nil)
```

### `setBorderColor(id, color)`

Change a toast's border color without dismissing it.

| Parameter | Type | Description |
|-----------|------|-------------|
| id | number | Toast id |
| color | table | RGBA array, like {1.0, 0.5, 0.0, 1.0} |

**Returns:** `boolean`, false if the toast isn't there or the color isn't a table starting with a number

```lua
notify.setBorderColor(toastId, { 1.0, 0.0, 0.0, 1.0 })
```

### `registerType(name, defaults)`

Save a preset under a name, then use the name as the `level` in `show()`.

```lua
notify.registerType("achievement", {
    icon = IconGlyphs.Trophy,
    borderColor = { 1.0, 0.84, 0.0, 1.0 },
    pulse = { speed = 3.0, strokeMin = 0, strokeMax = 2.0, easing = "easeInOut" },
    ttl = 5.0,
})

notify.show("Achievement unlocked!", "achievement")
```

`name` has to be a string and `defaults` a table, or the call does nothing. Registering a name again replaces it. `defaults` is kept as-is, not copied, and merged into `opts` on every `show()` for that level, with `opts` winning. It can hold any key `show()` reads.

### `configure(opts)`

Change the defaults for every toast. Only the keys you pass change. Unknown keys are ignored without a word, so check spelling.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| position | string | "topRight" | "topRight", "topLeft", "bottomRight", "bottomLeft". Anything else is treated as topRight |
| maxVisible | number | 5 | Most toasts drawn at once |
| ttl | number | 3.0 | Seconds a toast stays |
| safeZone | number | 20 | Pixels from the screen edge |
| toastWidth | number\|"auto" | "auto" | Width. 0 or "auto" fits the text on one line, a number wraps it |
| toastHeight | number\|"auto" | "auto" | Height. 0 or "auto" fits the content |
| toastPadding | number | 24 | Inner padding |
| spacing | number | 10 | Gap between toasts |
| windowRounding | number | 0 | Corner rounding. 0 uses ImGui's window rounding |
| windowBorderSize | number | 3.0 | Border thickness |
| borderOpacity | number | 0.8 | Border opacity, 0 to 1 |
| entryAnimation | string | "slideUp" | Entry animation |
| entryEasing | string | "easeIn" | Entry easing |
| entryDuration | number | 0.2 | Entry time in seconds |
| exitAnimation | string | "fade" | Exit animation |
| exitEasing | string | "easeOut" | Exit easing |
| exitDuration | number | 0.5 | Exit time in seconds |

`configure` is shared by every mod using WindowUtils, so another mod can change these too.

### `clear(force?)`

Remove every toast except pinned ones, or pinned ones too with `force = true`. No exit animation, but each one's `onDismiss` fires. The `onClear` callbacks don't run.

### `clearCategory(category)`

Remove every toast in that category, pinned ones included. No exit animation, but each one's `onDismiss` fires. Does nothing if `category` isn't a string.

Then every `onClear` callback runs, even if nothing matched.

### `onClear(callback)`

Register a function that `clearCategory()` calls with the category string. Non-functions are ignored.

### `count()`

**Returns:** `number`, how many toasts are in the queue, drawn or waiting

### `draw()`

Internal. WindowUtils calls it every frame there's a toast.

## Entry and Exit Animations

Entry and exit each have their own animation, easing and duration.

### Animation Types

| Type | Entry | Exit |
|------|---------------|---------------|
| "slideUp" | Slides up from below | Slides up and away |
| "slideDown" | Slides down from above | Slides down and away |
| "slideLeft" | Slides in from the right | Slides away to the left |
| "slideRight" | Slides in from the left | Slides away to the right |
| "fade" | Fades in | Fades out |

The slides move 40 pixels and fade at the same time. An unknown name just fades.

### Easing Curves

| Curve | Description |
|-------|-------------|
| "linear" | Constant speed |
| "easeIn" | Quadratic, speeds up |
| "easeOut" | Quadratic, slows down |
| "easeInOut" | Quadratic at both ends |
| "exponential" | Fast start, eases into place: 1 - 2^(-10*t) |
| "bounce" | Bounces at the end |

An unknown easing name is linear.

### Configuration Example

```lua
notify.configure({
    entryAnimation = "slideDown",
    entryEasing = "exponential",
    entryDuration = 0.3,
    exitAnimation = "slideUp",
    exitEasing = "bounce",
    exitDuration = 0.8,
})
```

When a toast goes, the ones after it slide over to close the gap.

## Pinned Toasts

A pinned toast stays until the player clicks its X or you call `dismiss(id)`. Both fire `onDismiss`. The difference is the animation:

- The X unpins it and plays the normal exit animation. `onDismiss` fires once that's finished.
- `dismiss(id)` removes it on the spot and fires `onDismiss` straight away.

```lua
local id = notify.show("Download complete", "success", { pinned = true })

-- Later, remove it now (no exit animation, onDismiss still fires)
notify.dismiss(id)

-- Or react to the player closing it
notify.show("Action required", "warn", {
    pinned = true,
    onDismiss = function(toastId)
        -- Runs after the exit animation, once the toast is gone
        print("Toast " .. toastId .. " fully dismissed")
    end,
})
```

The X can only be clicked while the CET overlay is open, since the mouse doesn't reach ImGui otherwise. With the overlay shut a pinned toast just sits there.

## Callback Timing

`onDismiss` fires once for every toast that leaves the queue, however it leaves. The toast is already gone by then, so you can show or dismiss other toasts from it. An error in it, or in an `onClear` callback, is caught and printed to the CET console.

| Path | `onDismiss` fires |
|------|-------------------|
| ttl runs out and the exit animation finishes | yes |
| Pinned toast closed with the X | yes, after the exit animation |
| `dismiss(id)` | yes, straight away |
| `clear()` / `clear(true)` | yes, straight away |
| `clearCategory(category)` | yes, straight away |
| Dropped because the queue was full | yes |

## Pulse Effect

Any toast can have a pulsing border. Its opacity and thickness follow a sine wave.

While a toast pulses, `borderOpacity` is ignored: the border's alpha follows the pulse from 0.4 to 1.0, times the toast's own fade. `strokeMin` and `strokeMax` are added to the normal border size, not used instead of it. Keys you leave out default to `speed = 4.0`, `strokeMin = 0`, `strokeMax = 1.5`, `easing = "linear"`.

```lua
-- Quick pulse
notify.pulse("Attention needed!")

-- Your own settings
notify.show("Critical alert", "error", {
    pulse = {
        speed = 6.0,         -- radians per second
        strokeMin = 0.5,     -- least added thickness
        strokeMax = 3.0,     -- most added thickness
        easing = "easeInOut" -- any easing curve above
    }
})
```

### Changing a live pulse

```lua
local id = notify.show("Monitoring...", "info", {
    pinned = true,
    pulse = { speed = 4.0, strokeMin = 0, strokeMax = 1.5, easing = "linear" }
})

-- Later
local pulse = notify.getPulseConfig(id)
if pulse then
    pulse.speed = 8.0
    pulse.easing = "bounce"
end

-- Border color too
notify.setBorderColor(id, { 1.0, 0.0, 0.0, 1.0 })
```

## Custom Border Color

```lua
notify.show("Custom color", "info", {
    borderColor = { 1.0, 0.5, 0.0, 1.0 }  -- orange
})
```

The icon takes the border color too. The text is always white, on ImGui's window background at 92% opacity.

## Custom Types

Register a preset once instead of repeating opts:

```lua
-- Once, at init
notify.registerType("download", {
    icon = IconGlyphs.Download,
    borderColor = { 0.3, 0.8, 1.0, 1.0 },
    ttl = 8.0,
    pinned = true,
})

-- Anywhere
notify.show("Downloading update...", "download")
```

## Auto-size Width

```lua
-- Fit the text (either works)
notify.configure({ toastWidth = "auto" })
notify.configure({ toastWidth = 0 })
```

Width also decides how the text is laid out. Auto width puts the message on one line, so a long message makes a very wide toast. A number wraps it to fit. Height counts as auto when it's `"auto"`, `0` or nil.

## Icons

| Level | Glyph | Without IconGlyphs |
|-------|-------|----------|
| info | InformationOutline | `i` |
| success | CheckCircleOutline | `ok` |
| warn | AlertOutline | `!` |
| error | AlertOctagonOutline | `X` |

Any other level, registered types included, gets the info glyph unless the type or the toast's `opts` sets an `icon`.
