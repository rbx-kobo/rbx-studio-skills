Test UI in both landscape and portrait orientations on a device, capturing screenshots for comparison.

## What to do

1. Connect to Studio — if multiple instances are open, call `list_roblox_studios` and `set_active_studio` first

2. **Check if the game supports portrait** — read `StarterGui.ScreenOrientation`:
   - `LandscapeSensor` / `LandscapeLeft` / `LandscapeRight` → **Tell the user this game is landscape-only.** Ask if they still want to proceed.
   - `Sensor` → Both orientations supported, proceed.
   - `Portrait` → Portrait only, skip landscape.

3. **Read the starting state** — run the "Before the first device switch" read in SKILL.md "Before and after a UI test" and keep the result. Follow its "At every device switch" check for each switch in this workflow. If no device is active, pick the latest `Phone` (highest generation number) from the device list. Switch via `execute_luau`. Orientation only works on phones and tablets: if the user asked for a desktop, console, or VR device, tell them it has no portrait mode and stop. If a device is already active, check its form first with `svc:GetDeviceInfoAsync(svc:GetDeviceAsync()).DeviceForm`; if it isn't `Enum.DeviceForm.Phone` or `Enum.DeviceForm.Tablet`, tell the user and offer to switch to a phone.

4. **Capture both orientations:**

   a. Set **Landscape** via `execute_luau`:
   ```lua
   local svc = game:GetService("StudioDeviceSimulatorService")
   svc:SetOrientationAsync(Enum.ScreenOrientation.LandscapeLeft)
   task.wait(0.2)
   return "Orientation: " .. tostring(svc:GetOrientationAsync()) .. " | Viewport: " .. tostring(workspace.CurrentCamera.ViewportSize)
   ```
   b. `screen_capture` — analyze landscape layout

   c. Set **Portrait** via `execute_luau`:
   ```lua
   local svc = game:GetService("StudioDeviceSimulatorService")
   svc:SetOrientationAsync(Enum.ScreenOrientation.Portrait)
   task.wait(0.2)
   return "Orientation: " .. tostring(svc:GetOrientationAsync()) .. " | Viewport: " .. tostring(workspace.CurrentCamera.ViewportSize)
   ```
   d. `screen_capture` — analyze portrait layout

5. Check `get_console_output` for errors.

6. **Report:**

```
Orientation Test: <Device Name>

| Orientation | Viewport  | Issues |
|-------------|-----------|--------|
| Landscape   | WxH       | ...    |
| Portrait    | WxH       | ...    |
```

7. Report any visual differences with fix suggestions.

8. **Restore** — follow "After the test" in SKILL.md "Before and after a UI test", and tell the user what it says. Orientation is kept across `SetDeviceAsync` and `StopSimulationAsync`, so if the original device isn't a phone or tablet, its step 1 sets back the orientation the test phone opened in, while the test phone is still active; otherwise the next phone or tablet would open in portrait.

## Key facts

- `SetOrientationAsync` errors unless the active device is a phone or tablet — activate the device first
- `SetOrientationAsync` does NOT clear resolution/DPI overrides
- `Camera.ViewportSize` axes swap in portrait: X < Y
- `GetResolutionAsync()` always returns landscape-canonical values — don't assert it matches ViewportSize
- Use `LandscapeLeft` by default; only `LandscapeRight` if user explicitly asks
- See SKILL.md for full API reference
