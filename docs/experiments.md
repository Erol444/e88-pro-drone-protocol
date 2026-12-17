# Results and incident log

[Overview](../README.md) · [Decoding](video.md)

All observations are from one unit on 16 December 2026. The camera comparisons and automatic dashboard logs are separate datasets. Do not add their counts together when reproducing the README.

## Stream comparison

Each nonempty cell is a separate five-second test with a new connection and both video ports monitored. Numbers count complete decoded images. A dash means the combination was outside this series. The short startup windows were for checking format and dimensions.

| Requested mode | Handshake | Front frames | Bottom frames |
|---|---|---:|---:|
| JPEG 640×480 with preliminary video settings | 2 | 14 | 9 |
| JPEG 640×480 with preliminary video settings | 58 | 14 | 15 |
| JPEG 640×480 direct | 58 | — | 10 |
| JPEG 1280×720 direct | 58 | 7 | — |
| H.264 640×480 direct | 2 | 9 | 9 |
| H.264 640×480 direct | 58 | 10 | 8 |
| H.264 1280×720 direct | 58 | 11 | 10 |

All 242 fragments were type 2. They formed **126 JPEGs** at 240 × 320 before rotation. The 57 images from H.264 requests were also JPEG. No type 3 video appeared. Both quantization tables matched standard quality 50 in 96 images, including the final three from every trial. The counts above use the corrected multi-fragment parser verified against saved datagrams. An earlier parser counted one record per UDP packet and underreported frames.

### Two lenses

Both worked individually. With Front then Bottom and again with Bottom then Front, the aircraft acknowledged both opens but sent **zero** video packets to either port over 4.8 s in each order. Closing both and reopening Bottom recovered the feed. The SECOND variant by itself yielded five Bottom images in 2 s. Adding SECOND to Front produced no video for 2.4 s and a further 1.7 s after selection. FIX returned error 6. Use a single active lens. This test does not rule out other firmware.

### Still quality

