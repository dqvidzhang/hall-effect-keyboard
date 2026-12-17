# Custom Hall Effect Keyboard

We're designing and building a keyboard from scratch. Each switch moves a magnet past a Hall effect sensor. The firmware will use the sensor reading to decide when a key is pressed or released.

## Target requirements

- [ ] Adjustable actuation point in 0.1 mm increments
- [ ] Rapid Trigger
- [ ] Plug-and-play USB
- [ ] Each key sends the correct keycode
- [ ] Reliable keypresses without missed or duplicate inputs
- [ ] Multiple keys register at the same time
- [ ] Solid physical build
- [ ] PCB fits all 60% keyboard cases
- [ ] 1000 Hz USB polling rate

## First milestone — one working key

Before designing the full PCB, we'll build a one-key prototype that sends a keystroke over USB.

- [ ] Choose a magnetic switch, a compatible linear Hall effect sensor, and a USB-capable microcontroller with an analog input.
- [ ] Mount the switch and sensor in a repeatable position. Record the sensor orientation and distance from the magnet so either of us can reproduce the setup.
- [ ] Log readings at rest, halfway down, and at full travel over several presses. Check that the readings change consistently and leave enough room to distinguish a press from a release.
- [ ] Set separate press and release thresholds from the measurements. Verify that holding the key produces one key-down event and releasing it produces one key-up event.

## Decisions to make together

| Decision | Current choice |
| --- | --- |
| Layout and key count | Open |
| Switch and sensor pairing | Open |
| Microcontroller and firmware toolchain | Open |
| Plate, case, and mounting style | Open |
| Prototype budget | Open |

## Sharing prototype results

For each hardware revision, record the part numbers, wiring, firmware commit, and measured readings together. Include a photo or sketch of the sensor placement so we can compare results across builds.
