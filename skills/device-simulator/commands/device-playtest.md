Test UI on a device in Play mode — verify that the game's runtime UI works at the target device resolution.

## What to do

1. Connect to Studio — if multiple instances are open, call `list_roblox_studios` and `set_active_studio` first

2. **Read the starting state** — run the "Before the first device switch" read in SKILL.md "Before and after a UI test" and keep the result. Follow its "At every device switch" check for each switch in this workflow.

3. **Set the device BEFORE entering Play mode** — if user specified a device, use that. Otherwise pick the latest `Phone` (highest generation number) from the device list. Switch via `execute_luau` (see SKILL.md "Switch to a device").

4. Enter Play mode via `start_stop_play`.

5. Wait for game to initialize (~5-8 seconds), then take screenshot via `screen_capture`. Analyze visually. For exact positions, run the viewport coordinate query from SKILL.md with `datamodel_type = "Client"` against `Players.LocalPlayer.PlayerGui`, without its `break` (see the Play mode note there).

6. Check `get_console_output` for runtime errors.

7. (Optional) If the user asks for interaction testing:
   - `user_mouse_input` to click buttons — **add a wait (100-200ms) between moveTo and click**
   - `user_keyboard_input` to test input flows
   - Take another screenshot after interaction

8. Stop Play mode via `start_stop_play`.

9. **Restore** — follow "After the test" in SKILL.md "Before and after a UI test", and tell the user what it says.

10. **Report:**

```
Play Mode Test: <Device> (<width>x<height>)

  Viewport: <viewport_size>
  Console: no errors

  Observations:
  - ...
```

If issues found, include fix suggestions.

## Critical constraints

- **Set the device before entering Play mode.** During Play, setters only work with `datamodel_type = "Client"`; they ERROR on `"Server"`
- Getter methods work in all game states
- During Play the Edit datamodel is not available — use `"Client"` to read `PlayerGui` and live `AbsolutePosition`/`AbsoluteSize`
- **user_mouse_input**: add wait between moveTo and click to avoid mis-targeting
- See SKILL.md for full API reference and pre-placed verification script (Advanced section)