The saved Bottom comparison contained 15 baseline JPEGs, 8 after requesting quality 2, 8 during the shutter test and 3 after restoring the original setting. Only the first two startup images differed from Q50. The reported setting stayed at 0. Neither lens supplied a downloadable original. See [shutter behavior](video.md#still-capture-flow). A larger preview export would not establish higher optical resolution.

## Dashboard image audit

23 session folders, 15 with frames, 7,178 complete JPEGs and 7,169 display events. The difference reflects the distinction between receiving and rendering. Read each indexed slice, decode it, inspect dimensions and chroma sampling, then compare both JPEG quantization tables to a standard encoder’s integer quality settings from 1 to 100. Quality here means a table match. It does not measure resolved detail, bitrate or the firmware’s internal quality setting.

| Matched quality | 5 | 10 | 15 | 20 | 25 | 30 | 35 | 40 | 45 | 50 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Images | 14 | 7 | 6 | 5 | 8 | 5 | 10 | 4 | 5 | 7,114 |

All were 4:2:0 and 240 × 320. Every coarser sample occurred within its session’s first eight images. The earlier 5,625-image audit of 13 nonempty sessions is a subset. For clearer stills, keep the original JPEG and skip the first eight frames. Neither on-screen zoom nor MP4 frame rate increases source detail.

## Per-run measurements

Start at the first takeoff send receipt, inclusive. Stop at the first Land or Motor stop receipt, exclusive. Repeated takeoff flags belong to one interval. Count Mac frame events, divide by elapsed Mac time and take the largest gap between consecutive frame events inside each window. Times below identify session start in Bogotá. Repeated letters distinguish runs in the same session. These intervals measure the receiver during requested flight. Actual liftoff and touchdown times are unknown.

| Session | Lens | Seconds | Frames | fps | Max gap ms | ID discontinuities | Tracked pairs | Settled pairs |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| 14:05:54 A | Front | 1.482 | 13 | 8.77 | 179 | 0 | 4 | 0 |
| 14:05:54 B | Front | 7.188 | 67 | 9.32 | 184 | 0 | 66 | 51 |
| 14:05:54 C | Front | 4.812 | 45 | 9.35 | 184 | 0 | 44 | 30 |
| 14:06:52 | Front | 2.592 | 24 | 9.26 | 184 | 0 | 23 | 8 |
| 14:09:24 A | Front | 2.143 | 18 | 8.40 | 183 | 2 | 4 | 0 |
| 14:09:24 B | Front | 6.429 | 57 | 8.87 | 271 | 3 | 56 | 42 |
| 14:11:32 | Front | 2.529 | 24 | 9.49 | 181 | 0 | 4 | 0 |
| 15:18:20 | Front | 6.025 | 56 | 9.30 | 185 | 0 | 5 | 0 |
| 15:19:49 | Front | 11.327 | 102 | 9.01 | 269 | 3 | 31 | 10 |
| 15:24:22 | Front | 8.995 | 83 | 9.23 | 184 | 0 | 31 | 3 |
| 15:34:02 | Front | 7.638 | 71 | 9.30 | 185 | 0 | 5 | 0 |
| 17:48:00 | Bottom | 5.720 | 38 | 6.64 | 451 | 9 | 0 | 0 |
| 18:06:28 | Bottom | 12.399 | 113 | 9.11 | 198 | 1 | 13 | 2 |

**711 ÷ 79.279 = 8.97 fps** pooled. Individual frame ID jumps count once regardless of jump size. The front-facing pairs help evaluate the tracker. Only Bottom feeds the settled ground-motion estimate. Neither Bottom run met the six-pair threshold.

### How we counted motion samples

A tracked pair had two frames 20–300 ms apart with enough matching features to estimate scene movement. We tracked Shi–Tomasi corners with forward and backward Lucas–Kanade optical flow, then fit a partial affine transform with RANSAC. We required at least 10 matches spanning 20% of each image dimension and at least 9 inliers covering 60% of matches.

A settled pair also had to start at least 1.5 s after the takeoff request and follow 500 ms of centered channels with no action flags. Send receipts had to stay within 150 ms of each other and the latest one within 150 ms of the frame. For Bottom, we required six settled pairs spanning at least 800 ms within a 1.6 s window before reporting median scene motion in pixels per second. This measures image movement only.

## Packet audit

The complete history contains 3,657 ordinary control requests and 314 light diagnostics. Reconstruct the four centered unsigned channels plus flags for each request, compare in order with the phone receipts in that session, and validate length, markers and XOR. All 3,971 matched. No watchdog sends or incoming flight or angle reports were recorded. Every recorded trim was 0/0/0.

| Flag hex | 00 | 01 | 02 | 04 | 40 | 80 |
|---|---:|---:|---:|---:|---:|---:|
| Receipts | 3,203 | 282 | 84 | 251 | 107 | 44 |

The 00 column includes light-off diagnostics. All 282 takeoff sends had four 128s. Four ordinary steering sends in the 15:19:49 session requested positive pitch (+20). No takeoff packet did. This distinction resolves the apparent conflict with the earlier audit of 1,301 receipts through 14:11:32, which saw no positive pitch and 153 centered takeoff sends across seven requests.

## What went wrong

- **Early build.** A key pressed during the timed takeoff flag could be discarded until released and pressed again because auto-repeat was ignored. The old fixed steps were ±14/24/35 across every axis. Low Back was 114, compared with 76 at full Low Back in HFUFO. At 14:11:32 there were only five and four Back sends, about 249 and 182 ms. The updated UI tracks held input through the pulse and separates gain from travel.
- **15:24:22, Land then Esc.** All 366 commands in the last enabled interval matched. At session time 01:43.897 Land was accepted. There were 21 centered Land sends from +4 to +959 ms. The UI disabled the channel at +1,005 ms. There were zero stop sends. First recorded focus loss was +8.266 s. The image went dark. This offers no evidence about impact or actual motor state. See the [offline reproduction and fix](control.md#why-unconfirmed-exists).
- **15:34:02, Front.** 584 sends. Calibration had 22 sends about 14 s before takeoff. There were 21 centered takeoff sends. Medium ±20 yielded 70 Back sends at −14 over roughly 3.48 s, with 42 Right and 28 Left. No positive pitch, yaw or throttle offsets. Land at +7.638 s, stop at +8.643 s. Frame IDs 492–562 yielded just 5 reliable pairs out of 70.
- **17:48:00, Bottom.** 178 sends, including 22 takeoff sends. Right appeared around +1.76 s, Back at +2.297 s and Left at +3.801 s. There were 26 consecutive Left + Back sends at −14/−14 between +4.399 and +5.697 s, followed by stop at +5.720 s. A floor highlight moved roughly 55 px left and 30 px down. No adjacent pair passed the full tracking filter. A single reflection cannot establish aircraft motion.
- **18:06:28, Bottom.** Medium ±35. All 355 sends had centered throttle, including 22 takeoff sends. The first Right arrow came about 2.049 s after takeoff began. Land at +12.399 s and stop at +13.539 s produced 21 sends each. The takeoff flag is separate from the throttle channel. No climb command was encoded by the arrows.

The operator estimated drift around 0.5 m/s forward, sometimes also right, and liftoff heights around 30 cm on Medium and 1 m on High. There was no altitude, heading, attitude or velocity feedback to validate those impressions. The gain does not modify the takeoff pulse. Persistent drift with centered sends does not isolate a faulty IMU, a receiver issue, mechanical imbalance or any other specific cause. No optimal trim, stable hover or reliable automatic landing was demonstrated.
