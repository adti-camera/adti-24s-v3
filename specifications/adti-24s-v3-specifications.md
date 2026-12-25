# ADTi 24S V3 specifications

[Documentation home](../README.md) ·
[Flight controller connection guide](../guides/flight-controller-connection.md)

Source: official product page [https://www.adti.camera/products/adti-24mp-24s-v3-surveyor-lite-drone-mapping-cameras](https://www.adti.camera/products/adti-24mp-24s-v3-surveyor-lite-drone-mapping-cameras) (accessed 2026-12-24).
Values are reproduced from that page; anything not stated there is
marked "Not specified" rather than inferred.

| Item | Value |
| --- | --- |
| Sensor | Sony CMOS, APS-C, 24.3 effective megapixels |
| Sensor size | 23.50 × 15.60 mm (366.6 mm²) |
| Pixel pitch | 3.92 µm (approx.) |
| Focal length multiplier | 3.13x as listed on the product page — to confirm (other 24MP models list 1.5x) |
| Aspect ratio | 3:2 |
| Color filter / AA filter | RGBG / Fixed |
| Color depth | 24.1 bits |
| Maximum effective ISO | 1,347 |
| Image resolutions | 6000 × 4000 (24.0 MP, 3:2); 6000 × 3376 (20.3 MP, 16:9); 4240 × 2832 (12.0 MP); 4240 × 2400 (10.2 MP); 3008 × 2000 (6.0 MP); 3008 × 1688 (5.1 MP); plus panorama/other modes listed on the product page |
| Image file format | JPEG, RAW, RAW+JPEG |
| Continuous shooting | 11.1 frames/second |
| Recommended shutter interval | 0.8 s per capture (page text says '24S V1' in this sentence — to confirm it applies to the 24S V3) |
| Video | 1920×1080 (60p/60i/30p/24p); 1440×1080 (30p); 640×480 (30p); XAVC S / AVCHD 2.0 / MP4 |
| HD video out | Yes, HDMI (HDMI video capture card for Android devices) |
| Lens mount | Sony E |
| Focus | Auto focus and manual focus; normal focus range 25 cm to infinity |
| Lens options / focal lengths | Not specified on the product page |
| Display | 2 inch mini touch screen (serial; detached display, 5 V DC) |
| Housing | Aluminum camera case |
| Camera size | 89.8 × 63 × 36.2 mm (feature list); physical-parameters section lists 8.9 × 6.3 × 3.6 cm |
| Camera weight | 143 g (feature list); physical-parameters section lists 133 g — to confirm |
| Package size / weight | 30 × 20 × 15 cm / 500 g |
| Power | 10–25 V DC (LiPo or Li-ion) |
| Operating temperature | −10 to 40 °C |
| Trigger interface | TTL or PWM, selectable by switch button; MAVLink via SDK control system (see below) |
| Geotagging / POS | Not specified on the product page — confirm whether an external POS&CTRL module is required |
| MAVLink / SDK | ADTi SDK camera control system; page states compatibility with AirPixel for PIX4 and ArduPilot MAVLink |

## To confirm

- Weight listed as both 143 g and 133 g; focal length multiplier listed as 3.13x (likely page error); shutter-interval sentence names the 24S V1; geotagging/POS, lens options, QGC/RTSP and Camera Assistant support not specified; 'PIX4' wording reproduced as-is.
