# Getting Started

## Prerequisites

- A FluidNC-based controller (e.g. a PiBot V4.96 PRO) **already flashed with FluidNC firmware and a working `config.yaml` for your machine**. This app is a web control interface for an existing, already-configured FluidNC setup — it does not flash firmware or write machine configuration. If you haven't done that yet, see [FluidNC's own documentation](http://wiki.fluidnc.com/en/home) first.
- A Raspberry Pi (or any small Linux box) to run the app on, connected to the controller over USB serial. The app never runs on your own laptop/desktop — it runs on the Pi, and any browser on the same network connects to it.
- Raspberry Pi 4 is what's built and tested on. Pi 3 and Pi Zero 2 W are architecturally compatible (64-bit) and expected to work but are untested by the maintainers. **The original Raspberry Pi Zero W will not work at all** — its chip has no 64-bit support.

There are two ways to get the app running on the Pi. Pick one.

## Option A — Pre-flashed SD card image (fastest)

1. Download the `.img.xz` file from the [latest release](https://github.com/MP3DPT/fluidnc-webcontrol/releases/latest)'s Assets (named `fluidnc-webcontrol-vX.Y.Z.img.xz`, matching that release's version).
2. Open [Raspberry Pi Imager](https://www.raspberrypi.com/software/), choose **"Use custom"**, and select the downloaded file directly — it decompresses automatically, no OS customization step needed, and SSH is already enabled.
3. Flash it, then boot the Pi with the controller connected over USB (or connect it to your network over Ethernet/WiFi — see below).
4. Open `http://<pi-ip-address>:8000` from any browser on the network. No install step required.

**Default login for the Pi itself: `pi` / `raspberry`.** SSH in and run `passwd` to change it right after your first boot, same as you would for any device that ships with a known default. This login is only for SSH/console access to the Pi — the app runs under its own dedicated system account, so renaming `pi`, changing its password, or switching to key-only SSH afterward has no effect on the web UI at all.

Need WiFi instead of a wired connection? SSH in over the wired connection first (or attach a monitor/keyboard) and run `sudo raspi-config` → System Options → Wireless LAN.

This image includes the in-app auto-updater, so you generally won't need to reflash a new image for future releases — see [Updating the App](Updating-the-App).

## Option B — Install on your own Raspberry Pi OS

If you'd rather install onto a Pi you've already set up yourself:

```bash
git clone https://github.com/MP3DPT/fluidnc-webcontrol.git
cd fluidnc-webcontrol
sudo ./scripts/install.sh
```

This handles the whole setup: Node.js via nvm, the `dialout` group for serial access, dependencies and build, a scoped sudoers entry (only `/sbin/shutdown` and `systemctl restart fluidnc-webcontrol` — nothing broader), and a systemd service so the app starts on boot and restarts on crash.

Then connect the controller via USB and open `http://<pi-ip-address>:8000` from any browser on the network.

If you'd rather not run the installer, or want a one-off foreground process instead of a systemd service, see the **Manual install** steps in the main repo's README.

## First connection

1. Open the app in a browser — the **Connection** panel is top-left.
2. Pick your controller's serial port from the dropdown (usually `/dev/ttyUSB0` or similar) and click **Connect**. If nothing shows up, click the refresh icon next to the dropdown, and double-check the USB cable and that FluidNC is actually running on the controller.
3. Click **Home** to home the machine, if your setup has limit switches and homing configured. The Home button pulses orange as a reminder whenever you're connected but haven't homed yet this session — the app has no reliable way to ask the controller "were you already homed", so every fresh connection is treated as needing one. **Park** (next to Jog Control) stays disabled until homing completes, since parking without a real reference position risks a crash.
4. The **Toolpath** panel shows a live 3D preview once you load a G-code file; the grid auto-fits whatever's loaded, with the origin (0,0) anchored at a corner to match where a machine's home position usually sits.

Want to try it out before running a real job? [`samples/gcode_test.gcode`](https://github.com/MP3DPT/fluidnc-webcontrol/blob/master/samples/gcode_test.gcode) in the repo is a small, safe test cut — good for a first **Run**, or for checking a plugin fires correctly, ideally with no tool installed the first time.

## Where to go next

- Set your spoilboard's actual size under **Settings → Working Area** so the grid switches from auto-fit to your fixed size, and loading a job that doesn't fit warns you which side(s) it exceeds. Leave both dimensions at 0 to keep auto-fit.
- Try the **Tools** sidebar tab for one-off generators like [Surfacing / Facing](Plugin-Surfacing-Facing) — configure it, generate, and the toolpath loads straight into the Program tab ready to run.
- Set your preferred default corner under **Settings → Park Corner**, then use the **Park** button next to Jog Control any time you want the spindle rapidly out of the way — purely on demand, never triggered automatically when a job finishes.
- In the **Console** tab, ↑/↓ recall commands you've actually sent — this history is saved on the Pi itself, so it survives a reboot and looks the same from any device.
- Browse the [Plugins](Plugins) page to add fan control, notifications, a smart-plug spindle switch, webcam preview, or touch-plate Z-probing.
- Use **Settings → Backup & Restore → Export backup** before reinstalling the app on a new device, or just to have a copy of your settings and plugin config.
- Check [Updating the App](Updating-the-App) to understand how new releases reach your Pi.
