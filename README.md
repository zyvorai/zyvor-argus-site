<img src="docs/assets/hero.svg" width="100%" alt="Zyvor Argus: Autonomous QA for your releases.">

**From requirement to test to verdict, on every deploy.**

# Zyvor Argus

Argus reads your requirements, scores them, generates Playwright tests, runs them on each deploy and shows what broke in a live console. It is for teams that want QA tied to requirements. [Website](https://zyvorai.github.io/zyvor-argus-site/) · [Download for Mac](https://github.com/zyvorai/zyvor-argus-site/releases/latest)

This repository hosts the public download page and binary releases for Zyvor Argus. Source is private. For container images, email sales@zyvor.dev.

## Install and uninstall the Mac app

Needs a Mac with Apple silicon and macOS 11 or later; the app is notarized. Download the DMG from the [releases page](https://github.com/zyvorai/zyvor-argus-site/releases), open it and drag **Zyvor Argus** to Applications. The app runs its own server on this Mac only. On first run it downloads a test browser (several hundred MB), so it needs an internet connection once.

To uninstall, quit from the menu (closing the window only hides it) and delete the app from Applications. To remove its data too, delete:

- `~/Library/Application Support/ZyvorArgus/` (settings, licence key, your tests and reports, and the downloaded browser)
- `~/Library/WebKit/dev.zyvor.argus.desktop/`, `~/Library/Caches/dev.zyvor.argus.desktop/` and `~/Library/Preferences/dev.zyvor.argus.desktop.plist`

## Licence

**Free** on up to 3 nodes for your own use, production included.\
**Free to evaluate** for 60 days on any number of nodes (not for production).\
**Anything else** needs a paid order: [pricing](https://zyvor.dev/pricing) · sales@zyvor.dev

Covered by the [Zyvor Production Licence v2.0](LICENSE) with the
[Free Use Addendum](FREE-USE-ADDENDUM.md). Those files are the terms; this is a summary.
Earlier releases keep the licence they shipped with.
