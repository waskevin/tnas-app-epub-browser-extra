# epub-browser for TerraMaster TOS

Offline-prepared dual-architecture materials for `linux/amd64` and `linux/arm64`.

- Upstream: https://github.com/dfface/epub-browser
- Image: `docker.io/dfface/epub-browser@sha256:1a74acf739b27b9d0285e926f7572a764604a6f9d6e1c2c43ba6deb703915b4a`
- Web port: `18580` (container `80`)
- Persistent data: `./Library` and `./EpubBrowserFiles`
- Runtime user: `1000:1000`
- Runtime evidence: `publish/extra100-epub-browser-runtime-x86-20261206.json`, `publish/extra100-epub-browser-runtime-arm64-20261206-r3.json` (HTTP 200, persistence passed)
- Submission status: offline_only_not_submitted
- App IDs: `epub-browser-extra-tnas`, `epub-browser-extra-tnas-arm64`
- Package version: `1.0.1`
