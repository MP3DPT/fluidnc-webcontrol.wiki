# Surfacing / Facing

Generates a facing toolpath — flattening a spoilboard or panel — from a small set of dimensions, then loads the result straight into the Program tab, ready to run. No G-code you write yourself, no separate CAM software for this one task.

Unlike most plugins, this one doesn't live on the main dashboard. It's a **"tool"** — a one-off generator you configure occasionally, not something you glance at during every job — so it lives behind the sidebar's **Tools** tab instead. It still appears in the **Plugins** tab too (with a "Tool - open from Tools" badge), since enabling/disabling it and its defaults are still configured there.

## Using it

Open **Tools → Surfacing / Facing → Open**:

- **Mode** — **Target depth** (surface down to a specific Z you set) or **Wasteboard surfacing** (covers your entire configured **Settings → Working Area**, with a confirmation step before generating against it, since that can be a large toolpath)
- **Direction** — **Horizontal (X)** or **Vertical (Y)** raster (back-and-forth zig-zag passes), or **Spiral** (a rectangular inward spiral instead of straight passes)
- **Origin** — pick which corner (or center) the generated coordinates are relative to. This only changes the *sign* of the output — it doesn't jog anywhere or zero anything itself. You're expected to have already jogged to and zeroed work X/Y/Z at whichever corner you pick, the same convention [Z-Probe | Touch Plate](Plugin-Z-Probe-Touch-Plate) uses for Z
- **X/Y dimension**, **Target depth**, **Depth of cut** (per-pass), **Stepover %**, **Overrun**, **Retract height** — all in mm
- **Bit diameter**, **Feed rate**, **Spindle RPM**, **Spindle delay** — machine/cutter settings, defaults tuned from real air-testing on actual hardware

Click **Generate G-code** — the toolpath loads directly into the **Program** tab (same as loading a file from the File Manager), and the dialog closes itself a moment later. Nothing runs automatically; **Run** is still a separate, deliberate step.

## What it doesn't do

- Doesn't touch work coordinate offsets or zero any axis — set those yourself first
- Doesn't turn the spindle on/off beyond what the generated G-code itself does — pair with [Smart Plug Control](Plugin-Smart-Plug-Control) if your spindle needs a smart plug switched on before the job
- Doesn't save the generated file to the File Manager's library — it's a one-time load into the Program tab; use **Program → Load File...** to save it afterward if you want to keep it

## Setup

None beyond installing the plugin — no system packages, no accounts, nothing to configure before your first use.
