# wpe-pd2031-bundle

WPE WebKit 2.55.1.1 device bundle for the vivo PD2031 Skyward recovery,
split into chunks for WiFi download via jsDelivr.

- Archive: `wpe-device-bundle.tar.xz`, 44,506,388 bytes
- Archive SHA-256: `24ff421c1cf3bf5931405a8e4be41970d5c4f45cf86d819aa961481c214b8493`
- Unpacked: 179,301,162 bytes, root directory `wpe/` (installs to `/data/wpe`)
- Chunks: 4 near-equal parts, see `manifest.json`

Download each `wpe-device-bundle.tar.xz.partNN` file, verify its SHA-256
against `manifest.json`, concatenate in order, verify the archive SHA-256,
then extract the tar.xz into `/data`.

Round 5: AHardwareBuffer 60 fps gate first (stub isSupported/allocate over
memfd/ashmem, fps logged), snapshot-present browser fallback with chrome,
touch, pinyin keyboard, direct domestic DNS shim and CA bundle.
