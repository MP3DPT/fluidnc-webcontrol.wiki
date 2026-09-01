# Updating the App

Once you're running on a version with the auto-updater (v0.4.0 or later), you don't need SSH to get new releases — the About page has an **Update now** button that handles the whole process in place.

## What happens when you click Update

1. **Release notes** for the new version are shown before anything happens, so you can see what's changing.
2. If any installed plugin has a newer version available in the [plugin index](Plugins), you're asked whether to update those in the same pass.
3. You're offered a **backup first** — checked by default. If you say yes, the app exports your full settings/plugin backup automatically and opens your browser's save dialog so you pick where to save it on your own computer, before touching anything.
4. The update downloads, runs `npm install` and rebuilds both the frontend and backend **in a separate staging area** — nothing about the live, running app is touched yet.
5. Only once every step above has succeeded does it swap the new version into place and restart the backend service (a few seconds, not a full reboot).
6. Your browser automatically reloads once the restart completes, and you land back on the app running the new version.

If any step fails — a network blip during download, a build error — the live install is untouched and you're told what went wrong. It only ever swaps in a version that built successfully from a clean download.

## While an update is running

You'll see live progress (downloading → installing dependencies → building → restarting). Two safety rules apply in both directions:

- You **can't start an update while a job is running** — stop or finish the job first.
- You **can't start a job while an update is in progress** — the Run button is disabled until the update finishes.

This is enforced by the backend itself, not just the UI, so it holds even if you have the app open in more than one browser tab or device at once.

## When you *do* need a new SD card image instead

Most releases are ordinary frontend/backend changes — the in-app updater handles those on an already-flashed Pi with no image rebuild needed. A fresh SD card image is only necessary for changes the updater itself can't apply:

- Changes to the updater/update mechanism itself
- The systemd service unit or the sudoers grant
- The Node.js version or other OS-level setup
- The install directory structure

The release notes for a given version say whether it includes a new image. If you're on a very old image that predates the auto-updater entirely (pre-v0.4.0), you'll need one manual `sudo ./scripts/install-image.sh` re-run over SSH to get onto a version with the updater before the button appears at all — see [Getting Started](Getting-Started).

## If you installed manually (not from the SD image)

The **Update now** button's restart step needs a specific sudoers permission. If you used `scripts/install.sh` before in-app updates existed, or set up the sudoers entry yourself, make sure it includes both commands:

```bash
echo "$USER ALL=(ALL) NOPASSWD: /sbin/shutdown, /bin/systemctl restart fluidnc-webcontrol" | sudo tee /etc/sudoers.d/fluidnc-webcontrol
sudo chmod 440 /etc/sudoers.d/fluidnc-webcontrol
```

Without the `systemctl restart` half, Update now will download and build the new version successfully but fail at the very last step trying to restart the service — see [Troubleshooting](Troubleshooting).
