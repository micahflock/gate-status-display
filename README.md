# Gate Status Display

A two-LED indicator for the state of my backyard gates, driven by Apple Home automations off existing contact sensors.

## What it is

An ESP32 DOIT DevKit V1 running HomeSpan firmware that exposes two HomeKit Lightbulb services. Apple Home automations flip the lights on and off based on contact-sensor state, so I can glance at the display near the back door before letting the dog out and see at a glance whether both gates are closed.

## Repo layout

- `CLAUDE.md` — project brief and conventions, loaded into Claude Code sessions
- `docs/` — detailed requirements (hardware, HomeKit behavior, LED state machine)
- `platformio.ini` — PlatformIO build configuration
- `src/` — firmware source (populated by the implementation plan)

## Build and flash

Install the PlatformIO VS Code extension, open this folder, plug in the board over micro-USB, and run:

```
pio run -t upload
pio device monitor
```

The HomeSpan setup code prints to the serial monitor. Add the device to Apple Home by entering that code, or via HomeSpan's serial CLI for Wi-Fi provisioning on first boot.

## HomeSpan default setup code

`466-37-726` — HomeSpan's library default. Change only if you understand HomeSpan's setup-code validation rules.
