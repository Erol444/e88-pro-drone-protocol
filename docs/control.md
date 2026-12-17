# Flight control and recovery

[Overview](../README.md) · [Local relay](transport.md#local-usb-formats) · [Incident evidence](experiments.md)

The working model has three independent states. There is a video connection, authorization to send control frames, and an **estimate** of flight state based on previous requests. None is proof of physical motor state. A camera-only session must remain possible without ever enabling flight control.

## RX5 wire format

One eight-byte UDP datagram to the paired aircraft on 3456. All fields are unsigned bytes. Values in the flag table are hexadecimal. The app selects the RX family for this version. Other drones sold as E88 may use different framing or assign other meanings to identical bits.

| Byte | Value |
|---:|---|
| 0 | Start marker `0x66` |
| 1 | Roll, positive right |
| 2 | Pitch, positive forward |
| 3 | Throttle, positive climb |
| 4 | Yaw, positive right |
| 5 | Action flags |
| 6 | XOR of bytes 1 through 5 inclusive |
| 7 | End marker `0x99` |

Centered channels are 128 decimal (`0x80`). A centered ordinary frame has checksum zero. Offsets in the UI and logs are relative to 128. Recompute the checksum on the final encoded values. These are offline decoder fixtures from the log.

| Capture | Bytes in wire order |
|---|---|
| Centered | `66 80 80 80 80 00 00 99` |
| Medium ±20, Back | `66 80 72 80 80 00 F2 99` |
| Medium ±20, Left + Back | `66 72 72 80 80 00 00 99` |
| Medium ±35, Right + Back | `66 98 67 80 80 00 FF 99` |

| Flag bit | HFUFO meaning | Dashboard behavior |
|---|---|---|
| `0x01` | One-key takeoff | Centered pulse |
| `0x02` | Land | Centered recovery request |
| `0x04` | Motor stop | Immediate cutoff request, can cause a fall |
| `0x08` | Flip | App finding only. Blocked in relay |
| `0x10` | Headless | Selected alone when `headness_Cmd_10` equals 1 |
| `0x20` | Legacy headless bit | Combined as `0x30` on the fallback path |
| `0x40` | Light request | Hidden as a live toggle on this profile |
| `0x80` | Horizontal calibration | Ground-only timed request |

The allowlist for regular operation 12 was `00, 01, 02, 04, 10, 30, 40, 50, 70, 80` in hex. Never enumerate unknown values against the drone. Of 256 possible flag bytes, 248 include a takeoff, land, cutoff, flip or calibration bit. HY uses a different encoder and a different light bit. Do not transplant a command table from a visually similar remote.

## Keys, gain and trim

| Operator input | Channel change |
|---|---|
| Left / Right arrows | Negative / positive roll |
| Down / Up arrows | Negative / positive pitch |
| S / W | Negative / positive throttle |
| A / D | Negative / positive yaw |
| Space | Release all directional inputs. Existing trim still applies in ordinary flight |
| L / Esc | Request land / immediate motor stop |

One key equals one fixed virtual stick deflection. Holding repeats that position without ramping it. Opposite directions cancel on the same axis. Diagonal inputs act on both axes without normalization. Keyboard and on-screen pads update the same held state. Ignore OS key repeats. Clear held state on tab changes, focus loss and action transitions. Keep end-of-takeoff behavior as described below.

Start with **Medium 70%, travel ±20, trim 0/0/0, headless off**. Travel options correspond to roughly 16% and 27% of a 128-count half-range. For roll, pitch and yaw, offset from center by that travel, scale the signed displacement by gain, add 128, truncate the unsigned result toward zero, then add integer trim. For a full-range joystick, return raw 0 and 255 unchanged at 100% even with trim. For raw 255 at lower gains use 127 plus 128 times gain before truncation and trim. Clip the app result to 0–255. The desktop never requests those endpoints. Throttle is fixed at ±14 on W/S, independent of gain and travel, with no trim field.

| Gain | Negative / positive at ±20 | Negative / positive at ±35 |
|---|---:|---:|
| Low 40% | −8 / +8 | −14 / +14 |
| Medium 70% | −14 / +14 | −25 / +24 |
| High 100% | −20 / +20 | −35 / +35 |

The asymmetry at Medium ±35 follows from truncating the absolute value. Clamp the final desktop channel to 92–164 inclusive, even after trim. Independently reject offsets beyond ±36 on the phone. The values are digital counts, with no known conversion to angle, velocity or reaction time.

Each trim field spans −6 to +6. Roll left is negative, pitch back is negative. Apply trim only in ordinary flight. At rest in that state, a candidate trim of −1/−1/0 produces roll 127, pitch 127, throttle 128, yaw 128. This one-step trial was staged offline to oppose reported forward/right drift. It has **no flight validation**. All recorded settings were zero. Center all axes resets all three offsets.

HFUFO’s default right stick controls roll/pitch and its left controls yaw/throttle. Its handedness setting swaps sticks. Touch X scales by 256 and inverted Y by 255, which can make a held midpoint truncate to 127. Release normally resets to 128 in hold mode. The app also has a different throttle initialization with hold disabled. Do not change this receiver’s neutral value on that basis.

Headless mode generally changes the directional reference from the aircraft’s current nose to a stored heading. No verified heading reference was returned here. It cannot be treated as position hold. Keep it off by default.

## State transitions

| State | Operator event | Result |
|---|---|---|
| Locked | Live image younger than 1.4 s, paired profile and completed 2 s Enable hold | Enable locally and begin centered transmissions. Separate from takeoff |
| Enabled, grounded by operator observation | Disable | End local control session |
| Enabled, no takeoff or action pending | Hold Calibrate 1.3 s while level and stationary | 1 s centered calibration request. Resume neutral. No acknowledgement |
| Enabled, fresh video | Hold Take off 1.3 s | Mark takeoff requested. Clear prior keys. Send one second of centered takeoff requests |
| Takeoff pulse | Press or release a key or pad | Track it. Only still-held inputs apply when the pulse ends. Ignore taps completed within the pulse |
| Flight requested | 50 ms tick | Encode held inputs and trim. Add selected supported mode bits only when the action flag is clear |
| Live | L, Land or automatic landing event | Clear holds and inputs. Start a 1 s centered land pulse. Do not downgrade an existing cutoff |
| Live or landing | Esc or Motor stop | Interrupt a land pulse immediately. Send a 1 s centered stop pulse. Ignore repeat during its own pulse |
| Land or stop pulse finished | Timer expires | **Unconfirmed**. Block steering and takeoff. Send only the local USB recovery heartbeat |
| Unconfirmed after land | L or Esc | Retry land or escalate to stop |
| Unconfirmed after stop | Esc | Retry stop. L is blocked |
| Unconfirmed | Operator sees grounded aircraft and stopped propellers and holds confirmation for 2 s | End local session, clear recovery. No implied sensor confirmation |
| Link lost | Worker exit or transport error | Clear held inputs, show explicit loss of control. Never replay a previous command on reconnect |

A precise 50 ms timer drives normal sends. Actions also transmit immediately, so a one-second pulse can produce 21–22 receipts. Holds are canceled on release, loss of window focus or image age over 1 s, except the motor-stopped confirmation can tolerate stale video. Confirmation still needs focus and continuous hold. A live action request is never scheduled by opening the camera.

## Why Unconfirmed exists

The earlier dashboard disabled controls one second after Land. Esc worked at +500 ms and was discarded at +1,100 ms in an offline reproduction. One recorded incident had 21 land sends, a local disable at +1.005 s and no stop sends. The operator reported an ineffective stop. That build did not log ignored keypresses, so the exact Esc timing is unknown.

The corrected dashboard ends only the pulse. It keeps the channel available for retries and requires physical observation before ending recovery. Capture L and Esc at window level before child widgets consume them, with no Ctrl, Alt or Meta, and ignore auto-repeat. Log accepted and ignored requests. Keep the action row visible on every tab. Refuse to close an active flight or recovery session, switch to Flight and request landing if no recovery is under way. Never let the UI represent a timer expiry as a successful landing.

## Failure handling

- On loss of focus release all inputs immediately. If it happens during takeoff, request landing immediately. After more than 1 s without focus or a frame age above 1.5 s, request land if flight was requested and recovery is not already running. Otherwise disable idle control when there is no action. Preserve ongoing recovery.
- The Android side checks roughly every 30 ms. When live, a gap above 400 ms expires the relay. Reject late commands. On expiry or end of input while locally marked live and in flight, the helper makes one best-effort sequence of 20 centered landing sends 50 ms apart. Do not repeat on cleanup. Stop requests clear its in-flight estimate. A land request keeps the estimate until disable or cutoff.
- A valid recovery heartbeat refreshes the local deadline only during recovery. The relay independently enforces centered recovery channels and allows only repeated landing before cutoff, or a stop. Reject steering, takeoff and invalid flags until disable. If USB, Wi-Fi or phone fails, the final request may never arrive.
- A failed control write means **Link lost**. Stop the session and disclose that the dashboard can no longer send Land or Motor stop. Avoid automatic retries after a new connection.

All interlocks above describe software behavior. The operator observed unexpected drift and inconsistent physical responses. No reliable onboard failsafe was established.
