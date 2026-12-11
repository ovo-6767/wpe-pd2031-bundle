# wpe-pd2031-bundle

WPE WebKit 2.55.1.1 device bundle for the vivo PD2031 Skyward recovery,
split into chunks for WiFi download via jsDelivr.

- Archive: `wpe-device-bundle.tar.xz`, 44,361,936 bytes
- Archive SHA-256: `a1dbbf3644ddece3acf1447288f8a5ffef687821902ba7ed82e482e64c7d4196`
- Unpacked: 178,960,528 bytes, root directory `wpe/` (installs to `/data/wpe`)
- Chunks: 4 near-equal parts, see `manifest.json`

Download each `wpe-device-bundle.tar.xz.partNN` file, verify its SHA-256
against `manifest.json`, concatenate in order, verify the archive SHA-256,
then extract the tar.xz into `/data`.

Round 3 frame-delivery diagnostics: the vendor Mali route now resolves
its dependencies (starting with android.hardware.graphics.common@1.0.so)
from the phone's own mounted system partition
(/mnt/system/system/lib64 on LD_LIBRARY_PATH) — no proprietary libraries
are bundled. Adds a vendor-system EGL-loader route and snapshot
timing/repeat measurement. Modern JS and snapshot rasterization were
proven on device in previous bundles; live frame delivery is still to be
proven with this one.
