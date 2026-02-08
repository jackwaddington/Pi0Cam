# Pi0Cam

A [Raspberry Pi Zero W](https://www.raspberrypi.com/products/raspberry-pi-zero-w/) with camera module, part of [jWorld](https://github.com/jackwaddington/jWorld).

## What it does

Runs the full [smart-timelapse-pipeline](https://github.com/jackwaddington/smart-timelapse-pipeline) autonomously -- scheduling based on sunrise/sunset, capturing photos, compiling video, uploading to [YouTube](https://www.youtube.com/@RoihuCam), backing up to NAS, and cleaning up after itself. All on a single core with 512MB RAM.

## Hardware

| Component | Spec |
|-----------|------|
| Board | Raspberry Pi Zero W |
| CPU | 1 core, 1GHz |
| RAM | 512MB |
| Camera | Pi Camera Module |
| Network | WiFi (on-board) |

## Software

- [smart-timelapse-pipeline](https://github.com/jackwaddington/smart-timelapse-pipeline) -- the full pipeline running on this device
