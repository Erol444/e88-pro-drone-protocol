# Evidence and compatibility

[Overview](../README.md) · [Device fingerprint](transport.md#profile-fingerprint) · [Results](experiments.md)

## How to interpret these findings

| Evidence | What it supports |
|---|---|
| Saved HTTP profile, CTP responses, UDP captures and original JPEGs | What the tested camera actually advertised and delivered |
| Desktop source, Android relay and offline regression checks | What the reference implementation did and what a rebuild should preserve |
| 23 dashboard logs and operator reports | Requests, local sends, images and visible behavior. The logs cannot establish radio reception or physical motor state |
| HFUFO app review | How this app interprets settings and formats. A code path in the app may be absent from the device |
| Related camera SDKs and third-party receivers | Context for hypotheses and protocol comparisons. Neither supplies the exact firmware source |

The [two hardware photos](../README.md) show the tested unit and packaging. The [six front-camera samples](../README.md#front-camera-samples) are individual JPEGs from the session logs. App files, source code, full flight recordings, packet captures, network identifiers and personal paths are excluded. See [how we measured frame rate](experiments.md#per-run-measurements).

## HFUFO reference build

The installed Google Play package was [HFUFO](https://play.google.com/store/apps/details?id=com.xaufohf.rxdrone), ID `com.xaufohf.rxdrone`, version 1.5.8, build 58. The review used its base APK and five installed splits. Base APK SHA-256 was `23c5579b30fe97cd59204186f6abc9154664265e8e153d87eb744a7d75add17f`.

Line numbers refer to JADX 1.5.7 output from that build. The decompiler reported 127 errors across the app. Key shutter, size, light, scaling, trim and packet logic was checked against disassembly. Locate the class and named feature if another decompiler changes the line numbers. In this table HD means `HDManualCtrlActivity`.

| Area | Where to look |
|---|---|
| Network and description | MainActivity 545–555, IConstant 84–87, DeviceDescription 20–39, CommandHandler 1091–1120 |
| Access version and transport | MainApplication 275–284 and 330–331, CommunicationService 62, DeviceClient 101–107 and 434–489 |
| Resolution and stream selection | AppUtils 1324–1373, 2436–2462 and 2499–2519, HD 3838–3888 and 4175–4185, DeviceClient 205–220, CommandHandler 1016–1068, ProtocolOfQZ 757–779 |
| Player | RealtimeStream 90–96, UDPRTStreamImpl 55–61, 87–100 and 147–152, SDPServer 92–99, ARM64 libjl_player.so function udp_set_resolution |
| Shutter and local scaling | HD 943–1000, 3034–3049, 4023–4046, 5505–5529 and 6550–6584, DeviceClient 459–465 and 590–595, VideoCapture 310–355, DeviceDesc 239–244, CommandHandler 1171–1174 |
| Quality, FIX and SECOND | HD 3731 and 3874, DeviceClientCmd 216–228, TopicKey 40, CommandHandler 663–665, 815 and 944–963 |
| Stick mapping and gain | RockerBgView 174–178 and 364–422, ManualView 535–564, 1183–1188 and 1286–1302, AppUtils.changeXonSpeedB 113–139, HD 4430–4454, 5161–5176 and 5363–5391 |
| Packet generation | ProtocolBase 105–120, 138–147, 199–275 and 540–551, ProtocolOfRx 22–29, 69–105, 153–158 and 170–180, UDPClientGPS 514–550 |
| Light gating and protocol selection | AppUtils 1734–1745, SettingActivity 490–494 and 1288–1290, HD 1398–1405 and 6222–6233, ProtocolOfRx 275–284, ProtocolOfHY 152–164 and 322–329, BufChangeHex 539–546 and 565–575 |
| Battery and return data | CommandHandler 518–520, HD 1393–1439, 3486–3501 and 6467–6499, ProtocolBase 359–431, BufChangeHex 63–65 and 139–158, ProtocolOfGPS 508–536 |

The app initially selects HY for product versions −1, 2 or 3 and RX otherwise. Inbound data can influence the selection. Our unit reported 5. The firmware name and IP alone do not identify an encoder. The app’s native resolution setter stores dimensions locally. Its RTP 6666 and SDP 8082 are phone-local playback endpoints. The review found no DEX caller for the RTSP URL getter, the SDK video-parameter setters or the separate QZ photo helper. Unused app features are poor evidence for device support.

## Related projects

- [Y-dnh’s E88 Pro OpenCV receiver](https://github.com/Y-dnh/E88-pro_opencv) was a useful HF UFO reference for camera reception. A direct Mac receiver would need a Mac route to the drone’s Wi-Fi. The USB design keeps that route on Android.
- [TurboDrone](https://github.com/marshallrichards/turbodrone) discusses different E88 variants and Jieli camera work. Its model name match did not establish support for this HFUFO profile. The observed camera uses the [20-byte fragment header](video.md#one-udp-datagram-can-contain-multiple-fragments). We did not verify a drop-in TurboDrone configuration for video or controls.
- [scrcpy](https://github.com/Genymobile/scrcpy) provided a separate way to mirror the installed vendor app. A screen recording from that path adds another layer of encoding.
- Two [related AC79 source copies](telemetry.md#why-4-is-not-a-battery-percentage) explain a plausible constant camera battery field. The firmware running on this aircraft was not recovered.

## Physical remote and remaining unknowns

The handheld controller’s blue board has a meandering antenna trace beside a small IC and a separate larger IC. The photographs did not reveal a reliable part number. A separate direct radio link is plausible. The pictures cannot establish its band, pairing scheme, protocol, compatibility with the Wi-Fi control bytes, range or latency. No inexpensive USB radio was verified as a drop-in replacement. The Android bridge is the demonstrated Mac interface.

Open questions include native sensor resolution, usable onboard storage, dedicated LED control, the exact heading reference, real battery telemetry, reliable position hold and why the aircraft drifted. The absence of reports does not prove the absence of an onboard sensor. Record new results under their own firmware profiles.
