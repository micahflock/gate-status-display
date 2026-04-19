# Ultraplan prompt

Copy the block below and send it with `/ultraplan` from the Claude Code CLI,
after committing and pushing the rest of this repo to GitHub.

---

Plan the implementation of the Gate Status Display firmware described in this repository. Read `CLAUDE.md`, `docs/hardware.md`, `docs/homekit-behavior.md`, and `docs/led-states.md` before drafting — they define the requirements, the hardware constraints, and the LED state machine you must match. Also look at `platformio.ini` to confirm the build environment; do not plan to change it.

I want the plan back structured as:

1. **Implementation outline** — the ordered list of files you'll create under `src/`, what each one is responsible for, and the shape of the main `loop()`. Name the HomeSpan primitives you'll use (`homeSpan.begin`, `homeSpan.poll`, `homeSpan.setStatusCallback`, `SpanAccessory`, `Service::LightBulb`, `Service::AccessoryInformation`, `Characteristic::On`, `Characteristic::Identify`, etc.) and briefly justify each choice against the requirements in `docs/`.

2. **LED state machine** — how the physical LED output is arbitrated between status mode and HomeKit mode, covering every state in `docs/led-states.md`. Show the concrete algorithm for generating each non-blocking blink pattern from `millis()`, how state transitions reset pattern phase, and how HomeKit `On` writes are stored during status mode and restored on return to HomeKit mode.

3. **Wi-Fi and HomeKit lifecycle** — what setup runs on first boot, how provisioning works, how the device behaves through each `HS_STATUS` value, how it recovers from Wi-Fi loss, and what happens if the user removes and re-pairs the accessory. Map each HomeSpan status value to the state it triggers in our state machine.

4. **Testing approach** — how I verify this works. Which behaviors can be tested from serial logs alone, which require actually pairing to Home on an iPhone, and what manual checks I should run to confirm each of the seven LED states. Flag any state that's hard to force and suggest how to force it.

5. **Risks and unknowns** — anything you're less than confident about: HomeSpan API behavior, PlatformIO quirks, HomeKit edge cases, DOIT DevKit V1-specific gotchas, or library-version compatibility. For each, say what you'd do to resolve it (a doc to fetch, a quick test to run, a question to ask me).

6. **Open questions for me** — ambiguities in the requirements I should resolve before you execute.

Treat everything outside `src/` as already settled. The repo is scaffolded, the docs are authoritative, `platformio.ini` is committed and should not be changed without flagging it as a question. Do not plan for any of the non-goals listed in `CLAUDE.md`.

Ask clarifying questions before drafting if anything in the docs is ambiguous or internally inconsistent.
