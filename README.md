# E88 Pro Drone • HFUFO camera and RX5 flight deck

**Both cameras delivered 320 × 240 JPEG video.** The firmware advertised 25 fps. We measured **8.97 fps** across [13 runs](docs/experiments.md#per-run-measurements), timed from the first takeoff command to the first land or stop command.

I tested the E88 Pro pictured below with a custom Mac dashboard. An Android phone joined the aircraft’s Wi-Fi and bridged packets over USB. The Mac kept its usual internet connection. No second Wi-Fi adapter was required. The notes cover both the visual interface and the data needed to recreate it independently.

| Front camera | Bottom camera, controller and box |
|:---:|:---:|
| <img src="images/front.svg" width="324" alt="The unfolded E88 Pro held facing forward, with the camera below its nose"> | <img src="images/box.svg" width="324" alt="The underside of the same drone beside its E88 Pro box and two-stick controller"> |

## Front camera samples

The box says “HD.” **Both cameras were pretty bad.** The front camera blurred the wood grain and lost detail in the shadows. Sometimes colored bands took over part or all of the frame.

| Wood floor | Cupboard and lamp | Video noise |
|:---:|:---:|:---:|
| <img src="images/front-wood-floor.jpg" width="207" alt="Blurry wood grain viewed from floor level"> | <img src="images/front-cupboard.jpg" width="207" alt="Dark cupboard and a lamp against a warm wall"> | <img src="images/front-noise.jpg" width="207" alt="Multicolored horizontal bands obscuring the entire frame"> |
| <img src="images/front-wood-floor-2.jpg" width="207" alt="Wider view across the wooden floor from the front camera"> | <img src="images/front-cupboard-2.jpg" width="207" alt="Close view of the exposed bulb above the cupboard"> | <img src="images/front-noise-2.jpg" width="207" alt="Colored bands covering the right side of a wood floor image"> |

All six JPEGs came from the front camera stream. I rotated them upright without recompressing them. Click any frame to see it at 320 × 240.

## What actually worked

| Question | Result on the tested unit |
|---|---|
| Hardware fingerprint | `AC79X_wifi_car_camera`, firmware `B8.2227.H0T13.LY1.2WIFI`, `products_version` 5, HFUFO 1.5.8 |
| Front / Bottom | UDP 2224 / 2225. Both delivered 240 × 320 portrait images, rotated 90° clockwise for display. Bottom was the final default. |
| Image quality | All 7,178 source JPEGs used 4:2:0 chroma subsampling. 7,114 of 7,178 matched standard JPEG quality 50 tables. The 64 coarser frames were within the first eight of their sessions. |
| Frame rate | 711 images over 79.28 s across the 13 intervals. Individual windows averaged 6.64–9.49 fps. Camera-only sessions sometimes showed 2–3 fps. Gaps reached 451 ms in one flight window. |
| Recording | The automatic log retains original JPEG bytes and arrival times. Optional silent MP4 uses a 10 fps output timeline and can repeat images. |
| HD / H.264 | Both handshake versions worked. Even when asked for H.264 or 1280 × 720, the device returned small JPEGs. [12 trial results](docs/experiments.md#stream-comparison) |
| Both cameras together | Opening both stopped video in either order. Closing both and reopening one restored it. |
| Still photographs | Lossless local PNG of an already compressed source. Both onboard shutter tests returned SD offline. An SD-equipped original remains untested. |
| Controls | 3,971 Android send receipts matched 3,657 regular requests and 314 light-test requests in order. Operator observed liftoff. **No aircraft acknowledgements or verified position hold.** |
| Battery and lights | Camera level 4 stayed constant. No useful pack percentage. Light requests changed blink cadence temporarily, with no distinct on/off state. |

**Read the [landing incident and recovery rules](docs/control.md#why-unconfirmed-exists) before implementing controls.** The aircraft drifted even with centered sticks. An earlier build could discard Esc after Land. The fix preserves a stop-request path while connected. Neither a send receipt nor a dark camera image means the motors stopped. Treat this as experimental hardware. Build and test with a fake transport first.

## Rebuild guide

| Document | What it specifies |
|---|---|
| [Transport and pairing](docs/transport.md) | Device identification, phone routing, session lifecycle, CTP framing, USB relay and receipts |
| [Video and stills](docs/video.md) | Camera startup, JPEG reassembly, switching, capture flow and compression |
| [Flight controls](docs/control.md) | RX5 byte layout, values, timing, gain, trim, focus, recovery and watchdog |
| [Flight deck UI](docs/dashboard.md) | Screen layout, states, shortcuts, tab contents, local imaging features |
| [Telemetry and lights](docs/telemetry.md) | What to display, what to distrust, receive formats and LED behavior |
| [Measurements and incidents](docs/experiments.md) | Trials, logs, disagreements between advertised and observed performance |
| [Sources and limits](docs/sources.md) | APK version, class references, related projects, open questions |
| [Agent checklist](AGENTS.md) | Build order and offline acceptance tests |

The findings apply to **one hardware and firmware combination** observed on 16 December 2026. E88 Pro is a retail label shared by different electronics. All addresses below are local to the aircraft network. Unique network names, phone IDs, APKs, private images and raw logs are omitted. No implementation or executables are included.
