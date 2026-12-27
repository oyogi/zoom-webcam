<div align="center">

# Zoom Webcam

**Crop a Linux webcam to a square, preview it in mpv or share the feed through PipeWire.**

<a href="https://github.com/oyogi/zoom-webcam/actions/workflows/ci.yml"><img src="https://github.com/oyogi/zoom-webcam/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI" align="middle"></a>
`Linux · Bash`
[`MIT`](LICENSE)

[Requirements](#requirements) · [Quick start](#quick-start) · [Framing](#customize-the-frame) · [Português](README.pt-BR.md)

<img src="docs/crop.svg" width="808" alt="A 1280 × 720 image with 440 pixels removed on each side and 160 above and below, leaving a 400 × 400 square scaled to 720 × 720">

</div>

The two Bash scripts use the same centered **400 × 400** crop. Scaling it up changes the size of the output without adding detail.

| Script | Purpose | Output |
| --- | --- | --- |
| [`webcam_mpv.sh`](webcam_mpv.sh) | View a cropped webcam preview with low-latency options | Borderless mpv window fitted to 360 × 360 |
| [`webcam_zoom.sh`](webcam_zoom.sh) | Publish the cropped feed as a PipeWire video source | 720 × 720 YUY2 video named `Zoom_Cam` |

> [!IMPORTANT]
> Both scripts activate `/dev/video0` and try to set its brightness to `150`. The camera keeps the change after you stop the script. Check your current value first. If the camera rejects the adjustment, the script warns you and continues.

## Requirements

- Linux with Bash and a V4L2 webcam that supports MJPEG at 1280 × 720, 30 fps.
- `v4l2-ctl` from `v4l-utils` and permission to access the camera device.
- For the preview: Flatpak and [mpv from Flathub](https://flathub.org/en/apps/io.mpv.Mpv), using the application ID `io.mpv.Mpv`.
- For the PipeWire feed: a running PipeWire desktop session, GStreamer tools, and the `v4l2src`, `jpegdec`, `videocrop`, `videoscale`, `videoconvert`, `queue`, and `pipewiresink` elements.

### Install dependencies

#### Ubuntu / Debian

On Ubuntu or Debian, install the dependencies for both scripts:

```bash
sudo apt update
sudo apt install git v4l-utils flatpak gstreamer1.0-tools \
    gstreamer1.0-plugins-base gstreamer1.0-plugins-good \
    gstreamer1.0-pipewire
```

The [gstreamer1.0-pipewire package](https://packages.debian.org/stable/gstreamer1.0-pipewire) provides the `pipewiresink` element.

#### Fedora

On Fedora Workstation or another Fedora installation managed with DNF, install the dependencies for both scripts:

```bash
sudo dnf install git v4l-utils flatpak gstreamer1 \
    gstreamer1-plugins-base gstreamer1-plugins-good pipewire-gstreamer
```

Fedora's `gstreamer1` package includes `gst-launch-1.0` and `gst-inspect-1.0`. The [pipewire-gstreamer package](https://packages.fedoraproject.org/pkgs/pipewire/pipewire-gstreamer/) provides `pipewiresink`.

Your desktop must have a working PipeWire session to run `webcam_zoom.sh`. Installing plugins alone does not configure one.

#### mpv via Flatpak

Install the mpv Flatpak, adding Flathub if needed:

```bash
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
flatpak install flathub io.mpv.Mpv
```

See the [Flatpak documentation](https://docs.flatpak.org/en/latest/using-flatpak.html) for remote and application installation details. On other distributions, install the equivalent packages with your package manager.

## Quick start

```bash
git clone https://github.com/oyogi/zoom-webcam.git
cd zoom-webcam
```

Find your webcam and check its supported capture modes and controls:

```bash
v4l2-ctl --list-devices
v4l2-ctl -d /dev/video0 --list-formats-ext
v4l2-ctl -d /dev/video0 --list-ctrls
v4l2-ctl -d /dev/video0 --get-ctrl=brightness
```

The default is MJPEG at 1280 × 720 and 30 fps. If your device or capture mode differs, [update both scripts](#customize-the-frame) first. If you want to restore the brightness later, note the reported value now.

### Preview the cropped webcam

```bash
bash webcam_mpv.sh
```

The preview requests a borderless window near the bottom-right corner, with a 20-pixel offset. Placement depends on your window manager or compositor. mpv's on-screen controls and default input bindings are disabled. Stop it with **Ctrl+C** in the terminal that launched it.

### Start the PipeWire camera feed

Run `gst-inspect-1.0 pipewiresink` to check the plugin before turning on the camera. If GStreamer cannot find it, check the package for your distribution under [Install dependencies](#install-dependencies).

```bash
bash webcam_zoom.sh
```

Keep the terminal open while using the feed. In an application that supports PipeWire cameras, look for `Zoom_Cam` in its camera selector. Stop the feed with **Ctrl+C**.

The script publishes a PipeWire source. It does not create a `/dev/video*` loopback device. Visibility in Zoom or other conferencing apps depends on their camera backend and your desktop's PipeWire integration. Applications that only enumerate V4L2 devices may not list this source.

Run one script at a time if your webcam does not support multiple simultaneous clients.

## Customize the frame

Settings are edited directly in the scripts. There are no command-line options.

| Setting | Where to change it |
| --- | --- |
| Camera device | Every `/dev/video0` occurrence in each script, including the brightness command |
| Brightness | `--set-ctrl=brightness=150` in both scripts. Choose a supported value or remove the command and its warning together. |
| Capture mode | mpv's `video_size`, `framerate`, and `input_format` and GStreamer's `image/jpeg` caps |
| Preview crop | `--vf=crop=400:400` in `webcam_mpv.sh` |
| Preview size and position | `--autofit=360x360` and `--geometry=-20-20` in `webcam_mpv.sh` |
| PipeWire crop | `videocrop top=160 bottom=160 left=440 right=440` in `webcam_zoom.sh` |
| PipeWire output size | `video/x-raw,width=720,height=720` in `webcam_zoom.sh` |
| Camera label | `node.description=Zoom_Cam` in `webcam_zoom.sh` |

For the default GStreamer crop:

```text
width:  1280 - 440 - 440 = 400
height:  720 - 160 - 160 = 400
```

For a centered square of size `S`, crop `(input_width - S) / 2` from each side and `(input_height - S) / 2` from the top and bottom. Use whole-pixel values that leave a positive frame size. A smaller crop gives a tighter frame. A larger crop includes more of the scene.

If you change the capture resolution, recalculate the crop. See the [GStreamer crop documentation](https://gstreamer.freedesktop.org/documentation/videocrop/videocrop.html) and [mpv manual](https://mpv.io/manual/stable/) for additional options.

To restore brightness after stopping the script, replace `VALUE` with the original reading and use the same camera device, e.g. `v4l2-ctl -d /dev/video0 --set-ctrl=brightness=VALUE`.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Camera missing or wrong image | Run `v4l2-ctl --list-devices` and update every device reference in the script. |
| Device busy | Close other camera applications and stop the other script before retrying. |
| Permission denied | Check device permissions and your desktop's camera access settings. For the preview, also check the mpv Flatpak's device permissions. |
| Brightness error | Inspect `--list-ctrls`. The camera may use a different range or lack a brightness control. Adjust or remove the brightness command. |
| Unsupported format or negotiation error | Inspect `--list-formats-ext` and choose a supported format, resolution, and frame rate. If switching away from MJPEG, also adapt the GStreamer caps and decoder. |
| `no element "pipewiresink"` or another missing element | Install the corresponding GStreamer plugin package. Use `gst-inspect-1.0 pipewiresink` to check the PipeWire plugin. |
| mpv Flatpak not found | Install `io.mpv.Mpv`. A native mpv installation alone does not satisfy the script's `flatpak run` command. |
| `Zoom_Cam` missing from an app | Confirm the pipeline is still running and PipeWire is available. Reopen the app's camera selector. Check whether the app supports PipeWire video sources. |

When reporting an issue, include the script used, terminal error output, Linux distribution, and webcam capture modes.

[Contributing](CONTRIBUTING.md) · [Report a bug](https://github.com/oyogi/zoom-webcam/issues/new?template=bug.yml) · [Security](SECURITY.md)
