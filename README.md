# Canal prive

Single-file, serverless 1:1 chat with end-to-end encryption, running in the browser.

- Transport: WebRTC DataChannel (peer-to-peer), manual signaling by copy/paste (no server).
- Crypto: ECDH P-256 -> HKDF-SHA256 -> AES-256-GCM (WebCrypto), on top of DTLS.
- Short authentication string binds both ECDH keys and both DTLS fingerprints (detects signaling MITM).
- Ephemeral: nothing stored, keys non-extractable, replay counter, length padding.
- Secret mode for passwords: masked, not kept on sender side, auto-wiped after 60 s.
- Strict CSP: no network request from the page (connect-src 'none').

Verify integrity: `sha256sum index.html`

## License

MIT - Copyright (c) 2026 Laurent Marquet. Free to use, modify and share, provided the copyright notice is kept. See LICENSE.
