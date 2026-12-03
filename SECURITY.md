# Security policy

## Reporting a vulnerability

Please do not open a public issue for security problems.

Report privately through GitHub:
https://github.com/lwmmedia/canal-prive/security/advisories/new

Include a description, steps to reproduce and the impact. You will get an
acknowledgement as soon as possible; please allow time for a fix before any
public disclosure.

## Scope

- `index.html`: the whole application (UI, WebRTC transport, WebCrypto layer).
- Hosting configuration (GitHub Pages, custom domain, HTTPS).

Out of scope: the public STUN server used by default, and the security of the
channel used to exchange the invitation codes (a substituted code is detected
by the 16-digit safety number, which users must compare by voice).

## Design summary

- Peer-to-peer WebRTC DataChannel, manual signaling, no message server.
- ECDH P-256 -> HKDF-SHA256 -> AES-256-GCM on top of DTLS.
- Safety number binds both ECDH public keys and both DTLS fingerprints.
- Ephemeral non-extractable keys, replay counter, length padding.
- Strict CSP (`connect-src 'none'`): the page makes no network request.

## Integrity check

Compare the file served at the live URL with the reference hash of the
tagged release:

    sha256sum index.html

Release v1.0 - SHA-256 of index.html:

    641a9278cfa610e044245ee0076f753a94f926de19d5d8c8f7f630fdbbbaa041
