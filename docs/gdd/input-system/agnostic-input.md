# Input Strategy

AeroBeat has two ways to play: a **webcam** in front of the athlete, or a **VR headset** in the browser (WebXR). Both feed the same judge, scoring and charts. Only the input path differs. The technical detail is in [VR and webcam input](../../architecture/vr-and-webcam-input.md).

## Where each input stands (2026-12-01)

| Input | Gameplay | Menu |
| :--- | :--- | :--- |
| **Webcam** (MediaPipe pose tracking, on the device) | **Live** in game 0.0.158, on phones, tablets and computers | Wrist pointing: on the `menu-integration` branch only, not live |
| **VR** (Quest controllers or tracked hands) | On `main` of `aerobeat-web-assembly`, **not released** | VR menu: on the `menu-integration` branch only, not live |
| **Mouse and touch** | Not a gameplay input. Used for Test mode and setup | Live in the current flat menu; also on the `menu-integration` branch |

- **Live** means in the public game at <https://www.aerobeat-workouts.com> (version 0.0.158).
- **On `main`, not released** means merged code that runs on review pages but is not in a release yet. See [Release process](../../operations/release-process.md).
- **`menu-integration` branch** means the new 3D menu in front of the real game. It is published for review only, at <https://www.aerobeat-workouts.com/review/integration/>.

## Gameplay input

- **Webcam** is the default and the only gameplay input in the live game. Camera video and pose data never leave the device.
- **VR** is an extra mode. It needs HTTPS and a browser with immersive VR (Quest Browser or desktop Chromium). Webcam play stays the default.
- Webcam and VR scores are kept apart.

## Menu input

The new 3D menu accepts mouse, touch, webcam wrists and VR controllers or hands. Each input has its own select gesture (for example, both wrists held on one target for 520 ms). This menu is not in the live game yet.

## Out of scope

Keyboards, gamepads and other controllers are not gameplay inputs. Quest controllers are the only controllers, and only in VR.

## Why the input layer stays separate

Gameplay code never sees MediaPipe or WebXR directly. Each input produces the same two hand poses for the judge. This keeps the judge identical for both inputs and lets a new input join without changing gameplay rules.
