# Z-Probe | Touch Plate

Touch-plate Z probing — probes down, zeros work Z corrected for the plate's thickness, then retracts clear. This used to be a core app feature; it's plugin-owned because Z-probe hardware varies a lot across the CNC market, so anyone whose probe works differently can swap this out for their own plugin instead of being stuck with one hardcoded workflow.

Unlike the other bundled plugins, this one renders a live control panel directly on the main dashboard (bottom-right, next to Jog Control) rather than only a Settings page — you use it from there, not from Plugins → Configure.

## Before you install

Your controller needs a probe input wired and configured in FluidNC's `config.yaml` already — this plugin sends a standard probe move (`G38.2`-style) and reads the result FluidNC reports back; it doesn't do anything controller-side that FluidNC itself doesn't already support. If jogging Z down onto the plate manually doesn't trigger a probe alarm/stop on its own, the wiring or config needs fixing first — that's outside this plugin.

## Using it

The panel (**Z-PROBE | TOUCH PLATE**) has four fields and one button:

| Setting | Default | Notes |
|---|---|---|
| Max travel | -25 mm | How far down the probe is allowed to move before giving up (no contact = "probe did not trigger within travel distance") |
| Feed | 100 mm/min | Probing speed — slow and consistent matters more than fast here |
| Probe thickness | 0 mm | Your touch plate's actual thickness. At the moment of contact the tool is this far above true work zero — the plugin doesn't zero the contact point directly, it tells the controller the current position *is* this thickness, so work zero lands correctly on the material surface once retracted |
| Retract distance | 5 mm | How far to pull back (opposite the probing direction) after a successful probe, so the tool clears the plate |

Enter your plate's actual thickness, place the plate on the material, jog roughly into position, and click **Probe & Zero Z**. On success you'll see the machine-coordinate contact point and confirmation that work Z was zeroed; on failure (no contact within Max travel) you'll see that explicitly rather than a silent wrong zero.

## Troubleshooting

- **Button is disabled** — the plugin needs an open connection to the controller; connect first.
- **"No contact — probe did not trigger within travel distance"** — the plate wasn't actually within range, or the probe circuit isn't making a clean connection. Increase Max travel cautiously, or check the physical probe connection.
- **Z ends up wrong after a successful probe** — almost always an incorrect Probe thickness value; re-measure the plate.
