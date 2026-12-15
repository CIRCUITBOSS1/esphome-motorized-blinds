# Changelog

## 2026-12-15
- **Default device name changed** from `blind-test` / "Test Blind" to `motorized-blind` /
  "Motorized Blind". If your blind already runs under the old name, set `name: blind-test`
  in the substitutions to keep the same device in Home Assistant and the same OTA address.
- `secrets.example.yaml` now holds placeholders only. ESPHome refuses to build until you
  put in your own API key, so nobody ends up with the example key by accident.
- GitHub Actions now compiles both configs as well as validating them.
- README rewritten: entity list, substitutions, several blinds from one config, using
  the config straight from GitHub, troubleshooting.
- Issue form for bug reports.

## 2026-10-15
- First release: ESP32-C6 Super Mini + ULN2003 + 28BYJ-48, manual calibration, optional
  limit-switch auto-calibration.
