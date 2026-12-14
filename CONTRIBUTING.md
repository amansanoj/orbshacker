# Contributing to Discord Quest Completer (Orion)

Thank you for your interest in contributing. This project provides a zero-install Discord Quest automation suite running natively in Discord Desktop.

---

## Getting Started

1. **Fork the repository** on GitHub.
2. **Clone your fork**:

   ```bash
   git clone https://github.com/akm1311/orbshacker.git
   cd orbshacker
   ```

3. **Create a topic branch**:

   ```bash
   git checkout -b feature/your-feature-name
   ```

4. **Make your changes**:
   - Primary script: [`quest_script.js`](./quest_script.js) (JavaScript / Discord Webpack store patches)
   - Local relay: [`tools/orion-relay.mjs`](./tools/orion-relay.mjs) (Localhost CSP proxy for `ACHIEVEMENT_IN_ACTIVITY` quests)
   - Setup utility: [`enable_devtools.py`](./enable_devtools.py) (Python 3.10+)
   - Tests: [`tests/quest_refresh.test.js`](./tests/quest_refresh.test.js)
5. **Commit your changes**:

   ```bash
   git commit -m "feat: describe your change cleanly"
   ```

6. **Push to your fork and open a Pull Request**:

   ```bash
   git push origin feature/your-feature-name
   ```

---

## Development & Architecture Standards

### In-Client Console Script (`quest_script.js`)

- **Runtime**: Runs directly in Discord's Chromium/Electron developer console as a single self-contained file.
- **Language**: Modern ES6+ JavaScript (`"use strict"`).
- **Zero External Spoofing**: Do not introduce fake binary executables (`.exe`) or filesystem pollers. Automation must operate via Discord's internal stores (`RunningGameStore`, `QuestStore`, `FluxDispatcher`, `RestAPI`).
- **Safety & Privacy**: Never commit or log Discord tokens, authentication cookies, or personal system file paths.
- **Cross-Platform Compatibility**: Ensure features work identically on both macOS and Windows Discord Desktop clients.
- **CSP & DOM**: Keep styling CSP-safe and DOM manipulation clean.

### Toolchain & Testing

- **Run unit tests** using Bun:

  ```bash
  bun test
  ```

- **Verify script syntax** using Bun:

  ```bash
  bun build quest_script.js --no-bundle --outfile=/tmp/quest_script_check.js
  ```

---

## Pull Request Guidelines

1. **Run the test suite**: Ensure `bun test` passes before opening a PR.
2. **Test locally in Discord**: Verify your changes in Discord Desktop with DevTools enabled (`Ctrl + Shift + I` on Windows/Linux, `Cmd + Option + I` on macOS).
3. **Document changes**: Update [`README.md`](./README.md) or `.agents/` guidelines if you change configuration defaults, project structure, or supported quest types.
4. **Keep PRs atomic**: One feature, bug fix, or quest handler enhancement per PR.

---

## Reporting Issues

When reporting an issue, please provide:

- **Operating System**: (e.g., Windows 11, macOS Sequoia Apple Silicon)
- **Discord Version / Channel**: (Stable, PTB, or Canary)
- **Quest Name & Task Type**: (e.g., Play Game, Stream, Watch Video, Activity, In-Activity Achievement)
- **Console Log Output**: Redact any personal account tags or IDs before posting.
