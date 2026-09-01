# FAQ

**Does this flash FluidNC firmware onto my controller?**
No. This is a web control interface for an existing, already-configured FluidNC setup. Your controller must already be running FluidNC with a working `config.yaml` before this app does anything useful. See [FluidNC's own documentation](http://wiki.fluidnc.com/en/home) for flashing firmware and writing machine configuration.

**Does it work with plain GRBL or grblHAL (not FluidNC)?**
It's not built for that. The goal is to be FluidNC-native from the start — built against FluidNC's actual protocol and state machine — rather than a GRBL-based sender with partial FluidNC support bolted on.

**Metric or imperial?**
Metric (millimeters) throughout. There's no imperial/inches unit toggle currently.

**Does it need internet access to run?**
No — jogging, connecting, and streaming a job all happen over your local network only. Internet is only needed for two optional things: **Browse** in the Plugins tab (fetches the plugin index from GitHub) and checking for app updates. Installing a plugin from a `.zip` works fully offline.

**Can more than one browser/device be connected at once?**
Yes. Any browser on the same network can connect — phone, tablet, PC, more than one at a time. Machine state, job progress, and update status broadcast to every connected client, not just the one that triggered an action.

**Can I run the backend on Windows or macOS instead of a Raspberry Pi?**
Not practically. The backend needs to physically own the USB serial connection to your controller, so it has to run on whatever small computer is actually wired to the machine — a Raspberry Pi is what's built and tested, but any small Linux box wired to the controller would work the same way. Your own laptop/desktop is just a browser client, same as a phone or tablet.

**Does it support laser or plasma setups, not just routers/mills?**
The app works with any FluidNC-based controller and machine, laser and plasma included. That said, there's currently no native spindle/laser control (M3/M4/M5 + speed) in the core app — Smart Plug Control covers on/off via a smart plug in the meantime; direct G-code spindle/laser control is on the roadmap.

**What happens if an in-app update fails partway through?**
Nothing touches your live install until the download, dependency install, and build all succeed in a separate staging area first. A failed step just leaves the running app exactly as it was — see [Updating the App](Updating-the-App).

**Where are my G-code files stored?**
On the Pi itself (visible in the File Manager sidebar tab), not in the browser or on whatever device you're viewing the app from.

**I flashed the SD card image a while ago — do I need a new one for every release?**
No. The pre-flashed image includes the in-app auto-updater, so ordinary releases apply through the **Update now** button with no reflash needed. A new image is only needed for the rare release that changes something the updater itself can't touch (the updater's own code, the systemd service, sudoers, Node version, install layout) — see [Updating the App](Updating-the-App) for exactly when that applies.

**Is this affiliated with the FluidNC project?**
No. This is an independent community project, not affiliated with or endorsed by the FluidNC project, Bart Dring, or any controller manufacturer.
