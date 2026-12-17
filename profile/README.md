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
  Free PC controller toolkit, online gamepad tester, and MIT open-source tools for Windows and the web at <a href="https://gamepadly.com"><strong>gamepadly.com</strong></a>.
</p>

## Projects (MIT)

| Repository | What it does | Links |
| :--- | :--- | :--- |
| **[gamepadly-desktop](https://github.com/gamepadly/gamepadly-desktop)** | Free Windows 10/11 app for Switch 2 Pro, Switch Pro, and Joy-Con 2 (L + R) over native Bluetooth or USB-C: Xbox 360 (XInput) and Switch Pro hot-swap for Steam, non-Steam PC games, and emulators, plus Joy-Con 2 wireless optical mouse, 6-axis motion, HD Rumble, and anti-cheat auto-release. | [Overview](https://gamepadly.com/desktop) · [Latest Release](https://github.com/gamepadly/gamepadly-desktop/releases/latest) |
| **[gamepadly-link](https://github.com/gamepadly/gamepadly-link)** | Optional (`< 200 KB`) pure user-mode WASAPI Windows tray tool for PS5 DualSense and DualSense Edge USB speaker audio and 4-channel voice-coil haptics. | [Overview](https://gamepadly.com/link) · [Latest Release](https://github.com/gamepadly/gamepadly-link/releases/latest) |
| **[gamepadly-sdk](https://github.com/gamepadly/gamepadly-sdk)** | Zero-dependency TypeScript SDK powering gamepadly.com: Gamepad API and WebHID input, stick drift and circularity diagnostics, PS5 adaptive triggers, Xbox impulse triggers, Switch Pro HD Rumble, and mobile handheld controls. | [Docs](https://gamepadly.com/sdk) · [npm](https://www.npmjs.com/package/@gamepadly/sdk) · [llms.txt](https://gamepadly.com/sdk/llms.txt) |

## Try in your browser

- **[Online gamepad tester](https://gamepadly.com/)** - check buttons, triggers, and rumble, plus dedicated tools for [0% deadzone stick drift & 360° circularity](https://gamepadly.com/stick-drift-test) and [polling rate & jitter](https://gamepadly.com/controller-polling-rate-test)
- **Model-specific testers** - [PS5 DualSense](https://gamepadly.com/ps5-controller-tester) (adaptive triggers, touchpad, speaker & mic), [Xbox](https://gamepadly.com/xbox-controller-tester) (4-motor trigger rumble), and [Switch Pro](https://gamepadly.com/switch-pro-controller-tester) (HD Rumble & 6-axis motion)
- **[PC controller guides](https://gamepadly.com/guides)** - model-specific troubleshooting for PS5 DualSense, Xbox, Switch Pro, Switch 2 Pro, and Joy-Con 2
- **[Controller mini games](https://gamepadly.com/mini-games)** & **[SDK live examples](https://gamepadly.com/sdk/examples)** - zero-install browser games and standalone `@gamepadly/sdk` HTML demos

## Principles

- **Read-only hardware safety**: Never writes controller firmware, NVRAM, or console pairing tables.
- **Clean hardware reset**: Resets triggers, rumble, and lightbars on disconnect, sleep, exit, or page close.
- **Loopback-only, zero silent probing**: Local Windows tools bind strictly to `127.0.0.1`, and web pages never contact localhost on load.
