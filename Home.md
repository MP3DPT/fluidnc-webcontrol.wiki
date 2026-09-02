# fluidnc-webcontrol Wiki

A free, open-source, community-driven web control UI for [FluidNC](https://github.com/bdring/FluidNC)-based CNC controllers — connect, jog, home, probe, load and stream G-code with a live 3D toolpath preview, all from a browser on your network.

This wiki is the user guide: installing it, using it day to day, and setting up each bundled plugin. For the technical README (architecture, contributing, roadmap), see the [main repo](https://github.com/MP3DPT/fluidnc-webcontrol).

This project is an independent community effort and is not affiliated with or endorsed by the FluidNC project, Bart Dring, or any controller manufacturer.

> **Before you start:** your controller must already be running FluidNC firmware with a working `config.yaml` for your machine. This is a web control interface for an *existing, already-configured* FluidNC setup — it does not flash firmware or write machine configuration for you. Haven't set that up yet? See [FluidNC's own documentation](http://wiki.fluidnc.com/en/home) first.

## Quick navigation

### Getting started
- [Getting Started](Getting-Started) — flashing the SD card image or installing manually, first connection, running your first job
- [Updating the App](Updating-the-App) — the in-app "Update now" button, what it does and when a new SD image is needed instead

### Plugins
- [Plugins](Plugins) — how the plugin system works, browsing vs. installing a `.zip`, the bundled plugin table
- [Fan SHIM Control](Plugin-Fan-SHIM-Control)
- [Notifications](Plugin-Notifications)
- [Smart Plug Control](Plugin-Smart-Plug-Control)
- [Surfacing / Facing](Plugin-Surfacing-Facing) — G-code generator, lives under the sidebar's **Tools** tab
- [Webcam Preview](Plugin-Webcam-Preview)
- [Z-Probe | Touch Plate](Plugin-Z-Probe-Touch-Plate)
- [Writing a Plugin](Writing-a-Plugin) — the real `PluginContext` API, for anyone building their own

### Help
- [Troubleshooting](Troubleshooting) — common problems and fixes
- [FAQ](FAQ) — frequently asked questions

## Safety first

This is a web control interface for real, physical machinery. Always follow proper CNC safety practices:

- Keep your work area clear and the machine properly secured before running anything
- Never leave the machine unattended during a job
- Test new G-code with a dry run (or air-run, no tool installed) before cutting real material
- Understand your controller's alarm codes and how to trigger an emergency stop
- The in-app **EMERGENCY STOP** button halts motion immediately with no confirmation dialog — know where it is before you need it

## Getting help

For bugs and feature requests, use [GitHub Issues](https://github.com/MP3DPT/fluidnc-webcontrol/issues). The Logs page's **Export diagnostics** button (Logs → Export diagnostics) bundles your recent log history, settings, and plugin state into one file to attach — it redacts anything marked sensitive (API keys, tokens, webhook URLs) to just whether it's set, never the actual value.
