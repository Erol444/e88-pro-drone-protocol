# Recreating the flight deck

[Overview](../README.md) · [Controls](control.md) · [Video](video.md)

## Window and data flow

Start at 1120 × 740 logical pixels. The header and six equal readouts span the window. Below them, the left panel expands for video. The right panel stays 362 px wide. The panels are separated by 16 px. Use 15 px outer padding and 11 px vertical spacing. Keep long device detail in a scrollable area.

| Region | Content in display order |
|---|---|
| Header | E88 Pro / Flight deck, automatic log frame count, Replay, Logs, USB connection status, HFUFO, Connect drone |
| Readouts | Drone battery, Wi-Fi, SD card, second camera, control, session |
| Left panel | Video state and measured dimensions/FPS, Front, Bottom, Rotate 90°, aspect-fit preview, contextual status message, Capture still P, Record V, 3 s timer, Gallery |
| Right panel | Flight, Camera, Device and Trim tabs. Persistent Take off and Land row, then a separate red Motor stop button across the bottom |

The reference uses a near-black background `#10161c`, slate panels `#172128`, borders `#2c3941`, mint primary actions `#83ebce` and white text `#eaf2f5`. Selected buttons use `#254d48` with a mint outline. Warning text is amber. The cutoff button uses `#56282e` and pink text. Use 14 px Helvetica Neue or equivalent, 12 px monospaced readout titles, 14 px panel radii and 8 px button radii. Always include a readable state label with color.

The UI thread owns keys, held buttons, timers, status, current view and flight state. A worker owns setup, the camera loop and teardown. Send updates back with a session generation and monotonic timestamp. A stale worker must never overwrite the current view or complete a canceled photo. Keep disk writes, stitching, gesture inference and downloads off the control timer. Bound queues and surface errors.

## Screen states

| State | What the user should see and be able to do |
|---|---|
| Offline | Blank or clearly illustrative preview, unknown readouts, controls locked. Connect starts Bottom on first launch. Front and Bottom can select a camera while locked. |
| Connecting | Progress indicator with checking phone, finding network, joining, verifying route, reading profile and waiting for image. Cancel works throughout. No live indicator from mere SSID association. |
| Switching | Wait for old session teardown. Clear image history and session timer. Finish recording and reject late callbacks. |
| Live preview | Show camera name, USB plus paired SSID, measured size, rolling FPS and elapsed time since first image. The default control state is Locked. |
| Stale | After 1.4 s without a fresh frame, label the last image stale, show Signal lost and disable capture. A recovered frame can restore preview. |
| Recording | Label preview REC, show Stop recording, lock rotation and keep raw logging separate. |
| Control enabled | Display Live RX5 and a real-control warning. Block camera changes, mirror launch, disconnect, replay/log shortcuts and edits to trim, headless, travel and gain. |
| Recovery | Show Requesting land or Requesting stop, then Unconfirmed. Keep retry actions and the physical stop confirmation visible. |
| Link lost | Explicitly say the dashboard can no longer send a stop. Keep motor state unknown. No silent reset to an ordinary idle display. |

Drop display callbacks older than 500 ms while retaining valid logged source frames. Estimate displayed FPS by counting history arrivals within one second. Save 40 entries. Show the last frame during interruptions with its status. An unknown profile may be inspected in an isolated read-only mode, never promoted to a known control profile by appearance.

## Flight tab

Place a wrapped warning above Hold 2 s to enable live controls. During an active hold, replace the button text with remaining time to one decimal place. Enabling is distinct from takeoff. Display two three-column pads. Place W above A/S/D, then Up above Left/Down/Right. Each key shows its letter or arrow above the action name. Pad keys are 42 px high with 5 px gaps.

Below the pads, put HFUFO gain and Stick travel side by side. Show calculated Back, Forward and Throttle offsets immediately below. The preview updates on trim, travel or gain change. Defaults are Medium and ±20. Medium ±35 shows Back −25, Forward +24, Throttle ±14.

