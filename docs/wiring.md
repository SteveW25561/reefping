# Wiring Guide

Low-voltage USB-powered builds only. Nothing connects to the aquarium or mains equipment. Unplug USB before wiring, and if anything heats up or smells, unplug it.

Which parts apply:

| Board | SCD41 sensor | Sound |
|---|---|---|
| 4-inch (4B) | Not supported (can receive shared room stats) | Built-in speaker, nothing to wire |
| 4.3-inch | 4-pin I²C header | Passive buzzer on the 3-pin **Sensor AD** header |
| 7-inch | 4-pin I²C header | Passive buzzer on the 3-pin **Sensor AD** header |
| 7-inch P4 (7B) | 4-pin PH2.0 **I2C** header | Add-on speaker on the speaker header |

## SCD41 CO₂ / temperature / humidity (4.3-inch and 7-inch)

The sensor shares the board's I²C bus with touch and the backlight expander.

| Signal | Board pin |
|---|---|
| SDA | **GPIO8** |
| SCL | **GPIO9** |
| Address | `0x62` |
| Power / ground | 3.3 V / GND from the same header |

Connect the sensor to the board's **4-pin I²C header** (VCC, GND, SDA, SCL). Check the wire order against the silkscreen on your board and sensor before powering on.

Notes:
- The firmware only reads the sensor; it saves nothing to it.
- Board heat raises the reading. Use the temperature offset on the setup page and keep the sensor away from the screen's rear.
- The sensor needs room air: the 4.3-inch and 7-inch cases include vents and a splash-shielded compartment.
- Enable **Share this panel's sensor** on the setup page to publish readings to other ReefPing panels on your network.

## Buzzer (4.3-inch and 7-inch)

A 5V passive piezoelectric buzzer module ([BOM](../bom/BOM.md)), 3 pins, on the board's 3-pin **Sensor AD** header:

| Header pin | Module pin |
|---|---|
| 3V3 | VCC |
| GND | GND |
| AD (**GPIO6**) | I/O (signal) |

**Check the order.** The header reads 3V3, GND, AD, but many modules are silk-screened VCC, I/O, GND. A plug that goes straight across swaps GND and signal, so the cable must cross them.

Notes:
- The module is fed 3.3 V, so it is quiet. The header does not supply 5 V.
- Firmware assumes a **low-level-trigger** module (idles HIGH, sounds on LOW pulses). If the buzzer hums or warms while idle, your module is the other polarity.
- Test with the **Test** buttons in the Sound section of the setup page.
- Hot-glue the module into its holder in the printed case.

## 7-inch P4

Unplug power before wiring.

- **Speaker:** 8 Ω 2–3 W with a **PH2.0** 2-pin plug, on the speaker header. Never use the smaller 1.25 mm **battery** socket.
- **SCD40 / SCD41 sensor (optional):** the 4-pin header labelled **I2C** on the back. The silkscreen beside it reads **SCL, SDA, GND, VCC**: match by these names, not by cable colour. VCC is 3.3 V as shipped; leave the solder pad as it is.

The speaker and sensor have been tried on a bare board; not yet inside the printed case.

## 4-inch (4B)

No external wiring is needed for sound: the board's ES8311 codec drives its onboard speaker. Plug in USB-C power only.

## Verified status

Built and tested on the 4.3-inch and 7-inch boards, with the SCD41 on the 4-pin I²C header and the buzzer on the 3-pin Sensor AD header, inside the printed cases. Board headers are documented by Waveshare: https://docs.waveshare.com/ESP32-S3-Touch-LCD-7 and https://docs.waveshare.com/ESP32-S3-Touch-LCD-4.3
