# Glass Launcher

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
