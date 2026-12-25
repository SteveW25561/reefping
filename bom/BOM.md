# Bill of Materials

Pick the column set for your screen size. Links are Amazon listings (US / Canada).

**Amazon shopping lists** (all parts in one place): [amazon.com list](https://www.amazon.com/hz/wishlist/ls/3KUSQ8Q1TW0B7?ref_=wl_share) · [amazon.ca list](https://www.amazon.ca/hz/wishlist/ls/1MACTUAEADW4U?ref_=wl_share)

## 4-inch (square, 480×480)

| Item | Qty | Notes |
|---|---|---|
| Waveshare ESP32-S3 Smart 86, 480×480 (ESP32-S3-Touch-LCD-4B) | 1 | [amazon.com](https://www.amazon.com/dp/B0FL7DVW44) · [amazon.ca](https://www.amazon.ca/dp/B0FL7DVW44) |
| USB-C cable and 5 V power supply | 1 | Right-angle adapter or right-angle cable helps fit the desk stand; otherwise use a plug with the smallest boot and no strain relief |
| Printed case back and ribbon stand | 1 + 1 | [`3d-prints/4-inch`](../3d-prints/4-inch) |
| #6 (3.5 mm) pan-head screws | 2 | Wall mounting |

No buzzer needed: the board has a built-in speaker. The 4-inch firmware does not read a CO₂ sensor; it can show room stats shared by a 4.3-/7-inch panel.

## 4.3-inch (800×480)

| Item | Qty | Notes |
|---|---|---|
| Waveshare ESP32-S3 4.3inch Capacitive Touch Display Development Board, 800×480 | 1 | [amazon.com](https://www.amazon.com/dp/B0CNCRZWVB) · [amazon.ca](https://www.amazon.ca/dp/B0CNCRZWVB) |
| SCD40 / SCD41 CO₂, temperature and humidity sensor module (I²C, 2.4–5.5 V) | 1 | [amazon.ca](https://www.amazon.ca/dp/B0HPBDRVYV) |
| 5 V passive buzzer module (piezoelectric buzzer board) | 1 | [amazon.com](https://www.amazon.com/dp/B0GW8JFRMX) · [amazon.ca](https://www.amazon.ca/dp/B0GW8JFRMX) |
| Ultra-thin USB-C right-angle male to female panel-mount screw cable, 30 cm | 1 | **Case B only (optional).** Routes power to a USB-C port on the underside of the case to hide the cable. Case A needs no cable: use the board's built-in USB-C port on the upper right side. [amazon.com](https://www.amazon.com/dp/B0FQNPK1SQ) · [amazon.ca](https://www.amazon.ca/dp/B0FQNPK1SQ) |
| M2.5 screws | 4 | Optional: secure the board in the case |
| Hot glue | – | Holds the buzzer |
| USB-C cable and 5 V power supply | 1 | See the USB note below |
| Printed case, front frame, CO₂ lid | – | [`3d-prints/4.3-inch`](../3d-prints/4.3-inch) |

## 7-inch (800×480)

| Item | Qty | Notes |
|---|---|---|
| Waveshare ESP32-S3 7inch Capacitive Touch LCD Development Board, 800×480 | 1 | [amazon.com](https://www.amazon.com/dp/B0D2NMCY7K) · [amazon.ca](https://www.amazon.ca/dp/B0D2NMCY7K) |
| SCD40 / SCD41 CO₂ sensor module | 1 | [amazon.ca](https://www.amazon.ca/dp/B0HPBDRVYV) |
| 5 V passive buzzer module | 1 | [amazon.com](https://www.amazon.com/dp/B0GW8JFRMX) · [amazon.ca](https://www.amazon.ca/dp/B0GW8JFRMX) |
| Ultra-thin USB-C right-angle male to female panel-mount screw cable, 30 cm | 1 | **Required** to route USB to the port on the underside of the case. Connect it to the board's **UART1** USB-C port so you can still flash over USB with the case assembled. [amazon.com](https://www.amazon.com/dp/B0FQNPK1SQ) · [amazon.ca](https://www.amazon.ca/dp/B0FQNPK1SQ) |
| Hot glue | – | Holds the buzzer |
| USB-C cable and 5 V power supply | 1 | See the USB note below |
| Printed case | – | [`3d-prints/7-inch`](../3d-prints/7-inch) |

## 7-inch P4 (1024×600)

| Item | Qty | Notes |
|---|---|---|
| Waveshare ESP32-P4-WIFI6 7inch Display Development Board, 1024×600 (ESP32-P4-WIFI6-Touch-LCD-7B) | 1 | [amazon.com](https://www.amazon.com/dp/B0HND1VRKR) · [amazon.ca](https://www.amazon.ca/dp/B0HND1VRKR) |
| Speaker, 8 Ω 2–3 W | 1 | [amazon.com](https://www.amazon.com/dp/B0D7S8FFKY) · [amazon.ca](https://www.amazon.ca/dp/B0D7S8FFKY). **Change its plug to a PH2.0 2-pin connector.** The case pocket takes a speaker up to 40 × 28 × 7 mm: check before you print |
| SCD40 / SCD41 CO₂ sensor module | 1 | Optional. [amazon.ca](https://www.amazon.ca/dp/B0HPBDRVYV) |
| Ultra-thin USB-C right-angle male to female panel-mount screw cable, 30 cm | 1 | **Case B only (optional).** [amazon.com](https://www.amazon.com/dp/B0FQNPK1SQ) · [amazon.ca](https://www.amazon.ca/dp/B0FQNPK1SQ) |
| M2.5 × 8 pan or socket head screws | 4 | Hold the board in the case |
| Hot glue | – | Holds the speaker |
| USB-C cable and 5 V power supply | 1 | See the USB note below |
| Printed case, front frame, sensor lid and stand | – | [`3d-prints/7-inch-7B`](../3d-prints/7-inch-7B) |

**Never plug a speaker into the battery socket** (the smaller 1.25 mm one).

## Future option: VOC sensor (not yet built)

| Item | Notes |
|---|---|
| SGP41 VOC / NOx gas sensor, 2–5 V, I²C (GY-SGP41 terminals) | [amazon.com](https://www.amazon.com/dp/B0D4RDM591) · [amazon.ca](https://www.amazon.ca/dp/B0HVX8MHXQ). **Not supported by the current firmware and not part of any build yet.** Do not buy it for ReefPing today |

## Connections

- **CO₂ sensor:** the board's 4-pin **I²C** header.
- **Buzzer (4.3- and 7-inch):** the board's 3-pin **Sensor AD** header.
- **Speaker (7-inch P4):** the board's speaker header.

Details in the [wiring guide](../docs/wiring.md).

## USB note

Right-angle USB-C adapters or right-angle cables help the builds fit on their desk stands. Otherwise use a USB-C cable with the smallest connector boot and no strain relief.

## Not included

A Neptune Apex controller on your local network.
