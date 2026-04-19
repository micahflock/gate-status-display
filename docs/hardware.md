# Hardware reference

## Board

**DOIT ESP32 DevKit V1** (30-pin variant), identifiable by the silkscreen label "ESP32 DEVKIT V1" on the underside.

- MCU module: ESP32-WROOM-32 (dual-core Xtensa LX6 @ 240 MHz, 520 KB SRAM, 4 MB flash)
- USB interface: Silicon Labs CP2102 USB-to-UART bridge, micro-USB connector
- Onboard LED: GPIO 2 (do not use — it's a strapping pin)
- Onboard buttons: `EN` (reset) and `BOOT` (manual bootloader entry)
- PlatformIO board ID: `esp32doit-devkit-v1`

CP2102 drivers are built in on current macOS and Windows; no manual driver install is needed.

## GPIO assignments

| Use | GPIO | Notes |
|-----|------|-------|
| LED 1 (first gate — e.g., "Front Gate") | 16 | Safe output, no strapping concerns |
| LED 2 (second gate — e.g., "Back Gate") | 17 | Safe output, no strapping concerns, physically adjacent to 16 |

### Pins to avoid

- **GPIO 0, 2, 12, 15** — strapping pins that affect boot behavior; don't drive LEDs from these.
- **GPIO 6–11** — reserved for the onboard SPI flash. Using them will brick the board until re-flashed.
- **GPIO 34–39** — input-only, no output drive capability.

### Safe alternatives if 16 or 17 are unavailable

GPIO 4, 5, 13, 14, 18, 19, 21, 22, 23, 25, 26, 27, 32, 33 are all safe for LED output. If you swap, update this doc and the firmware's pin constants together.

## LED wiring

Each LED is wired identically:

```
ESP32 GPIO (16 or 17) ──┬── [resistor] ──┬── LED anode (longer leg)
                        │                │
                        │                └── LED cathode (shorter leg) ── GND rail
                        │
                      (optional decoupling not needed at this scale)
```

Resistor goes between the GPIO and the LED anode. LED cathode returns to any GND pin on the board (there are three: one near VIN, one near `D15`, one near `3V3` — any of them are fine).

## Resistor calculation

ESP32 GPIO drives ~3.3 V when HIGH. Using `R = (V_source − V_forward) / I_target`:

| LED color | Typical V_forward | Target I at 220 Ω | Target I at 330 Ω |
|-----------|-------------------|-------------------|-------------------|
| Red       | ~2.0 V            | ~5.9 mA           | ~3.9 mA           |
| Yellow    | ~2.1 V            | ~5.5 mA           | ~3.6 mA           |
| Green (std) | ~2.2 V          | ~5.0 mA           | ~3.3 mA           |
| Blue / white | ~3.0 V         | ~1.4 mA           | ~0.9 mA (too dim) |

Recommended defaults from a typical starter kit:

- **Red, yellow, or standard green LEDs:** use **220 Ω**. Comfortable brightness at ~5–6 mA, well under the 40 mA per-pin ceiling, and visible at night without being blinding.
- **Blue or white LEDs:** use **100 Ω** (yields ~3 mA). 220 Ω is acceptable but dim; 330 Ω is too dim for these colors.
- If you only have 330 Ω resistors on hand, they're safe with any color — just expect dimmer output on blue/white.

Both LEDs should use the same resistor value so they appear matched in brightness.

## Breadboard layout (suggested)

```
                  [ESP32 DOIT DevKit V1 straddling center gap]
                  
  Left rail: 3.3V      (not used for LEDs)
  Right rail: GND      (LED cathodes return here)

  GPIO 16 ── 220Ω ── LED1 anode ; LED1 cathode ── GND rail
  GPIO 17 ── 220Ω ── LED2 anode ; LED2 cathode ── GND rail
```

Keep the resistor on the GPIO side of the LED (it's equivalent either way electrically, but convention and neatness both favor "signal → resistor → load"). Don't forget to connect the breadboard's ground rail to one of the ESP32's GND pins — forgetting this is the #1 "why doesn't it work" cause.

## LED polarity

- **Longer leg** = anode (+), connects toward the resistor and GPIO
- **Shorter leg** = cathode (−), connects to GND
- Flat side of the LED package also indicates the cathode

Reversing the LED won't damage it at these currents; it just won't light.
