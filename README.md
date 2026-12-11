# wpe-pd2031-bundle

WPE WebKit 2.55.1.1 device bundle for the vivo PD2031 Skyward recovery,
split into chunks for WiFi download via jsDelivr.

- Archive: `wpe-device-bundle.tar.xz`, 44,360,392 bytes
- Archive SHA-256: `456533d46912d8bf76154bc494968357ceeae6cfcd6e621db4669aa7d4d85363`
- Unpacked: 178,955,336 bytes, root directory `wpe/` (installs to `/data/wpe`)
- Chunks: 4 near-equal parts, see `manifest.json`

Download each `wpe-device-bundle.tar.xz.partNN` file, verify its SHA-256
against `manifest.json`, concatenate in order, verify the archive SHA-256,
then extract the tar.xz into `/data`.

This bundle carries the frame-delivery diagnostics: fixed fake-EGL config,
mapping-only SHM buffer formats, EGL provenance and device-node logging,
WebKitImage snapshot, and stub/vendor/accelerated-compositing A/B attempts.
Modern JS was proven on device in the previous bundle; frame delivery is
still to be proven with this one.
