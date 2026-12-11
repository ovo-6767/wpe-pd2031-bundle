# wpe-pd2031-bundle

WPE WebKit 2.55.1.1 device bundle for the vivo PD2031 Skyward recovery,
split into chunks for WiFi download via jsDelivr.

- Archive: `wpe-device-bundle.tar.xz`, 44,371,136 bytes
- Archive SHA-256: `e8b007af121f741a8c27aa45f5b1dd0439a34e2a44698112546368e236653cbe`
- Unpacked: 178,993,821 bytes, root directory `wpe/` (installs to `/data/wpe`)
- Chunks: 4 near-equal parts, see `manifest.json`

Download each `wpe-device-bundle.tar.xz.partNN` file, verify its SHA-256
against `manifest.json`, concatenate in order, verify the archive SHA-256,
then extract the tar.xz into `/data`.

Round 4 frame-delivery matrix: vendor Mali works on device but no
frames yet; launcher now logs every WPEPlatform vfunc call and exposes
env levers (real EGL display, screen announce/scale, force
compositing, vblank timer, snapshot stream). Skyward tries ten vendor
combinations in one run. Live frame delivery is still to be proven.
