# wpe-pd2031-bundle

WPE WebKit 2.55.1.1 device bundle for the vivo PD2031 Skyward recovery,
split into chunks for WiFi download via jsDelivr.

- Archive: `wpe-device-bundle.tar.gz`, 69,948,240 bytes
- Archive SHA-256: `959f644ace98ca6e8f7224b3f1b7f82e984dfe66423575072a4e73503c5d89ab`
- Unpacked: 178,925,026 bytes, root directory `wpe/` (installs to `/data/wpe`)
- Chunks: 5 × 14 MiB (last chunk smaller), see `manifest.json`

Download each `wpe-device-bundle.tar.gz.partNN` file, verify its SHA-256
against `manifest.json`, concatenate in order, verify the archive SHA-256,
then extract the tar.gz into `/data`.

The tar.gz was repacked from `wpe-device-bundle.tar.xz`
(44,368,244 bytes, SHA-256
`1502602507c1807d2fa4d89e34a9721f3facb804978aa1ee0b45b49950c3558b`)
because Skyward already ships flate2 (gzip) + tar and has no xz decoder.
Member inventory (paths, modes, symlinks, content hashes) was verified
identical between the two archives.
