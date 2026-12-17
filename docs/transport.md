# Transport and pairing

[Overview](../README.md) · [Video](video.md) · [Controls](control.md)

## Architecture

The Mac owns the UI, decoder, files, clock and operator inputs. The Android phone owns the Wi-Fi sockets. USB carries binary streams and local control records via Android Debug Bridge (ADB). The drone is its own access point. This arrangement leaves the Mac free to use home Wi-Fi. It does not require internet sharing through Android.

The tested desktop used Python 3.11, PySide6, OpenCV and NumPy. A temporary Android Java helper ran through `app_process` with a read-only DEX/JAR on the shell class path. It did not install an app or background service. The phone also provided a raw TCP pipe. HFUFO and scrcpy were a separate comparison mode. Do not let two clients own the camera or flight session at once.

| Transport | Endpoint | Direction and purpose |
|---|---|---|
| HTTP | `192.168.80.1:8080` | Device profile and any media file specifically returned by the camera |
| TCP | `192.168.80.1:3333` | Persistent CTP requests, replies and asynchronous notifications |
| UDP | phone 3456 ↔ `192.168.80.1:3456` | Short camera messages, RX5 flight frames and possible inbound telemetry |
| UDP | phone 2224 | Front video from the drone |
| UDP | phone 2225 | Rear video, called Bottom on the dashboard |

## Connection lifecycle

