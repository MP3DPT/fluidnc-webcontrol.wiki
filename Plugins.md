# Plugins

Anything FluidNC can't know about your specific shop — a cooling fan, a phone notification, a smart plug wired to the spindle, a webcam — lives in a plugin instead of the core app. A plugin is just a folder with a `plugin.json` manifest and an entry module, loaded from `~/.fluidnc-webcontrol/plugins` (or `/var/lib/fluidnc-webcontrol/plugins` on the pre-flashed image) at runtime. Installing one is a normal in-app action — no rebuild or restart needed.

## Installing a plugin

Open the **Plugins** tab in the sidebar:

- **Browse** what's available — the app fetches [`plugins.json`](https://github.com/MP3DPT/fluidnc-webcontrol/blob/master/plugins.json) from the main repo and lists anything you don't already have installed, one click to install. This needs the Pi to have internet access, since it's reaching out to GitHub.
- **Install from a `.zip`** manually, for a plugin you built yourself, got somewhere else, or grabbed on another device — this works with no internet at all, which matters since running the CNC itself (jogging, streaming G-code) never needs internet either, only a local network between the Pi and your browser. If Browse can't reach the index, the app tells you so and points you at this instead.

Once installed, each plugin gets a **Configure** panel (for its settings) and a toggle to enable/disable it. Some plugins (Z-Probe | Touch Plate) also add a live panel to the main dashboard. A **"tool"** plugin (Surfacing / Facing, currently the only one) works differently — instead of a permanent dashboard panel, it's a one-off generator you open on demand from the sidebar's separate **Tools** tab; it still shows up in this Plugins list too (with a "Tool - open from Tools" badge) since enabling/disabling and configuring defaults still happen here.

If a plugin has a newer version available, [updating the app](Updating-the-App) offers to bundle plugin updates into the same restart.

## Shipped today

| Plugin | What it does | Setup |
|---|---|---|
| [Fan SHIM Control](Plugin-Fan-SHIM-Control) | Temperature-based fan control for the Pimoroni Fan SHIM | Needs `gpiod` — already installed by `install.sh` |
| [Notifications](Plugin-Notifications) | Pushes alarms, job-completion, and connection-loss events to ntfy.sh, Discord, or Telegram | Needs a provider account |
| [Smart Plug Control](Plugin-Smart-Plug-Control) | Turns the spindle's smart plug on before a job (with a spin-up delay) and off after, regardless of how the job ended | Needs a one-time Tuya key extraction |
| [Surfacing / Facing](Plugin-Surfacing-Facing) | Generates a facing toolpath (raster or spiral) for flattening a spoilboard or panel — opens as a **Tools** tab dialog, not a dashboard panel | None — just set dimensions and cutter |
| [Webcam Preview](Plugin-Webcam-Preview) | Live preview for up to 4 USB or IP webcams on the main screen | Needs `ffmpeg` + `v4l-utils` for USB cameras — already installed by `install.sh` |
| [Z-Probe \| Touch Plate](Plugin-Z-Probe-Touch-Plate) | Touch-plate Z probing with plate-thickness correction, as a live panel on the main screen | None — just enter your plate's dimensions |

All six are pre-installed (disabled by default) on the SD card image, and are also available through Browse on a manual install.

## Writing your own

Want to build a plugin? See [Writing a Plugin](Writing-a-Plugin) for the real `PluginContext` API this app exposes — direct access to the serial connection and program runner, a settings store, before-run hooks, custom actions, and a scoped Express router, all in a full-trust model (the same model OctoPrint plugins or npm packages use, not a restricted sandbox).
