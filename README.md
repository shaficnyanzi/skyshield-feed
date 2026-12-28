# SkyShield Signed TUF Threat Feed Mirror

Public static mirror serving cryptographically signed 4-role TUF metadata and
hashed `SKYSBASE` / `SKYSDELT` phishing & malware blocklists for SkyShield clients.

- Zero source code
- Zero private keys
- Verified with Ed25519 + NIST FIPS 204 ML-DSA-65 hybrid root rotation (`1.root.json -> 2.root.json`)
- Refreshed automatically every 6 hours using non-root online keys only
