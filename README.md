# texecom-esp32

**A small ESP32 bridge that puts a Texecom Premier Elite alarm panel on your network, securely.**

The ESP32 plugs into one of the panel's COM ports, takes its power from it, and runs
[ESPHome](https://esphome.io). It carries the panel's serial line over ESPHome's encrypted API to
[texecom-service](https://github.com/danielroy96/texecom-service), which connects the alarm to
Home Assistant and to [texecom-dashboard](https://github.com/danielroy96/texecom-dashboard).

```mermaid
flowchart LR
  panel["Texecom panel<br/>COM port"] -- "12V, GND,<br/>TX, RX" --- esp["ESP32<br/>(this repo)"]
  esp -- "Wi-Fi,<br/>encrypted API" --- service["texecom-service"]
  service --> ha["Home Assistant"]
  service --> dash["texecom-dashboard"]
```

The ESP32 only passes bytes along. It does nothing with the alarm by itself, and only someone
holding its API key can reach the panel through it. The parts: an ESP32 dev board,
a 12V to 5V USB buck converter, and two resistors.

> **This is a DIY project for your own panel.** It isn't approved by Texecom and isn't suitable for
> a monitored or insurance-graded system. Opening the panel and wiring to it is at your own risk; if
> your alarm is installed and maintained by an installer, ask them first.

## Build one

1. **Wire it:** the parts, the COM port's pinout, the wiring diagram and the voltage divider are
   in [docs/wiring.md](docs/wiring.md). Measure before you connect the ESP32.
2. **Set up the panel** in the engineer menu: the COM port to `No Module Fitted`, and a UDL
   password ([docs/wiring.md](docs/wiring.md#panel-settings-engineer-menu)).
3. **Flash it:**

   ```bash
   pipx install esphome==2026.11.2
   cp secrets.example.yaml secrets.yaml      # fill it in; never commit it
   esphome run texecom-bridge.yaml           # USB the first time, Wi-Fi after
   ```

   Or include the package in your own ESPHome config:

   ```yaml
   packages:
     texecom: github://danielroy96/texecom-esp32/packages/texecom.yaml@main
   ```

4. **Point texecom-service at it** with `bridge.transport: esphome_api` and the same API key
   ([docs/firmware.md](docs/firmware.md#connect-texecom-service)).

## Documentation

- [Wiring the bridge to the panel](docs/wiring.md)
- [The ESPHome firmware](docs/firmware.md): building, flashing, connecting the service, why it's
  encrypted, and updating ESPHome safely

## Contributing

Issues and pull requests are welcome, especially wiring notes and measurements from other panel
models and boards. CI checks the ESPHome config compiles. Never commit `secrets.yaml`.

## Licence

[MIT](LICENSE).
