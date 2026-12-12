<p align="center">
  <a href="https://gamepadly.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://gamepadly.com/brand/gamepadly-lockup-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="https://gamepadly.com/brand/gamepadly-lockup-light.svg" />
      <img src="https://gamepadly.com/brand/gamepadly-lockup-light.svg" alt="Gamepadly" height="44" />
    </picture>
  </a>
</p>

<p align="center">
  Open-source controller and haptics tools for the web and Windows — the stack behind <a href="https://gamepadly.com"><strong>gamepadly.com</strong></a>.
</p>

## Projects (MIT)

| Repository | What it does | Links |
| :--- | :--- | :--- |
| **[gamepadly-sdk](https://github.com/gamepadly/gamepadly-sdk)** | Zero-dependency TypeScript SDK for cross-brand input, PS5 adaptive triggers, Switch Pro HD Rumble, Xbox impulse triggers, and haptics in web games. | [Docs](https://gamepadly.com/sdk) · [npm](https://www.npmjs.com/package/@gamepadly/sdk) · [llms.txt](https://gamepadly.com/sdk/llms.txt) |
| **[gamepadly-desktop](https://github.com/gamepadly/gamepadly-desktop)** | Windows tray companion for PC controllers — starting with wireless BLE & USB-C Switch 2 Pro support (gyro, HD Rumble, GL/GR remapping) for Steam and emulators. | [Overview](https://gamepadly.com/desktop) · [Latest Release](https://github.com/gamepadly/gamepadly-desktop/releases/latest) |
| **[gamepadly-link](https://github.com/gamepadly/gamepadly-link)** | Optional `< 200 KB` user-mode WASAPI tray companion for DualSense 4-channel web audio (built-in speaker + left/right voice-coil haptics). | [Overview](https://gamepadly.com/link) · [Latest Release](https://github.com/gamepadly/gamepadly-link/releases/latest) |

## Try in your browser

- **[Online controller tester](https://gamepadly.com)** — 0% deadzone stick drift, 360° circularity, button bounce, triggers, and haptics
- **[SDK live examples](https://gamepadly.com/sdk/examples)** — single HTML files with built-in controller simulation
- **[Haptic mini-games](https://gamepadly.com/mini-games)** — zero-install browser demos built on `@gamepadly/sdk`

## Principles

- **Read-only hardware safety** — Never writes controller firmware, NVRAM, or pairing tables.
- **Clean hardware reset** — Resets triggers, rumble, and lightbars on disconnect, exit, or page close.
- **Loopback-only, zero silent probing** — Local companions bind strictly to `127.0.0.1`, and web pages never contact localhost on load.
