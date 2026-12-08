# Blob Tracker Camera

**Project 002 · Live:** https://iiifebri.github.io/blob-tracker/

A live camera with a machine-vision tracking overlay. The video stays untouched; thin white boxes with class labels (human, animal, vehicle, object, ground, texture, unknown) follow detected objects in real time, TouchDesigner style.

![Blob Tracker Camera](preview.png)

## What it does

- Live camera, back or front, with real-time blob detection
- White tracking rectangles with lowercase class labels, clustered on moving subjects
- Sensitivity and box density sliders, labels toggle
- Capture photo and record video with the overlay
- Demo mode with a procedural snow scene before you allow the camera
- Nothing leaves your device; detection runs locally in the browser

One self-contained `index.html`, no build step, no dependencies. Built with Muse.

## Run locally

Camera needs HTTPS or localhost:

```bash
python3 -m http.server 8080
```
