# Flying Wing

A side project to design, build and fly a small RC flying wing: a swept delta
wing with winglets, a rear pusher prop and two elevons (no tail).

The plan is to fly it in the PicaSim simulator first, then build the real
airframe and fly it with the same radio setup.

## Hardware (planned)

- Radio: Jumper T-Pro running OpenTX 2.3.14
- Receiver: R88
- Airframe: foam flying wing, about 80-100 cm span, swept leading edge, winglets
- Power: brushless outrunner in pusher layout, ESC, 3S LiPo
- Control: two elevons (left/right), mixed on the radio

## How the elevons work

A flying wing has no separate elevator or rudder. Each trailing-edge surface
does two jobs:

- Pitch: both elevons move up or down together.
- Roll: the elevons move in opposite directions.

The mix is done on the T-Pro in OpenTX, so the receiver gets one channel per
elevon.

## Status

Planning. See [TODO.md](TODO.md) for the phased checklist.

## Related

This repo is separate from the main RC_Plane project, which holds the sim
controller sketch and the T-Pro radio setup docs.
