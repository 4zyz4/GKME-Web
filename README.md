<p align="center">
  <img src="assets/icon-192.png" alt="GKME-Web" width="128"/>
</p>

<h1 align="center">GKME-Web</h1>

<p align="center">
  <strong>G</strong>amepad <strong>K</strong>eyboard <strong>M</strong>ouse <strong>E</strong>mulator — web gamepad<br/>
  The browser controller of the GKME family
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-GPLv3-blue.svg" alt="License: GPL v3"/></a>
</p>

<p align="center">
  <strong>English</strong> · <a href="README.zh-CN.md">简体中文</a>
</p>

Turn your phone's browser into a virtual gamepad: open the "web gamepad" address served by the desktop GKME app and the browser becomes a virtual controller — no app to install, no cable required.

- 💬 QQ group (Chinese): **639317971**
- 🖥️ Desktop companion: [GKME-Windows](../GKME-Windows) (embedded HTTP + WebSocket server, hosts this project)
- 📱 Android client and the whole project: [GKME](../GKME)

## Table of Contents

- [Features](#features)
- [Screenshots](#screenshots)
- [How It Works](#how-it-works)
- [Quick Start](#quick-start)
- [Deployment & Integration](#deployment--integration)
- [Requirements](#requirements)
- [Project Structure](#project-structure)
- [License](#license)

---

## Features

### 🔌 Connectivity

| Feature | Description |
|---------|-------------|
| **Connect from the browser** | Just open the address shown by the desktop app — nothing to install |
| **WebSocket transport** | Opens a WebSocket to the desktop app's embedded server (same-origin `/ws`), reusing the same protobuf protocol as the Android client; only the UDP framing is replaced by WebSocket binary frames |
| **Auto reconnect** | Reconnects automatically with exponential backoff after a disconnect (5 s cap) |
| **Device identity & naming** | A device ID and device name are generated on first visit and persisted (`localStorage`) so the desktop app can tell browsers apart |
| **Battery reporting** | Reads and reports battery level and charging state via the Battery API |

### 🎮 Virtual Gamepad

| Feature | Description |
|---------|-------------|
| **Full button set** | ABXY, bumpers LB/RB, analog triggers LT/RT, View/Menu/Guide/Share, stick clicks (L3/R3), mic mute |
| **Sticks** | Left/right analog sticks with touchpad (velocity) mode and deadzone; draws the stick cap and L/R labels |
| **D-Pad** | One-piece D-Pad or four independent direction buttons |
| **Touchpad** | The controller's touchpad area |
| **Mouse pad** | Touchpad-style mouse: single/double/triple-finger tap, double-tap-then-drag, one-finger cursor movement, two/three-finger scrolling; configurable sensitivity, acceleration, swipe threshold, scroll sensitivity and axis inversion. A "precision touchpad" mode can report raw touches (up to 5 points) to the desktop, which then recognizes cursor movement, taps and multi-finger gestures |
| **Mouse buttons** | Left, right, middle, back and forward (stored separately from the mouse-pad gesture bindings) |
| **Keyboard** | Full keyboard layout (letters / digits / function keys / modifiers / arrows, etc.) with Shift and sticky modifiers |
| **Custom keypad** | Complete keyboard mapping (letters / digits / function keys / modifiers, etc.) with 4-way / 8-way modes and Shift-shifted characters |
| **Macros** | Global macro library: records the final mapped output in the game view (buttons / sticks / triggers / keyboard / mouse / touchpad), supports hold-to-trigger, looping and exclusive playback; the detail page previews the whole macro as curves plus per-button tick rows, with zoom, pan and trimming at both ends. Single macros can be imported/exported as JSON; exporting a layout embeds the macros it references and asks on import |
| **Physical controller passthrough** | Reads a standard-mapped controller through the browser Gamepad API and forwards its buttons / sticks / triggers; each layout can remap buttons, shape sticks, map 4/8-way buttons, both sticks or the mouse, and turn a physical touchpad into mouse gestures under **Global Settings → Physical Controller** |
| **Motion (gyroscope)** | Reads the phone's gyroscope and accelerometer via DeviceMotion with the same six behaviors as Android: gamepad motion, mouse pointing, left/right stick view, and left/right stick direction (accelerometer steering wheel); configurable grip orientation, activation (always on / hold a button), reference direction, coordinate system, sensitivity and deadzone / anti-deadzone. Sensitivity curves have no editor yet (imported curves are kept but inactive) |

#### Mouse Pad Gestures (defaults, editable in the layout editor)

| Gesture | Default action |
|---------|----------------|
| One-finger tap | Left click |
| Two-finger tap | Right click |
| Three-finger tap | Middle click |
| Double-tap then swipe | Left-button drag |
| One-finger swipe | Move cursor |
| Two/three-finger swipe | Scroll |

The mouse pad derives acceleration from "pointer speed" (independent of touch sampling rate and send interval); the double-tap window is 200 ms and the swipe threshold defaults to 4 px. The web client uses WebSocket, which is equivalent to the Android Wi-Fi / USB connection, so scroll amounts are sent in 120-count units (Bluetooth uses 1-count units).

### 🎨 Layout & Appearance

| Feature | Description |
|---------|-------------|
| **Custom layouts** | Drag to move and resize; the editing grid only fades in while dragging/resizing |
| **Global settings** | While editing a layout you can open a per-layout "Global Settings" page: grid on/off and density, motion mapping (grip orientation, activation, behavior, reference direction, coordinate system, sensitivity, deadzone) and the full physical controller mapping (buttons, sticks, 4/8-way, mouse, touchpad gestures). Stick curves, gyro sensitivity curves and volume-key mapping are out of scope for this version |
| **Layout presets** | Three built-in layouts ("Full Controller / Keyboard / Mouse"); create, edit, duplicate, rename, delete and restore defaults, with preview cards. Presets can be exported/imported as JSON (referenced macros are bundled on export) |
| **Block while held** | Custom and macro buttons can "block other buttons while held": outputs in the list are locked and any of them currently held is released first; you can choose whether force-released buttons are restored afterwards |
| **Button styles** | Xbox / PlayStation / Nintendo Switch |
| **Stroke width** | Control strokes use real screen pixels (matching Android) |

### ⚡ Haptics & Settings

| Feature | Description |
|---------|-------------|
| **Button vibration** | Separate vibration for press and release, with custom durations |
| **Game rumble** | Route to the phone's motor ([Vibration API](https://developer.mozilla.org/docs/Web/API/Vibration_API)) or a physical controller's motors (Gamepad API `dual-rumble`), with optional left/right swap |
| **Settings button shortcuts** | Swipe on the settings button to run shortcuts in 4 or 8 directions: previous/next layout, open layout picker, open settings, open macros, start/stop service (opens the connection page on the web), edit current layout |
| **Polling rate** | 30–1000 Hz |
| **Keep screen awake** | Keeps the screen on via the Screen Wake Lock API |
| **Sleep mode (approximation)** | A mask approximating Android's sleep mode |
| **Reset** | One-tap reset of all settings or of the current preset |
| **About page** | Same as Android: app info, connection methods, open-source project links, the full GPLv3 text, and author/sponsor links |

### 📲 As a PWA

| Feature | Description |
|---------|-------------|
| **Add to home screen** | Ships a `manifest.webmanifest` with `display: standalone` |
| **Locked landscape** | The manifest declares `orientation: landscape`; on iOS the page is rotated with CSS and a full-screen hint is shown |
| **App icons** | 192 / 512 icons plus an Apple Touch Icon |

---

## Screenshots

<p align="center">
  <a href="assets/screenshots/en/gamepad.png"><img src="assets/screenshots/en/gamepad.png" alt="Full controller layout" width="100%"/></a>
</p>

<p align="center"><strong>Full controller</strong> — ABXY, bumpers and analog triggers, sticks, D-Pad, touchpad and the settings button, all in one landscape layout</p>

| Keyboard | Mouse pad |
|:---:|:---:|
| <a href="assets/screenshots/en/keyboard.png"><img src="assets/screenshots/en/keyboard.png" alt="Keyboard layout"/></a> | <a href="assets/screenshots/en/mouse.png"><img src="assets/screenshots/en/mouse.png" alt="Mouse pad layout"/></a> |
| **Keyboard** — full 75% keyboard with Shift and sticky modifiers | **Mouse pad** — touchpad-style mouse with gestures, precision mode and gyro |

| Layout editor | Global settings |
|:---:|:---:|
| <a href="assets/screenshots/en/editor.png"><img src="assets/screenshots/en/editor.png" alt="Layout editor"/></a> | <a href="assets/screenshots/en/global-settings.png"><img src="assets/screenshots/en/global-settings.png" alt="Global settings"/></a> |
| **Layout editor** — drag to move and resize; the grid only fades in while editing | **Global settings** — per-layout grid, motion and full physical controller mapping |

| Macro preview | Layout presets |
|:---:|:---:|
| <a href="assets/screenshots/en/macros.png"><img src="assets/screenshots/en/macros.png" alt="Macro preview"/></a> | <a href="assets/screenshots/en/presets.png"><img src="assets/screenshots/en/presets.png" alt="Layout presets"/></a> |
| **Macro preview** — stick/trigger curves and per-button tick rows, with zoom, pan and trimming | **Layout presets** — built-in Full controller / Keyboard / Mouse presets with preview cards |

---

## How It Works

From the desktop app's point of view the browser is just another GKME "controller device":

1. The desktop GKME app starts its embedded HTTP + WebSocket server, hosts this project's static files and shows the access address (default port `37285`);
2. The browser loads the page and opens a WebSocket to the same-origin `/ws?id=…&name=…`;
3. It sends `Hello` during the handshake and then streams `GamepadInput` upstream;
4. Each binary frame is `[1-byte type][protobuf payload]`, using the same type constants as the Android UDP transport;
5. The desktop app sends messages such as `Vibration`, `LED` and `TestTone` back down to drive haptics.

The protobuf definitions come from the desktop app's `proto/gamepad_state.proto` and are manually encoded/decoded in the browser by `js/proto.js`.

---

## Quick Start

1. Run GKME (the Windows build) on your PC and start the service;
2. Note the "web gamepad" address shown in the UI (for example `http://192.168.x.x:37285/`);
3. Put the phone and the PC on the same LAN and open that address in the phone's browser;
4. Tap "Connect / Enter fullscreen" and start playing. Landscape is recommended for the full layout.

> The first connection needs a manual tap; the page shows connection status and byte counters.

> Motion (gyroscope / accelerometer) only works in a **secure context**, so the default `http://192.168.x.x:37285/` will not expose sensors. To use motion, tick **"HTTPS (motion)"** on the web gamepad card in the desktop app (built-in self-signed certificate, no domain needed) and use the `https://` address from that card; on the phone, tap "Advanced → Proceed to 192.168.x.x (unsafe)" the first time.

---

## Deployment & Integration

This project is a **pure static, zero-build, zero-dependency** front end: just host `index.html`, `css/`, `js/`, `assets/` and `manifest.webmanifest`. It does rely on the same-origin WebSocket bridge provided by the desktop app, so the normal way to use it is together with [GKME-Windows](../GKME-Windows).

- **Submodule integration**: both [GKME](../GKME) (Android) and [GKME-Windows](../GKME-Windows) pull this project in as a Git submodule, checked out at `android/src/main/assets/web` and `GKME-Web/` respectively. Clone those repositories with `--recursive`, or run `git submodule update --init`;
- **Desktop bundling**: `GKME.csproj` packs the submodule contents into the published `web\` directory, served by the embedded `WebServer`;
- **Development**: `WebServer` also walks up from the development output directory to find the `GKME-Web` submodule at the repository root;
- **Local preview**: any static server can display the UI, but connecting requires the desktop service.

---

## Requirements

| Item | Requirement |
|------|-------------|
| Browser | A modern mobile browser with WebSocket and ES Modules support (Chrome / Edge / Safari, etc.) |
| Gamepad host | A local PC running the GKME desktop app |
| Screen orientation | Landscape recommended; fullscreen on iOS requires "Add to Home Screen" |
| Vibration | Phone motor requires Vibration API support (mostly mobile); controller motors require the Gamepad API to expose `vibrationActuator` |
| Motion | Requires DeviceMotion API support and a secure context (HTTPS or localhost); on iOS 13+ a user gesture is also required. Tick "HTTPS (motion)" on the desktop web gamepad card (self-signed; tap "Advanced → Proceed to 192.168.x.x (unsafe)" the first time) |
| Keep awake | Requires Screen Wake Lock API support |
| Multi-touch (iOS) | iOS accessibility "Zoom" must be disabled (see below) |

> **iOS accessibility "Zoom" steals multi-touch**
>
> That feature recognizes multi-finger gestures at the system level, bypassing the page's touch pipeline, so `touch-action` and `preventDefault()` cannot intercept it. When it is enabled, any change in the number of touch points (for example holding one finger and then pressing two more) makes iOS dispatch `pointercancel` to the **already pressed** fingers — the original touch points disappear and buttons are released or the mouse pad loses a contact; the newly pressed fingers are unaffected.
>
> Disable it in "Settings → Accessibility → Zoom" (or turn off the gesture sub-items) before using the web gamepad.

---

## Project Structure

```
GKME-Web/
├── index.html              # Entry page (canvas, connection mask, settings panel, editing overlays)
├── manifest.webmanifest    # PWA manifest
├── css/
│   └── style.css           # All styles
├── js/
│   ├── app.js              # App controller: wires connections, layouts, input, haptics and settings
│   ├── protocol.js         # WebSocket transport and device identity
│   ├── proto.js            # Hand-written protobuf codec
│   ├── controls.js         # Control catalog, HID codes and label mappings
│   ├── layout.js           # Layout engine and rendering (core)
│   ├── editor.js           # Layout editor
│   ├── macro.js            # Macro data model, persistence and recording samples
│   ├── macro-page.js       # Macro settings page, detail page (preview / trim) and macro picker
│   ├── macro-preview.js    # Macro curve / timeline preview and trim interaction
│   ├── global-settings.js  # Per-layout "Global Settings" page (grid / motion / physical controller mapping)
│   ├── physical.js         # Physical controller mapping, stick shaping/routing and touchpad settings
│   ├── gyro.js             # Motion mapping model (gyro / accelerometer → mouse / sticks) and accelerometer steering wheel
│   ├── sensors.js          # DeviceMotion sensor reading, permissions and grip reorientation
│   ├── picker.js           # Binding value picker (gamepad / mouse / keyboard)
│   ├── presets.js          # Built-in layout presets
│   ├── state.js            # Settings and preset persistence
│   ├── settings-pages.js   # Settings page builders
│   ├── haptics.js          # Vibration / Gamepad haptics
│   ├── dialog.js           # Dialogs
│   ├── license.js          # Embedded full GPLv3 text (used by the About page)
│   ├── dom.js              # DOM helpers
│   ├── icons.js            # Icons
│   └── orientation.js      # Screen orientation and fullscreen
└── assets/                 # Icons and images
```

---

## License

Released under the [GNU General Public License v3.0](LICENSE).

Copyright (C) 2025 4zyz4

```
This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program.  If not, see <https://www.gnu.org/licenses/>.
```
