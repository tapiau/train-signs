# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

ESP32-based firmware for a 96×26 pixel LED train station display sign at Sheffield Hackspace. The display is driven by two SPI boards and controlled via an HTTP API.

**Hardware:** Seeed XIAO ESP32C3, two SPI display boards wired as top/bottom halves of the 96×26 display.

## Build System

Uses **PlatformIO**. Four firmware variants are defined in `platformio.ini`:

```bash
# Build and upload a specific environment
pio run -e server -t upload       # HTTP server (primary production firmware)
pio run -e movingwords -t upload  # Scrolling text demo
pio run -e checkerboard -t upload # Checkerboard test pattern
pio run -e test -t upload         # Hardware test pattern

# Build without uploading
pio run -e server

# Monitor serial output (115200 baud)
pio device monitor
```

The build system uses `build_src_filter = +<*.h> +<main-${PIOENV}.cpp>` so each environment compiles only its corresponding `main-<env>.cpp` entry point.

## Credentials

WiFi credentials must be placed in `src/Credentials.h` (gitignored). Create this file with your WiFi SSID and password before building the `server` environment.

## Architecture

```
Adafruit_BigClockSPI   - SPI bus wrapper (bit-level buffering, latch/keepalive GPIO)
Adafruit_BigClock      - Display driver (extends GFXcanvas1, manages 2 SPI boards,
                         complex pixel-to-hardware segment mapping, keepalive thread)
Adafruit_Widget        - Content layer (text/image rendering, scrolling, alignment,
                         frame-based animation, flashing effect)
main-server.cpp        - HTTP server application (WiFi, JSON API, widget → display loop)
```

### Display Hardware Mapping

The most complex part of the codebase is `displaySegment()` in `Adafruit_BigClock.cpp`. The 96×26 display is divided into 16 segments per board (top/bottom), with intricate pixel-to-hardware coordinate mapping that varies by even/odd segment, even/odd row, and column position (columns vary between 5–7 pixels wide). Do not modify this without reading it very carefully.

The keepalive signal must toggle every 4ms or the display hardware resets — this runs in a background FreeRTOS thread (`keepaliveCallback`).

### HTTP API (`server` firmware)

Listens on port 80, accepts POST requests with JSON body (max 4KB):

```json
{
  "text": "Hello\nWorld",
  "text_wrap": false,
  "flash": false,
  "invert": false,
  "horizontal_align": -1,
  "vertical_align": -1,
  "image": "<base64 bitmap>",
  "image_width": 24,
  "image_height": 24,
  "speed": 5
}
```

Alignment values: `-1` = LEFT/TOP, `0` = CENTER/MIDDLE, `1` = RIGHT/BOTTOM.

### Image Conversion

`icons/image2bytes.py` converts image files to base64 format suitable for the `image` API field.
