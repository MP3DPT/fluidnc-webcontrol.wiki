# Smart Plug Control

Turns a Tuya-protocol smart plug on before a job (with a spin-up delay) and off after, regardless of how the job ended. Many budget/white-label smart plugs — including generic ones sold under other brand names — are Tuya devices under a different sticker, so this covers more hardware than the name suggests.

## Before you install: the one real hurdle

This plugin talks to the plug **locally, over your LAN** — no cloud round-trip once it's set up, and no Tuya account needed for day-to-day use. But to talk to it locally at all, you need three values the plug doesn't hand out on its own:

- **IP address** — of the plug, on your network
- **Device ID**
- **Local Key**

There's no way around a one-time extraction step to get the Local Key. The plug has to have been set up in the Tuya/Smart Life (or equivalent) phone app first, then you pull its keys back out using a tool like [tinytuya](https://github.com/jasonacox/tinytuya)'s setup wizard:

```bash
pip install tinytuya
python -m tinytuya wizard
```

The wizard asks for credentials from Tuya's IoT Platform (a free developer account, separate from the Smart Life app account) and a **Data Center region** matching where your Smart Life account is registered (e.g. Western Europe, Central Europe, Americas, Eastern America, China, India). Picking the wrong region is the single most common way this step silently fails — the wizard's QR code just keeps expiring with no clearer error than that. If it's not working, double-check the region before anything else.

Once the wizard finds your device, note down its **IP**, **Device ID**, and **Local Key** — that's all this plugin needs. Nothing after this point touches Tuya's servers again.

**Before moving on, give the plug a DHCP reservation on your router** (sometimes called "address reservation" or "static lease", set by the plug's MAC address). Without one, its IP can silently change or its lease can expire and not renew cleanly, which breaks this plugin's local connection even though the Tuya/Smart Life app keeps working fine (the phone app goes through Tuya's cloud by device ID, not your LAN — it doesn't care what local IP the plug has). See Troubleshooting below if you're hitting this now.

## Configuring the plugin

In the app: **Plugins → Smart Plug Control → Configure**, set Driver to "Tuya (local network)", and fill in the three values above.

| Setting | Default | Notes |
|---|---|---|
| Protocol version | 3.3 | Most Tuya devices use 3.3; try 3.1/3.4/3.5 if Test times out |
| Spin-up delay | 4s | How long to wait after turning the plug on before the job starts, so the spindle reaches speed first |
| Turn on before running a job | On | |
| Turn off when the job ends | On | Fires regardless of how the job ended — completed, stopped, or errored |
| Return to X0 Y0 | On | Only on a clean completion, not on stop/error |

## Troubleshooting

- **Test: Turn On times out with "Timeout waiting for status response"** — almost always the wrong **Protocol version**. Try the other options (3.1/3.3/3.4/3.5).
- **Wizard's QR code keeps expiring** — the IoT Platform project's Data Center region doesn't match your Smart Life account's region. Fix the region before anything else.
- **Values you extracted don't work at all** — confirm you copied the IP, Device ID, and Local Key from the same device entry in the wizard's output, not mixed from two different devices if you have more than one Tuya plug.
- **Was working, now Test times out or you can't even `ping` the plug's IP from the Pi/your PC — but the Tuya/Smart Life app can still control it fine.** This is a local network issue, not a plugin or plug fault: the plug's IP on your LAN has drifted (DHCP lease expired and it either didn't renew cleanly or something else took the IP) or its wifi radio silently dropped and hasn't reconnected. The phone app keeps working regardless because it goes through Tuya's cloud, which doesn't care about the plug's local IP. Power-cycling the plug often "fixes" it temporarily by forcing a fresh DHCP request — but it'll keep recurring until the plug has a **DHCP reservation** on your router (see above), which pins it to one IP permanently. If it still won't reconnect after a reservation is set, check your router for a wifi client idle-timeout setting that might be dropping it.
