# AntiPilot PC Control (Global Plugin)

You have Windows desktop mouse, keyboard, window, and screenshot control via the `antipilot_antipilot-pc` MCP server (`pc_screenshot`, `pc_get_state`, `pc_mouse_*`, `pc_type_text`, `pc_key_press`, `pc_hotkey`, `pc_list_windows`, `pc_focus_window`, `pc_wait`).

- When the user asks you to control their PC, click on-screen UI, type into desktop apps, switch windows, or take a desktop screenshot, read and follow the `pc-control` skill.
- Always observe first with `pc_screenshot` (or `pc_get_state`) before clicking, and verify with a follow-up `pc_screenshot` after UI actions.
- If AntiPilot reports `Paused` or `EmergencyStopped` (user pressed `Ctrl+Shift+F12` or clicked Pause/Stop in `AntiPilot.exe`), stop immediately and ask the user to resume in AntiPilot.
