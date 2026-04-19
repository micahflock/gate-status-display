# LED state machine

The two physical LEDs serve double duty: they're HomeKit-driven output lights during normal operation, and they're the device's status display during every other state. This doc defines the full state machine, the blink patterns, and the rules for switching between "status mode" and "HomeKit mode."

## Modes

The firmware has exactly two mutually exclusive modes for LED output:

- **Status mode** — the LED state manager drives both LEDs according to the pattern for the current lifecycle state. HomeKit writes are accepted and stored, but not reflected on the LEDs.
- **HomeKit mode** — the LEDs are driven directly by the `On` characteristic of their respective Lightbulb services. Entered only when HomeSpan reports a paired, connected state. Exited immediately on any status change that takes us out of the paired state.

On entry to HomeKit mode, the LEDs adopt whatever the last-stored `On` values were from each Lightbulb service.

## State table

All blink patterns are **non-blocking** — implemented with `millis()`-based timing in the state manager, not `delay()`. Both LEDs share a common time base so synchronized patterns look clean.

| State | Trigger (HomeSpan status) | LED 1 (GPIO 16) | LED 2 (GPIO 17) | Purpose |
|-------|---------------------------|-----------------|-----------------|---------|
| `BOOT` | firmware start, before `homeSpan.begin()` completes | On for 500 ms, then off | On for 500 ms, then off | Power-on self-test: confirms both LEDs are wired correctly |
| `PROVISIONING` | `HS_WIFI_NEEDED` (no Wi-Fi credentials stored) | Synchronized slow blink: 1 Hz, 50% duty (500 ms on, 500 ms off) | Synchronized — same phase as LED 1 | "I'm waiting for you to set up Wi-Fi" |
| `CONNECTING` | `HS_WIFI_CONNECTING` | 2 Hz, 50% duty, in **anti-phase** with LED 2 (on when LED 2 is off) | 2 Hz, 50% duty, anti-phase with LED 1 | Alternating pattern clearly reads as "working on it" |
| `PAIRING` | `HS_PAIRING_NEEDED` (Wi-Fi up, no HomeKit controller paired) | Brief synchronized blip: 50 ms on, 1950 ms off (2-second period) | Same phase as LED 1 | Minimal activity, clearly "alive but waiting for you" |
| `NORMAL` (HomeKit mode) | `HS_PAIRED` | Driven by `On` characteristic of Front Gate service | Driven by `On` characteristic of Back Gate service | Normal operation. LEDs obey Home. |
| `RECONNECTING` | Wi-Fi loss after having been paired | Double-blink every 2 s: 100 ms on, 100 ms off, 100 ms on, 1700 ms off | Same phase as LED 1 | Distinctive from every other pattern — tells you at a glance "I lost network" |
| `ERROR` | Unrecoverable fault (failed HomeSpan init, filesystem error, etc.) | Continuous rapid strobe: 10 Hz, 50% duty | Same phase as LED 1 | Unambiguous failure indication; prompts a reset |

## Pattern design rationale

Each pattern is deliberately distinguishable from the others at a glance from ~2 meters away in a dim hallway:

- **Off** = normal + both gates closed (the desired state every night)
- **On (one or both)** = normal + at least one gate open (action required)
- **Slow sync blink (1 Hz)** = needs Wi-Fi setup (rare, once per device lifetime)
- **Fast alternating (2 Hz, out of phase)** = connecting, should resolve in seconds
- **Short blip every 2 s** = waiting for HomeKit pairing
- **Double-blink every 2 s** = Wi-Fi lost; device is trying to reconnect
- **Rapid strobe** = something is wrong, reset the device

No two patterns share a rate and duty. The double-blink of `RECONNECTING` is specifically chosen to not be confusable with `CONNECTING` (which is continuous alternating) or `PAIRING` (which is a single brief blip).

## State transitions

HomeSpan emits status changes through the callback registered with `homeSpan.setStatusCallback()`. The state manager:

1. Receives the new `HS_STATUS` value.
2. Maps it to one of the states above.
3. Resets its pattern timer (so a new pattern starts cleanly from t=0 rather than in the middle of a cycle).
4. If entering `NORMAL`, reasserts the last-stored `On` values from both Lightbulb services onto the LEDs.
5. If leaving `NORMAL`, captures the current `On` values (so they can be restored on re-entry).

Entry into `ERROR` should be sticky — don't auto-recover, since the condition is by definition unrecoverable. Log to Serial and hold the strobe pattern until the user resets.

## Implementation notes for the plan

- A single `update()` method on the state manager, called from `loop()` on every iteration, owns both LED outputs. It reads the current state, computes the pattern phase from `millis()`, and writes `digitalWrite()` for each GPIO. This keeps LED control in one place and makes status/HomeKit mode arbitration trivial.
- The Lightbulb `On` characteristic update handlers **do not** directly call `digitalWrite()`. They update a stored "desired" boolean on the state manager. In HomeKit mode, `update()` reflects those booleans on the LEDs; in any other mode, the booleans are stored but not reflected.
- Use `unsigned long` for `millis()` timestamps and handle rollover correctly (compare deltas with subtraction, not absolute values).

## Testing the state machine

Every state above should be reachable for manual inspection:

- `BOOT` — power cycle
- `PROVISIONING` — flash a clean build with no stored Wi-Fi creds, or use HomeSpan's CLI to wipe them
- `CONNECTING` — observed briefly during normal startup with valid creds
- `PAIRING` — after first successful Wi-Fi connect on a fresh device, before pairing in Home
- `NORMAL` — after pairing completes
- `RECONNECTING` — turn off Wi-Fi router, or block the ESP32's MAC, while paired
- `ERROR` — harder to force; plan should call this out as "test by deliberately breaking something" rather than assuming a clean path
