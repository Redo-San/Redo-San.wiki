# Toolkit

Module catalog, verified algorithm counts, tech stack, and run instructions for the RedoSan Digital Authenticity Toolkit. Counts are verified against the source registries, not documentation.

---

## Modules

| Module | What it does |
| ------ | ------------ |
| **Watermark** | Image watermarking — spatial, frequency and hybrid embedding |
| **Audio Watermark** | Audio watermarking across 8 algorithms |
| **Pixel Injection** | Steganography and pixel-domain injection |
| **Document Watermark** | Zero-width characters, Unicode homoglyphs, whitespace replacement |
| **Fingerprint** | Cryptographic and perceptual hashing |
| **C2PA** | Content provenance manifests, CBOR / COSE Sign1 |
| **Certificate** | Digital passports — PDF, DOCX, EPUB, OTS |
| **DID** | Decentralized identity — `did:key`, Ed25519 / P-256 / RSA |
| **Timestamp** | OpenTimestamps — create, verify, upgrade |
| **Forensic** | ELA, noise analysis, JPEG marker inspection |
| **Metadata** | EXIF reader |
| **Converter** | FFmpeg.wasm for image, audio, video, documents, subtitles |
| **Face Biometric** | Face detection, registration and matching |
| **ID Forge** | UUID v4 / v7, ULID, NanoID, SWHID |

The flagship repository additionally ships Iris Biometric, Voice Biometric, Removal Tools, and the Raido assistant chatbot — see the [main wiki](https://github.com/Redo-San/RedoSan-Authenticity/wiki).

Exports to **PDF · DOCX · JSON · CSV · TXT · XML · HTML**. Interface in **8 languages**: Arabic, German, English, Spanish, French, Japanese, Korean, Chinese.

---

## Algorithm breakdown

| Area | Count | Verified in |
| ------------------ | ----: | ----------- |
| Image watermark | 9 | `watermark.js` numeric dispatch cases `1`–`9` |
| Audio watermark | 8 | `aw1` … `aw8` embed/extract pairs |
| Pixel injection | 22 | 19 embedding algorithms + 3 detection utilities |
| Document watermark | 3 | `DOCW_ALGOS`: ZWC, Unicode homoglyphs, whitespace |
| Fingerprint | 21 | 17 cryptographic + 4 perceptual (pHash, dHash, aHash, wHash) |

**63 algorithms.** Cryptographic coverage: SHA-1, SHA-224/256/384/512, SHA3-224/256/384/512, MD2, MD4, MD5, BLAKE2b, BLAKE2s, BLAKE3, RIPEMD-160, Whirlpool.

---

## Tech stack

HTML5 · CSS3 · JavaScript · Python · Node.js · Git · Playwright

No UI framework. No runtime dependency for the browser build.

---

## Run it

```bash
git clone https://github.com/Redo-San/RedoSan-Authenticity.git
cd RedoSan-Authenticity
npm install
node cli/index.js --help      # the `redosan` CLI
node dev-server.js           # local web app on :8080
```

Requires Node.js >= 22.14.0. Full setup guide: [[Installation|https://github.com/Redo-San/RedoSan-Authenticity/wiki/Installation]] on the main project wiki.

---

## Related

- [[Home]]
- [[Projects]]
- [RedoSan-Authenticity wiki](https://github.com/Redo-San/RedoSan-Authenticity/wiki)
