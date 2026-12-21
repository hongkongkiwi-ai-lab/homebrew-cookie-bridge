# Homebrew Tap for `cookie-bridge`

[![Auto-Update Formula](https://github.com/hongkongkiwi-ai-lab/homebrew-cookie-bridge/actions/workflows/auto-update.yml/badge.svg)](https://github.com/hongkongkiwi-ai-lab/homebrew-cookie-bridge/actions/workflows/auto-update.yml)
[![Formula CI](https://github.com/hongkongkiwi-ai-lab/homebrew-cookie-bridge/actions/workflows/test-formula.yml/badge.svg)](https://github.com/hongkongkiwi-ai-lab/homebrew-cookie-bridge/actions/workflows/test-formula.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-0e9488.svg)](https://github.com/hongkongkiwi-ai-lab/cookie-bridge/blob/main/LICENSE)

Official Homebrew tap for [`hongkongkiwi-ai-lab/cookie-bridge`](https://github.com/hongkongkiwi-ai-lab/cookie-bridge) — move browser logins between Chromium, Firefox, and AI browsers as a CLI and MCP server.

---

## Installation

```bash
brew tap hongkongkiwi-ai-lab/cookie-bridge
brew install cookie-bridge
```

Or in a single command:

```bash
brew install hongkongkiwi-ai-lab/cookie-bridge/cookie-bridge
```

Install the latest commit directly from `main`:

```bash
brew install --HEAD hongkongkiwi-ai-lab/cookie-bridge/cookie-bridge
```

### Upgrade & Uninstall

```bash
brew update && brew upgrade cookie-bridge
brew uninstall cookie-bridge
```

---

## Supported Platforms

| Platform | Binary |
|---|---|
| macOS Apple Silicon (`aarch64-apple-darwin`) | `cookie-bridge` |
| macOS Intel (`x86_64-apple-darwin`) | `cookie-bridge` |
| Linux ARM64 (`aarch64-unknown-linux-gnu`) | `cookie-bridge` |
| Linux x86_64 (`x86_64-unknown-linux-gnu`) | `cookie-bridge` |

---

## Quick Usage After Install

```bash
cookie-bridge --version
cookie-bridge browsers
cookie-bridge doctor
```

---

## Automatic Release Updates

This tap stays synchronized with releases from [`hongkongkiwi-ai-lab/cookie-bridge`](https://github.com/hongkongkiwi-ai-lab/cookie-bridge):

```
Tag vX.Y.Z pushed to hongkongkiwi-ai-lab/cookie-bridge
   │
   ▼
release.yml builds macOS, Linux, and Windows tarballs + SHA256SUMS
   └── Sends `repository_dispatch` (event_type: release-published) if HOMEBREW_TAP_TOKEN is set
          │  (plus 6-hour scheduled fallback check in auto-update.yml)
          ▼
scripts/update-formula.rb
   ├── Fetches release metadata + SHA256SUMS
   ├── Renders Formula/cookie-bridge.rb for all 4 macOS/Linux targets
   ├── Verifies Ruby syntax (`ruby -c`)
   └── Commits & pushes to `main` (verified by test-formula.yml)
```

- **Zero-config:** `auto-update.yml` polls every 6 hours using GitHub's built-in `GITHUB_TOKEN`.
- **Instant on release (optional):** Add a fine-grained PAT with `contents: write` on `hongkongkiwi-ai-lab/homebrew-cookie-bridge` as repository secret `HOMEBREW_TAP_TOKEN` in `hongkongkiwi-ai-lab/cookie-bridge`.
- **Manual sync:** Run `ruby scripts/update-formula.rb [tag]` or trigger **Auto-update Formula** from the Actions tab.

---

## License

MIT — same as [`cookie-bridge`](https://github.com/hongkongkiwi-ai-lab/cookie-bridge/blob/main/LICENSE).
