<div align="center">

# GlazeDock

**A compact glass-style app launcher and screenshot tool for Windows 10 and Windows 11**

![Platform](https://img.shields.io/badge/Windows-10%20%2F%2011%20(x64)-0078D4?style=flat-square&logo=windows)
![Version](https://img.shields.io/badge/Version-3.0.0-6366F1?style=flat-square)
![Rendering](https://img.shields.io/badge/Rendering-Direct2D%20%2F%20DirectComposition-10B981?style=flat-square)
![Languages](https://img.shields.io/badge/Languages-6-F59E0B?style=flat-square)
![Privacy](https://img.shields.io/badge/Telemetry-None-22C55E?style=flat-square)

</div>

---

## Table of Contents

- [About](#about)
- [Key Features](#key-features)
- [Getting Started](#getting-started)
- [How to Use](#how-to-use)
  - [Opening the Bar](#opening-the-bar)
  - [Adding Apps, Websites, and Groups](#adding-apps-websites-and-groups)
  - [Keyboard and Mouse Controls](#keyboard-and-mouse-controls)
  - [Built-in Screenshot Tool & Editor](#built-in-screenshot-tool--editor)
- [Settings Overview](#settings-overview)
- [Data Storage and Backups](#data-storage-and-backups)
- [Privacy and Permissions](#privacy-and-permissions)
- [System Requirements](#system-requirements)

---

## About

**GlazeDock** is a lightweight native Windows launcher that keeps everything you use every day within reach: desktop programs, folders, files, websites, and Start Menu apps.

Press your hotkey (or move your cursor into a hot screen corner), and a translucent glass bar appears with blur, highlights, and smooth animations. GlazeDock also includes a built-in screenshot capture tool with quick markup, text annotations, and cropping.

> [!NOTE]
> The interface is GPU-rendered via Direct2D and DirectComposition only while something moves, keeping idle CPU and memory usage minimal. There are no accounts, no ads, and no tracking.

---

## Key Features

### Glass-Style Launcher
- **Launch anything:** Add programs, files, folders, websites, and Start Menu apps (including UWP/Store apps).
- **Groups:** Organize related shortcuts into folders directly inside the dock.
- **Automatic website icons:** Website favicons download in the background without freezing the bar, and you can choose which installed browser opens each link.
- **Running app indicators & window switching:** Running apps are marked on the bar; clicking an icon switches to an already open window instead of launching a duplicate (use `Ctrl` to open a new instance).
- **Administrator launch:** Run any app elevated on demand (`Shift + Enter` or via the context menu) or enable **Always run as administrator** in its properties.
- **Missing file awareness:** Items pointing to deleted or moved local files are dimmed on the bar, and a clear notification is shown if an item fails to launch.
- **System tray integration:** Single-instance background app that stays out of the taskbar and lives quietly in the system tray.

### Built-in Screenshot Tool
- **Area or window capture:** Drag to select a region (with a magnifier loupe for precision) or click a highlighted window to capture it.
- **Color picker:** Press `C` (without `Ctrl`) during capture to copy the `#RRGGBB` color under the cursor to your clipboard.
- **Instant clipboard copy:** Optionally copy captures to the clipboard the moment you release the mouse button.
- **Actions window (editor):** Draw with a marker, add text with customizable background chips, crop, undo, copy, or save to disk.
- **Custom saving:** Choose your own destination folder and pick from three filename formats, with automatic numbering when taking multiple shots in the same second.

### Customization & Localization
- **Flexible placement:** Dock the bar to any screen edge (Bottom, Top, Left, or Right) on your primary display or whichever monitor has the cursor.
- **Glass & icon styling:** System, Light, or Dark theme; adjustable icon size, glass blur, tint opacity, animation speed, icon shape (Original, Tile, Circle), dock magnification effect, and automatic light-background removal for icons.
- **6 languages:** English, Русский, 简体中文, Español, Deutsch, and Français.

---

## Getting Started

1. Download and run `GlazeDock.exe` — no installation is required. The app minimizes to the system tray (near the clock) and shows a prompt on the bar guiding you to add your first item.
2. Left-click the **GlazeDock** tray icon or press the default shortcut `Ctrl + Alt + Shift + Space`, then `L` to open the bar.
3. Right-click the tray icon and choose **Settings** to customize shortcuts, appearance, and screenshot options.

---

## How to Use

### Opening the Bar

You can summon GlazeDock in four ways:
- **Global hotkey (three styles):**
  - *Two-step chord* — default: `Ctrl + Alt + Shift + Space`, then `L`.
  - *Single shortcut* — e.g., `Ctrl + Alt + Space`.
  - *Double-tap* — quickly press a single key or modifier twice (e.g., double-tap `Ctrl` or `Shift`).
- **Hold first shortcut:** When enabled, holding the first part of a chord for `0.7` seconds opens the bar without pressing the second key.
- **Hot screen corner:** Move the cursor into the chosen corner (Top left, Top right, Bottom left, or Bottom right) and pause briefly.
- **System tray:** Left-click the tray icon to open the bar; right-click for **Open bar**, **Take screenshot**, **Settings**, and **Exit**.

### Adding Apps, Websites, and Groups

- **Drag & Drop:** Drag any file, folder, or shortcut directly onto the open bar.
- **Using the `+` button on the bar or the Apps tab in Settings:**
  - *Program or file…* — pick an executable, script, document, or shortcut.
  - *Folder…* — add quick access to any directory.
  - *Website (URL)…* — enter a URL, choose a browser (Default browser or any browser detected on your PC), and optionally download the site's favicon.
  - *Start Menu app…* — browse and search installed Start Menu and UWP apps.
  - *New group…* — create a folder inside the bar to keep items organized.
- **Reordering & properties:** Drag icons directly on the bar or reorder rows in **Settings → Apps**. Right-click any icon to launch, run as administrator, open file location, move to a group (or top level), remove from list, or open **Properties…** (customize name, command-line arguments, browser, custom `png`/`jpg`/`ico`/`exe` icon, re-download website icon, or toggle always running as administrator).

### Keyboard and Mouse Controls

| Action | Control |
| --- | --- |
| Select an icon | `←` `→` `↑` `↓`, `Home`, `End` |
| Scroll a long list | Mouse wheel or arrow keys |
| Launch selected item | `Enter` or left-click |
| Run as administrator | `Shift + Enter` or via right-click menu |
| Launch a new instance | `Ctrl + Enter` or `Ctrl + click` |
| Quick launch first 9 items | `1`–`9` |
| Search items | Type any letters |
| Go back from group / erase search | `Backspace` |
| Remove selected item | `Delete` |
| Clear search → exit group → close bar | `Esc` |

### Built-in Screenshot Tool & Editor

**1. Capturing** (default shortcut: `Ctrl + Alt + Shift + Space`, then `S`, or via the tray menu):
- The screen freezes and dims immediately.
- **Area:** Drag the mouse to select a region (with a magnifier for pixel-accurate selection).
- **Window:** Hover over a window to highlight it and click once (or press `Enter`).
- **Full screen:** Press `Ctrl + A`.
- **Pick color under cursor:** Press `C` (without `Ctrl`) to copy the `#RRGGBB` hex code to your clipboard.
- **Cancel:** Press `Esc` or right-click.

**2. Actions Window (Editor):**

| Tool / Action | Shortcut | Description |
| --- | --- | --- |
| Marker | `M` | Freehand markup |
| Text | `T` | Add text labels with optional background chips |
| Crop | `C` | Select a crop area (`Enter` to apply) |
| Undo | `Ctrl + Z` | Undo the last stroke, text, or crop |
| Copy | `Ctrl + C` | Copy the edited image to the clipboard |
| Download (Save) | `Ctrl + S` | Save as PNG, JPEG, or BMP |
| Close | `Esc` | Close the actions window |

> [!TIP]
> The editor offers 5 colors and 3 stroke/font sizes. If both instant clipboard copying and the actions window are disabled in settings, screenshots are automatically saved as PNG files to your chosen folder.

---

## Settings Overview

The Settings window has five tabs:

1. **Shortcut** — Pick a bar shortcut style (Single shortcut, Two-step chord, Double-tap), choose a preset or record your own, and configure **Hold first shortcut** and **Hot screen corner**.
2. **Appearance** — Live preview of the bar, edge position and monitor selection, glass theme, icon shape, sliders for icon size (`32–72`), blur (`4–30`), tint (`10–70%`), and animation speed (`50–150%`), dock magnification toggle, and light icon background removal.
3. **Apps** — Full list of items and groups with drag-to-reorder, quick add, properties editing, removal, and list export/import.
4. **General** — Interface language, closing the bar after launch, switching to open windows, launching with Windows, backup export/import, keyboard cheat sheet, and privacy policy link.
5. **Screenshot** — Independent screenshot hotkey (with conflict checks), enable/disable toggle, instant clipboard copy, actions window toggle, click-to-pick windows, **Instant open** (keeps a ~40 MB GPU buffer ready for zero-delay capture), destination folder, and filename format.

---

## Data Storage and Backups

- **Local files:** Your app list, hotkeys, and settings are saved locally on your PC inside `%LOCALAPPDATA%\GlazeDock\launcher.txt` (UTF-8), alongside an automatic backup `launcher.txt.bak`. Downloaded website icons are cached in `%LOCALAPPDATA%\GlazeDock\icons`.
- **Export & Import:** You can export your configuration and app list to a `.txt` file at any time and import it on another PC. Importing validates the file format and preserves your previous list in `launcher.txt.bak`.
- **Migration:** On first launch, GlazeDock automatically imports an existing `launcher.txt` placed next to `GlazeDock.exe` or from a previous *GlassLauncher* installation.

---

## Privacy and Permissions

GlazeDock runs completely locally and sends no telemetry, analytics, or crash reports. You can also view the full Privacy Policy directly from **Settings → General**.

- **Global keyboard hook:** Used solely to detect your configured launcher and screenshot hotkeys. Keystrokes are never recorded, stored, or transmitted.
- **Internet access:** Used only when you add a website with icon downloading enabled or manually re-download a site's icon.
- **Open windows:** Enumerated locally only to indicate running apps and switch to existing windows.
- **Autostart:** Off by default; managed through the standard **Launch with Windows** toggle in **Settings → General**.

---

## System Requirements

- **OS:** Windows 10 (version 1809 / build 17763 or later) or Windows 11, x64.
- **Graphics:** Any GPU supporting Direct3D 11 / Direct2D / DirectComposition.<div align="center">

# GlazeDock

**A compact glass-style app launcher and screenshot tool for Windows 10 and Windows 11**

![Platform](https://img.shields.io/badge/Windows-10%20%2F%2011%20(x64)-0078D4?style=flat-square&logo=windows)
![Version](https://img.shields.io/badge/Version-3.0.0-6366F1?style=flat-square)
![Rendering](https://img.shields.io/badge/Rendering-Direct2D%20%2F%20DirectComposition-10B981?style=flat-square)
![Languages](https://img.shields.io/badge/Languages-6-F59E0B?style=flat-square)
![Privacy](https://img.shields.io/badge/Telemetry-None-22C55E?style=flat-square)

</div>

---

## Table of Contents

- [About](#about)
- [Key Features](#key-features)
- [Getting Started](#getting-started)
- [How to Use](#how-to-use)
  - [Opening the Bar](#opening-the-bar)
  - [Adding Apps, Websites, and Groups](#adding-apps-websites-and-groups)
  - [Keyboard and Mouse Controls](#keyboard-and-mouse-controls)
  - [Built-in Screenshot Tool & Editor](#built-in-screenshot-tool--editor)
- [Settings Overview](#settings-overview)
- [Data Storage and Backups](#data-storage-and-backups)
- [Privacy and Permissions](#privacy-and-permissions)
- [System Requirements](#system-requirements)
- [Project Structure](#project-structure)

---

## About

**GlazeDock** is a lightweight native Windows launcher that keeps everything you use every day within reach: desktop programs, folders, files, websites, and Start Menu apps.

Press your hotkey (or move your cursor into a hot screen corner), and a translucent glass bar appears with blur, highlights, and smooth animations. GlazeDock also includes a built-in screenshot capture tool with quick markup, text annotations, and cropping.

> [!NOTE]
> The interface is GPU-rendered via Direct2D and DirectComposition only while something moves, keeping idle CPU and memory usage minimal. There are no accounts, no ads, and no tracking.

---

## Key Features

### Glass-Style Launcher
- **Launch anything:** Add programs, files, folders, websites, and Start Menu apps (including UWP/Store apps).
- **Groups:** Organize related shortcuts into folders directly inside the dock.
- **Automatic website icons:** Website favicons download in the background without freezing the bar, and you can choose which installed browser opens each link.
- **Running app indicators & window switching:** Running apps are marked on the bar; clicking an icon switches to an already open window instead of launching a duplicate (use `Ctrl` to open a new instance).
- **Administrator launch:** Run any app elevated on demand (`Shift + Enter` or via the context menu) or enable **Always run as administrator** in its properties.
- **Missing file awareness:** Items pointing to deleted or moved local files are dimmed on the bar, and a clear notification is shown if an item fails to launch.
- **System tray integration:** Single-instance background app that stays out of the taskbar and lives quietly in the system tray.

### Built-in Screenshot Tool
- **Area or window capture:** Drag to select a region (with a magnifier loupe for precision) or click a highlighted window to capture it.
- **Color picker:** Press `C` (without `Ctrl`) during capture to copy the `#RRGGBB` color under the cursor to your clipboard.
- **Instant clipboard copy:** Optionally copy captures to the clipboard the moment you release the mouse button.
- **Actions window (editor):** Draw with a marker, add text with customizable background chips, crop, undo, copy, or save to disk.
- **Custom saving:** Choose your own destination folder and pick from three filename formats, with automatic numbering when taking multiple shots in the same second.

### Customization & Localization
- **Flexible placement:** Dock the bar to any screen edge (Bottom, Top, Left, or Right) on your primary display or whichever monitor has the cursor.
- **Glass & icon styling:** System, Light, or Dark theme; adjustable icon size, glass blur, tint opacity, animation speed, icon shape (Original, Tile, Circle), dock magnification effect, and automatic light-background removal for icons.
- **6 languages:** English, Русский, 简体中文, Español, Deutsch, and Français.

---

## Getting Started

### Running the Desktop App
1. Launch `GlazeDock.exe` — the app minimizes to the system tray (near the clock) and shows a prompt on the bar guiding you to add your first item.
2. Left-click the **GlazeDock** tray icon or press the default shortcut `Ctrl + Alt + Shift + Space`, then `L` to open the bar.
3. Right-click the tray icon and choose **Settings** to customize shortcuts, appearance, and screenshot options.

### Microsoft Store / MSIX Package (Not right now!)
The repository also includes the manifest and build scripts to package GlazeDock as an `.msix` for Microsoft Store distribution or local sideloading:
- `build.bat` compiles `GlazeDock.exe` (requires Visual Studio Build Tools with C++ desktop development and Windows SDK with C++/WinRT).
- `make-msix.bat` packages `GlazeDock.msix` after filling in your publisher details in `Package/AppxManifest.xml`.

---

## How to Use

### Opening the Bar

You can summon GlazeDock in four ways:
- **Global hotkey (three styles):**
  - *Two-step chord* — default: `Ctrl + Alt + Shift + Space`, then `L`.
  - *Single shortcut* — e.g., `Ctrl + Alt + Space`.
  - *Double-tap* — quickly press a single key or modifier twice (e.g., double-tap `Ctrl` or `Shift`).
- **Hold first shortcut:** When enabled, holding the first part of a chord for `0.7` seconds opens the bar without pressing the second key.
- **Hot screen corner:** Move the cursor into the chosen corner (Top left, Top right, Bottom left, or Bottom right) and pause briefly.
- **System tray:** Left-click the tray icon to open the bar; right-click for **Open bar**, **Take screenshot**, **Settings**, and **Exit**.

### Adding Apps, Websites, and Groups

- **Drag & Drop:** Drag any file, folder, or shortcut directly onto the open bar.
- **Using the `+` button on the bar or the Apps tab in Settings:**
  - *Program or file…* — pick an executable, script, document, or shortcut.
  - *Folder…* — add quick access to any directory.
  - *Website (URL)…* — enter a URL, choose a browser (Default browser or any browser detected on your PC), and optionally download the site's favicon.
  - *Start Menu app…* — browse and search installed Start Menu and UWP apps.
  - *New group…* — create a folder inside the bar to keep items organized.
- **Reordering & properties:** Drag icons directly on the bar or reorder rows in **Settings → Apps**. Right-click any icon to launch, run as administrator, open file location, move to a group (or top level), remove from list, or open **Properties…** (customize name, command-line arguments, browser, custom `png`/`jpg`/`ico`/`exe` icon, re-download website icon, or toggle always running as administrator).

### Keyboard and Mouse Controls

| Action | Control |
| --- | --- |
| Select an icon | `←` `→` `↑` `↓`, `Home`, `End` |
| Scroll a long list | Mouse wheel or arrow keys |
| Launch selected item | `Enter` or left-click |
| Run as administrator | `Shift + Enter` or via right-click menu |
| Launch a new instance | `Ctrl + Enter` or `Ctrl + click` |
| Quick launch first 9 items | `1`–`9` |
| Search items | Type any letters |
| Go back from group / erase search | `Backspace` |
| Remove selected item | `Delete` |
| Clear search → exit group → close bar | `Esc` |

### Built-in Screenshot Tool & Editor

**1. Capturing** (default shortcut: `Ctrl + Alt + Shift + Space`, then `S`, or via the tray menu):
- The screen freezes and dims immediately.
- **Area:** Drag the mouse to select a region (with a magnifier for pixel-accurate selection).
- **Window:** Hover over a window to highlight it and click once (or press `Enter`).
- **Full screen:** Press `Ctrl + A`.
- **Pick color under cursor:** Press `C` (without `Ctrl`) to copy the `#RRGGBB` hex code to your clipboard.
- **Cancel:** Press `Esc` or right-click.

**2. Actions Window (Editor):**

| Tool / Action | Shortcut | Description |
| --- | --- | --- |
| Marker | `M` | Freehand markup |
| Text | `T` | Add text labels with optional background chips |
| Crop | `C` | Select a crop area (`Enter` to apply) |
| Undo | `Ctrl + Z` | Undo the last stroke, text, or crop |
| Copy | `Ctrl + C` | Copy the edited image to the clipboard |
| Download (Save) | `Ctrl + S` | Save as PNG, JPEG, or BMP |
| Close | `Esc` | Close the actions window |

> [!TIP]
> The editor offers 5 colors and 3 stroke/font sizes. If both instant clipboard copying and the actions window are disabled in settings, screenshots are automatically saved as PNG files to your chosen folder.

---

## Settings Overview

The Settings window has five tabs:

1. **Shortcut** — Pick a bar shortcut style (Single shortcut, Two-step chord, Double-tap), choose a preset or record your own, and configure **Hold first shortcut** and **Hot screen corner**.
2. **Appearance** — Live preview of the bar, edge position and monitor selection, glass theme, icon shape, sliders for icon size (`32–72`), blur (`4–30`), tint (`10–70%`), and animation speed (`50–150%`), dock magnification toggle, and light icon background removal.
3. **Apps** — Full list of items and groups with drag-to-reorder, quick add, properties editing, removal, and list export/import.
4. **General** — Interface language, closing the bar after launch, switching to open windows, launching with Windows, backup export/import, keyboard cheat sheet, and privacy policy link.
5. **Screenshot** — Independent screenshot hotkey (with conflict checks), enable/disable toggle, instant clipboard copy, actions window toggle, click-to-pick windows, **Instant open** (keeps a ~40 MB GPU buffer ready for zero-delay capture), destination folder, and filename format.

---

## Data Storage and Backups

- **Local files:** Your app list, hotkeys, and settings are stored in `%LOCALAPPDATA%\GlazeDock\launcher.txt` (UTF-8), alongside an automatic backup `launcher.txt.bak`. Downloaded website icons are cached in `%LOCALAPPDATA%\GlazeDock\icons`.
- **Export & Import:** You can export your configuration and app list to a `.txt` file at any time and import it on another PC. Importing validates the file format and preserves your previous list in `launcher.txt.bak`.
- **Migration:** On first launch, GlazeDock automatically imports an existing `launcher.txt` placed next to the executable or from a previous *GlassLauncher* installation.

---

## Privacy and Permissions

The full privacy policy is available in [StoreListing/PRIVACY.md](StoreListing/PRIVACY.md).

- **Global keyboard hook:** Used solely to detect your configured launcher and screenshot hotkeys. Keystrokes are never recorded, stored, or transmitted.
- **Internet access:** Used only when you add a website with icon downloading enabled or manually re-download a site's icon.
- **Open windows:** Enumerated locally only to indicate running apps and switch to existing windows.
- **Autostart:** Off by default; uses the Windows Registry in the standalone `.exe` and a system `StartupTask` in the MSIX Store package.

---

## System Requirements

- **OS:** Windows 10 (version 1809 / build 17763 or later) or Windows 11, x64.
- **Graphics:** Any GPU supporting Direct3D 11 / Direct2D / DirectComposition.

---

## Project Structure

| File / Folder | Purpose |
| --- | --- |
| `GlazeDock.cpp` | Main application source (UI, GPU rendering, launcher, screenshot tool, settings) |
| `StartupTask.cpp` | MSIX `StartupTask` autostart integration |
| `GlazeDock.exe` | Compiled Windows executable |
| `GlazeDock.exe.manifest` | Windows compatibility and visual styles manifest |
| `build.bat` | MSVC build script for `GlazeDock.exe` |
| `make-msix.bat` | Packaging script for `GlazeDock.msix` |
| `Package/` | `AppxManifest.xml` and scaled app logo assets |
| `StoreListing/` | Store descriptions in 6 languages, store icons, and `PRIVACY.md` |
| `icons/` | Cached website favicons |
| `launcher.txt` | Sample configuration and app list |
| `test-install.ps1` / `run-wack.ps1` / `TEST_PLAN.md` | Local MSIX install script, Windows App Cert Kit runner, and release test checklist |# GlazeDock

A compact and lightweight launcher for Windows written in pure C++ (Win32 API, Direct2D, DirectComposition, DirectWrite) with no third-party dependencies.

## Features

- **Visual Style**: Liquid glass aesthetic with background blur, edge refraction, specular highlights, cursor-following lighting, and spring-based animations.
- **Low Resource Usage**: Hardware-accelerated rendering via Direct3D 11 / Direct2D, on-demand frame rendering only during motion, and automatic GPU memory release when idle.
- **Flexible Activation**:
  - Customizable key chord (defaults to `Ctrl + Alt + Shift + Space`, followed by `L`).
  - Holding the initial key combination (0.7 seconds).
  - Screen hot corner.
  - Clicking the system tray icon.
- **Controls and Navigation**:
  - Full keyboard support: arrow keys, `Home` / `End`, `Enter` (`Shift + Enter` to run as administrator, `Ctrl + Enter` to launch a new instance), `1`–`9` keys for quick launch, and type-to-search filtering.
  - Drag and drop files, folders, and shortcuts directly onto the bar (OLE Drag & Drop).
  - Drag icons to reorder them and scroll with the mouse wheel when overflowing.
- **Item Organization**:
  - Nested groups (folders inside the dock).
  - Support for executables, directories, websites (with automatic favicon fetching and custom browser selection), and Start Menu / UWP apps.
  - Running application indicators and automatic window switching.
- **Customization and Portability**:
  - Settings window featuring Windows 11 Mica backdrop and an interactive live preview.
  - Configurable screen edge placement (bottom, top, left, right), target monitor, theme (light, dark, system), icon size and shape, blur radius, and animation speed.
  - Portable storage: all settings and items are saved in a UTF-8 `launcher.txt` file next to the executable, with import and export options.

## Keyboard Shortcuts

| Key | Action |
| :--- | :--- |
| `Arrow keys`, `Home`, `End` | Navigate between icons |
| `Enter` | Launch selected item or focus existing window |
| `Shift + Enter` | Run as administrator |
| `Ctrl + Enter` | Open a new instance |
| `1` – `9` | Quick launch item by position |
| `Any character` | Filter items by name |
| `Backspace` | Delete search character or exit current group |
| `Delete` | Remove selected item |
| `Esc` | Clear search, exit group, or hide the bar |

## Building from Source

The entire application is contained within a single `GlassLauncher.cpp` file.

### MinGW (GCC)
```bash
g++ -O2 -DUNICODE -D_UNICODE -mwindows -static GlassLauncher.cpp -o GlassLauncher.exe -lgdiplus -lgdi32 -luser32 -lshell32 -lcomdlg32 -ladvapi32 -lole32 -luuid -lcomctl32 -ld3d11 -ldxgi -ld2d1 -ldwrite -ldcomp -lwininet -ldxguid
```

### MSVC
All required libraries and manifest dependencies are linked directly in the source code via `#pragma comment` directives.

## System Requirements

- Windows 10 or Windows 11 (Mica backdrop in the settings window requires Windows 11 22H2 or later).
