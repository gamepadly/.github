# Gamepadly

Open-source controller and haptics tools for the web, and the stack behind [gamepadly.com](https://gamepadly.com).

## Projects (MIT)

| Repository | Package | What it does |
| :--- | :--- | :--- |
| **[gamepadly-sdk](https://github.com/gamepadly/gamepadly-sdk)** | [`@gamepadly/sdk`](https://www.npmjs.com/package/@gamepadly/sdk) | Zero-dependency TypeScript SDK that adds cross-brand controller input, PS5 adaptive triggers, Switch Pro HD Rumble, Xbox impulse triggers, and haptics to web games. Built for developers and AI coding agents. [Docs](https://gamepadly.com/sdk) |
| **[gamepadly-link](https://github.com/gamepadly/gamepadly-link)** | [Releases](https://github.com/gamepadly/gamepadly-link/releases/latest) | Optional Windows tray companion (~164 KB, user-mode WASAPI) for DualSense 4-channel audio: controller speaker plus left/right voice-coil haptics. Open protocol, forkable. |

## Try it in your browser

- [SDK examples](https://gamepadly.com/sdk/examples): single HTML files, no build step, with a simulation mode if no controller is nearby
- [Online gamepad tester](https://gamepadly.com): 0% deadzone stick drift, 360° circularity, button bounce
- [Haptic mini-games](https://gamepadly.com/mini-games)

## Principles

- Never writes controller firmware or NVRAM. Hardware reads are read-only; writes are volatile runtime output reports.
- Resets triggers and motors when a page closes.
- Never contacts localhost on page load. Companion connections only start from a user click.