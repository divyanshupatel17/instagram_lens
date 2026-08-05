# IGLens — Instagram Followers Cleaner

A free, open-source Chrome/Edge extension that lives in your browser **side panel**.
It shows who doesn't follow you back, who *you* don't follow back, and lets you
clean up safely — one account at a time, using only your own logged-in session.
Nothing leaves your computer.

> Repo: **https://github.com/divyanshupatel17/instagram_lens**

[![Stars](https://img.shields.io/github/stars/divyanshupatel17/instagram_lens?style=social)](https://github.com/divyanshupatel17/instagram_lens)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

<p align="center"><img src="extension/icons/icon128.png" width="96" alt="IGLens icon"></p>

> ⭐ **If IGLens helps you, please [star the repo](https://github.com/divyanshupatel17/instagram_lens)** — it helps others find it.

## Features

- **Side panel UI** — no popups, no new screens. Premium glassmorphism with
  **light & dark golden** themes.
- **Separate per-list sync** — load **Followers** and **Following** independently,
  up to a max you choose.
- **Mutual / non-mutual** badge on every account, verified reliably (followers via
  the GraphQL `followed_by_viewer` flag; following via `friendships/show`).
- **"Load only non-mutual"** mode — pull just the people you don't follow back
  (followers) or who don't follow you back (following).
- **Clean up safely** — remove followers or unfollow accounts one at a time, with a
  human-like randomized delay. Live progress shows how many were processed.
- **Keep list** — star anyone you never want to touch; they're excluded from actions.
- **Export** any list to a `.txt` file.
- **100% local** — your data is stored only in your browser. No servers, no tracking.

## Install

### From source (unpacked)

1. Download or clone this repo.
2. Open `chrome://extensions` (or `edge://extensions`).
3. Enable **Developer mode** (top-right).
4. Click **Load unpacked** and select the **`extension/` folder** (the one
   containing `manifest.json`).
5. Pin IGLens and click its icon while logged in to Instagram — the side panel opens.

### Chrome Web Store

Coming soon. A ready-to-upload `iglens.zip` is produced for submission (see
**Packaging** below).

## Usage

1. Open and log in to **instagram.com** in a tab.
2. Click the IGLens toolbar icon to open the side panel.
3. Choose **Load: All** or **Only non-mutual**, then click **Sync followers**
   and/or **Sync following**.
4. Use the **Followers** / **Following** tabs and the Mutual / Non-mutual filter,
   star anyone you want to **keep**, then **Remove** / **Unfollow** the non-mutual
   accounts. Keep the Instagram tab open while it runs.

## Safety

Instagram limits how many accounts you can remove/unfollow per day (~100–200,
varies by account). Defaults are conservative. If actions start failing, you've
likely hit the limit — wait a day and continue. Use responsibly; this tool only
uses Instagram's own endpoints with your own session.

## Privacy

IGLens collects nothing. All data stays in your browser's local storage. See
[`docs/PRIVACY.md`](docs/PRIVACY.md).

## Project layout

| Path | Purpose |
|------|---------|
| `extension/` | **Everything that ships.** Load this folder unpacked. |
| `extension/manifest.json` | MV3 manifest (side panel) |
| `extension/sidepanel.*` | Side panel UI (HTML/CSS/JS) |
| `extension/background.js` | Service worker — opens the side panel |
| `extension/ig-agent.js` | Injected agent: fetch/remove/unfollow via your session |
| `extension/icons/` | Shipped PNG icons referenced by the manifest |
| `extension/_locales/` | Localized name/description |
| `design/icons/icon.svg` | Source art the PNGs are rendered from (not shipped) |
| `design/store/` | Web Store listing copy, promo tiles, screenshots |
| `docs/` | Changelog and privacy policy |
| `docs/site/` | Published to GitHub Pages: `/` and `/privacy` |
| `.local/` | Untracked working area (build output, archive). Never committed. |

## Packaging (Chrome Web Store)

Everything that ships lives in `extension/`, so the upload zip is just that folder
zipped with `manifest.json` at the zip root. On Windows (PowerShell):

```powershell
Add-Type -AssemblyName System.IO.Compression.FileSystem
New-Item -ItemType Directory -Force .local\build | Out-Null
Remove-Item .local\build\iglens.zip -ErrorAction SilentlyContinue
$root = (Resolve-Path extension).Path
$zip  = [System.IO.Compression.ZipFile]::Open(
          (Join-Path (Get-Location) '.local\build\iglens.zip'), 'Create')
Get-ChildItem $root -Recurse -File | ForEach-Object {
  # Zip entries MUST use forward slashes — Chrome will not resolve backslashes.
  $entry = $_.FullName.Substring($root.Length + 1).Replace('\', '/')
  [System.IO.Compression.ZipFileExtensions]::CreateEntryFromFile($zip, $_.FullName, $entry) | Out-Null
}
$zip.Dispose()
```

> Upload `.local/build/iglens.zip` to the Web Store dashboard. The policy URL is
> `https://divyanshupatel.com/instagram_lens/privacy` — see `design/store/listing.md`.

## Support

⭐ **Star the repo:** https://github.com/divyanshupatel17/instagram_lens

## Contributing

Issues and PRs welcome — see [`CONTRIBUTING.md`](CONTRIBUTING.md).

## License

[MIT](LICENSE) © Divyanshu Patel. Not affiliated with or endorsed by Instagram/Meta.
