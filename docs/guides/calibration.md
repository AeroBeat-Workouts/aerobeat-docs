# Calibration

Before each Play run, AeroBeat calibrates to the athlete's body. It takes a few seconds and needs no buttons.

## How it works

1. Press **Start**. The game asks for camera access.
2. Stand back so the camera sees your head, shoulders, arms and hands. For Boxing with knee strikes on, it must also see both knees.
3. Hold a **T-pose** (arms straight out to the sides) for two seconds. An on-screen checklist shows what the camera can see.
4. The game locks a 4×3 play grid to your body, sized from the T-pose it just measured.
5. A 3-2-1 countdown starts, then the song.

Calibration is kept only for the current session. Nothing is uploaded or saved to an account.

## Tips

- Light your face and hands from the front.
- Keep a plain background behind you if you can.
- Calibrate from the spot and posture you will play in.
- If tracking is lost for a moment during a song, the game freezes the grid and keeps going. If it is lost for longer, the game pauses and asks you to recalibrate.

## Changing camera

Switching camera, mirroring or the camera's aspect ratio throws away the calibration. The next run calibrates again.

## Not available yet

- Separate audio or video latency calibration.
- A seated mode with its own calibration.
- Calibration for non-camera input in the live game (0.0.158), which is camera only. VR play, built on `main` but not released, uses a one-second controller T-pose instead; see [VR and webcam input](../architecture/vr-and-webcam-input.md).

The calibration rules in detail live in the `aerobeat-web-input` README.
