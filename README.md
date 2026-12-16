# texecom-esp32

An ESP32 on a Texecom Premier Elite alarm panel's COM port, running [ESPHome](https://esphome.io). It carries the port over ESPHome's encrypted native API (`serial_proxy`) to [texecom-service](https://github.com/danielroy96/texecom-service), which talks to the panel and connects it to Home Assistant and [texecom-dashboard](https://github.com/danielroy96/texecom-dashboard).

The ESP32 only passes bytes along. It does nothing with the alarm by itself, and only someone holding its API key can reach the panel through it.

> **This is a DIY project for your own panel.** It isn't approved by Texecom and isn't suitable for a monitored or insurance-graded system. Opening the panel and wiring to it is at your own risk; if your alarm is installed and maintained by an installer, ask them first.

## What you need

- **An ESP32 with three UARTs:** a classic ESP32 such as an ESP32-WROOM-32 DevKitC. The 32U version takes an external antenna, which helps inside a metal panel box.
- **A 12V → 5V buck converter with a USB output.** One that takes 9–36V in is fine. Check that it boots the ESP32 before wiring it to the panel.
- **Two resistors to bring the panel's 5V TX down to the ESP32's 3.3V:** 5.6kΩ in series and 10kΩ to ground (see "The divider" below).
- **Optional:** a 220Ω–1kΩ resistor in series with the ESP32's TX.
- **A lead for the COM header.** Check the pitch on your board; it's usually 2.54mm.

## The COM port

| Pin | What it is |
|---|---|
| 1 | **12V** (13–14V: the battery charging voltage). Powers the buck. **Never connect it to an ESP32 pin, and don't short it.** |
| 2 | Not used |
| 3 | GND |
| 4 | Panel RX |
| 5 | Panel TX: 5V logic |

Sources: [Cyber Gibbons](https://cybergibbons.com/alarms-2/programming-a-texecom-premier-elite-12-w-using-a-ftdi-cable/), [pialarm](https://github.com/RoganDawes/pialarm).

## Wiring

```
Panel pin 1 (12V) ─────────────────────► buck IN+
Panel pin 3 (GND) ─────────────────────► buck IN−
                  ──────────────┬──────► ESP32 GND   (keep this wire, see below)
                             [10kΩ]
Panel pin 5 (TX) ───[5.6kΩ]─────┴──────► ESP32 GPIO16 (RX)
Panel pin 4 (RX) ◄──[1kΩ]─────────────── ESP32 GPIO17 (TX)
buck USB 5V ─────── USB cable ─────────► ESP32 USB port
```

- **Power from the COM port:** its 12V is there to power Texecom's own communicators, which draw about as much as an ESP32 (40–50 mA at 12V on average). It shares the panel's auxiliary supply, so it shortens battery standby a little during a power cut.
- **Into the USB port, not the 5V pin:** the board's input protection stays in the path, and the plug can't go in backwards.
- **Keep the separate GND wire** to the ESP32, even if the buck joins input and output ground, so the serial lines have a sure reference.
- **On a breadboard,** power the ESP32 from your computer's USB and connect only pins 3, 4 and 5. A breadboard short on pin 1 hits the panel's supply. Add pin 1 and the buck once everything is soldered.
- **If the ESP32 resets when Wi-Fi starts,** fit a 470 µF capacitor across its 5V and GND.

### The divider

5.6kΩ in series and 10kΩ to ground. On one Elite 64 the panel's TX measured about 1.3kΩ source resistance, which gives 5.0 × 10 / (10 + 5.6 + 1.3) ≈ **2.95V** at GPIO16: under the ESP32's 3.6V limit and above its ~2.5V logic-high threshold. 4.7k + 10k, 2k + 4.7k and 10k + 15k also work.

Older write-ups describe a ~9.1kΩ resistor inside the panel, so that a single resistor to ground is enough. That panel measured ~1.3kΩ instead: a lone 15k to ground left 4.6V on the pin. **Panel revisions differ, so always measure.**

## Before you connect the ESP32

1. Enter the **engineer menu** before opening the lid, so the tamper doesn't go off. Then power the panel down (mains and battery) before touching the header.
2. Measure pin 5 to pin 3 with nothing connected: about 5V.
3. Fit the divider and measure where GPIO16 will connect: about 2.95–3.2V. **Only connect the ESP32 if it's under 3.6V.**
4. Note the firmware version (Engineer Utils → System Tests → View Version Number). texecom-service's README lists which versions it knows.

## Panel settings (engineer menu)

- **COM port type: `0: No Module Fitted`** (UDL/Digi Options → Com Port Setup). Then the panel speaks UDL (Wintex's protocol) and the Connect protocol on that port, at 19200 baud. COM1 is the usual choice.
- **A UDL password** (letters and digits). texecom-service logs in with it.
- **The line is 19200 8N2: two stop bits.** With one, the panel refuses every UDL and Connect frame. The package sets this.

## Build and flash

1. Install ESPHome (`pipx install esphome==2026.11.2`, the version CI checks).
2. Copy `secrets.example.yaml` to `secrets.yaml` and fill it in. Make the API key with `openssl rand -base64 32`. `secrets.yaml` is git-ignored: never commit it.
3. First flash over USB: `esphome run texecom-bridge.yaml`. Later ones go over Wi-Fi (OTA), protected by `ota_password`.

To use the package from your own device config instead of this one, include it straight from GitHub (pin a release tag in place of `main` once there is one):

```yaml
packages:
  texecom: github://danielroy96/texecom-esp32/packages/texecom.yaml@main
```

It sets up the UART (`texecom_panel`) and the serial proxy (`Texecom panel`). Change the pins with the `texecom_rx_pin` and `texecom_tx_pin` substitutions. Your config must have `api:` with an encryption key.

## Connect texecom-service

In texecom-service's config:

```yaml
bridge:
  transport: esphome_api
  host: texecom-bridge.local   # or its IP address
  # serial_proxy: Texecom panel
```

Give it the same API key in `ESPHOME_API_KEY`. The proxy takes **one subscriber at a time**, so while texecom-service holds it, anything else is refused. That includes Home Assistant, if an integration ever asks for it. Home Assistant's own API connection to the device (for its Wi-Fi signal and uptime sensors) is fine.

## Why the encrypted API, not a TCP bridge

A raw TCP ↔ serial bridge (ESPHome's `stream_server`, ser2net) lets any device on your network connect to the panel, and texecom-service's UDL login, password included, crosses the network in the clear. Anyone who sees it can read the panel's config memory, which holds the user codes in plain text. Over the native API the link is encrypted (Noise) and only a client with the key gets in.

The panel's own "Encrypted Ports" option uses Texecom's undocumented scheme for its modules, which no open client speaks.

## Updating ESPHome

`serial_proxy` is marked experimental, so its messages may change between ESPHome releases. Before flashing a newer ESPHome, check its `api.proto` serial proxy messages against texecom-service's `internal/esphomeapi`. A failed flash leaves the alarm without its bridge until you flash again, so OTA updates are best done by hand.

## Licence

MIT (see [LICENSE](LICENSE)).
