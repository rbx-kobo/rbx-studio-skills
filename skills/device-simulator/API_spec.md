# StudioDeviceSimulatorService — API Specification

Full API reference for the Device Simulator Lua API. This document is for agent reference — for behavior instructions and workflows, see `SKILL.md`.

## What is device simulation?

Roblox Studio has a **Device Simulator** that resizes the game viewport to match a real device's screen resolution. It doesn't run on a real phone — it changes how Studio renders the viewport so you can preview how your game would look on that device.

When you activate a device (e.g., iPhone 17 Pro at 874x402), Studio:
1. Resizes the viewport to that resolution
2. The game's UI re-layouts based on the new `Camera.ViewportSize`
3. You see what a player on that device would see

When you stop simulation, the viewport goes back to Studio's default size.

## The lifecycle

```
No simulation ("default")
  │
  ├── SetDeviceAsync(id) ──→ Device active (viewport = device resolution)
  │                              │
  │                              ├── SetOrientationAsync() ──→ viewport rotates (phone or tablet only)
  │                              ├── SetResolutionAsync() ──→ override device resolution
  │                              ├── SetPixelDensityAsync() ──→ override DPI
  │                              └── SetScalingModeAsync() ──→ change how viewport fits in Studio
  │
  └── SetDeviceAsync("default") or StopSimulationAsync() ──→ back to no simulation
```

## Device presets vs overrides

- **Device preset** = a named device with fixed Width, Height, PixelDensity (e.g., "iPhone 17 Pro" = 874x402 @ 460dpi)
- **Overrides** = you can change resolution and DPI after activating a device
- `SetDeviceAsync` **clears** resolution and DPI overrides (resets to device native)
- `SetOrientationAsync` does **NOT** clear overrides
- `SetScalingModeAsync` **persists forever** — never cleared by anything

## Typical flow

```lua
local svc = game:GetService("StudioDeviceSimulatorService")

-- 1. Get the list of available devices (IDs are dynamic, never hardcode)
local devices = svc:GetDeviceListAsync()

-- 2. Find the device by display name
for _, id in devices do
    local info = svc:GetDeviceInfoAsync(id)
    if info.Name == "iPhone 17 Pro" then

        -- 3. Activate the device (viewport resizes)
        svc:SetDeviceAsync(id)
        task.wait(0.2)  -- MUST wait for viewport to update

        -- 4. Read the result
        print(workspace.CurrentCamera.ViewportSize)  -- e.g., 750, 362
        break
    end
end
```

Key rules:
- **Always search by name** — device IDs are internal strings like `"iphone_17_pro"`, not display names
- **Always `task.wait(0.2)` after any setter** — viewport updates are async
- **Check `GetDeviceAsync()` to verify** — returns the active device ID, or `"default"` if not simulating

---

## Service

```lua
local svc = game:GetService("StudioDeviceSimulatorService")
-- SECURITY: Plugin context only (call via execute_luau MCP tool)
```

### Core pattern: find device by name, then activate

Device IDs are internal strings (e.g., `"iphone_17_pro"`) — NOT the display name. Always search by `Name`:

```lua
local svc = game:GetService("StudioDeviceSimulatorService")
local devices = svc:GetDeviceListAsync()
for _, id in devices do
    local info = svc:GetDeviceInfoAsync(id)
    if info.Name == "iPhone 17 Pro" then
        svc:SetDeviceAsync(id)
        task.wait(0.2)
        break
    end
end
```

### Important: all methods are async

Every method yields the calling coroutine (device state lives on a different thread from Lua). Always use `pcall` for methods that can error:

```lua
local ok, err = pcall(function()
    svc:SetDeviceAsync("nonexistent_id")
end)
if not ok then warn(err) end
```

---

## Methods

