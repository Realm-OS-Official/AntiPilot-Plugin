---
name: pc-control
description: >-
  Control the user's Windows PC mouse, keyboard, and windows visually using the AntiPilot MCP tools.
  Use when the user asks you to click, type, drag, scroll, switch windows, or operate desktop applications outside the browser sandbox.
---

# AntiPilot PC Control

Use the `antipilot-pc` MCP tools (`pc_screenshot`, `pc_get_state`, `pc_mouse_*`, `pc_type_text`, `pc_key_press`, `pc_hotkey`, `pc_list_windows`, `pc_focus_window`, `pc_wait`) to operate the Windows desktop like a human with a mouse and keyboard.

## Workflow

1. **Observe first**: Call `pc_screenshot` (default `target: "primary"`, `drawCursor: true`) or `pc_get_state` before clicking so you have current pixel coordinates, cursor location, and active window info.
   - If you need tighter coordinate accuracy, call `pc_screenshot` with `drawGrid: true` (overlays a 200px coordinate grid) or `target: "region"`.
   - On multi-monitor setups, `pc_screenshot` returns `OriginX` and `OriginY`; convert image-local `(ix, iy)` to virtual screen coordinates `(OriginX + ix, OriginY + iy)` when passing `x, y` to mouse tools.
2. **Focus & Act**:
   - Prefer `pc_focus_window` or `pc_hotkey` (e.g., `["win", "r"]`, `["alt", "tab"]`, `["ctrl", "s"]`) when faster and cleaner than hunting for small icons.
   - Use `pc_mouse_click` with exact `(x, y)` coordinates, `pc_type_text` for text entry (with `pressEnter: true` if submitting), and `pc_mouse_scroll` to scroll lists or pages.
3. **Verify**: After actions that change UI state (launching apps, clicking buttons, submitting dialogs), call `pc_wait` briefly if needed and take a follow-up `pc_screenshot` to confirm the expected result.

## Safety & Elevation (UIPI) Rules

- If any tool returns an error saying AntiPilot is **PAUSED** or **EmergencyStopped** (user pressed `Ctrl+Shift+F12` or clicked Stop/Pause in the AntiPilot Windows app), stop immediately and ask the user to resume in AntiPilot before retrying.
- If a tool reports a **Windows UIPI** block (the foreground or target window is running elevated as Administrator while AntiPilot is non-elevated, e.g. `IsElevated: true`), inform the user and ask them to click **Restart as Admin** in the AntiPilot window or tray menu (or focus a non-elevated window).
- Never attempt to click inside AntiPilot's own window to unpause or alter user safety toggles.
- Ask the user before performing destructive actions (deleting files, submitting purchases, changing system security settings).
