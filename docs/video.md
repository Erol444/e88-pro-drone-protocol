# Camera stream and still images

[Overview](../README.md) · [Transport](transport.md) · [Measurements](experiments.md)

## Startup sequence

This is the working sequence from the desktop receiver. The extra wake and selection messages match helpers in HFUFO. Their necessity was not isolated. Open and switch cameras with flight controls locked. Never use a control packet as a camera keepalive.

1. Verify the route and profile, start the 3456 helper and bind the video listener. The final dashboard picked Bottom first. Front is logical camera 0 on UDP 2224. Bottom is the camera described as rear or pull, logical camera 1 on 2225. The label identifies a port. Physical lens orientation may change.
2. Send the wake datagram three times, about 160 ms apart. Establish TCP 3333 with a 4 s connect timeout. Send `PUT APP_ACCESS` with `type` = 0 and `ver` = 2 as strings. Wait about 250 ms. Matching the app’s version 58 also worked.
3. The desktop sent `PUT VIDEO_PARAM` then `PUT OPEN_RT_STREAM`. For both, use string fields `format` = 0, `w` = 640, `h` = 480, `fps` = 25. Space topic requests about 250 ms apart. The app can also open directly. The extra parameter request did not unlock HD.
4. For Front, send the Front selector. For Bottom, send `PUT CLOSE_RT_STREAM` with `status` = 1, then `PUT OPEN_PULL_RT_STREAM` using the same four fields, then the Bottom selector. Our direct Bottom test also worked with no preliminary Front open.
5. Read video, TCP and the 3456 return pipe concurrently. Refresh wake roughly every 3 s while locked. Suppress these UDP camera messages when controls are enabled. Continue [TCP polling](transport.md#ctp-over-tcp). Keep the connection in loading state until an image decodes.
6. On normal exit send `PUT CLOSE_RT_STREAM` or `PUT CLOSE_PULL_RT_STREAM` with string `status` = 1 for the active camera. On a failed dual-open experiment, close both before reopening one. Switching cameras creates a new session. Use a 9 s no-complete-image timeout, independent of the earlier stale warning.

| Camera purpose | Exact UDP 3456 payload, hex |
|---|---|
| Wake or refresh | `CC 5A 01 82 02 36 B7` |
| Select Front | `CC 5A 01 82 02 38 B9` |
| Select Bottom | `CC 5A 01 82 02 39 B8` |

These seven bytes use a different envelope from the eight-byte control frame. The last byte here equals the selector XOR `81` hex. Do not generalize this to unverified selectors.

## One UDP datagram can contain multiple fragments

Remove the optional USB length prefix first. Walk the datagram in steps of **20 plus the fragment payload length**. A datagram may contain the beginning and end of one image as separate records. Treating the whole datagram as a single fragment lost images in an early diagnostic.

| Offset | Width | Interpretation |
|---:|---:|---|
| 0 | 1 | Low 7 bits give type. 2 = JPEG, 3 = H.264 in the SDK. `82` hex appears on final JPEG fragments. |
| 1 | 1 | Unused by this decoder |
| 2 | 2 | Unsigned little-endian fragment payload length |
| 4 | 4 | Unsigned little-endian frame ID |
| 8 | 4 | Unsigned little-endian complete image size |
| 12 | 4 | Unsigned little-endian fragment offset into the image |
| 16 | 4 | Opaque, observed zero in examples. Do not treat as a capture clock |
| 20 | variable | Encoded bytes for this fragment |

**Worked example.** One 3,616-byte datagram held two headers, a 2,964-byte payload at offset 0 and a 612-byte payload at offset 2,964. Both records had frame ID 191 and total length 3,576. The decoded portrait JPEG was 240 × 320. That is a single frame.

Keep separate assemblers by stream and frame ID. The reference kept at most five incomplete images per stream, evicting the oldest. Offset zero starts or replaces an image. Require a positive fragment length no greater than the declared total and a total no larger than 2,000,000 bytes. Require the next offset to equal the accumulated length. Drop truncated, conflicting, oversize or gapped records. Do not carry a truncated UDP fragment into the next datagram. USB reads themselves can split any record.

On exact completion, verify JPEG start `FF D8` and an end marker `FF D9` somewhere inside the buffer. Padding can follow it. Decode before announcing success. Keep the complete original bytes for logging. The UI may display only the newest frame in a read batch. Rotate 90° clockwise by default, separately configurable per lens. Check actual pixel dimensions after decoding. A CTP width, a resized widget and the camera sensor’s native resolution are different measurements.

## Camera-specific observations

| Field | Front | Bottom |
|---|---|---|
| Reported video parameters | 640 × 480 at 25 | 1280 × 720 at 25 |
| Normal open response | 640 × 480, format 0 | 240 × 320, format 0 |
| Received portrait JPEG | 240 × 320 | 240 × 320 |
| Upright preview | 320 × 240 | 320 × 240 |

`PULL_VIDEO_STATUS` reported a present second camera with format 1. The actual stream still returned JPEG. Both preview capability lists contain only level 0. HFUFO maps levels 0, 1 and 2 to 640 × 480, 1280 × 720 and 1920 × 1080. None establishes real detail. A 720p file would have twelve times the pixels of our decoded image.

**Switching only.** `OPEN_SECOND_RT_STREAM` returned video on 2225 alone, and stalled alongside Front. Its extra field `rate` maps to SAMPLE in the SDK, with 25 passed in this app path. No evidence that it adjusts bitrate. `OPEN_FIX_RT_STREAM` returned errno 6, `CTP_NO_TOPIC_MSG`. The two-up VR display duplicates the same image locally.

## Still capture flow

- Keep the last 40 received frames with their times. For P or Capture still, consider the most recent second. Score the central two-thirds in each dimension by grayscale Laplacian variance. Select the sharpest frame, apply orientation and active edits, and save a timestamped local PNG immediately. Lossless storage preserves existing artifacts. A useful refinement is to deprioritize coarse startup JPEG tables when sharper material exists.
- If there is no outstanding photo request, separately send `PUT PHOTO_CTRL` without dimensions or parameters. Wait up to 1.5 s for a reply in the dashboard. Timeouts, absent descriptors and error replies keep the preview. Do not claim a device original.
- A usable `param.desc` can be a path, stringified JSON, array or object. Handle escaped paths and the first item’s `f`, `path` or `file`. Accept only JPEG paths under `/mnt/` on the verified device, reject traversal and external targets, URL-encode the path and fetch via HTTP 8080. Verify status, JPEG bytes and decode. Save those bytes separately as the matching JPG and report actual dimensions. This success branch remains unverified on our unit.
- The HFUFO app schedules a local capture fallback after 500 ms. A timely file descriptor can cancel that fallback. The app may resize the downloaded image or rendered preview. Its `photo_size` getter maps values at least 1, including this profile’s 5, to level 1. Local Front output can be 1920 × 1080 and rear defaults to 640 × 480. These dimensions do not prove optical resolution.
- Both tested shutters replied `CTP_SD_OFFLINE_MSG`, errno 2. The board’s card-slot availability and possible on-card resolution remain unknown. One device setting, `PHOTO_QUALITY` with `qua` = 2, was read back as 0 and did not change JPEG tables. `PHOTO_RESO` was a receive path in the APK review. No supported stream-quality setting was found.

See [dashboard media controls](dashboard.md#camera-tab-and-gallery) for recording, burst and panorama behavior.
