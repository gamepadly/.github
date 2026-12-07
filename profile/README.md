# Gamepadly

Open-source controller and haptics tools for the web and Windows, and the stack behind [gamepadly.com](https://gamepadly.com).

## Projects (MIT)

- **[gamepadly-sdk](https://github.com/gamepadly/gamepadly-sdk)** ([npm](https://www.npmjs.com/package/@gamepadly/sdk) · [Docs](https://gamepadly.com/sdk)) — Zero-dependency TypeScript SDK for cross-brand controller input, PS5 adaptive triggers, Switch Pro HD Rumble, Xbox impulse triggers, and haptics in web games. Built for developers and AI coding agents.
- **[gamepadly-desktop](https://github.com/gamepadly/gamepadly-desktop)** ([Overview](https://gamepadly.com/desktop) · [Releases](https://github.com/gamepadly/gamepadly-desktop/releases/latest)) — Windows tray companion for PC controllers, starting with wireless Bluetooth LE and USB-C Switch 2 Pro support (6-axis gyro, dual-band HD Rumble) for Steam, emulators, and web testers. Preserves console pairing.
- **[gamepadly-link](https://github.com/gamepadly/gamepadly-link)** ([Overview](https://gamepadly.com/link) · [Releases](https://github.com/gamepadly/gamepadly-link/releases/latest)) — Optional ~164 KB Windows tray companion (user-mode WASAPI) for DualSense 4-channel audio: controller speaker plus left/right voice-coil haptics. Open protocol, forkable.

## Try it in your browser

- [SDK examples](https://gamepadly.com/sdk/examples) — single HTML files, no build step, with a simulation mode if no controller is nearby
- [Online gamepad tester](https://gamepadly.com) — 0% deadzone stick drift, 360° circularity, button bounce
- [Haptic mini-games](https://gamepadly.com/mini-games)

## Principles

- Never writes controller firmware, NVRAM, or pairing tables. Hardware reads are read-only; writes are volatile runtime output reports.
- Resets triggers and rumble motors on disconnect, app exit, or page close.
- Loopback-only local companions. Web pages never contact localhost on page load — connections only start from a user click.