Buttons should not steal keyboard focus. Apply the same press, release and emergency handling to keyboard and pointer controls. Clear held inputs on navigation. See the [exact state machine](control.md#state-transitions), including guards that also run on the phone. A simulation must have an unmistakable label and no path to a real transport.

## Camera tab and gallery

Apply rotation first. Then center crop for zoom, resize to the same dimensions, optionally mirror horizontally and apply the effect. Duplicate the final image side by side only for the VR preview. Keep the unfiltered log and onboard original independent of every edit.

| Feature | Reference behavior |
|---|---|
| Rotation | 90° clockwise per press, independent quarter-turn counters per lens, both initially one |
| Zoom | Original, 1.5×, 2×, 3×. Digital crop only |
| Effect | Natural, Grayscale, Local contrast, Edges, Warm |
| Local contrast | CLAHE on LAB luminance, clip limit 2 and 6 × 6 tiles |
| Edges / Warm | Canny thresholds 60 and 130. Warm multiplies BGR by 0.87, 1, 1.1 and saturates |
| Still / timer | P saves sharpest recent local PNG and requests an original. Delay 3 s for timer. Ignore a timer from another session |
| Burst | Five local-only captures of the latest frame, spaced 300 ms apart |
| V-sign shutter | Optional local one-hand detector on the oriented image. Index and middle up, ring and little fingers down. One inference at a time, check after 1.5 s, add 2 s cooldown after detection. Disable gracefully if unavailable |
| Panorama | Add oriented unedited frames, 2–16 with overlap. Clear resets. Stitch in a worker only with controls locked. Report alignment failure and keep originals |
| Record | V starts or ends a silent MPEG-4 Part 2 MP4 at nominal 10 fps. Write the latest edited frame on the 50 ms UI tick when at least 95 ms since the previous write and age under 1.5 s. Do not fill a long gap with a burst |
| Gallery | Open the local Photos folder. Name files by lens, date, time and subsecond suffix. Keep device JPG, preview PNG, panorama PNG and MP4 distinct |

The camera-only utility also used C to switch, R to rotate, S to save and Q to quit. **Do not reuse S for save in the flight window.** S is descent there.

## Device and Trim tabs

Device has a read-only, scroll-preserving details pane with firmware, raw camera parameters, decoded telemetry, last update time and support fields. Show advertised stream parameters separately from actual decoded dimensions. Below it place the [light diagnostic](telemetry.md#light-comparison) and Hold to calibrate. Calibration requires enabled controls, no pending action and no requested flight. Confirm the aircraft is stationary and level before using it. Do not recalibrate in flight.

Trim has three labeled integer fields ordered Roll, Pitch and Yaw. Range −6 to +6, no keyboard focus for the spin controls. Then Center all axes, a checkable Headless mode and a note explaining when offsets apply. Lock all settings while live. The fields are session UI values. The tested app has no persistent factory trim or automatic correction.

## Local logging and replay

The dashboard saved each session locally. It appended original JPEGs to `camera.mjpg` and indexed each frame by byte offset, length and ID in `events.jsonl`. Frames, inputs, send receipts and telemetry shared one clock in milliseconds since session start on the Mac. A separate `timeline.csv` summarized events.

Replay opens the operator’s own files offline. At each slider position, show the latest image, inputs and send receipt at or before that time, including their ages. Support frame stepping, 0.25× to 4× playback and a jump to one second before takeoff. Replay must never send commands.

## Switching to the vendor app

HFUFO releases the desktop camera worker before opening the installed Android app `com.xaufohf.rxdrone` in a USB screen mirror. Reuse the existing mirror window if present. Report missing app or USB access instead of silently falling back to screen capture. The app’s rendered screen does not establish camera resolution. The desktop does not log independent HFUFO sessions. Phone-only tracking and drawn flight paths were outside the desktop implementation.
