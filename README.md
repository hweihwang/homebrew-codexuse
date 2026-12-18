# CodexUse for Homebrew

Install [CodexUse 8](https://codexuse.com) (free) on an Apple Silicon Mac:

```bash
brew install --cask hweihwang/codexuse/codexuse
```

Update it with Homebrew:

```bash
brew update
brew upgrade --cask codexuse
```

CodexUse 8 turns your Apple Silicon Mac into a personal Codex software factory: a decision-first Desk with Captain docked beside it, live parallel Codex worker Sessions in isolated git worktrees, and a local Account Pool for the ChatGPT accounts you own (Stay until limit, Most headroom, or Priority order).

Requires macOS 13 or later on Apple Silicon (M1 or newer). Install the built-in `codexuse` CLI from **Settings (⌘,) → General** (`codexuse status --json`, `codexuse pool status`, `codexuse guide`).

`brew uninstall --zap --cask codexuse` also removes the app's settings, Desk state, saved pool accounts, and logs from this Mac.

[Website](https://codexuse.com) · [Docs](https://codexuse.com/docs/) · [Release notes](https://codexuse.com/releases/) · [Issues](https://github.com/hweihwang/codexuse-desktop-releases/issues) · Independent, not affiliated with OpenAI.