| Method | Returns | Notes |
|--------|---------|-------|
| `GetDeviceListAsync()` | `{string}` | Array of device ID strings (see example below) |
| `GetDeviceInfoAsync(id)` | `table` | Device metadata (see example below) |
| `SetDeviceAsync(id)` | — | `"default"` stops sim. **Clears resolution + DPI overrides.** |
| `GetDeviceAsync()` | `string` | Active ID or `"default"` |
| `StopSimulationAsync()` | — | Stop simulation (recommended over `SetDeviceAsync("default")`) |
| `SetOrientationAsync(ori)` | — | See enum values below. **Requires an active phone or tablet** (errors with no device, or on desktop, console, and VR devices). |
| `GetOrientationAsync()` | `Enum.ScreenOrientation` | |
| `SetResolutionAsync(w, h)` | — | 1–7680 × 1–4320. Landscape-canonical: w = longer dimension. **Requires active device.** |
| `GetResolutionAsync()` | `Vector2` | **Requires active device** (errors if no device active). |
| `SetPixelDensityAsync(dpi)` | — | 72–10000. Controls widget physical size, NOT Camera.ViewportSize. **Requires active device.** |
| `GetPixelDensityAsync()` | `number` | **Requires active device.** Same unit as `SetPixelDensityAsync`: a preset reads `PixelDensity / ResolutionScale` from `GetDeviceInfoAsync` (iPhone 17 Pro: 460 / 3 ≈ 153.3). |
| `SetScalingModeAsync(mode)` | — | See enum values below. **Requires active device. Persists across SetDeviceAsync.** |
| `GetScalingModeAsync()` | `Enum.DeviceSimulatorScalingMode` | **Requires active device.** |
| `CreateDeviceAsync(config)` | `string` | Returns DeviceId = Name. See config below. |
| `UpdateDeviceAsync(id, config)` | — | Custom devices only. If active, changes take effect immediately. |
| `RemoveDeviceAsync(id)` | — | Custom devices only. If active, auto-deactivates first. |

---

## Enum values (use these exact paths in Luau)

**Orientation:**
```lua
Enum.ScreenOrientation.LandscapeLeft   -- default landscape
Enum.ScreenOrientation.LandscapeRight
Enum.ScreenOrientation.Portrait
```

**Scaling mode:**
```lua
Enum.DeviceSimulatorScalingMode.FitToWindow        -- scale viewport to fit Studio widget (default, most common)
Enum.DeviceSimulatorScalingMode.ActualResolution    -- 1:1 pixel mapping, may be larger than widget
Enum.DeviceSimulatorScalingMode.ScaleToPhysicalSize -- uses DPI to calculate physical size on your monitor
```

| Mode | When to use |
|------|------------|
| `FitToWindow` | Default. Viewport scaled to fit Studio. Good for most testing. |
| `ActualResolution` | See exact pixels. Useful for pixel-perfect UI checks. May overflow Studio widget on high-res devices. |
| `ScaleToPhysicalSize` | Simulates physical device size on your monitor using DPI. Only mode where `SetPixelDensityAsync` has visual effect. |

**DeviceForm:**
```lua
Enum.DeviceForm.Phone    -- default for CreateDeviceAsync
Enum.DeviceForm.Tablet
Enum.DeviceForm.Desktop
Enum.DeviceForm.Console
Enum.DeviceForm.VR
```

---

## Return value examples (verified)

### GetDeviceListAsync

Returns an array of internal ID strings — NOT display names:
```lua
{"iphone_XR", "iphone_11", "iphone_13", "iphone_16", "iphone_17_pro", "ipad_10th_generation", "ipad_pro_M4_11in", "ipad_pro_M5_13in", "samsung_galaxy_a06", "samsung_galaxy_s25_ultra", "meta_quest_3", "xbox", ...}
```

### GetDeviceInfoAsync

```lua
{
    DeviceId = "iphone_17_pro",        -- internal ID (used for SetDeviceAsync)
    Name = "iPhone 17 Pro",            -- display name (use this for matching)
    Width = 874,
    Height = 402,
    PixelDensity = 460,
    ResolutionScale = 3,
    DeviceForm = Enum.DeviceForm.Phone, -- Phone, Tablet, Desktop, Console, VR
    IsCustom = false,
    PortraitKeyboardHeight = 306,
    LandscapeKeyboardHeight = 181,
}
```

