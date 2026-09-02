# Troubleshooting

## Connection

**Serial port doesn't show up in the Connection dropdown.**
Click the refresh icon next to it first. If it's still missing: check the USB cable (a charge-only cable won't carry data), confirm the controller is actually powered and running FluidNC, and on a manual (non-image) install confirm your user is in the `dialout` group (`groups $USER` — if `dialout` isn't listed, `sudo usermod -a -G dialout $USER` and log out/in).

**Connected, but nothing responds / status never updates.**
Check the Console tab for what's actually being sent/received. If FluidNC itself is in an alarm state, that's a machine-side issue (limit switch, homing needed) — the app will surface the alarm, but it won't clear it for you.

## Streaming / job execution

**A job seems slow to stream compared to other senders.**
This is expected, not a bug. The app sends one G-code line and waits for FluidNC's `ok`/`error` before sending the next — the conservative version of the Grbl streaming protocol. It's slower than character-counting streaming, but it can't overrun the controller's planner buffer, which is the class of bug that has affected other senders paired with FluidNC.

**Loaded job shows a warning that it's bigger than the working area.**
You've set a fixed working area size under **Settings → Working Area**. Either the job genuinely doesn't fit your spoilboard, or your working area dimensions need adjusting. Set both dimensions to 0 to go back to auto-fit (the grid sizes itself to whatever's loaded).

**Park button is disabled / Home button keeps pulsing orange even though the machine is fine.**
Park requires the machine to have been homed *this session* — the app has no reliable way to ask the controller whether it was already homed before this connection, and a freshly power-cycled controller can report Idle immediately rather than some locked alarm state. Click **Home** once; both the pulsing and the disabled Park button clear as soon as `$H` completes successfully. This resets on every disconnect and on any alarm, so it can reappear after either of those even if you'd homed earlier in the same session.

**The machine doesn't park automatically when a job finishes anymore.**
That's intentional (removed in v0.4.8) — it used to fight a G-code file's own end-of-program move, since plenty of CAM posts already emit a return-to-0,0 before `M30`. The machine now just does whatever the loaded file does at the end; use the **Park** button afterward yourself if you want the spindle out of the way.

## Updating

**"Update now" downloads and builds successfully but fails restarting the service.**
This means the sudoers entry only grants `/sbin/shutdown`, not the newer `systemctl restart fluidnc-webcontrol` permission (common if you set up your install before in-app updates existed). Fix it:
```bash
echo "$USER ALL=(ALL) NOPASSWD: /sbin/shutdown, /bin/systemctl restart fluidnc-webcontrol" | sudo tee /etc/sudoers.d/fluidnc-webcontrol
sudo chmod 440 /etc/sudoers.d/fluidnc-webcontrol
```
See [Updating the App](Updating-the-App) for the full picture.

**No "Update now" button appears at all.**
You're on a version that predates the auto-updater (before v0.4.0). You'll need one manual re-run of `scripts/install-image.sh` (image installs) or a fresh `git pull` + rebuild (manual installs) over SSH to get onto a version with the updater — after that, the button handles everything going forward.

## Plugins

**Browse can't reach the plugin index.**
The Pi needs internet access to fetch `plugins.json` from GitHub. If it's offline (which is otherwise fine — running the CNC itself never needs internet), use **Install from .zip** instead with a plugin you've downloaded elsewhere.

**Smart Plug Control's Test button times out.**
Almost always the wrong Tuya **Protocol version** — see [its page](Plugin-Smart-Plug-Control) for details.

**Webcam tile never starts.**
`ffmpeg` and `v4l-utils` aren't installed, or the device path points at the wrong `/dev/videoN` node — see [its page](Plugin-Webcam-Preview).

**Fan SHIM doesn't respond to test buttons.**
Confirm `gpiod` is installed and the board is actually seated on the GPIO header — see [its page](Plugin-Fan-SHIM-Control).

## Settings and data

**Lost settings/plugin config after reinstalling.**
Settings and plugin config live outside the app's own directory (so a redeploy or update never touches them), but a full OS reinstall wipes everything. Use **Settings → Backup & Restore → Export backup** *before* reinstalling, then **Restore from backup** afterward.

## Getting more help

**Settings → Logs** has the app's own error/warning history (not machine G-code traffic — that's the Console tab). **Export diagnostics** bundles that log, your general settings, plugin versions/enabled state, and connection status into one file to attach when asking for help — it never includes G-code file names or content, and any plugin field marked sensitive (API keys, tokens, webhook URLs) is redacted to just whether it's set, not the value.

Still stuck? Open a [GitHub Issue](https://github.com/MP3DPT/fluidnc-webcontrol/issues) with the diagnostics export attached.
