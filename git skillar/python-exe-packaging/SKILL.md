---
name: python-exe-packaging
description: >-
  Use when packaging Python desktop applications (CustomTkinter, tkinterdnd2,
  vosk, edge_tts, winrt, pywinauto, telethon, sqlite3) into Windows .exe builds
  with PyInstaller or Nuitka, fixing missing hidden imports, DPI hooks, data
  bundling, or build.bat issues.
---

# Python Windows `.exe` Packaging

## Core Rules for Frozen Builds
1. **Path Resolution (`sys._MEIPASS`):** Always resolve bundled `assets/` via a helper that checks `getattr(sys, "frozen", False)` and `sys._MEIPASS`, while storing mutable runtime data (`logs`, `plugins`, SQLite DBs, encrypted memory) in `%LOCALAPPDATA%\Altron` — never inside the installation directory.
2. **PyInstaller `--onedir` over `--onefile`:** For heavy stacks (`customtkinter`, `vosk`, `sounddevice`, `winrt`, `telethon`), prefer `--onedir` to keep startup fast and avoid temp extraction delays and antivirus false positives.
3. **Required Collections & Hidden Imports:**
   - `--collect-all`: `customtkinter`, `vosk`, `edge_tts`, `sounddevice`, `tkinterdnd2`
   - `--collect-submodules`: `telethon`, `pywinauto`, `winrt`, `yordamchi`
   - `--hidden-import`: `pystray._win32`, `win32clipboard`, `win32com.client`, `pythoncom`, `pywintypes`
   - Include `--runtime-hook` for DPI awareness (e.g. `hook_dpi.py`) before Tk initialization.
4. **Windowed Mode Safety:** With `--windowed` (`noconsole`), `sys.stdout` and `sys.stderr` can be `None`. Guard subprocesses with `CREATE_NO_WINDOW` and configure file logging before UI startup.

## Verification Checklist
1. Run `pytest tests -q` before building.
2. Execute `build.bat` (or `PyInstaller --noconfirm --clean`) and inspect `build_log.txt` for missing module warnings (`warn-Altron.txt`).
3. Launch `dist\Altron\Altron.exe` from a clean shell outside the repo root to verify bundled `assets/` and runtime imports work without relying on `CWD`.
