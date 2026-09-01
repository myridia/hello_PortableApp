# AGENTS.md — hello_PortableApp

## What this is
A demo of a Windows portable application layout, bundling a NAppGUI "Hello World" app into a PortableApps-style folder structure.

## Stack
- C / NAppGUI (GUI)
- PortableApps-style directory layout
- Windows `.exe` binaries

## Build
NAppGUI apps are built with CMake, e.g.:
```bash
cmake --build build --config Release -j 4
```
(this repo ships the pre-built `HelloCApp.exe` and a `hello_c_nappgui.exe` inside the portable tree)

## Run
Copy the `portable/` folder to a Windows machine and launch `portable/HelloCApp.exe`.

## Structure
- `portable/App` — the application and its AppInfo (icons, launcher .ini)
- `portable/Data` — per-user settings (`Data/settings`)
- `portable/HelloCApp.exe` — portable launcher entry point

## Conventions
- No comments in code unless asked.
- Verify: `cmake --build build --config Release`
