# AGENTS.md

Instructions for AI coding assistants working in this repository. This file is the single
source of truth; `CLAUDE.md` only points here.

---

## What this is

IGLens is a Chrome/Edge **Manifest V3** extension that lives in the browser side panel. It
shows which Instagram accounts don't follow you back (and vice versa) and lets you remove or
unfollow them one at a time, using the user's own logged-in session.

Vanilla HTML/CSS/JS. **No build step, no dependencies, no bundler.** Do not introduce npm,
TypeScript, or a framework without being asked.

Everything runs locally in the browser. Nothing is sent to a server — preserve that property.

## Repository layout

```
extension/           Everything that ships. Load THIS folder unpacked.
  manifest.json      MV3 manifest — side panel, no popup, no content_scripts
  background.js      Service worker; opens the side panel on action click
  sidepanel.html/css/js   The entire UI; sidepanel.js drives the agent
  ig-agent.js        Injected into the user's instagram.com tab via chrome.scripting
  icons/             icon16/48/128.png — referenced by manifest
  _locales/en/       Localized extName / extDescription
design/
  icons/icon.svg     Source art the PNGs are rendered from. NOT shipped.
  store/             Web Store listing copy, promo tiles, screenshots
docs/                CHANGELOG.md, PRIVACY.md — internal, never published
  site/              Published to GitHub Pages
    index.html       -> /
    privacy/index.html -> /privacy
.local/              Untracked working area. Never committed.
  build/iglens.zip   Packaged upload artifact
```

## Rules that matter

- **All paths inside `extension/` are relative to `extension/`**, which is the extension
  root at runtime. `manifest.json`, `sidepanel.html`, and `chrome.scripting.executeScript`
  all rely on this. Adding a file outside `extension/` makes it unreachable at runtime.
- **`docs/site/` is the published Pages root; everything else in `docs/` is internal.**
  The policy URL is `https://divyanshupatel.com/instagram_lens/privacy` — served by
  `docs/site/privacy/index.html`. Keep legal paths extensionless and directory-based
  (`privacy/index.html`, not `privacy-policy.html`) so URLs stay `/privacy`, `/terms`.
- **The privacy policy must describe what the extension actually stores.** It currently
  says lists you *load*; there is no import feature. If import ever ships, update the
  policy to say "load or import" before releasing.
- **CI never builds or packages the extension.** `validate.yml` only parses the manifest
  and checks referenced files exist; `publish-site.yml` only uploads `docs/site/`.
- Build DOM with `textContent` / `createElement` for any user-controlled string (usernames,
  display names). **Never `innerHTML`** — these strings come from Instagram.
- Instagram rate-limits removals/unfollows (~100–200/day). Actions run one at a time with a
  randomized human-like delay. Don't parallelize or shorten the delays.

## Common tasks

- **Run it:** `chrome://extensions` → Developer mode → Load unpacked → select `extension/`.
- **Package it:** see *Packaging* in `README.md`; output goes to `.local/build/iglens.zip`.
- **Change the icon:** edit `design/icons/icon.svg`, re-render PNGs into `extension/icons/`
  (command in `CONTRIBUTING.md`).
- **Bump the version:** `extension/manifest.json` `version`, then add a `docs/CHANGELOG.md` entry.
