# Chrome Web Store — Publish Checklist & Paste-Ready Copy

Work top to bottom in the developer dashboard, then **Save draft** → **Submit**.

---

## 1) Package to upload
Upload **`.local/build/iglens.zip`** (manifest.json at the zip root).

## 2) Store listing tab

**Item name** (from the manifest — verify it shows as):
```
IGLens – Instagram Followers Tracker & Cleaner
```

**Category:** `Social & Communication`

**Language:** English (United States)

**Summary** (short, ≤132 chars — keyword-rich for search):
```
IGLens: see who doesn't follow you back on Instagram, find non-followers & unfollowers, remove/unfollow them. Free.
```

**Detailed description** (paste all of this — names the product up front so search shows it):
```
IGLens (Instagram Lens) is a free, open-source Instagram followers tracker and cleaner that runs in your browser side panel — privately, on your own device.

Use IGLens to instantly see who doesn't follow you back on Instagram, find your non-followers and unfollowers, and clean up your followers and following lists.

WHAT YOU GET
• See who doesn't follow you back: people you follow who don't follow you.
• See your non-mutual followers: people who follow you that you don't follow back.
• A mutual / non-mutual badge on every follower and every account you follow.
• "Load only non-mutual" mode to pull just the accounts that aren't reciprocal.
• Remove followers or unfollow accounts one at a time, with a human-like randomized delay so you stay within Instagram's limits.
• A "keep" list so you never touch people you care about.
• Export any list to a .txt file.
• A clean glassmorphism interface with light and dark themes.

WHO IT'S FOR
Anyone who wants an Instagram unfollowers tracker / non-followers checker to find
who unfollowed them or who doesn't follow back, and to tidy up their account.

PRIVACY FIRST
IGLens has no servers and no tracking. Everything runs in your browser using your own logged-in Instagram session, and all data stays in local storage on your device. It is fully open source — inspect every line at:
https://github.com/divyanshupatel17/instagram_lens

SAFETY
Instagram limits how many accounts you can remove/unfollow per day. IGLens uses conservative defaults and acts one account at a time to protect your account.

IGLens is not affiliated with or endorsed by Instagram or Meta.

Keywords: Instagram followers tracker, who doesn't follow me back, non-followers, unfollowers, unfollow, followers cleaner, IGLens, Instagram Lens.
```

**Screenshots** (1280×800, 24-bit PNG, no alpha — upload all three, in order):
- `design/store/assets/screenshot-1-followers.png`
- `design/store/assets/screenshot-2-non-followers.png`
- `design/store/assets/screenshot-3-cleanup.png`

(All accounts in the screenshots are anonymized as @user1, @user2… — no real names or IDs.)

---

## 2b) Graphic assets tab

- **Store icon (128×128):** `design/store/assets/store-icon-128.png`
- **Small promo tile (440×280):** `design/store/assets/promo-tile-small-440x280.png`
- **Marquee promo tile (1400×560):** `design/store/assets/promo-tile-marquee-1400x560.png`
- **Promo video:** leave blank (optional YouTube URL).

All tiles/screenshots are 24-bit PNG with no alpha, as required.

---

## 3) Privacy practices tab  ← this clears the sidePanel error

**Single purpose:**
```
IGLens lets a user review their own Instagram follower/following relationships and remove or unfollow accounts they choose, from a browser side panel.
```

**Permission justifications** (one per permission the store lists):

- **sidePanel**
```
Used to display the extension's entire user interface in the browser side panel. There is no popup or web page; the side panel is how the user interacts with IGLens.
```
- **scripting**
```
Used to inject a helper script into the user's own open instagram.com tab so that reading the user's follower/following lists and the remove/unfollow actions they initiate run within their authenticated session.
```
- **storage** and **unlimitedStorage**
```
Used to cache the user's loaded followers/following lists, their "keep" list, and settings locally on the device (chrome.storage.local). Unlimited storage covers large accounts. Nothing is sent anywhere.
```
- **Host permission: https://www.instagram.com/***
```
The extension only operates on instagram.com. Host access is required to read the signed-in user's own followers/following and to perform the remove/unfollow actions the user explicitly starts. Requests go directly from the user's browser to Instagram.
```

**Data usage** (check these):
- Collects: nothing is sent to the developer. (If a category must be chosen, the user's IG account data is processed **locally only**.)
- ✅ I do not sell or transfer user data to third parties.
- ✅ I do not use or transfer user data for purposes unrelated to the single purpose.
- ✅ I do not use or transfer user data to determine creditworthiness or for lending.

**Privacy policy URL:**
```
https://divyanshupatel.com/instagram_lens/privacy
```
> This works once GitHub Pages is enabled (see below). The file is at the repo
> root, so the URL above resolves directly.

---

## 4) Enable the privacy-policy URL (GitHub Pages)
1. Push the repo to `https://github.com/divyanshupatel17/instagram_lens`.
2. GitHub → repo **Settings → Pages**.
3. **Source:** **GitHub Actions** → Save. The `publish-site.yml` workflow deploys `docs/site/`.
4. Wait ~1 minute, then open:
   `https://divyanshupatel.com/instagram_lens/privacy`
   It must return the page (HTTP 200) before the store will accept it.

If you prefer not to use Pages, any reachable HTTPS page with the same text works.

## 5) Additional fields
- **Homepage URL:**
```
https://github.com/divyanshupatel17/instagram_lens
```
- **Support URL:**
```
https://github.com/divyanshupatel17/instagram_lens/issues
```
- **Official URL / website:** optional — select `divyanshupatel.com` only if you've
  verified it in Google Search Console; otherwise leave as None.
- **Mature content:** **No** (this item contains no mature content).

## 6) Rebuild the zip (if you change code)
See the **Packaging** section in the repo README.
