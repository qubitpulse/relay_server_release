# Mac Relay Server

**Version 0.3.0**

Mac Relay Server is the macOS companion for the
[Really Remote](https://apps.apple.com/us/app/id6758628512) iOS app. It runs on your Mac and
connects the app to your tmux terminal sessions over your own network.

This repository holds signed, notarized binaries only.

- **Download:** [latest release](https://github.com/qubitpulse/relay_server_release/releases/latest)
- **Website:** [particlewaves.org](https://particlewaves.org)
- **Privacy:** self-hosted; your phone talks to your Mac and nothing routes through us. Optional push
  alerts go through Apple ([privacy policy](https://particlewaves.org/really-remote/privacy.html)).
- **Issues:** bug reports and questions are welcome here.

To verify a download:

```sh
shasum -a 256 MacRelayServer.dmg      # compare with the checksum in the release notes
xcrun stapler validate MacRelayServer.dmg
spctl -a -vv -t exec "/Applications/Mac Relay Server.app"   # -> source=Notarized Developer ID
```

---
(c) 2026 Particle Waves Technology LLC
---
