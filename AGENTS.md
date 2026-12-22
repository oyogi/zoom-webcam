# AGENTS.md

Two independent Bash scripts that crop a webcam on Linux. The [README](README.md) explains
every setting and how to calculate the crop.

| Script | What it does |
| --- | --- |
| `webcam_mpv.sh` | Shows the cropped image in the mpv Flatpak |
| `webcam_zoom.sh` | Publishes it to PipeWire as `Zoom_Cam`, through GStreamer |

## Check

```bash
shellcheck *.sh
bash -n webcam_mpv.sh && bash -n webcam_zoom.sh
```

Running a script turns the camera on and changes its brightness, which stays changed. Ask
before you do it, and say so when a change was not tried with a camera.

## Rules

- Keep the scripts short, without options or dependencies beyond those in the README.
- The camera, brightness, capture mode and crop appear in both scripts: change them
  together.
- Update the tables of the README when a default changes.
- Commits follow [Conventional Commits](https://www.conventionalcommits.org).
