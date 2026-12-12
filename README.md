# AC zone controller for Home Assistant

An ESP32-S3 based zone damper controller for a ducted air conditioner, running ESPHome. It drives up to 5 three-wire (open/close) damper actuators and 2 analog 0-10 V dampers, and controls a Daikin unit over Bluetooth through its Madoka remote.

📖 Project page: **https://torkis.me/projects/ac-control/** ([magyarul](https://torkis.me/hu/projects/ac-control/))

![PCB layout](docs/images/pcb-layout.png)

## Overview

- **10 high-side switch outputs** (24 V) in pairs for 5 reversible damper actuators with three wires (common, open, close), e.g. Belimo NM24. Each output: TLP291 optocoupler → AO3401 P-MOSFET, SS16 freewheeling diode.
- **2 analog outputs (0-10 V)** from filtered PWM through an LM358, for proportional dampers.
- **Aircon** connector: a UART interface (TX/RX) to the AC unit with BSS138 level shifters and ESD protection, for the Daikin serial protocol (as in the [Faikin](https://github.com/revk/ESP32-Faikin) project). With my unit it did not work, so the AC is controlled over BLE instead.
- The ESP32-S3's **Bluetooth** talks to the Daikin Madoka (BRC1H) wired remote, so the AC unit itself is also controlled from Home Assistant. This is what the example config uses.
- **Which one to use:** with a supported unit the Aircon UART connection controls the AC directly, without the Madoka BLE remote (it works only with some Daikin units, see the Faikin project). Then the regulation can follow temperatures measured room by room, together with the zone dampers. With the Madoka the unit regulates to the temperature the Madoka itself measures, so the remote has to be placed in a central spot.

## Repository layout

| Path | Content |
|---|---|
| `docs/ac-control-schematic.pdf` | Schematic + PCB print |
| `docs/bom.csv` | Bill of materials with notes |
| `docs/images/` | Schematic and PCB layout previews |
| `production/ac-control-gerber.zip` | Gerber and drill files |
| `esphome/` | ESPHome configuration |

The smallest ESP32-S3-WROOM-1-N4 (4 MB flash) is enough; a module with more flash also fits (set `flash_size` in the YAML).

Ready-to-order files are attached to every [release](https://github.com/torkis/ac-control/releases/latest).

## Power supply

- Input: P1 (VIN, 24 V DC, the supply of the damper actuators). D1, a unipolar SMAJ24A TVS across the input, protects against reverse polarity and clamps overvoltage above 24 V.
- U1 MP1584 module set to 3.3 V (VCC) for the ESP32-S3. **Set and check the output voltage before fitting the module!**
- On an adjustable module, replace the trimmer with 47 k ∥ 56 k (≈ 25.5 k; with the module's 8.2 k bottom resistor this gives ≈ 3.29 V).
- The LM358 of the analog outputs runs directly from VIN.

## Damper outputs (SWO1-SWO10)

- The GPIO drives the LED of a TLP291 optocoupler through 220 Ω. The optocoupler pulls the gate of an AO3401 P-MOSFET low (10 k pull-up to VIN, 10 k series), which switches VIN to the output. SS16 freewheeling diode to GND on every output.
- P4 (15-pin): 5 groups of open (A), close (B) and GND, one group per actuator.

| Actuator | P4 pins | Outputs | GPIO (A / B) |
|---|---|---|---|
| M1 | 1, 2, 3 | SWO1 / SWO2 | IO6 / IO7 |
| M2 | 4, 5, 6 | SWO3 / SWO4 | IO15 / IO16 |
| M3 | 7, 8, 9 | SWO5 / SWO6 | IO17 / IO18 |
| M4 | 10, 11, 12 | SWO7 / SWO8 | IO9 / IO10 |
| M5 | 13, 14, 15 | SWO9 / SWO10 | IO11 / IO12 |

## Analog outputs (0-10 V)

- PWM → RC filter (10 k / 10 µF) → LM358 non-inverting amplifier → 100 Ω series resistor → P3, with a clamp diode on each output.
- P3: 1 VIN, 3 AOUT1, 2 AOUT2, 4 GND.

| Output | GPIO |
|---|---|
| AOUT1 (PWM1) | IO14 |
| AOUT2 (PWM2) | IO13 |

## Other connectors, GPIO map

| Connector | Function |
|---|---|
| P2 Aircon | UART to the AC unit (Daikin serial protocol): TX IO48, RX IO47 (BSS138 level shifters), not used in the example config |
| J3 UART (PRG) | 1 VCC, 2 RXD, 3 TXD, 4 GND |
| J1 RST / J2 BOOT | EN / IO0 |
| LD1 | IO3 |

## Firmware

ESPHome (esp-idf): [`esphome/ac-control.yaml`](esphome/ac-control.yaml). Copy `esphome/secrets.example.yaml` to `secrets.yaml` and fill it in.

How the example config works:

- **Time-based dampers (M1, M2):** Belimo NM24 actuators without position feedback, driven by GPIO pairs with an interlock. Each damper is a `fan` entity with 4 speeds in Home Assistant: off = closed, 1-4 = 25/50/75/100%. The position is estimated from the run time (`dN_open_s`/`dN_close_s`, the full travel time). Moving to 0% or 100% always runs the full time plus 10 s against the mechanical end stop (the Belimo's overload protection stops it), which also re-calibrates the estimated position.
- **Analog dampers (AOUT1, AOUT2):** `fan` entities with 4 speeds on the PWM outputs, scaled to an adjustable min/max level (`d6_min`/`d6_max` …).
- **Daikin AC:** a `climate` entity through the Madoka BLE remote, using the `daikin_madoka` component from the [Petapton/esphome](https://github.com/Petapton/esphome/tree/madoka) fork. Replace the BLE MAC address with your own remote's.
- **Room sensor:** an AHT20 + BMP280 module (temperature, humidity, pressure) on I2C. The J3 header pins (GPIO43/44) are used as I2C, so UART logging is disabled (`baud_rate: 0`).

### Flashing

The first upload goes over a serial cable, after that ESPHome updates over Wi-Fi (OTA). I use a CP2102 USB-UART module (3.3 V logic):

- Power the board from its own supply and leave the adapter's 3.3 V / 5 V pin unconnected: the CP2102's 3.3 V output gives only about 100 mA, too little for the ESP32-S3, and it would work against the board's own 3.3 V.
- Connect only three wires to J3 UART (PRG): adapter TX → RXD, adapter RX → TXD, GND → GND (J3: 1 VCC, 2 RXD, 3 TXD, 4 GND).
- Download mode: short the J2 BOOT pins, then short J1 RST briefly (or switch the power on with BOOT shorted).
- Upload with `esphome run ac-control.yaml --device /dev/ttyUSB0`, then remove the BOOT short and reset the board (J1 RST).
- In the example config J3 is used as I2C for the room sensor: disconnect the sensor while flashing over the cable.

## Bill of materials

[`docs/bom.csv`](docs/bom.csv): designator, quantity, value, package and a note on the role of every part.

## Manufacturing

Gerber and drill files are in [`production/ac-control-gerber.zip`](production/ac-control-gerber.zip).

## License

- Hardware (`docs/`, `production/`): [CERN-OHL-P-2.0](LICENSES/CERN-OHL-P-2.0.txt)
- Firmware (`esphome/`): [MIT](LICENSES/MIT.txt). The `daikin_madoka` component is not part of this repository; it is fetched from its own source with its own license.
