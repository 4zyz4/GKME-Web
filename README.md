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

Turn any browser into a virtual gamepad for GKME. Open the Web gamepad page served by the GKME desktop app (Windows/Linux) or by an Android phone in Controlled Device mode, and the browser becomes a full controller with the same custom layout editor and macro system as the Android client. No app to install and no cable required.

- QQ group (Chinese): **639317971**
- Desktop host: [GKME-Windows](../GKME-Windows) (embedded HTTP + WebSocket server, hosts this project)
- Android host and main project: [GKME](../GKME) (Controlled Device mode also hosts this project)

## Table of Contents

- [Screenshots](#screenshots)
- [Features](#features)
- [Quick Start](#quick-start)
- [How It Works](#how-it-works)
- [Deployment & Integration](#deployment--integration)
- [Requirements](#requirements)
- [Differences from the Android Client](#differences-from-the-android-client)
- [Project Structure](#project-structure)
- [License](#license)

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

## Features

GKME-Web is not a stripped-down remote: it brings the GKME layout engine and macro workflow to the browser. Its two signature strengths are **a deeply configurable custom layout system** and **a complete macro workflow**; around them sit touch input, physical controller forwarding, motion controls, haptics and PWA support.

### Custom Layout: Every Control Is Configurable

The layout editor runs entirely in the browser. Start from a built-in preset or build a layout from scratch; every control can be positioned, resized, rotated and tuned individually, and layouts are stored as presets that can be switched instantly.

#### Building and editing layouts

| Feature | Description |
|---------|-------------|
| **Built-in and user presets** | Built-in presets for a full controller, a 75% keyboard and a mouse layout. Create, edit, copy, rename, delete and restore built-in presets to defaults, with preview cards before switching. |
| **Grid and free placement** | Snap controls to a grid with adjustable density (30–240 columns, default 120), or turn snapping off for free placement. The editing grid fades in only while dragging or resizing. Layouts use the same structure as the Android client, so presets round-trip cleanly. |
| **Direct manipulation** | Drag controls to move them, drag handles to resize, drag follow areas, and rotate controls in 90° steps. The floating parameter panel can be dragged and collapsed. |
| **Multi-select editing** | Drag in empty space to box-select; drag a selection as a group while keeping relative positions; pinch with two fingers to resize one control or a whole selection; batch-delete selected controls. Tapping a stack of overlapping controls opens a picker to choose the exact control to edit. |
| **Overlap handling** | Each control can decide whether it triggers when overlapping another control; the picker also lets you select a control hidden underneath another one. |
| **Macro-aware JSON** | Export and import layouts as JSON. Exporting embeds the macros referenced by the layout's macro buttons; importing asks whether to import them too and remaps macro IDs automatically. |

#### Control library

| Category | Controls |
|----------|----------|
| **Gamepad** | A/B/X/Y, separate D-pad direction buttons, integrated D-pad, left/right sticks, LT/RT triggers, LB/RB, Select/Home/Menu, Share/touchpad click, L3/R3, mic mute and the gamepad touchpad. |
| **Keyboard** | A complete on-screen key set for the built-in 75% keyboard: letters, digits, modifiers, F1–F12, navigation keys and arrow keys. Key labels show the shifted character while Shift is held. |
| **Mouse** | Mouse touchpad and left/right/middle/back/forward mouse buttons. |
| **Custom** | Circular and rectangular custom buttons, a 4-way or 8-way custom keypad, and circular or rectangular macro buttons. |

#### Per-control settings

Position and size, 90° rotation, idle/active opacity (0–100%), overlap trigger and "used to activate gyro" are available on most controls; button-like controls also support swipe trigger and auto-hold. Each control type adds its own options:

| Control | Notable options |
|---------|-----------------|
| **Left / right stick** | Rectangular follow area: tap anywhere in the configured rectangle to snap the stick center to the finger; adjustable area size, opacity and overlap trigger. Stick sensitivity 10–300%. Dead zone and anti-dead zone. Touchpad mode maps finger velocity instead of position (flick to move, stop to recenter). Fast-response prediction uses touch history to reduce latency. Double-tap for L3/R3. |
| **Linear trigger** | Emulate a pressure-sensitive linear trigger by sliding instead of tapping; choose slide direction (up/down/left/right), travel distance (1–40) and fast-response prediction. Swipe trigger is available as an alternative trigger style. |
| **Gamepad touchpad** | Extended touch area: touches anywhere inside a configurable rectangle are mapped proportionally to touchpad coordinates while the visible touchpad keeps its size; area size and opacity are adjustable. Double-tap for touchpad click. |
| **Mouse touchpad** | Seven independently remappable gestures: single tap, two-finger tap, three-finger tap, double-tap then drag, one-finger swipe, two-finger swipe and three-finger swipe. Actions include none, move cursor, left/right/middle click or drag, and scroll as appropriate for each gesture. Mouse sensitivity 0.1–3.0×, swipe threshold 0–20, scroll sensitivity 0.01–1.00, pointer acceleration 0–0.5, and vertical/horizontal scroll inversion. Precision touchpad mode reports raw multi-finger contacts to the host's Windows Precision Touchpad device and disables the local gesture mapping. |
| **Integrated D-pad** | Center size 0–70% (0 hides the center) and follow area with adjustable size, opacity and overlap trigger. |
| **Custom keypad** | 4-way or 8-way modes with diagonals; center shape square or circle; center size 0–70%; follow area with adjustable size, opacity and overlap trigger. An independent display text, output chord and combo timing can be set for every region, plus a double-tap center output. |
| **Custom button** | Custom display text; map any combination of gamepad, mouse and keyboard outputs; chord timing (simultaneous, frame-by-frame, or custom 1–100 ms). Press-to-block: while held, selected outputs are locked and any already-held ones are released first; optionally restore still-held keys on release. Also supports auto-hold, swipe trigger, overlap trigger and gyro activation. |
| **Macro button** | Bind any macro from the global library; choose click-once or hold-to-play, looping while held, and exclusive playback. Supports press-to-block as well, and reuses the geometry and display options of custom buttons. |

Sensitivity curves do not have an editor in the web client. Curves imported from Android presets are preserved: on-screen and physical-stick curves are still applied, while the gyro stick curve is stored without being applied. See [Differences from the Android Client](#differences-from-the-android-client).

#### Layout-wide settings

The full-screen Global Settings page inside layout editing controls the whole preset; every value is saved with the preset. Three categories are available: Grid, Gyro and Physical Controller.

| Setting | Description |
|---------|-------------|
| **Grid** | Toggle grid snapping and adjust density from 30 to 240 columns with a live preview. |
| **Gyro mapping** | Motion orientation (landscape, portrait, inverted portrait or unspecified); activation mode (always on, or only while a control marked "used to activate gyro" is held); behavior (gamepad gyro, gyro-to-mouse, gyro-to-left/right-stick view, accelerometer steering left/right); coordinate system (yaw, roll, yaw+roll, world) for gyro-to-mouse/stick modes; base direction (vertical/flat) for steering; sensitivity; gyro dead zone and anti-dead zone. The shared sensitivity-curve editor is not included in this version. |
| **Physical controller remapping** | Grouped buttons and four back paddles can be remapped to gamepad, mouse or keyboard outputs, with combo timing and a gyro-activation flag. Left/right sticks can stay native or map to 4-way buttons, 8-way buttons, the left/right stick axis or mouse, each with dead zone, anti-dead zone, per-direction output chords/timing and mouse sensitivity 10–300% (stick curve editing is not included). The physical touchpad can pass through natively or act as a mouse with single-tap, two-finger tap, double-tap-drag and one/two-finger swipe gestures, sensitivity and scroll inversion. |

Volume-key mapping is not available in the web client.

### Macros: Record, Inspect, Trim, Replay

Macros are a first-class, global resource in GKME-Web. Record real output in the game view, inspect it as a timeline, trim it precisely, and bind it to reusable on-screen buttons.

| Capability | Description |
|------------|-------------|
| **Recording** | Open Settings → Macros → Record, return to the game view, and tap the draggable record button (the Settings button changes into it) to start and stop. Name, re-record or discard when finished. Sampling runs every 12 ms for buttons, sticks, triggers, keyboard and touchpad, and mouse motion/wheel reports are merged at 8 ms. |
| **What is recorded** | The final mapped output: gamepad buttons, stick positions, trigger values, keyboard scan codes, mouse buttons/motion/wheel, normal and precision touchpad contacts, and physical-controller output. Gyro input is not recorded. |
| **Preview** | Analog channels (left/right stick axes, LT/RT) are drawn as curves; each digital channel gets its own row with bright press and dim release lines. Single-finger drag pans the timeline, pinch zooms from 1× to 8×, Ctrl/Cmd + wheel also zooms, double-tap resets, and the content reveals from left to right on entry. Channel and frame/occurrence summaries appear below. |
| **Trim** | Drag handles on the preview, pan and zoom for alignment, and see live start, end and duration. The minimum length is 80 ms; reset restores the whole macro. Inputs already active before the cut are reconstructed at 0 ms so the trimmed macro starts from the correct state. |
| **Library and sharing** | The macro library is shared by all layouts. Rename or delete macros, import/export single macros as JSON, and re-import safely (new IDs, automatic `(2)`, `(3)` suffixes for duplicate names). |
| **Layout export** | Exporting a layout embeds the macros used by its macro buttons. Importing asks whether to import those macros too, remaps IDs to the new macros, and resolves name clashes automatically. |

Macro buttons can play a macro in several ways:

| Mode | Behavior |
|------|----------|
| **Click once** | Tap the button once to play the whole macro. |
| **Hold to play** | Hold to play; releasing immediately stops the macro. |
| **Hold + loop** | Hold to loop the macro for as long as the button is held; releasing stops it. |
| **Exclusive mode** | While playing, all other input is blocked (touch, physical controller, mousepad and gyro output), output already held is cleared, and all macro output is released when playback ends. |
| **Blended (default)** | Macro output is merged with live input: buttons are unioned, sticks add and clamp, triggers take the maximum, keyboard state is kept separately, mouse buttons are unioned and mouse motion accumulates. |

Only one macro plays at a time; starting another stops and releases the previous one.

### Device Emulation & Input

| Feature | Description |
|---------|-------------|
| **On-screen gamepad** | Full emulation: A/B/X/Y, sticks, D-pad, analog triggers, shoulder buttons, touchpad click, mic mute and more, with Xbox / PlayStation / Switch glyph styles. |
| **On-screen keyboard & mouse** | Complete on-screen keyboard mapping including the 75% keyboard preset and Shift-shifted labels; auto-hold modifiers work as sticky keys. Includes a mouse touchpad, mouse buttons and custom keypads with 4-way / 8-way modes. |
| **Physical controller forwarding** | Reads a standard-mapped controller through the browser Gamepad API and forwards its buttons, sticks and triggers. Each layout can remap buttons, shape sticks, map 4/8-way buttons, route sticks to either axis or the mouse, and turn a physical touchpad into mouse gestures under Global Settings → Physical Controller. |
| **Motion control** | Reads the phone's gyroscope and accelerometer via DeviceMotion with the same six behaviors as the Android client: gamepad gyro, gyro-to-mouse, left/right stick view and accelerometer steering for the left/right stick. Configure orientation, activation (always on or hold a marked button), base direction, coordinate system, sensitivity and dead zone / anti-dead zone. Motion requires a secure context (HTTPS or localhost); on iOS 13+ a user gesture is also required. |
| **Battery reporting** | Reads battery level and charging state via the Battery API (when available) and reports them to the host so software such as Steam can display them. |

### Haptics & Settings

| Feature | Description |
|---------|-------------|
| **Button vibration** | Press and release feedback can each be set to none or a custom duration (5–60 ms). Actual feel depends on browser and device Vibration API support. |
| **Game rumble** | Route game rumble to the phone motor ([Vibration API](https://developer.mozilla.org/docs/Web/API/Vibration_API)) or a connected physical controller's motors (Gamepad API `dual-rumble`), with optional left/right swap. |
| **Connection & session** | Connection status, polling rate from 30 to 1000 Hz, automatic reconnect with exponential backoff (5 s cap), persisted device ID and name, and a fullscreen shortcut. |
| **Settings button wheel** | Swipe the Settings button outward to open a 4-way or 8-way wheel. Map directions to previous/next layout, layout picker, Settings, Macros, start/stop service (opens the connection page on the web), or edit the current layout; a normal tap still opens Settings. |
| **Display & language** | Xbox / PlayStation / Nintendo Switch button styles; keep the screen awake via the Screen Wake Lock API; an approximate sleep/screen-off overlay; follow-system or English, Simplified Chinese, Traditional Chinese (Taiwan / Hong Kong), Russian and French; one-tap reset of all settings or the current preset. |
| **About page** | App information, connection methods, open-source projects, the full GPLv3 text, and author / sponsor links. |

### PWA

| Feature | Description |
|---------|-------------|
| **Add to home screen** | Ships a `manifest.webmanifest` with `display: standalone` |
| **Locked landscape** | The manifest declares `orientation: landscape`; on iOS the page is rotated with CSS and a full-screen hint is shown |
| **App icons** | 192 / 512 icons plus an Apple Touch Icon |

---

## Quick Start

### 1. Start a GKME host

The browser controller connects to a GKME host on the same LAN. Either host works:

- **Desktop app (Windows or Linux)**: run GKME and start its service. The main window shows a **Web gamepad** card with a selectable network interface, an address such as `http://192.168.x.x:37285/` and a QR code.
- **Android controlled device**: in GKME choose WiFi → **As controlled device** → **Start service**, open the controlled-device page, and find the **Web gamepad** card with its address and QR code.

### 2. Open in the browser

1. Put the browser device and the host on the same LAN;
2. Open the address shown on the Web gamepad card in a modern browser, or scan its QR code;
3. Tap **Connect / Enter fullscreen** and start playing. Landscape is recommended for the full layout.

The first connection needs a manual tap; the page shows connection status and byte counters.

### 3. Enable HTTPS for motion

Motion (gyroscope / accelerometer) only works in a **secure context**, so the default `http://192.168.x.x:37285/` does not expose sensors. On the host's Web gamepad card, enable **HTTPS** (the desktop app labels it "Enable HTTPS"; the Android card has an HTTPS switch). The host serves the same page and `/ws` over TLS with a built-in self-signed certificate, no domain required:

- Open the `https://` address from the card;
- On the first visit tap **Advanced → Proceed to 192.168.x.x (unsafe)** (iOS: "Show Details → visit this website" / Chinese UI: "高级 → 继续访问 192.168.x.x（不安全）");
- HTTP remains available when the switch is off, but the browser will not expose motion sensors.

---

## How It Works

From the host's point of view the browser is just another GKME "controller device":

1. The host (the desktop app or the Android controlled device) serves this project's static files and provides a same-origin WebSocket bridge on port `37285`;
2. The browser loads the page and opens a WebSocket to same-origin `/ws?id=…&name=…`;
3. It sends `Hello` during the handshake and then streams `GamepadInput` upstream;
4. Each binary frame is `[1-byte type][protobuf payload]`, using the same type constants as the Android UDP transport;
5. The host sends downlink messages such as `Vibration`, `LedState`, `TestTone`, `TriggerEffects`, `HdRumble` and `AudioFrame` back to the browser; haptics supported by the browser and Gamepad API are applied.

The protobuf definitions come from the desktop repository's `proto/gamepad_state.proto` and are manually encoded/decoded in the browser by `js/proto.js`. Only the framing differs from the Android client's UDP / USB / Bluetooth transports.

---

## Deployment & Integration

This project is a **pure static, zero-build, zero-dependency** front end: just host `index.html`, `css/`, `js/`, `assets/` and `manifest.webmanifest`. It relies on the same-origin WebSocket bridge provided by the host, so the normal way to use it is together with [GKME-Windows](../GKME-Windows) or the Android app's Controlled Device mode.

- **Submodule integration**: both [GKME](../GKME) (Android) and [GKME-Windows](../GKME-Windows) pull this project in as a Git submodule, checked out at `android/src/main/assets/web` and `GKME-Web/` respectively. Clone those repositories with `--recursive`, or run `git submodule update --init`;
- **Desktop bundling**: `GKME.csproj` packs the submodule contents into the published `web\` directory, served by the embedded `WebServer`;
- **Android bundling**: the Android app packages this project from `android/src/main/assets/web` and serves it from its built-in Web gamepad server when running in Controlled Device mode;
- **Development**: `WebServer` also walks up from the desktop development output directory to find the `GKME-Web` submodule at the repository root;
- **Local preview**: any static server can display the UI, but connecting requires a GKME host service.

---

## Requirements

| Item | Requirement |
|------|-------------|
| Browser | A modern mobile browser with WebSocket and ES Modules support (Chrome / Edge / Safari, etc.) |
| Host | GKME desktop app (Windows / Linux) or Android GKME in Controlled Device mode, on the same LAN |
| Screen orientation | Landscape recommended; fullscreen on iOS requires "Add to Home Screen" |
| Vibration | Phone motor requires Vibration API support (mostly mobile); controller motors require the Gamepad API to expose `vibrationActuator` |
| Physical controller | Gamepad API with standard mapping; available buttons, sticks and vibration depend on the browser and operating system |
| Motion | Requires DeviceMotion API support and a secure context (HTTPS or localhost); on iOS 13+ a user gesture is also required. Enable HTTPS on the Web gamepad card (self-signed; accept the warning on first visit) |
| Battery reporting | Battery API support (optional; battery/charging state is omitted when unavailable) |
| Keep awake | Requires Screen Wake Lock API support |
| Multi-touch (iOS) | iOS accessibility "Zoom" must be disabled (see below) |

> **iOS accessibility "Zoom" steals multi-touch**
>
> That feature recognizes multi-finger gestures at the system level, bypassing the page's touch pipeline, so `touch-action` and `preventDefault()` cannot intercept it. When it is enabled, any change in the number of touch points (for example holding one finger and then pressing two more) makes iOS dispatch `pointercancel` to the **already pressed** fingers — the original touch points disappear and buttons are released or the mouse pad loses a contact; the newly pressed fingers are unaffected.
>
> Disable it in "Settings → Accessibility → Zoom" (or turn off the gesture sub-items) before using the web gamepad.

---

## Differences from the Android Client

| Area | Web client behavior |
|------|---------------------|
| **Role** | The browser is a controller only. Virtual gamepad creation, Controlled Device hosting, local mode, DSU, Bluetooth HID and the host apps' audio / haptics paths are provided by the Android or desktop apps, not by this front end. |
| **Appearance** | No background / color / image appearance editor; the visual theme is fixed and only the Xbox / PlayStation / Switch button style is selectable. |
| **Sensitivity curves** | No curve editor in the UI. Curves imported from Android presets are preserved: on-screen and physical-stick curves are still applied, while the gyro stick curve is stored but not applied. |
| **Volume keys** | Volume-key mapping is not available in the web client. |
| **Haptics & audio** | Only browser Vibration API and Gamepad `dual-rumble` are available; RichTap / PWLE HD vibration, Switch HD rumble, voice-coil audio, adaptive triggers and microphone forwarding are not part of the web client. |
| **Motion** | Requires HTTPS or localhost (and a user gesture on iOS 13+); physical controllers expose motion only if the browser's Gamepad API does. |
| **Physical controllers** | Forwarding uses the browser Gamepad API only; USB driver stacks, motion/touchpad capabilities and vibration depend on what the browser exposes. |
| **Macros** | The macro system matches the Android client's record / preview / trim / replay workflow, but gyro input is not recorded and only one macro plays at a time. |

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
│   ├── protocol.js         # WebSocket transport, device identity and battery reporting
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
│   ├── i18n.js             # UI translations (system, zh, zh-TW, zh-HK, en, ru, fr)
│   ├── dialog.js           # Dialogs
│   ├── license.js          # Embedded full GPLv3 text (used by the About page)
│   ├── dom.js              # DOM helpers
│   ├── icons.js            # Icons
│   └── orientation.js      # Screen orientation and fullscreen
└── assets/                 # Icons, images and screenshots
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
