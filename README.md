# wardrobe

Private mix-and-match wardrobe app. Static single-file build, no backend, no tracking.

- Item data is AES-256-GCM encrypted at build time; the page unlocks in-browser with a
  passphrase (PBKDF2-SHA256, 600,000 iterations via WebCrypto).
- Strict Content-Security-Policy: only the two inline scripts (by hash) may run; no
  external code, no network requests, no forms, no framing tricks.
- `noindex` + `no-referrer`. Outfits you save stay in your own browser (localStorage).
- The repo contains only the encrypted build artifact; the unencrypted source and data
  live elsewhere.