> **Note:** `SafeAreaInsets` is NOT a field on this table (confirmed via testing).

---

## DeviceConfiguration table

Used by `GetDeviceInfoAsync` (read), `CreateDeviceAsync` (create), and `UpdateDeviceAsync` (update):

| Field | Type | Create/Update | Description |
|-------|------|---------------|-------------|
| `DeviceId` | string | Read-only | Unique identifier (= Name for custom devices) |
| `Name` | string | Required | Display name, 1–200 chars, not `"default"` |
| `Width` | number | Required | Screen width in pixels, 1–7680 |
| `Height` | number | Required | Screen height in pixels, 1–4320 |
| `PixelDensity` | number | Required | DPI, 72–10000 |
| `DeviceForm` | Enum.DeviceForm | Optional (default: Phone) | `Phone`, `Tablet`, `Desktop`, `Console`, or `VR` |
| `IsCustom` | boolean | Read-only | Whether the device is user-created |
| `ResolutionScale` | number | Optional (default: 1.0) | Resolution scaling factor, > 0, max 10.0 |
| `PortraitKeyboardHeight` | number | Optional (default: 0) | Keyboard height in portrait mode |
| `LandscapeKeyboardHeight` | number | Optional (default: 0) | Keyboard height in landscape mode |

Example — create and update a custom tablet:
```lua
local id = svc:CreateDeviceAsync({
    Name = "My Custom Tablet",
    Width = 2560,
    Height = 1600,
    PixelDensity = 300,
    DeviceForm = Enum.DeviceForm.Tablet,
})
svc:SetDeviceAsync(id)

-- Update it later
svc:UpdateDeviceAsync(id, {
    Name = "My Custom Tablet",  -- all required fields must be present
    Width = 2732,
    Height = 2048,
    PixelDensity = 264,
    DeviceForm = Enum.DeviceForm.Tablet,
})

-- Clean up
svc:StopSimulationAsync()
svc:RemoveDeviceAsync(id)
```

Notes:
- `"default"` is reserved — `CreateDeviceAsync` will error
- Built-in presets are immutable — `UpdateDeviceAsync`/`RemoveDeviceAsync` only work on custom devices
- Custom devices are persisted to disk (survive Studio restart)

---

## ConfigurationChanged event

```lua
svc.ConfigurationChanged:Connect(function()
    -- No parameters passed to callback
    -- Fires on: SetDeviceAsync, SetOrientationAsync, SetResolutionAsync,
    --           SetPixelDensityAsync, SetScalingModeAsync, StopSimulationAsync,
    --           RemoveDeviceAsync (on active device),
    --           AND user interaction with the Device Simulator UI
    -- Does NOT fire on: CreateDeviceAsync, UpdateDeviceAsync/RemoveDeviceAsync on inactive device
    -- Note: getter calls inside the handler are async and will yield
    local deviceId = svc:GetDeviceAsync()
    if deviceId ~= "default" then
        local res = svc:GetResolutionAsync()
        print(string.format("Device: %s @ %dx%d", deviceId, res.X, res.Y))
    end
end)
```

---

## Call ordering

```
SetDeviceAsync       → anytime (activates device, clears resolution + DPI overrides)
SetOrientationAsync  → REQUIRES an active phone or tablet (errors otherwise)
SetResolutionAsync   → REQUIRES active device (errors otherwise)
SetPixelDensityAsync → REQUIRES active device (errors otherwise)
SetScalingModeAsync  → REQUIRES active device (persists independently, never auto-cleared)
```

**Recommended sequence:** `SetDeviceAsync` → `SetOrientationAsync` (phone or tablet only) → `SetResolutionAsync` (if needed)

---

## State Persistence

| Property | Cleared by SetDeviceAsync? | Cleared by StopSimulationAsync? |
|----------|---------------------------|-------------------------------|
| Resolution override | Yes | Yes |
| DPI override | Yes | Yes |
| Orientation | No (preserved) | No |
| Scaling mode | **No (persists forever)** | **No** |
| Custom devices | No (persisted to disk) | No |

