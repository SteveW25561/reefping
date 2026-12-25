# Build Guide

Low-voltage, USB-powered build. Nothing connects to the aquarium or mains equipment. Unplug USB while wiring.

Parts: [BOM](../bom/BOM.md). Prints: [3d-prints](../3d-prints/README.md). Wiring details: [wiring.md](wiring.md).

## Which USB port to use

The 4.3-inch and 7-inch boards have two USB-C ports. Power the board and flash it through the **UART** port, so you can still update by USB after the case is assembled.

| Board | Use this USB-C port |
|---|---|
| 4.3-inch | The **top** USB-C port (UART) |
| 7-inch | The port marked **UART1** |
| 4-inch | Either USB-C port works for power and flashing |

- **4.3-inch case A:** plug straight into the board's USB-C port on the upper right side.
- **4.3-inch case B and 7-inch case:** connect the right-angle USB-C flat panel cable to the UART port, and screw its socket into the underside of the case. This hides the cable and keeps USB flashing available.
- Right-angle USB-C adapters or cables help the build fit its desk stand. Otherwise use a cable with the smallest connector boot and no strain relief.

## 4.3-inch and 7-inch steps

1. Print the case parts. Use black filament for the 4.3-inch front frame.
2. Hot-glue the buzzer module into its holder in the case.
3. Connect the CO₂ sensor to the board's **4-pin I²C header**, and the buzzer to the **3-pin Sensor AD header** (see [wiring](wiring.md); check wire order).
4. Seat the sensor in its compartment (4.3-inch: can facing the left wall, then press the CO₂ lid on).
5. Case B / 7-inch: screw the panel USB-C socket into the case underside, and plug its cable into the UART port **before** the board goes in, as there is no room afterwards.
6. Slide the board in from the front. 4.3-inch: 4 optional M2.5 screws from the back.
7. 4.3-inch: press the front frame on until it clicks.
8. Flash the firmware ([flashing guide](flashing.md)) and run first-time setup.

## 7-inch P4 steps

The case is new and has not been printed or fit-checked yet ([3d-prints](../3d-prints/README.md)).

1. Flash the firmware first ([flashing guide](flashing.md)) and check the screen and Wi-Fi, so any problem shows before the board is cased.
2. Unplug. Change the speaker's plug to PH2.0, then glue the speaker into its pocket.
3. Optional CO₂ sensor: put it in the compartment, lead in the side slot, and press the lid on.
4. Plug the speaker and sensor into the board ([wiring](wiring.md#7-inch-p4)).
5. Case B: screw the panel USB-C socket into the case underside and plug its right-angle end into the lower USB-C port.
6. **Set the board's power switch to ON.**
7. Slide the board in from the front, fit the four M2.5 × 8 screws from the back, and press the front frame on.

## 4-inch steps

1. Print the case back and ribbon stand.
2. Replace the factory back plate with the printed back (it uses the factory screws). Thread the USB cable through the stand's back window before plugging in.
3. No sensor or buzzer wiring: the board has a built-in speaker.
4. Flash the firmware and run first-time setup.
