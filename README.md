# PlatformSpoofer (Equicord & Vencord User Plugin)

A Discord user plugin for **Equicord** and **Vencord** that adds a platform switcher button directly next to your **Mic** and **Deafen** controls in the Discord User Area. Built and maintained by **aricxoo**.

## Overview & How It Works

Unlike simple UI tweaks, changing how a Discord session identifies itself requires sending an `OP 2 (IDENTIFY)` Gateway payload with platform-specific client properties (`os`, `browser`, `device`, and `browser_user_agent`).

PlatformSpoofer splits this cleanly across two layers:

1. **Renderer Layer (`index.tsx` & `settings.ts`)**:
   - Registers a `UserAreaButton` via Equicord/Vencord's `UserAreaAPI` right beside your Mic and Deafen icons.
   - Renders the device picker menu through `ReactDOM.createPortal(..., document.body)` with fixed viewport-clamped positioning so the popup is never clipped by Discord's User Area container.
   - Listens to Discord's Flux events (`CONNECTION_OPEN`, `CONNECTION_CLOSED`, `LOGOUT`) to manage session state safely.
2. **Main-Process Native Layer (`native.ts`)**:
   - Runs in Electron's Node.js main process via `VencordNative.pluginHelpers.PlatformSpoofer`.
   - Opens a lightweight TLS WebSocket (`wss://gateway.discord.gg/?v=9&encoding=json`) with platform-matched `User-Agent` headers, handles `OP 10 (HELLO)` heartbeats (`OP 1`), and sends `OP 2 (IDENTIFY)` for the selected platform without restarting or reloading your main Discord client.

## Supported Platforms

| Key | Display Name | Spoofed `os` | Spoofed `browser` | Spoofed `device` |
|---|---|---|---|---|
| `default` | Default (Native) | Native | Native | Native |
| `web` | Discord Web (Chrome) | `Windows` | `Discord Web` | `""` |
| `ios` | iOS (iPhone) | `iOS` | `Discord iOS` | `iPhone17,1` |
| `android` | Android (Pixel 9) | `Android` | `Discord Android` | `Pixel 9` |
| `xbox` | Xbox Series X | `Console` | `Discord Embedded` | `Xbox Series X` |
| `playstation` | PlayStation 5 | `Console` | `Discord Embedded` | `PlayStation 5` |
| `vr` | VR Headset | `Console` | `Discord VR` | `Quest 3` |

## Features

- **One-Click User Area Menu**: Open the full device list right from the bottom-left User Area without opening settings.
- **No Client Restart Needed**: Switching devices connects/updates the background Gateway session without reloading Discord or dropping your voice call.
- **Portal-Rendered Menu**: Escapes User Area `overflow: hidden` clipping so every platform row and status footer is always visible.
- **Safe Lifecycle Guards**:
  - Automatically disconnects and resets to `Default (Native)` on `LOGOUT` or Gateway `4004` authentication failures.
  - `autoConnectOnStartup` is off by default so you never get trapped in a startup login loop.
- **Standalone Python Reference (`spoof.py`)**: Included in the repository for standalone multi-platform Gateway testing via `discord.py-self`.

## Installation (Equicord / Vencord)

1. Clone this repository:
   ```bash
   git clone https://github.com/aricxooo/Platform-Spoofer-Discord.git
   ```
2. Create the plugin folder inside your Equicord or Vencord source tree:
   ```text
   src/userplugins/platformSpoofer/
   ```
3. Copy these three files into `src/userplugins/platformSpoofer/`:
   - `index.tsx`
   - `settings.ts`
   - `native.ts`
4. Build Equicord or Vencord:
   ```bash
   pnpm build
   ```
5. **Fully quit and reopen Discord** (close it completely from the system tray as well, because `native.ts` runs in Electron's main process and is not reloaded by `Ctrl+R`).
6. Go to **Settings -> Equicord (or Vencord) -> Plugins** and enable **PlatformSpoofer**.

## Usage Guide

1. Look at the bottom-left **User Area** next to your **Mic** and **Deafen** icons to find the **PlatformSpoofer** device icon.
2. **Click the icon** to open the **Spoof Platform** popup menu.
3. **Select any platform** (`Discord Web`, `iOS`, `Android`, `Xbox Series X`, `PlayStation 5`, or `VR Headset`) to start spoofing immediately.
4. The icon highlights when a spoofed platform is active and shows the active platform name on hover.
5. Click **Default (Native)** at any time to disconnect the spoof session and return to normal.

## Plugin Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| `platform` | Select | `default` | Currently selected Discord platform identity. |
| `showToastNotification` | Boolean | `true` | Shows a toast notification when switching platforms. |
| `resetOnLogout` | Boolean | `true` | Automatically disconnects and resets to `default` on `LOGOUT` or `4004`. |
| `autoConnectOnStartup` | Boolean | `false` | Automatically reconnects the last spoofed platform when Discord starts. |

## Project Structure

```text
.
├── index.tsx       # Renderer UI button (UserAreaAPI), portal popup, and Flux lifecycle
├── settings.ts     # Equicord/Vencord plugin settings definition
├── native.ts       # Main-process Node.js TLS WebSocket Gateway handler
├── spoof.py        # Standalone Python multi-platform script (reference)
├── README.md       # Project documentation
├── LICENSE         # MIT License
└── .gitignore      # Ignores local configs, build outputs, and caches
```

## Troubleshooting

- **Button does not appear**: Ensure `UserAreaAPI` is enabled and that you rebuilt with `pnpm build`.
- **Native helper error / not switching**: Make sure `native.ts` is inside `src/userplugins/platformSpoofer/` and that you fully quit and reopened Discord (not just `Ctrl+R`).
- **Logged out (`4003` / `4004`)**: Discord's servers actively validate Desktop tokens against non-Desktop `IDENTIFY` payloads. If a session is rejected, `PlatformSpoofer` resets to `default` automatically. Keep `autoConnectOnStartup` set to `false` and log back in cleanly before trying again.

## Disclaimer

This project is provided for **educational and research purposes only**. Spoofing client identification or opening non-standard Gateway connections may violate [Discord's Terms of Service](https://discord.com/terms) and may cause Discord's servers to invalidate your session token (`4003` / `4004`). Use at your own risk.

## Author

- **aricxoo** ([GitHub](https://github.com/aricxooo))

## License

This project is licensed under the [MIT License](LICENSE).
