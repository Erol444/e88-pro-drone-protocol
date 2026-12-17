# Rebuilding from these notes

This is a documentation-only repository. Keep changes here in Markdown. Build an implementation in a separate workspace when requested. Start with [the measured limits](README.md) and read the [landing incident](docs/control.md#why-unconfirmed-exists) before designing the controls. The hardware label alone cannot identify a compatible drone.

## Build order

1. Model the [dashboard](docs/dashboard.md) with fake time, synthetic images and a recording transport that cannot send traffic. Keep device connection, live permission, requested flight and recovery as distinct state.
2. Implement [transport](docs/transport.md) and [camera parsing](docs/video.md) against offline fixtures. Keep framing for USB, CTP, UDP images and control data separate.
3. Implement [local logging and replay](docs/dashboard.md#local-logging-and-replay), then add [source-aware telemetry](docs/telemetry.md). Preserve unknown and stale states.
4. Recreate the [RX5 encoder and recovery rules](docs/control.md) behind an explicit live-control boundary. Verify with offline tests. No hardware interaction, network joining or flight authorization follows from these notes.
5. Compare new measurements against the [experiment log](docs/experiments.md). Distinguish operator observations, packet captures and [app-only behavior](docs/sources.md).

## Offline acceptance checks

| Exercise | Required outcome |
|---|---|
| Correct SSID with cellular route, wrong firmware, canceled connection, old worker delivering a frame | No false live or enabled state. Fresh image from the current session required |
| Arbitrary USB and TCP chunk boundaries, multiple records, malformed length | Recover complete valid records. Reject invalid sizes without unbounded allocation |
| Two fragments in one datagram, incomplete frame, invalid offset, repeated frame ID | One valid image for the worked example. Never display an incomplete or mixed image |
| Camera switch, gallery, timer, stale preview, recorder failure, replay | No motion packets. No old image presented as live. Surface errors. Replay cannot write to the relay |
| SD offline, late descriptor, level 4, missing telemetry | Keep the local PNG, refuse untrusted file paths, no fake battery percentage or height |
| Every gain, travel, trim limit, diagonal and opposing keys | Match the tables. Arrow keys leave throttle centered. Recompute checksum after clamping |
| Keyboard and pad pressed through takeoff, released early or focus lost | Pulse stays centered. Only still-held inputs survive. No stale replay on refocus |
| Esc 500 ms and 1,100 ms after Land, including on another tab | Both request stop. No automatic disable after the pulse. Steering remains blocked in recovery |
| Repeat L and Esc, held confirmation released early, disconnect and reconnect | No downgrade from stop. Require continuous physical confirmation. Never resume previous commands |
| Missed heartbeat, expired relay, failed write, stale image and USB loss | Honor separate watchdogs. No duplicate cleanup landing. Explicit link loss. Never infer stopped motors |
| Low texture, long gap, synthetic translation, motion during steering | Reject weak or unsettled samples, preserve sign, never feed visual estimates into automatic trim |

In future documentation, preserve original units and byte order. Label new profiles independently. Keep credentials, paired names, serials, local paths, unapproved photos, recordings, executables, decompiled app files and source code out of this repository.
