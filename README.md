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

## Alpha milestone

Set the actuation depth for one switch and have it register as a USB keyboard key when the press reaches that depth.

```mermaid
flowchart TD
    A[Press the switch] --> B[Magnet moves and Hall sensor voltage changes]
    B --> C[Microcontroller samples voltage with its ADC]
    C --> D[Firmware converts the reading to travel in mm]
    D --> E[Compare travel with press and release thresholds]
    U[User sets actuation depth] --> E
    E -->|Reaches actuation depth while released| F[Send USB key-down]
    E -->|Rises past release point while pressed| G[Send USB key-up]
```

**Alpha test**

- [ ] Set actuation to 1.0 mm. Press to 1.5 mm and verify one key-down, then release and verify one key-up.
- [ ] Set actuation to 2.0 mm. Press to 1.5 mm again and verify the key stays released.
- [ ] Continue to 2.0 mm and verify one key-down. Hold it steady, then release and verify one key-up.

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

## Sources

- [Proofscene — Inside a Mechanical Keyboard](https://proofscene.com/inside/mechanical-keyboard/)
