# Blind Guide

A wearable device that helps blind and visually impaired people find their way around a building. The user picks a starting point and destination with a knob, and an AI camera reads AprilTags placed along the route. Each tag triggers the next spoken direction through headphones.

This was a project from my sophomore year of high school.

## Hardware

- Arduino Mega
- HuskyLens AI camera
- YX5300 MP3 module with SD card and headphones
- Potentiometer
- 2 buttons

## Pins

| Part | Pins |
|---|---|
| HuskyLens | 10 (RX), 11 (TX) |
| MP3 module | 6 (RX), 7 (TX) |
| Potentiometer | A9 |
| Buttons | 30 (repeat), 52 (next) |

**Library:** HUSKYLENS

**Note:** The routes are specific to one building, and the audio files aren't included.
