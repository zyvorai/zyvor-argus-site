<img src="docs/assets/hero.svg" width="100%" alt="Zyvor Argus: Autonomous QA for your releases.">

# Zyvor Argus

Argus reads your requirements, scores them, generates Playwright tests, runs them on each deploy and shows what broke in a live console. It is for teams that want QA tied to requirements. [Website](https://zyvorai.github.io/zyvor-argus-site/) · [Download for Mac](https://github.com/zyvorai/zyvor-argus-site/releases/latest)

This repository hosts the public download page and binary releases for Zyvor Argus. Source is private. For container images, email sales@zyvor.dev.

## Install and uninstall the Mac app

Needs a Mac with Apple silicon and macOS 11 or later; the app is notarized. Download the DMG from the [releases page](https://github.com/zyvorai/zyvor-argus-site/releases), open it and drag **Zyvor Argus** to Applications. The app runs its own server on this Mac only. On first run it downloads a test browser (several hundred MB), so it needs an internet connection once.

To uninstall, quit from the menu (closing the window only hides it) and delete the app from Applications. To remove its data too, delete:

- `~/Library/Application Support/ZyvorArgus/` (settings, licence key, your tests and reports, and the downloaded browser)
- `~/Library/WebKit/dev.zyvor.argus.desktop/`, `~/Library/Caches/dev.zyvor.argus.desktop/` and `~/Library/Preferences/dev.zyvor.argus.desktop.plist`

## License

**Free, with no order** ([Argus Site Free Use Addendum](FREE-USE-ADDENDUM.md)): evaluate on any number of nodes for 60 days (no production use), or run up to 3 nodes, production included. This applies where other text here says a paid order is needed.

Zyvor Argus is licensed under the Zyvor Production Licence v2.0. Under the [Free Use Addendum](FREE-USE-ADDENDUM.md), evaluation is free for 60 days on any number of nodes (no production use), and use on up to 3 nodes for your own internal operations, production included, is free; beyond that a paid Order is needed; use beyond the free grants of the [Free Use Addendum](FREE-USE-ADDENDUM.md) needs a paid Order, see [pricing](https://zyvor.dev/pricing). See [LICENSE](LICENSE) and [NOTICE](NOTICE). Price: INR 24,999 per year (Argus Professional) incl. 18% GST in India. Buy: https://zyvor.dev/buy#argus. Orders of USD 5,000 or more and quotes are invoiced in USD through Skydo. Sales: sales@zyvor.dev
