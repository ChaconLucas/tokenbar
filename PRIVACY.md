# TokenBar Privacy Policy

**Effective date:** December 18, 2026

TokenBar is an open-source app (MIT) that shows your AI usage limits. It has no accounts, no analytics, no ads and no telemetry. The developer does not run any server for TokenBar and receives none of your data.

## What TokenBar reads

Only on your computer, and only to show usage limits:

- **Claude Code:** the usage limits Claude Code passes to its statusline. TokenBar installs a small script (`~/.tokenbar/claude-tee.*`) that saves a copy and then runs your original statusline unchanged.
- **Codex:** the latest usage-limit event in `~/.codex/sessions`. Only the limit numbers are kept.
- **Windsurf:** the usage stored in the editor's local state database.
- **Optional, off by default:** your Claude Code login (to ask Anthropic for the account's limits), your GitHub CLI token (Copilot), the local logins of Gemini CLI, Cursor, Amp or Factory Droid, and API keys you paste in Settings (GLM, MiniMax, Kimi, OpenRouter…).
- **Any AI you add yourself** as a JSON file in `~/.tokenbar/providers/`.

TokenBar never reads or sends your code, prompts or conversations. What it keeps is a usage snapshot: for each AI, the percentage used per limit window, when it resets, and when it was read.

## What it stores

All in `~/.tokenbar` (`%USERPROFILE%\.tokenbar` on Windows), on your computer:

- `snapshot.json`: the latest usage snapshot, overwritten on every refresh (no history is kept).
- `claude.json`: the latest copy from Claude Code's statusline.
- `desktop-pairing.json`: the pairing key and, if you set one, your server address.
- `connectors.json`: which optional connectors are on and the API keys you pasted (on the Mac, keys are kept in the Keychain instead).
- Small settings files (language, local API, webhook).

When you connect Claude Code, TokenBar also changes the `statusLine` entry in `~/.claude/settings.json`, keeping a backup.

## Where it sends data

- **Your AI providers:** an optional login or API key is sent only to the provider it belongs to (for example, the Claude Code login only to Anthropic, the GitHub token only to GitHub), to read your limits.
- **Paired phones and watches:** on your local Wi-Fi, the computer answers only devices that present the pairing key (shared through the QR code). Anyone holding that QR code can see your numbers, so don't post it.
- **Your own server (optional):** if you set a server address, the computer sends the usage snapshot to it. This is a server you deploy and control yourself (Cloudflare Worker + D1, code in `server/`). It stores only the SHA-256 hash of the key, never the key itself, and the latest snapshot.
- **A webhook (optional):** if you set one, it receives a message when a limit crosses 80% or 95% or resets.
- **Local API:** listens on 127.0.0.1 only; nothing outside your computer can reach it.
- **Updates:** the app checks GitHub Releases for a new version (about every 6 hours). This is a regular request to GitHub and sends none of your usage data.

## How long it is kept

- The snapshot on your computer and on your server is replaced on every refresh; only the latest one exists.
- Everything stays until you delete it. Nothing expires automatically.
- Phone and watch apps keep only the last numbers they received, on the device.

## How to delete it

1. In the app, disconnect Claude Code: it restores your original statusline and deletes `claude.json`.
2. Turn off any optional connectors you enabled.
3. Uninstall TokenBar, then delete the `~/.tokenbar` folder (`%USERPROFILE%\.tokenbar` on Windows). Uninstalling alone may leave this folder in place.
4. To cut off paired devices, renew the pairing key in the app, or uninstall the phone and watch apps (this also deletes what they stored).
5. If you set up a server, delete its row with `wrangler d1`, or delete the Worker and its database.

## Changes and contact

Changes to this policy are published in this file, and its history is public on GitHub. Questions: open an issue at https://github.com/ChaconLucas/tokenbar/issues. Security problems: see [SECURITY.md](SECURITY.md).
