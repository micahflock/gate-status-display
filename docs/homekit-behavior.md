# HomeKit behavior

## How the accessory appears in Apple Home

A **single HomeKit accessory** named "Gate Display" (renameable at pairing time), containing **two Lightbulb services** that each appear as their own tile in the Home app:

- Service 1: default name "Front Gate"
- Service 2: default name "Back Gate"

Both names are user-editable in the Home app after pairing. The firmware should not fight user renames.

### Why one accessory with two services (and not a bridge)

Two separate tiles in Home, individually named and individually automatable, without the bridge ceremony. A bridged accessory arrangement would work too, but it's overkill for two outputs on the same microcontroller.

## Services and characteristics

### Accessory Information service (required by HAP)

- `Name` — "Gate Display"
- `Manufacturer` — "DIY"
- `Model` — "Gate Status Display v1"
- `SerialNumber` — any unique string
- `FirmwareRevision` — semantic version of the firmware build
- `Identify` — on write, briefly blink **both** LEDs (e.g., 3 fast pulses) so the user confirms they're pairing with the right device

### Lightbulb service, instance 1 — "Front Gate"

- `Name` — "Front Gate"
- `On` — boolean, read/write. In HomeKit mode, writes drive GPIO 16.
- `Identify` behavior for this service specifically: blink **LED 1 only** for 3 fast pulses so the user can tell which LED is which during setup.

### Lightbulb service, instance 2 — "Back Gate"

- `Name` — "Back Gate"
- `On` — boolean, read/write. In HomeKit mode, writes drive GPIO 17.
- `Identify` behavior for this service specifically: blink **LED 2 only** for 3 fast pulses.

### Category

`Lighting` (HomeKit category code 5). Appears under the Lights category in Home.

## Pairing flow

1. Power the ESP32 over USB with firmware flashed for the first time.
2. LEDs enter the PROVISIONING pattern (see `docs/led-states.md`).
3. Connect to HomeSpan's setup over serial (115200 baud) and configure the home Wi-Fi SSID and password using HomeSpan's CLI commands. Alternatively, use HomeSpan's temporary captive-portal flow if preferred.
4. Device connects to Wi-Fi; LEDs transition to the PAIRING pattern.
5. In the Home app: `+` → Add Accessory → More options → select "Gate Display" from the discovered accessories list, or enter the setup code manually.
6. HomeSpan's default setup code is `466-37-726`. Acceptable for v1. Document in the README so you don't lose it.
7. After successful pairing, LEDs transition to NORMAL mode and mirror the On state of their respective Lightbulb services.

## Host automation pattern (not firmware's concern, documented for context)

In the Home app, create an automation per gate:

- **Trigger:** contact sensor state changes to "Open"
- **Action:** turn the corresponding Lightbulb (Front Gate or Back Gate) on
- **Separate automation** for the reverse: contact sensor → "Closed" → turn Lightbulb off

The firmware never reads the contact sensors. It only obeys the On/Off state Home sets on its own services.

## Failure modes to handle gracefully

- **Wi-Fi drops after pairing** → LEDs show the WIFI_LOST pattern (see `docs/led-states.md`). HomeSpan attempts reconnection in the background. Do not factory-reset automatically.
- **HomeKit controller goes offline but Wi-Fi is up** → device stays in NORMAL mode; writes won't arrive until a controller is reachable, which is fine.
- **Accessory re-paired (user removed and re-added)** → HomeSpan handles this; we just respect whatever state changes come through the status callback.

## Out of scope

- QR code generation for pairing (manual code entry is fine for v1)
- Custom pairing setup codes (default is fine for v1)
- Multiple paired controllers with different permissions (HomeKit handles this; no firmware work needed)
- Firmware update notifications in Home