1. Start with controls locked. Allocate a session ID, cancellation signal and [local log](dashboard.md#local-logging-and-replay). Pick the authorized physical USB device explicitly when emulators are present. Do not select a phone by guessing among several attached devices.
2. Read the phone’s actual connected SSID. This unit used an open network named `HF-` followed by eight hexadecimal characters. Store the exact paired name in local configuration. Never select a different aircraft by prefix alone. Scan for up to 7 s, checking about every 450 ms. Only join the configured network.
3. Check SSID and route about every 400 ms for up to 14 s. The route to `192.168.80.1` must use a Wi-Fi interface and a local `192.168.80.x` source. Our phone received `192.168.80.2`. Android sometimes showed the correct SSID while directing traffic to cellular. Leave the UI at **Verifying drone connection** until the route passes. Respect an Android prompt to keep a network without internet. A route failure is a connection failure.
4. Fetch `/mnt/spiflash/res/dev_desc.txt` over HTTP. Require HTTP 200 and a nonempty JSON body. The tested reply was plain text, 935 bytes. Read the profile again on every connection. Exact SSID, route, firmware and version gates belong on the trusted transport side as well as in the UI. The original version check compared the string `5`. Block control for unrecognized variants.
5. Start the phone helper in camera mode with controls disabled. Bind the correct video port before requesting video. Use separate binary pipes for each UDP listener, the 3456 helper and TCP. Keep diagnostic output off their standard output streams. [Open the selected stream](video.md#startup-sequence).
6. Remain in **Connecting** until the current worker delivers a fresh decoded frame. Only then start the session timer and show live video. Poll phone Wi-Fi RSSI every 5 s. Keep cancellation available throughout. Do not block the UI thread on USB or decoding.
7. On switch or disconnect, invalidate callbacks from the previous generation, cancel pending work, close that stream, release pipes and ports, close logs and finish any MP4. Wait for the preceding worker before opening the next. Disconnect leaves the phone’s Wi-Fi selection unchanged. No automatic control re-enable on reconnection.

## Profile fingerprint

Values are strings unless described as lists. Preserve the firmware’s spelling. A capability field is a hint until confirmed with data.

| Fields | Observed values |
|---|---|
| `product_type`, `firmware_version` | `AC79X_wifi_car_camera`, `B8.2227.H0T13.LY1.2WIFI` |
| `products_version`, `products_model`, `device_type`, `camera_type` | 5, 0, 1, 1 |
| `net_type`, `rts_type`, `ota_type`, `ota_step` | 1, 0, 1, 0 |
| `forward_support`, `behind_support`, `forward_record_support`, `behind_record_support` | Each a one-item list containing 0 |
| `rtsp_forward_support`, `rtsp_behind_support` | Each a one-item list containing 0 |
| `Switch_Camera`, `PiP`, `PTZ`, `support_projection` | 1, 0, 0, 0 |
| `frist_rt_stream`, `second_rt_stream`, `rear_flip`, `image_Mirror` | 1, 0, 1, 0 |
| `videc_size`, `videc_save`, `photo_size`, `videc_EIS` | 0, 2, 5, 0 |
| `plam_mode`, `music_mode`, `panorama_mode`, `gesture_mode`, `body_face_mode` | All 1 |
| `fisheye_mode`, `avoidance_func`, `avoidance` | All 0 |
| `flw_ctl_type`, `match_app_type` | 1, DVRunning 2 |
| `app_list` | Android and iOS match lists each contain 1.0 and 2.0 |
| `light_mode`, `headness_Cmd_10` | Absent on the tested profile |

## CTP over TCP

A message starts with four ASCII bytes `CTP:`. The following fields are packed with no padding.

| Offset | Size | Meaning |
|---|---:|---|
| 4 | 2 | Unsigned little-endian topic byte length N |
| 6 | N | ASCII topic, no terminator |
| 6 + N | 4 | Unsigned little-endian body byte length M |
| 10 + N | M | UTF-8 JSON object |

Buffer partial reads. Consume all complete messages in a read, retaining the incomplete tail. The receiver rejected topics longer than 128 bytes and bodies over 1 MiB. A wrong magic or unreasonable length ends that connection. Treat a damaged JSON body as unusable. The request field `op` is `GET` or `PUT`. Include `param` only when specified. Parameter values are usually decimal strings. Replies and notifications may contain `errno`, `param` and a message under `param.msg`. Multiple status messages can arrive on access. Associate by topic, handle duplicates, and check actual data even after a success reply.

Send `PUT CTP_KEEP_ALIVE` approximately every 7 s. Poll `GET BAT_STATUS` and `GET SD_STATUS` approximately every 5 s, starting at session initialization. Additional settings are commonly pushed automatically. Suppress credential-bearing topics and values such as SSID setup, passwords, keys, usernames and UUIDs from exported logs.

## Local USB formats

These are **our relay conventions**, separate from the drone’s protocol. The Mac writes exactly six bytes per command. The reader accumulates all six, including across partial reads. Byte 0 selects the operation. Bytes 1–4 carry unsigned absolute roll, pitch, throttle and yaw. Byte 5 carries flags. Never forward the six-byte wrapper to the aircraft.

| Byte 0 | Meaning | Remaining bytes |
|---|---|---|
| `0x36`, `0x38`, `0x39` | Camera wake, Front, Bottom | Five zeroes. Only when flight control is disabled |
| 10 decimal | Enable the live session locally | Four 128s and flag 0. Does not itself send a flight packet |
| 11 decimal | Disable locally and clear recovery state | Four 128s and flag 0 |
| 12 decimal | Validate and send one RX5 frame | Four bounded axes and one allowlisted flag |
| 13 decimal | Single locked bench light request | Four zeroes and flag 0 or 64. The relay constructs **centered** RX5 axes |
| 14 decimal | USB heartbeat during recovery only | Four 128s and flag 0. Refreshes the local timer without a radio packet |

Return streams are independent. Never assume a USB read ends on a record boundary.

- **Video pipe per port.** A two-byte unsigned big-endian datagram length followed by exactly that many bytes. Filter the sender to the paired drone IP. The reference helper requested a 1 MiB receive buffer, used a 65,535-byte receive array and a 12 s socket timeout. Closing stdin releases the socket.
- **Radio pipe, leading byte 1–255.** This byte is the incoming UDP payload length. Read that many bytes. The reference relay excludes zero-length and larger-than-255-byte inbound events.
- **Radio pipe, leading byte 0.** A USB-only send receipt. Next comes one byte of packet length, eight bytes of big-endian phone monotonic milliseconds, a one-byte watchdog indicator and the transmitted packet. Total size is 11 plus packet length. The relay creates it only after the UDP send returns. Camera and RX5 receipts share this path. An asynchronous bounded queue of 1,024 events can lose receipts under pressure.

Use separate readers or multiplex with a short timeout, about 80 ms in our camera worker. A closed pipe ends the session. A matching receipt proves the phone attempted a local send successfully. It gives no evidence of airborne reception or motor state.
