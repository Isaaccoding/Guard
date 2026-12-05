> **AltStore source retired.** Guard is no longer listed in its AltStore source. The restored BioLearn source is `https://raw.githubusercontent.com/Isaaccoding/biolearn/main/altstore.json`.

<div align="center">

<img src="assets/guard-icon-1024.png" width="112" alt="Guard app icon">

# Guard

**A cleaner Safari.**

A small iOS app and Safari content blocker for adult content.

[![Latest release](https://img.shields.io/github/v/release/Isaaccoding/Guard?style=flat-square&label=latest)](https://github.com/Isaaccoding/Guard/releases/latest)
[![Platform](https://img.shields.io/badge/iOS-17%2B-black?style=flat-square&logo=apple&logoColor=white)](https://github.com/Isaaccoding/Guard/releases/latest)

### [⬇ Download Guard.ipa](https://github.com/Isaaccoding/Guard/releases/latest/download/Guard.ipa)

</div>

---

## What it blocks

- Known adult sites and their subdomains.
- The adult-only `.xxx`, `.porn`, `.adult`, and `.sex` domains.
- Explicit terms in page and resource URLs.

The app checks whether the Safari extension is enabled, validates its rule
list, and can reload it after an update.

## Install

The IPA is **unsigned**. iOS will only run it after it is signed with your own
Apple ID.

1. Download [`Guard.ipa`](https://github.com/Isaaccoding/Guard/releases/latest/download/Guard.ipa).
2. Sign and install it with [AltStore](https://altstore.io), [SideStore](https://sidestore.io), or [Sideloadly](https://sideloadly.io).
3. On the iPhone, open **Settings → General → VPN & Device Management** and trust your developer profile.
4. Open **Settings → Safari → Extensions → Guard**, turn Guard on, and allow it on all websites.
5. Open Guard and tap **Reload blocker rules** if the status still shows off.

Free Apple IDs re-sign every 7 days; a paid Apple Developer account gets a year.

### Add Guard to AltStore

AltStore and SideStore can follow this repository as a source, so each new
build shows up as an update instead of a manual download:

```text
https://raw.githubusercontent.com/Isaaccoding/Guard/main/altstore.json
```

In AltStore open **My Apps → + → Add Source**, paste the link, then install
Guard from the **Guard builds** source. SideStore takes the same link under
**Sources → +**.

### Replacing BioLearn

Guard uses BioLearn's bundle identifier (`com.biolearn.BiologyApp`), so iOS
treats it as the same app. Delete BioLearn first if it is still installed:

1. Open **AltStore → My Apps**.
2. Swipe left on **BioLearn** and delete it.
3. If the old BioLearn source is still added, remove that source.
4. Install Guard, then delete the old BioLearn app if AltStore left it behind.

Deleting BioLearn removes its local data. Guard does not read or migrate it.

## Important limit

Guard is a **Safari content blocker**, not a system-wide porn filter. It cannot
inspect explicit images on sites that do not use a blocked address, native
apps, or other browsers. No sideloaded app can guarantee system-wide filtering
without special Apple entitlements. For wider coverage, combine Guard with
Screen Time restrictions or a filtering DNS profile.

## Privacy

Guard has no analytics, accounts, networking, or special entitlements. The app
and extension only read the blocker status and the bundled rule list.

## About this repository

This repository is a download page and AltStore source, not the app source.
Guard is built locally and only the finished `Guard.ipa` is uploaded as a
GitHub release asset.

The previous BioLearn app is no longer distributed by the BioLearn AltStore
source. Its historical GitHub releases remain available, but new installs
should use Guard.
