# Gate Status Display

ESP32 firmware that presents itself to Apple Home as two independently-addressable HomeKit lightbulbs, used as a physical status display for two yard gates. Home automations flip the lights based on contact-sensor state elsewhere in the Home; this firmware's only job is to obey the On/Off state set by HomeKit and run a distinct LED blink pattern when the device is not in normal operation.

## Project at a glance

- **Board:** DOIT ESP32 DevKit V1 (ESP32-WROOM-32, dual-core Xtensa LX6, 4 MB flash, CP2102 USB-UART bridge, micro-USB)
- **Framework:** Arduino, via PlatformIO, inside VS Code
- **HomeKit library:** HomeSpan — native HomeKit, no hub/bridge required, pairs directly over Wi-Fi
- **Power:** always USB. No deep sleep, no battery handling, no low-power modes.
- **Apple Home shape:** one HomeKit accessory containing two Lightbulb services, each independently nameable and automatable

## Files worth reading first

- `docs/hardware.md` — board pinout, LED wiring, resistor choices, why GPIO 16 and 17
- `docs/homekit-behavior.md` — how the accessory must appear in Home, pairing flow, service/characteristic layout
- `docs/led-states.md` — the full state machine for LED behavior across boot / provisioning / connecting / paired / network-lost / error

## Build, flash, monitor

With PlatformIO CLI (installed via the PlatformIO VS Code extension):

- `pio run` — build
- `pio run -t upload` — build and flash over USB (micro-USB cable, not USB-C)
- `pio device monitor` — serial monitor at 115200 baud
- `pio run -t clean` — wipe build artifacts

If `upload` fails because the board didn't auto-enter bootloader mode: hold BOOT, press-and-release EN (reset), release BOOT, then retry upload. Most DOIT DevKit V1 boards auto-reset correctly, but some batches don't.

## Conventions the firmware must follow

- **Non-blocking throughout.** Use `millis()`-based state transitions for every LED pattern. Never call `delay()` inside `loop()`. HomeSpan's main-loop handler must be called frequently or pairing and HomeKit callbacks stall.
- **Status mode and HomeKit mode are mutually exclusive.** Use `homeSpan.setStatusCallback()` to hook HomeSpan's lifecycle states into a central state manager that owns the LEDs. Only the `HS_PAIRED` state hands LED control to the Lightbulb On characteristic handlers; every other state drives the LEDs from the status pattern table in `docs/led-states.md`.
- **HomeKit writes during status mode are accepted but not reflected.** Store the intended On value; reassert it on the LEDs when we return to HomeKit mode.
- **Serial logging.** `Serial.begin(115200)` before `homeSpan.begin()`. Keep HomeSpan's log level at 1 during development for readable tracing; drop to 0 for packaging.
- **No hardcoded Wi-Fi credentials.** Use HomeSpan's built-in provisioning flow (CLI over serial, or the HomeSpan WiFi setup).

## Non-goals for v1

Do not implement or plan for:

- Reading contact sensors directly. Sensor logic lives in Apple Home automations; this device is only an output.
- OTA updates
- Deep sleep, wake-on-event, or any battery-oriented behavior
- Matter or Thread support
- Home Assistant, Homebridge, or MQTT bridging
- More than 2 LEDs or any additional GPIO peripherals
- Enclosure design, PCB design, or schematic capture
- Web configuration portal
- Internationalization of service names

## Reference material

- HomeSpan repo and README: https://github.com/HomeSpan/HomeSpan
- HomeSpan API reference docs: https://github.com/HomeSpan/HomeSpan/tree/master/docs
- PlatformIO espressif32 platform: https://docs.platformio.org/en/latest/platforms/espressif32.html
- DOIT ESP32 DevKit V1 pinout and notes: https://lastminuteengineers.com/esp32-pinout-reference/

Target HomeSpan 2.x (production release) and the ESP32 Arduino core version it requires; the PlatformIO platform version pulls a compatible core automatically. Verify against the current HomeSpan README before locking versions in `platformio.ini`.