---

## Known Limitations

1. **All methods are async** — every call yields the calling coroutine. Device state lives on a different thread from Lua. Always wrap in `pcall` if the call might fail.
2. **`"default"` is magic** — `SetDeviceAsync("default")` stops simulation. Never call `GetDeviceInfoAsync("default")`.
3. **Device IDs are dynamic** — always `GetDeviceListAsync()` + search by name. Never hardcode.
4. **`task.wait(0.2)` after any setter** — viewport updates are async.
5. **Getters require active device too** — `GetResolutionAsync`, `GetPixelDensityAsync`, `GetScalingModeAsync` all error when no device active.
6. **PlayServer blocks all setters** — `SetDeviceAsync`, `StopSimulationAsync`, `SetOrientationAsync`, `SetResolutionAsync`, `SetPixelDensityAsync`, `SetScalingModeAsync` all error. Getters and CRUD on non-active devices are not affected. Work in Edit mode and PlayClient (`execute_luau` with `datamodel_type = "Edit"` or `"Client"`).
7. **Resolution + DPI overrides are session-level** — not persisted, cleared on `SetDeviceAsync`.
8. **ScalingMode persists** — never auto-cleared by anything, not even `SetDeviceAsync`.
9. **Built-in presets are immutable** — `UpdateDeviceAsync`/`RemoveDeviceAsync` only work on custom devices.
10. **Resolution is landscape-canonical** — `SetResolutionAsync(w, h)`: w = longer dimension, h = shorter, regardless of current orientation.
11. **DPI controls widget size, not viewport** — `SetPixelDensityAsync` changes the physical size of the viewport widget on your monitor, NOT `Camera.ViewportSize`. Only visible in `ScaleToPhysicalSize` mode.
12. **Camera.ViewportSize ≠ GetResolutionAsync()** — ViewportSize is affected by orientation, scaling mode, and safe area. Use `GetDeviceAsync()` for deterministic verification.
13. **Orientation is phone and tablet only** — `SetOrientationAsync` errors when no device is active and on desktop, console, and VR devices. Activate the device first.

---

## Error Handling

Always use `pcall` — all methods can error:

```lua
local ok, err = pcall(function()
    svc:SetResolutionAsync(1920, 1080)
end)
if not ok then
    warn("SetResolutionAsync failed:", err)
end
```

| Error | Cause | Fix |
|-------|-------|-----|
| "service not enabled" | API not available | Tell user to check their Studio build |
| "no active device" | Called setter/getter without activating a device | Call `SetDeviceAsync` first |
| "orientation can only be set on mobile (phone or tablet) devices" | `SetOrientationAsync` with no device, or on a desktop, console, or VR device | Activate a phone or tablet first; skip orientation tests for other devices |
| setter error in play mode | Called from PlayServer context | Set device before entering play, or switch to PlayClient tab |
| "default" is not a valid device | Tried `GetDeviceInfoAsync("default")` | Check `GetDeviceAsync() ~= "default"` before calling |

---

## Performance Simulator

The Device Simulator toolbar's **Performance** pill simulates two things for the active device. If the pill isn't on the toolbar, this Studio doesn't have the Performance Simulator enabled.

- **Graphics** — the graphics quality level (1–21, or Automatic), set separately for editing (**Edit quality**) and for playtests (**Play quality**). *Selected device* uses the level that device typically runs at for both; *Manual* pins the levels.
- **Memory** — how much memory the device leaves for the experience, from its RAM (*Device RAM*) and how much other apps use (*Background*: Low, Mid, High). The only thing this changes is **how much content streaming keeps around the player**, so it only has an effect on a **StreamingEnabled** place, in **Play**, on the **Client**. It does not change Studio's process memory, texture resolution, frame rate, or CPU/GPU speed.

Settings are stored on the user's machine and kept across places and Studio restarts, so always restore what you changed.

### Graphics quality: `settings().Rendering` (fallback when the controls API is unavailable)

