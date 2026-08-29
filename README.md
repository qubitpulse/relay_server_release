# Mac Relay Server — releases

Signed, notarized builds of the **Mac Relay Server**, the macOS companion for
[Really Remote](https://apps.apple.com/us/app/id6758628512).

**This repository contains binaries only — no source code.** Really Remote is proprietary software;
this repo exists so the download has a stable public home.

## Download

**[Latest release →](https://github.com/qubitpulse/relay_server_release/releases/latest)**

The direct link `releases/latest/download/MacRelayServer.dmg` always resolves to the newest build, so
bookmarks and the website never go stale.

Every build is **signed with a Developer ID certificate and notarized by Apple**, so it opens without a
Gatekeeper warning. To verify a download yourself:

```sh
shasum -a 256 MacRelayServer.dmg      # compare with the checksum in the release notes
xcrun stapler validate MacRelayServer.dmg
spctl -a -vv -t exec "/Applications/Mac Relay Server.app"   # -> source=Notarized Developer ID
```

## What it does

The relay bridges your tmux sessions to the Really Remote iOS app over your own network. **It is
self-hosted**: it runs on your Mac, the phone talks to it directly, and nothing routes through us. See
the [privacy policy](https://particlewaves.org/really-remote/privacy.html) for the one exception —
optional push alerts, which necessarily involve Apple as the delivery service.

## Third-party software

This app bundles **tmux** and **libevent**. Their licences ship inside the app bundle at
`Contents/Resources/LICENSES/`, and are reproduced in [`NOTICE`](NOTICE).

## Issues

Bug reports and questions are welcome here, even though the source lives elsewhere.

---
© 2026 Particle Waves Technology LLC
