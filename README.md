# Smart Helmet – Vehicle Controller PCB (KiCad)

A 2-layer **ESP32 carrier board** for the vehicle unit of my Smart Helmet project. The vehicle only starts when the helmet unit (a second ESP32) confirms the rider is wearing the helmet. This board drives the 4-wheel prototype through a dual H-bridge motor driver.

Designed in **KiCad 10**: schematic → ERC → footprints → placement → routing → DRC → Gerbers.

## Board at a glance

| Item | Value |
|---|---|
| Size | 85 × 60 mm, 2 layers, 4 × M3 mounting holes |
| Controller | ESP32 DevKit V1 (30-pin), plugs into 2 × 15-pin sockets |
| Motor driver | TB6612FNG (SSOP-24), 2 channels: left and right wheel pairs |
| Power input | 2S Li-ion (7.4 V) through a screw terminal |
| 5 V supply | AMS1117-5.0 linear regulator (SOT-223) → ESP32 VIN |
| Protection | SS34 Schottky diode against reverse battery connection |
| Status | Designed and ready for fabrication (Gerbers in `gerbers/`) |

## Schematic blocks

1. **Power:** J3 battery → D1 (reverse protection) → SW1 (chassis power switch) → `+BATT` → U2 → `+5V` → ESP32 VIN. C1/C2 (10 µF) stabilise the regulator. D2 + R1 show power on.
2. **Motor driver:** U1 VM pins on `+BATT` with C3 (10 µF bulk) and C4 (100 nF). Logic VCC on the ESP32's `+3V3` with C5 (100 nF). Outputs AO1/AO2 → J4 (left motors), BO1/BO2 → J5 (right motors).
3. **ESP32 headers:** control signals connected with net labels. Unused pins marked no-connect.
4. **Status LED:** GPIO23 → D3 → R2 (330 Ω) → GND.

## ESP32 pin mapping

| Signal | ESP32 GPIO | TB6612FNG pin |
|---|---|---|
| PWMA | 25 | 23 |
| AIN1 | 26 | 21 |
| AIN2 | 27 | 22 |
| PWMB | 33 | 15 |
| BIN1 | 32 | 17 |
| BIN2 | 13 | 16 |
| STBY | 4 | 19 |
| Status LED | 23 | – |

GPIO34–39 are input-only and GPIO0/2/12/15 are boot strapping pins, so none of them drive the motor driver.

## Design decisions

- **TB6612FNG instead of L298N:** MOSFET outputs (about 1.2 A per channel) waste far less power than the L298N's bipolar outputs, and it accepts the ESP32's 3.3 V logic directly.
- **Reverse-polarity diode:** a Schottky (≈0.4 V drop) protects every part if the battery is connected backwards.
- **AMS1117 with 10 µF in and out:** the datasheet needs these capacitors for stability. A 2S pack stays above the ~6.1 V minimum input until it is nearly empty.
- **Decoupling:** 100 nF close to each supply pin removes fast switching noise. 10 µF on the motor supply covers motor start-up current.
- **Routing:** autorouted with Freerouting on both layers (top and bottom copper), 17 vias.
- **Antenna area:** no parts are placed under the ESP32's antenna end.
- **Motors:** small TT motors are rated about 6 V, so firmware limits PWM to about 75 % from the 7.4 V pack.

## Verification

- ERC: 0 errors, 0 warnings
- All 38 nets routed (0 unrouted), DRC checked
- 3D model reviewed for connector orientation (wire entries face the board edge)

## Files

| Path | Contents |
|---|---|
| `helmet_vehicle_controller.kicad_pro` | KiCad project (open this) |
| `helmet_vehicle_controller.kicad_sch` | Schematic |
| `helmet_vehicle_controller.kicad_pcb` | PCB layout |
| `gerbers/` | Gerber and drill files |
| `helmet_vehicle_controller_gerbers.zip` | Same files, zipped for JLCPCB / PCBWay upload |

## Author

**Dharshhan M K**, B.Tech ECE · [github.com/dharshhanmk](https://github.com/dharshhanmk)
