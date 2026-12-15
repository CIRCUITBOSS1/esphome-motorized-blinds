# ESPHome Motorized Blinds

[![Validate and build](https://github.com/CIRCUITBOSS1/esphome-motorized-blinds/actions/workflows/validate.yml/badge.svg)](https://github.com/CIRCUITBOSS1/esphome-motorized-blinds/actions/workflows/validate.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Made for ESPHome](https://img.shields.io/badge/made%20for-ESPHome-000000?logo=esphome)](https://esphome.io/)

A DIY motorized roller blind controller built on **ESPHome**: an **ESP32-C6 Super Mini**,
a **ULN2003** driver board and a **28BYJ-48** stepper motor. It shows up in Home Assistant
as a `cover` with open, close, stop and a position slider.

## Features
- Position-aware cover (0-100 %) that remembers its position across reboots
- Manual calibration with **Jog Up/Down**, **Set Top Here** and **Set Bottom Here**
- Optional limit switches for one-button **Auto Calibrate**
- Motor coils switch off when idle: no heat, no hum
- Flash-friendly: the position is saved only when the motor stands still
- One base config for any number of blinds, usable straight from GitHub

## Hardware
| Part | Notes |
|---|---|
| ESP32-C6 Super Mini | Built with the ESP-IDF framework. Other ESP32-C6 boards work too; the pins are substitutions. |
| ULN2003 driver board + 28BYJ-48 stepper (5 V version) | The motor runs from 5 V, with **GND shared** with the ESP32 |
| 5 V USB power supply | Powers the board and the motor |
| 2x limit switch (optional) | Normally open, between the pin and GND. Only for `blind-auto.yaml`. |

Mechanical parts (motor mount, chain sprocket) are not included yet, see the [Roadmap](#roadmap).

### Wiring
| ULN2003 | ESP32-C6 |
|---|---|
| IN1 | GPIO0 |
| IN2 | GPIO1 |
| IN3 | GPIO2 |
| IN4 | GPIO3 |
| + / VCC | 5V |
| - / GND | GND |
| Top limit switch (optional) | GPIO4 to GND |
| Bottom limit switch (optional) | GPIO5 to GND |

- All pins are substitutions at the top of `esphome/blind.yaml` and `esphome/packages/auto_calibrate.yaml`.
- Avoid GPIO8, GPIO9 and GPIO15 (they select the boot mode) and GPIO12/GPIO13 (USB). Check the pinout printed on your Super Mini clone.
- ESPHome warns that GPIO4 and GPIO5 are strapping pins. On the ESP32-C6 they only set the SDIO slave timing at reset, which this project doesn't use, so a limit switch that is pressed at power-on does no harm.
- Never power the motor from the 3.3 V pin.

## Quick start
```bash
pip install esphome
git clone https://github.com/CIRCUITBOSS1/esphome-motorized-blinds.git
cd esphome-motorized-blinds/esphome
cp secrets.example.yaml secrets.yaml   # then fill it in
esphome run blind.yaml                 # or blind-auto.yaml with limit switches
```
- The first flash goes over USB-C. If the port doesn't show up: hold **BOOT**, tap **RESET**, release BOOT. Later updates go over Wi-Fi (OTA).
- Home Assistant then finds the blind by itself (Settings > Devices & services > ESPHome). The key it asks for is `api_key` from your `secrets.yaml`.
- Running an older copy that was called `blind-test`? Set `name: blind-test` in the substitutions to keep the same device in Home Assistant (see [CHANGELOG.md](CHANGELOG.md)).

## Calibration
Until you calibrate, the full travel is assumed to be 20 000 steps.

**Manual** (`blind.yaml`)
1. Jog until the blind is fully open, then press **1. Set Top Here**.
2. Jog down to the closed position, then press **2. Set Bottom Here**.

**Automatic** (`blind-auto.yaml`): press **Auto Calibrate**. The blind runs up to the top
switch, then down to the bottom switch, and stores the travel. Each run gives up after
180 s if a switch is not reached.

## Home Assistant entities
| Entity | Type | What it does |
|---|---|---|
| Blind | cover | Open, close, stop, position 0-100 % |
| Stop | button | Stops the motor where it is |
| 1. Set Top Here | button (config) | Marks the current position as fully open |
| 2. Set Bottom Here | button (config) | Marks the current position as fully closed and stores the travel |
| Jog Up / Jog Down | button (config) | Moves by `jog_steps` (500 steps), for calibration |
| Auto Calibrate | button (config) | `blind-auto.yaml` only |
| Top Limit / Bottom Limit | binary sensor (diagnostic) | `blind-auto.yaml` only |

## Configuration
Everything you normally change is a substitution:

| Substitution | Default | What it sets |
|---|---|---|
| `name` | `motorized-blind` | Device and host name (letters, digits and dashes) |
| `friendly_name` | `Motorized Blind` | The name Home Assistant shows |
| `in1_pin` ... `in4_pin` | `GPIO0` ... `GPIO3` | ULN2003 inputs IN1-IN4 |
| `max_speed` | `400 steps/s` | Motor speed |
| `jog_steps` | `500` | Steps per Jog press |
| `top_limit_pin` | `GPIO4` | Top limit switch (`blind-auto.yaml`) |
| `bottom_limit_pin` | `GPIO5` | Bottom limit switch (`blind-auto.yaml`) |

### More than one blind
Give each blind a small file next to `blind.yaml` and override what differs:
```yaml
# esphome/living-room.yaml
substitutions:
  name: living-room-blind
  friendly_name: Living Room Blind
packages:
  blind: !include blind.yaml          # or blind-auto.yaml
```

### Without cloning this repository
ESPHome can fetch the config straight from GitHub. Put this in your own ESPHome folder,
next to a `secrets.yaml` with the same keys as [`secrets.example.yaml`](esphome/secrets.example.yaml):
```yaml
substitutions:
  name: bedroom-blind
  friendly_name: Bedroom Blind
packages:
  blind: github://CIRCUITBOSS1/esphome-motorized-blinds/esphome/blind-auto.yaml@main
```
Replace `@main` with a commit hash if you don't want updates to arrive by surprise.

## Troubleshooting
- **Moves the wrong way:** reverse the pin order (swap `in1_pin` with `in4_pin` and `in2_pin` with `in3_pin`).
- **Buzzes but doesn't turn:** lower `max_speed` (try `300 steps/s`), check the coil wiring order and the 5 V supply.
- **Position drifts:** a stepper has no feedback. Recalibrate now and then; with limit switches, press **Auto Calibrate**. The switches are only read during Auto Calibrate, they don't stop normal moves.
- **Wrong position after a power cut:** the position is saved only while the motor stands still, so a power cut in the middle of a move loses that move. Recalibrate.
- **No logs over USB:** the config sends logs to the C6's native USB (`hardware_uart: USB_SERIAL_JTAG`). Over Wi-Fi: `esphome logs blind.yaml`.

## Project layout
```text
esphome/
├── blind.yaml                 main config, manual calibration
├── blind-auto.yaml            blind.yaml + limit switches
├── packages/
│   └── auto_calibrate.yaml    limit switches and the Auto Calibrate script
└── secrets.example.yaml       copy to secrets.yaml
```
Every push is checked by GitHub Actions: both configs are validated and compiled.

## Roadmap
- [ ] Limit switches as end stops during normal moves
- [ ] NEMA 17 + TMC2209 variant for heavier blinds
- [ ] Printable mounts and gear files
- [ ] Stall-based homing (TMC2209 StallGuard)
- [ ] Schedules and light-sensor automations
- [ ] Photos and a wiring diagram

## Contributing
Issues and pull requests are welcome. For a bug, the issue form asks for your ESPHome
version, hardware and log, which makes it much quicker to sort out.

## License
[MIT](LICENSE) © 2026 CircuitBoss

The calibration flow was inspired by a public ESP32-S3 + Blynk roller blind project
(CC BY-SA). No files from that project are included here.
