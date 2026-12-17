# Wiring the bridge to the panel

> Opening the panel and wiring to it is at your own risk. If your alarm is installed and
> maintained by an installer, ask them first.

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
4. Note the firmware version (Engineer Utils → System Tests → View Version Number). texecom-service's README lists which panels and versions it knows.

## Panel settings (engineer menu)

- **COM port type: `0: No Module Fitted`** (UDL/Digi Options → Com Port Setup). Then the panel speaks UDL (Wintex's protocol) and the Connect protocol on that port, at 19200 baud. COM1 is the usual choice.
- **A UDL password** (letters and digits). texecom-service logs in with it.
- **The line is 19200 8N2: two stop bits.** With one, the panel refuses every UDL and Connect frame. The package sets this.
