# ADTi 24S V3 Mapping Camera

The ADTi 24S V3 is the fourth generation of ADTi's 24MP APS-C drone/UAV mapping cameras, with the ADTi SDK camera control system stated as compatible with AirPixel for PIX4 and ArduPilot MAVLink. ADTi states its shutter speed is twice as fast as the 24L V1/V2 and 24S V2, making it a good mapping option for fixed-wing UAVs. It has a serial mini touch screen for settings, HDMI video capture for checking settings on Android devices, and a switch button for TTL or PWM triggering.

Official product page: [https://www.adti.camera/products/adti-24mp-24s-v3-surveyor-lite-drone-mapping-cameras](https://www.adti.camera/products/adti-24mp-24s-v3-surveyor-lite-drone-mapping-cameras)

> This documentation set is prepared from the official ADTi product
> page above. Anything the page does not state is marked as not
> specified / to confirm in the specifications — verify against your
> unit's user manual before integration or flight.

## Highlights

- Sony 24MP APS-C CMOS sensor
- ADTi SDK camera control system; stated compatible with AirPixel for PIX4 and ArduPilot MAVLink
- TTL or PWM triggering via switch button
- Faster shutter (ADTi states twice as fast as 24L V1/V2 and 24S V2); suited to fixed-wing UAVs
- Aluminum case; serial mini touch screen; HDMI video capture
- JPEG / RAW / RAW+JPEG stills

## Power

10–25 V DC (LiPo or Li-ion). Avoid noisy, unregulated wall AC-DC adapters; use a clean
supply or the aircraft power system. Recommended shutter interval:
0.8 s (to confirm, see specifications) per capture.

## Geotagging

The official page does not specify the geotagging workflow or whether an external POS&CTRL module is required for the 24S V3. Confirm with ADTi before assuming real-time EXIF geotagging.

## Trigger and parameter settings

- PWM triggering directly from the flight controller
- GPIO triggering directly from the flight controller
- No MAVLink serial triggering

Set parameters with the buttons on the ADTi control screen.

## Documentation

- [Specifications](specifications/adti-24s-v3-specifications.md)
- [Flight controller connection and parameters (ArduPilot / PX4)](guides/flight-controller-connection.md)
- [QGroundControl guide](guides/qgroundcontrol.md)
- [Mission Planner guide](guides/mission-planner.md)
- [Camera Assistant software](software/README.md)
- [Documentation history](CHANGELOG.md)

## Notes

- Weight listed as both 143 g and 133 g; focal length multiplier listed as 3.13x (likely page error); shutter-interval sentence names the 24S V1; geotagging/POS, lens options, QGC/RTSP and Camera Assistant support not specified; 'PIX4' wording reproduced as-is.