```lua
local rendering = settings().Rendering
print(rendering.EditQualityLevel, rendering.QualityLevel) -- Edit quality, Play quality
rendering.EditQualityLevel = Enum.QualityLevel.Level04      -- Edit quality: Automatic, or Level01–Level21
rendering.QualityLevel = Enum.QualityLevel.Level04          -- Play quality
```

- `EditQualityLevel` is the Edit quality and `QualityLevel` is the Play quality. The Performance pill picks a write up within about a second: Graphics switches to Manual, and the other level stays as it is. If the toolbar is closed, this opens it (except for a `QualityLevel` write of Automatic or of the in-experience menu's level, which is just taken as the new baseline); a toolbar the user has hidden stays hidden.
- While the simulator follows quality (toolbar open, with a device active or Graphics on Manual), writing `QualityLevel` to Automatic, or to the level of the in-experience menu's current graphics step, is treated as the menu's own change and put back. Read the value again after about a second. `Values["graphics-play-quality"]` is the level playtests run at, which is not `QualityLevel` while that is Automatic.
- On a Studio version with one shared level (no `graphics-play-quality` in `Values`, below), writing either field changes both.
- **Never write `UserSettings().GameSettings`** (`SavedQualityLevel`, the in-experience menu's graphics step) — it can't be written from the Assistant. Reading it may also be blocked, so read it in `pcall`.
- Setting quality this way lands on Manual (except with the toolbar open, no device and Graphics on *Selected device*, where the simulator doesn't follow quality). To return to *Selected device*, use `SetSimulatorControlAsync("Performance", "graphics-mode", "Selected device")` (below), or ask the user to pick it on the pill.

### Simulator controls: `GetSimulatorStateAsync` / `SetSimulatorControlAsync`

These read and set a toolbar simulator (here `"Performance"`) through the same path as the toolbar panel, with the same validation, side effects and saved settings. Only the Assistant can call them (not the command bar or plugins). **They may not exist or be enabled in the user's Studio yet** — always call them in `pcall` and fall back (see errors below).

Both are **ephemeral APIs**: a call can print a warning starting with `StudioDeviceSimulatorService.<Method> is an ephemeral API.` to Output. That warning is expected, so don't report it as an error. Never write these calls into the user's scripts or plugins.

| Method | Returns | Notes |
|--------|---------|-------|
| `GetSimulatorStateAsync(simulatorName)` | `table` | Current state (see below). |
| `SetSimulatorControlAsync(simulatorName, controlId, value)` | — | Same as changing that control in the panel. Works in `"Edit"` and `"Client"`; errors in `"Server"` and `"Standalone"`. |

```lua
local svc = game:GetService("StudioDeviceSimulatorService")
local ok, state = pcall(function() return svc:GetSimulatorStateAsync("Performance") end)
-- state = {
--     Label = "Q13 - 4 GB",                                  -- the pill text
--     Values = { ["graphics-mode"] = "Manual", ["graphics-quality"] = "13", ["graphics-play-quality"] = "13",
--                ["memory-mode"] = "Manual", ["memory-tier"] = "4 GB", ["memory-load"] = "Low" },
--     Options = { ["memory-tier"] = { "2 GB", "3 GB", "4 GB", "6 GB", "8 GB", "12 GB" } }, -- only narrowed controls
--     DisabledControls = {},                                   -- only controls disabled right now
--     -- With memory Not simulated, Label is just "Q13" and memory-tier / memory-load are in DisabledControls.
-- }
```

**Performance controls** (all values are strings):

| controlId | Values |
|-----------|--------|
| `graphics-mode` | `"Selected device"`, `"Manual"` |
| `graphics-quality` | Edit quality: `"Automatic"`, `"1"` … `"21"` (setting it switches Graphics to Manual) |
| `graphics-play-quality` | Play quality, same values (setting it switches Graphics to Manual). Not in `Values` on a Studio version with one shared level; there `graphics-quality` is that level. |
| `memory-mode` | `"Selected device"`, `"Manual"`, `"Not simulated"` |
| `memory-tier` | One of `state.Options["memory-tier"]` — the tiers the active device's platform has (e.g. `"2 GB"` … `"12 GB"` on phones, `"8 GB"` … `"16 GB"` on Xbox). Setting it switches Memory to Manual. |
| `memory-load` | `"Low"`, `"Mid"`, `"High"` (most free memory → least) |

Rules (disabling and masking need a current Studio version):
- **Activate a device first** (`SetDeviceAsync`). With no device and the toolbar open, memory can't be simulated: its controls are in `DisabledControls` and setting them errors. With no device and the toolbar closed, the values are stored but have no effect until a device is active.
- **Set `memory-mode` before `memory-tier` and `memory-load`.** While memory is Not simulated, tier and load are disabled, and changing them errors on current Studio versions. `Values["memory-tier"]` then shows the nearest tier the active device offers, which may not be the stored one.
- Pick `memory-tier` from `state.Options["memory-tier"]`. A tier another platform has (e.g. `"16 GB"` on a phone) is not an error: it is moved to the nearest tier this device has, so read `Values["memory-tier"]` after setting. A value no platform has errors. Switching to a device whose platform lacks the pinned tier moves Memory back to Selected device (Output explains why).
- Don't parse `Label` — read `Values`.
- No `memory-*` keys in `Values` → memory simulation isn't available in this Studio; only graphics can be simulated.

### Measuring the memory effect (Play, Client datamodel)

```lua
local stream = game:GetService("Stats"):FindFirstChild("Received Stream Data", true)
if not stream then return "no streaming stats: not on the Play client, or the place isn't StreamingEnabled" end
return string.format("GCDistance=%d regions  CurrentRadius=%d studs  NumRegions=%d",
    stream.GCDistance:GetValue(), stream.CurrentRadius:GetValue(), stream.NumRegions:GetValue())
```

- One region = 64 studs. `GCDistance` is how far content is kept — memory simulation lowers it. `CurrentRadius` is how far content is fully streamed in right now. `CurrentRadius ≈ GCDistance × 64` means the memory limit is what stops streaming.
- Compare at the **same spot** under different settings. After a change, the radius grows about one ring every ~2s (and the server still has to send the content); a smaller budget often only shows once the player moves.
- No change can be a normal result, but only say the place fits the device's budget if the character moved through the area under both settings; otherwise report "no effect observed at this spot".
- `game:GetService("Stats"):GetTotalMemoryUsageMb()` is Studio's own memory and is **not** affected by the simulation.

### Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `GetSimulatorStateAsync is not a valid member` / "...is not yet enabled" | This Studio can't set simulators from Luau yet | Use `settings().Rendering` for graphics; ask the user to set Memory on the Performance pill, then measure |
| "simulator not found: Performance" / "simulator controls are not available" | This Studio doesn't have the Performance Simulator (no pill either) | Graphics only, through `settings().Rendering`; memory can't be simulated |
| "device simulator not available" (older Studio: "device emulator not available") | No place is open in that datamodel | Run in `"Edit"` or `"Client"` with a place open |
| "cannot change simulator controls in current game state" | Called from the `"Server"` or `"Standalone"` datamodel | Use `"Edit"` or `"Client"` |
| "...device RAM cannot be changed while memory is not simulated" / "...background load cannot be changed while memory is not simulated" | Tier/load set while `memory-mode` is Not simulated | Set `memory-mode` to `"Manual"` first |
| "...memory cannot be simulated for this device" | No device is active while the toolbar is open, or the device has no platform with memory tiers | `SetDeviceAsync` first, or pick another device |
| "...device RAM is not one of the offered options" | The tier was this computer's RAM (offered only with no device) | Pick a tier from `Options["memory-tier"]` with a device active |
| "...must match a Dropdown option" | Value isn't one of the control's options | Use the values above / `state.Options` |
| "...expects a string" | A number or boolean was passed (e.g. `4` instead of `"4"`) | Pass every Performance value as a string |
| "...has no control with Id ..." | Wrong `controlId` | Use the ids in the table above |
| "the request was cancelled" | Studio is shutting down | Stop; don't retry |
