# Telemetry, battery and lights

[Overview](../README.md) · [Transport](transport.md) · [Control flags](control.md#rx5-wire-format)

## Data contract

Each display field needs a source and freshness time. Camera status, local send receipts and actual flight telemetry have different meanings. In 23 dashboard sessions there were **zero logged radio receive, flight or angle events**. The following optional decoders describe app behavior and were not validated against live returns on this board.

| Readout | Source | Observed behavior and expiry |
|---|---|---|
| Drone battery | Valid flight packet | Unknown until a valid nonzero voltage arrives. Show one decimal volt and separate LOW warning. Expire after 5 s. No percentage calibration |
| Wi-Fi | Phone RSSI for the paired network | dBm, sampled about every 5 s. Expire after 12 s. Does not measure the handheld controller link |
| SD card | `SD_STATUS.online` | 1 = Online. All 406 recorded replies were 0. Unknown before first reply |
| Second camera | `PULL_VIDEO_STATUS.status` | 1 = Present. Does not imply simultaneous streaming |
| Control | Local state machine | Locked, Live RX5, timed action, Unconfirmed or Link lost. No motor feedback |
| Session | Mac monotonic time | Minutes and seconds since first good frame. No flight-duration claim |
| Camera level | `BAT_STATUS.level` | 406 of 406 replies were 4. Show raw in Device only. If camera status expires after 12 s and no flight telemetry exists, show unavailable |
| Wind and video | `WIND_VELOCITY.wind_velocity` and `VIDEO_CTRL.status` | Both returned 0 in each of 15 logged replies. Wind is a raw field. Onboard recording status is separate from the Mac writer |
| Other | `PHOTO_RESO.res`, `PHOTO_QUALITY.qua`, `TF_CAP`, `FLIGHT_FLIP` | Preserve raw values if present. The first two reported 0. FLIGHT_FLIP is an image-orientation feature in the app, separate from an acrobatic roll |

### Why 4 is not a battery percentage

The related [Jieli AC79 camera SDK](https://github.com/tuya/TuyaOpen-JieLi/blob/308788adad7b9f40ea7d720f367fa44b386902ea/chip/wl82/AC79_AIoT_SDK/apps/wifi_camera/wifi/ctp_cmd.c#L388-L398) and [another source copy](https://github.com/jeffreywugz/fw-AC79_AIoT_SDK/blob/2f7775a826f32da017736a029a5dfc5bcc9b132a/apps/wifi_camera/wifi/ctp_cmd.c#L387-L397) return constant 4 as a charging placeholder when battery data is unavailable. The exact firmware source was unavailable, so this is a likely explanation. It establishes neither charging nor remaining capacity.

HFUFO stores that integer. The APK review found no DEX caller reading the getter. A separate flight battery/height panel starts hidden. Its icon thresholds 25, 50 and 75 refer to another field. Do not derive four bars or a percentage. Missing warnings give no assurance of remaining charge.

## Inbound UDP 3456

Remove the radio pipe’s one-byte length first. Offsets below are zero-based in the drone’s packet.

| Envelope | Decode |
|---|---|
| 7 bytes, `66 07 … 99` | Byte 3 unsigned divided by 10 gives volts. Byte 4 bits `08`, `02`, `04` hex mean low battery, shutter and recording event. Height unavailable |
| 15 bytes, `66 0F … 99` | Same fields. XOR bytes 2 through 12 and compare to byte 13. Unsigned big-endian bytes 11–12 divided by 100 give metres |
| Prefix `AA AA F2`, length at least 16 | Signed big-endian pairs at offsets 10, 12, 14 divided by 100 for pitch, roll and yaw |
| GPS-family `46 48` with byte 3 = `65` hex | Separate APK path, byte 29 raw battery and byte 19 masks `40` and `80` hex for low voltage. Scale unknown. No GPS evidence for this unit |

Check length and trailer before decoding. A short packet cannot imply zero altitude. Store timestamps and invalidate stale angles independently in a rebuild. The reference dashboard triggered local photo and recording actions only on rising edges of their bits. Debounce duplicate events. Unknown packets are diagnostic data only.

## Light comparison

The app shows a light switch when `light_mode` equals 1. This profile omitted the field. The RX encoder sets or clears mask `0x40` in a shared flight frame. A different HY encoder uses `0x20` for a timed pulse. No separate LED-only command or return signal was established. Do not label a request as a confirmed LED state.

The historical Device dialog was a **propellers-removed bench diagnostic**. Even a centered frame may affect the motors. Keep the diagnostic separate from camera startup. Disable it unless the aircraft is stationary with propellers removed, the paired profile matches, a frame is fresh, the relay is connected with flight controls disabled and no hold or action is active. Require explicit confirmation. Opening or closing the dialog sends nothing.

- Single On and Off each requested one centered frame through local operation 13.
- Hold to compare required continuous focus and press. It ran Off, On, Off in three two-second phases at 50 ms spacing. Stop at 6 s or 120 requests, on release, loss of focus, invalid connection, cleared confirmation or write failure. Wait for the prior receipt. Abort after a 200 ms delay and never send a catch-up burst.
- In the full comparison 40 + 40 + 40 requests matched receipts, with 50 ms median spacing and a 45–54 ms range. An earlier release stopped after 105 sends.
- Both front and internal lights normally blinked around 2 Hz. Either single setting briefly slowed them to about 1 Hz before they returned to about 2 Hz. Holding the comparison did not produce distinct states. A link indicator is plausible. The cause remains unknown.

The same bit can have unrelated functions on other aircraft. Avoid random flag tests. The negative result is enough to leave a normal light toggle hidden here.
