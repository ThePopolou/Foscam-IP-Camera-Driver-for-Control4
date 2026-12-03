# Foscam IP Camera Driver for Control4

A Control4 DriverWorks driver for Foscam HD IP cameras. One driver covers both fixed and PTZ (pan/tilt/zoom) models. It detects what each camera can do and only shows PTZ and zoom controls in the Control4 apps on cameras that have them.

## Features

- **Snapshots** over HTTP using the Foscam CGI
- **Live H.264 video** over RTSP, with automatic or manual selection of the main or sub stream
- **Automatic PTZ / zoom detection** from the camera (`getProductAllInfo`: `ptFlag`, `zoomFlag`), with manual override
- **PTZ control**: pan, tilt, diagonal tap-to-move, zoom, home, cruise and presets
- **Named presets in the Control4 apps** (OS 4.0+), loaded from the camera
- **Clear error messages** in the log, such as "Username or password error"

## URLs used

| Purpose | URL |
|---|---|
| Snapshot | `http://IP:PORT/cgi-bin/CGIProxy.fcgi?cmd=snapPicture2&usr=USER&pwd=PASS` |
| Main stream | `rtsp://USER:PASS@IP:PORT/videoMain` |
| Sub stream | `rtsp://USER:PASS@IP:PORT/videoSub` |
| Detection / PTZ | `http://IP:PORT/cgi-bin/CGIProxy.fcgi?cmd=<command>&usr=USER&pwd=PASS` |

## Installation

1. Download the latest `foscam_ip_camera_vX.Y.Z.zip` from the **Releases** page and extract `foscam_ip_camera.c4z`.
2. Copy it to your `Documents\Control4\Drivers` folder, or use **Driver > Add or Update Driver** in Composer Pro. The driver filename stays the same in every release, so Composer updates the existing driver.
3. Add **Foscam IP Camera** to your project.

## Setup

1. On the camera's **Properties** tab, enter:
   - **Address**: the camera's IP address
   - **HTTP Port**: `88` (Foscam default)
   - **RTSP Port**: `554` (some older models use `88`)
   - **Authentication Required**: ticked, with the camera's username and password
2. After a few seconds, **Detected Camera** shows the model and whether it has pan/tilt and zoom. The PTZ controls and presets are then set up automatically.
3. Use the **Test** page to check the snapshot and video stream.
4. If the app still shows the old controls, refresh navigators or restart the app.

### PTZ options

- **Home Preset Name**: the preset used by the Home button. If left blank, the camera re-centres.
- **Cruise Name**: the cruise route started by the **Start Cruise** action
- **PTZ Speed**, **Zoom Speed**, **Move Step Duration** and **Zoom Step Duration**: how fast and how far each press moves

## Properties

| Property | Description |
|---|---|
| Stream Selection | Auto, Main (`videoMain`) or Sub (`videoSub`) |
| Auto Sub Stream Max Width | In Auto mode, views up to this width use the sub stream (default 640) |
| Camera is PTZ | Auto-detect (default), Yes or No |
| Zoom Lens | Auto-detect (default), Yes or No |
| Detected Camera | Model, firmware and detected features (read-only) |
| Preset 1–8 Name | Filled from the camera; used by numbered presets on Control4 OS before 4.0 |
| Last Snapshot URL / Last H264 URL | The most recent URLs requested, with the password masked |

## Known limitations

- Named presets in the apps need Control4 OS 4.0 or later. Earlier versions show no names to presets in the camera view.
- Foscam cameras can't rename or reorder presets. To change one, delete it and create a new one.
- The scan buttons are not used. Start a cruise with the **Start Cruise** action or programming instead.
- MJPEG is not supported, as Foscam HD cameras don't provide it by default.
- The camera account needs operator or admin rights for PTZ.

## Troubleshooting

Set **Log Mode** to **Print** and **Log Level** to **3 - Info** or higher, then check the Lua output in Composer Pro.

## Credits

Based on the Control4 *Camera Compatibility Test* driver template. PTZ commands follow the Foscam IPCamera CGI User Guide.

## Disclaimer

This is an unofficial driver. It is not affiliated with or endorsed by Foscam or Control4 (Snap One). Works fine (but use at your own risk).
