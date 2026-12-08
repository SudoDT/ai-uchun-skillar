---
name: windows-desktop-automation
description: >-
  Use when implementing or auditing Windows desktop automation in Python
  (pywinauto, win32com, winrt OCR, psutil, pystray, subprocess/PowerShell):
  process-tree timeouts, COM threading, DPI scaling, and action risk gating.
---

# Safe Windows Desktop Automation

## Subprocess & Process Safety
- **Always Set Timeouts:** Run shell commands with explicit `timeout` and terminate the entire process tree on timeout/cancel (`taskkill /F /T /PID <pid>` or `psutil` recursive kill) so orphaned child processes do not hang.
- **Hide Console Windows in GUI Apps:** Pass `creationflags=subprocess.CREATE_NO_WINDOW` when invoking PowerShell or CLI tools from a `--windowed` `.exe`.
- **Command & Path Guardrails:** Validate target paths (block system directories like `C:\Windows\System32` for writes/deletes) and classify actions into risk tiers (`safe`, `write`, `gui`, `danger`) requiring user confirmation before `write`/`danger` (and `gui` in strict/safe modes).

## GUI, COM & OCR (`pywinauto` / `winrt` / `pystray`)
- **COM Initialization:** Call `pythoncom.CoInitialize()` inside any worker thread that uses `win32com.client` or WMI, and pair with `pythoncom.CoUninitialize()` in `finally`.
- **DPI Awareness:** Keep DPI awareness initialized before creating Tk windows or reading screen coordinates (`pywinauto` / `mss` / `Pillow` screenshots) so coordinates do not drift on scaled monitors.
- **Tray Lifecycle:** Run `pystray.Icon.run_detached()` or in a daemon thread; always call `icon.stop()` cleanly during exit.
