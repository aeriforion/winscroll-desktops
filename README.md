[README.md](https://github.com/user-attachments/files/36203617/README.md)
# WinScroll Desktop

A lightweight, standalone Windows utility (~55 KB, zero external dependencies) for fast Virtual Desktop navigation and Taskbar control.

## Shortcuts & Features

1. **`Win + Mouse Scroll` — Slide Virtual Desktops Left & Right**
   - **`Win + Scroll Down`** → Next Virtual Desktop (`Right`)
   - **`Win + Scroll Up`** → Previous Virtual Desktop (`Left`)
   - One-click **Direction** switcher (`Down → Right` / `Up → Right`) and **Scroll Sensitivity** (`Fast` / `Normal` / `Relaxed`).
   - Blocks scroll pass-through while `Win` is held so active windows underneath don't scroll accidentally.

2. **Desktop Transition Animation**
   - **Windows Default (Default)**: Uses the native Windows desktop slide animation.
   - **No Animation**: Switches virtual desktops instantaneously with zero animation delay.

3. **`Win + 1 / 2 / 3 / 4` — Jump to Virtual Desktop**
   - Press **`Win + 1`**, **`Win + 2`**, **`Win + 3`**, or **`Win + 4`** to jump directly to Virtual Desktop 1–4 in a single native animation (expandable to `1–6` or `1–9`).
   - Optional **Auto-create desktop** (enabled by default) automatically creates the target desktop if it doesn't exist yet.

4. **`Win + Alt + 1–4` / `Win + Shift + 1–4` — Move Active Window to Another Virtual Desktop**
   - Press **`Win + Alt + 1–4`** or **`Win + Shift + 1–4`** (configurable in Settings: `Win + Alt`, `Win + Shift`, or `Both`; expandable up to `1–9`) to move the currently active window directly to the target Virtual Desktop.
   - Choose between **Stay on Desktop** (moves the window away and focuses the next window on your current desktop) or **Follow Window** (switches you to the target desktop along with the moved window).

5. **`Win + Left-Click Drag` — Drag Any Window + Native Windows Snap**
   - Hold **`Win`** and **Left-Click Drag** anywhere inside any window to move it smoothly—works on both standard title-bar windows and borderless/frameless apps.
   - **Windows Snap Compatible**: Dragging any resizable window to screen edges, corners, or the top of the screen triggers native **Windows Aero Snap** and **Windows 11 Snap Layouts** (can also be toggled off for unrestricted free drag).
   - Dragging a maximized window automatically restores and anchors it proportionally to your cursor without opening the Start Menu when `Win` is released.

6. **`Win + T` — Toggle Auto-Hide Taskbar**
   - Press **`Win + T`** anytime to toggle Windows **Taskbar Auto-Hide** on or off immediately without restarting Explorer.

7. **System Tray & Startup**
   - Closing the Settings window (`X`) or clicking **Minimize to Tray** keeps the app running quietly in the System Tray.
   - Click the tray icon to reopen Settings, or right-click for quick toggles and **Restart as Administrator**.


- Double-click **`build.bat`**, or run in PowerShell:
  ```powershell
  powershell -ExecutionPolicy Bypass -File .\build.ps1
  ```
