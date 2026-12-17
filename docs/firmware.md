# The ESPHome firmware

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
