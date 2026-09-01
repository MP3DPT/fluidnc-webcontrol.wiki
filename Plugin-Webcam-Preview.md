# Webcam Preview

Live preview for up to 4 cameras — USB webcams plugged into the Pi, or IP cameras on your network that already serve an MJPEG stream — shown on the main screen.

## Before you install: one system package

USB cameras need **ffmpeg** and **v4l2-ctl** (from `v4l-utils`) installed on the Pi itself — neither comes with Node.js or this app, and neither gets installed automatically. Without them, a USB camera tile will just fail to start.

```bash
sudo apt update
sudo apt install -y ffmpeg v4l-utils
```

IP cameras (MJPEG URL) don't need either of these — they're only used for capturing from a local `/dev/videoN` device.

## Finding the right device

A single USB webcam often exposes more than one `/dev/videoN` node (e.g. `/dev/video0` and `/dev/video1`), and only one of them actually captures video — the other is usually a metadata node. Once the plugin's installed, use **Plugins → Webcam Preview → Configure → List USB Cameras** to see what's actually connected, rather than guessing.

## Configuring the plugin

In the app: **Plugins → Webcam Preview → Configure**, enable a camera slot (up to 4), pick USB or IP as the source, and set the device path (USB) or stream URL (IP).

Per-camera fields:

| Setting | Applies to | Notes |
|---|---|---|
| Name | Both | Label shown on its tile |
| Source | Both | USB webcam (on this Pi) or IP camera (MJPEG URL) |
| Device path | USB | e.g. `/dev/video0` — use List USB Cameras to find it |
| Resolution | USB | 640×480 / 1280×720 (recommended) / 1920×1080 |
| Autofocus / Manual focus | USB | Only applies to cameras whose hardware actually supports focus control (e.g. the Logitech StreamCam) — on a fixed-focus camera, these fields simply won't do anything |
| Stream URL | IP | e.g. `http://192.168.1.50/video` |

## Troubleshooting

- **A USB camera tile fails to start** — confirm `ffmpeg` and `v4l-utils` are installed (see above), and that the Device path is actually the capture node, not a metadata node — use **List USB Cameras** to check.
- **Autofocus/Manual focus fields don't seem to do anything** — your camera's lens is very likely fixed-focus; this is expected, not a bug.
- **IP camera tile is blank** — confirm the Stream URL serves MJPEG directly (open it in a browser tab on its own — you should see a live image, not an HTML page), and that it's reachable from the Pi, not just from your own computer.
