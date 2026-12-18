# Third-party notices

## Siu-Leung/surge-youtube-enhance

This repository bundles the YouTube scripts from:

- Repository: https://github.com/Siu-Leung/surge-youtube-enhance
- Commit: `9f0689d415b7da88d1e10e673fa6ad74e5d7c03c`
- Paths: `scripts/youtube/request.js`, `scripts/youtube/response.js`
- Bundled as: `scripts/youtube.request.js`, `scripts/youtube.response.js`

The files are bundled unmodified except for an attribution comment added at the top.

`surge-youtube-enhance` is a fork of `gholts/surge` and its scripts are derived from
**Maasea/sgmodule** (https://github.com/Maasea/sgmodule), which is licensed under the
Apache License 2.0 (see `LICENSE`). Compared with upstream Maasea, the fork decrypts
and re-signs YouTube's UMP/onesie `initplayback` stream locally (AES-128-CTR +
HMAC-SHA256) instead of calling an external Cloudflare Worker, and adds Auto HD and
Jump Ahead. It does not include the caption translation (`captionLang`) feature of
the original Maasea response script.

## Bundled third-party components (inside `youtube.response.js`)

The following components are vendored inside `scripts/youtube.response.js` and are
distributed under the MIT License (their license text is preserved in the file header):

- **fflate** — Copyright (c) 2023 Arjun Barrett
- **@noble/ciphers** — Copyright (c) 2022 Paul Miller (https://paulmillr.com)
- **@noble/hashes** — Copyright (c) 2022 Paul Miller (https://paulmillr.com)

## Configuration

The Shadowrocket module configuration is adapted from the public YouTube Enhance
modules by Maasea and Siu-Leung and from the earlier YouTube Premium V2 configuration
distributed by NightmarketServer (original repository link now returns 404). Credits
remain with the original authors.
