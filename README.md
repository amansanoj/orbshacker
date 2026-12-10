# Discord Quest Completer (Orion)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE.md)
[![Platform: macOS & Windows](https://img.shields.io/badge/Platform-macOS%20%7C%20Windows-blue.svg)](#)
[![Discord Client](https://img.shields.io/badge/Discord-Desktop%20Console-5865F2?logo=discord&logoColor=white)](#)

An in-client Discord Quest automation script that runs directly inside the Discord desktop client developer console on **macOS** and **Windows**.

No fake executable binaries (`.exe`) or background spoofers are created on disk. All quest progress is handled in-memory by patching Discord's internal stores and dispatching native API payloads.

<p align="center">
  <img src="./assets/preview.jpg" alt="Orion Discord Quest Completer Interface" width="380" />
</p>

---

## Features

- **Parallel Game Quest Execution**: Runs multiple game quests concurrently (default concurrency: 15, configurable in settings) instead of sequentially.
- **Supports All 5 Discord Quest Types**:
  - **Play Game (`PLAY_ON_DESKTOP`)**: Patches Discord's internal `RunningGameStore` with target Application IDs so Discord emits native heartbeats.
  - **Stream Game (`STREAM_ON_DESKTOP`)**: Simulates an active broadcast stream.
  - **Watch Video (`WATCH_VIDEO`)**: Sends completion payloads to `/quests/{id}/video-progress`.
  - **Activity Quests (`PLAY_ACTIVITY`)**: Simulates participation in voice activities.
  - **In-Activity Achievements (`ACHIEVEMENT_IN_ACTIVITY`)**: Fulfills milestone criteria via the Discord Says OAuth flow (requires `tools/orion-relay.mjs`).
- **Lifecycle Automation**:
  - **Auto-Enroll**: Discovers and accepts available quests.
  - **Auto-Claim**: Claims rewards upon completion, with manual retry support if claiming fails or requires verification.
  - **Quest Availability Refresh**: Manual refresh reads Discord's local `QuestStore` without extra server requests; automatic discovery runs on a four-hour cadence.
  - **Audio Notifications**: Plays a completion chime when quests finish (toggleable in settings).
- **In-Client UI**:
  - Modal interface with real-time progress bars, quest selection checkboxes, reward filters, and a settings drawer.
  - Minimize to a floating `[Orion]` pill or toggle with `Shift + .` (`>`).
  - Direct navigation to Discord's `/quest-home` tab.

---

## Quick Start

### 1. Enable Discord DevTools (One-Time Setup)

Run the included helper script:

```bash
python3 enable_devtools.py
# or
bun run devtools
```

Or enable it manually by adding `"DANGEROUS_ENABLE_DEVTOOLS_ONLY_ENABLE_IF_YOU_KNOW_WHAT_YOURE_DOING": true` to your Discord `settings.json`:

- **macOS**: `~/Library/Application Support/discord/settings.json`
- **Windows**: `%APPDATA%\discord\settings.json`

Restart Discord completely (`Cmd + Q` on macOS, or quit from the System Tray on Windows) after updating `settings.json`.

### 2. Start the Local Relay (Optional, for `ACHIEVEMENT_IN_ACTIVITY`)

`PLAY_ON_DESKTOP`, `STREAM_ON_DESKTOP`, `WATCH_VIDEO`, and `PLAY_ACTIVITY` quests run directly in the Discord console. `ACHIEVEMENT_IN_ACTIVITY` quests authenticate against `*.discordsays.com`, which Discord's Content Security Policy (CSP) blocks from the main console context.

If you are running `ACHIEVEMENT_IN_ACTIVITY` quests, start the local relay before running the script:

```bash
bun run relay
# or
node tools/orion-relay.mjs
```

Orion automatically detects the relay at `http://127.0.0.1:43210` and proxies the `*.discordsays.com` authorization and progress calls through localhost.

### 3. Run the Script in Discord

1. Open the **Discord Desktop App**.
2. Open Developer Tools:
   - **macOS**: `Cmd + Option + I`
   - **Windows / Linux**: `Ctrl + Shift + I`
3. Open the **Console** tab.
4. Copy the contents of [`quest_script.js`](./quest_script.js), paste it into the console, and press `Enter`.
5. Select your quests in the Orion modal and click **Start**.

---

## Comparison

| Feature                           | In-Client Script (`quest_script.js`) | Legacy External `.exe` Spoofers |
| :-------------------------------- | :----------------------------------: | :-----------------------------: |
| **macOS Support**                 |                 Yes                  |        No (Windows only)        |
| **Parallel Game Tasks**           |     Yes (default 15 concurrent)      |         No (sequential)         |
| **Video Quest Speed**             |         Instant (~1 second)          |          Not supported          |
| **Unlisted Executable Games**     |         Supported via App ID         |  Fails without `.exe` mapping   |
| **Activity & Achievement Quests** |     Supported (via local relay)      |          Not supported          |
| **Disk Clutter**                  |        None (in-memory only)         |    Creates fake `.exe` files    |
| **Auto-Claim Rewards**            |              Supported               |             Manual              |

---

## Project Structure

```text
orbshacker/
├── quest_script.js             # Self-contained Discord console quest completer
├── enable_devtools.py          # Cross-platform utility to enable Discord DevTools
├── package.json                # Bun scripts (test, relay, devtools) and metadata
├── tools/
│   └── orion-relay.mjs         # Localhost proxy for ACHIEVEMENT_IN_ACTIVITY quests
├── tests/
│   └── quest_refresh.test.js   # Unit tests for quest availability refresh
├── assets/
│   └── preview.jpg             # Orion UI preview screenshot
├── .agents/
│   ├── agents.md               # Operating standards and agent directives
│   └── project-context.md      # Architecture and component overview
├── CONTRIBUTING.md             # Contribution guidelines
├── LICENSE.md                  # MIT License
└── README.md                   # Project documentation
```

---

## Testing

Run the test suite with Bun:

```bash
bun test
```

---

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for development standards and contribution guidelines.

---

## License

This project is licensed under the [MIT License](./LICENSE.md).

---

## Disclaimer

This tool interacts with Discord client internals and is provided strictly for educational purposes and protocol research. Use in compliance with applicable terms of service.
