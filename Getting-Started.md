# Getting Started

## Installation

### Option 1: Download Release

1. Download [ClipStash.app.zip](https://github.com/kiku-jw/ClipStash/releases/latest/download/ClipStash.app.zip)
2. Extract the zip
3. **Run in Terminal:** `xattr -cr ~/Downloads/ClipStash.app`
4. Move to `/Applications` and launch

> **Why xattr?** macOS Gatekeeper blocks apps not signed with Apple Developer ID ($99/year). The `xattr` command removes the quarantine flag. ClipStash is open-source — [verify the code](https://github.com/kiku-jw/ClipStash).

### Option 2: Build from Source

```bash
git clone https://github.com/kiku-jw/ClipStash.git
cd ClipStash
open ClipStash.xcodeproj
```

Press `⌘B` to build, `⌘R` to run.

---

## First Launch

1. ClipStash appears in your **menu bar** (clipboard icon)
2. Click the icon to open the clipboard history
3. Everything you copy will now be saved

---

## Basic Usage

| Action | Shortcut |
|--------|----------|
| Open history | Click menu bar icon |
| Navigate | `↑` / `↓` |
| Copy item | `Enter` or single-click |
| Search | `⌘F` or just start typing |
| Delete item | `⌘⌫` |
| Pin/unpin | `⌘P` |
| View full content | Double-click |

---

## Tips

- **Pin important clips** — they survive cleanup and stay at top
- **Use search** — FTS5 finds items instantly even with thousands of clips
- **Export for NotebookLM** — Settings → Export tab → auto-splits to ~180KB files
