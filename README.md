# WPA2-Personal (WPA2-PSK) 4-Way Handshake Visualizer

An interactive, animated web app that makes the invisible 2 seconds of a Wi-Fi "Connecting…" **visible** — and then shows how an attacker tries to crack it. The key derivation and HMAC-SHA1 MIC are computed with **real cryptographic algorithms over a real (minimal) WPA2 EAPOL-Key frame** — the same math `aircrack-ng` and `hashcat` use.

> **Scope:** this models **WPA2-Personal (PSK)** only — not WPA2-Enterprise (802.1X/EAP) or WPA3 (SAE). It is an educational **simulation**, not a live packet capture.

Built as a teaching tool to explain WPA2-Personal authentication at the cryptographic level.

## 🔗 Live demo

**👉 https://subhash-rgb-maker.github.io/wpa2-handshake-visualizer/**

Open it on any phone or laptop — no install needed.

## What it shows

- **The 4-way handshake, step by step** — both the Router (AP/authenticator) and Client (STA/supplicant) build the PMK, PTK, KCK and MIC; messages fly over the air; signatures match (connect) or clash (wrong password).
- **A one-click Play mode** that narrates the whole handshake like a video, at adjustable speed.
- **The attacker's side** — captures the handshake (shown as a real hashcat `-m 22000` line built from an actual EAPOL frame) and runs a **genuine** dictionary crack that recomputes the crypto per guess, with live guesses-per-second.
- **PMKID clientless attack** — implementation-dependent capture without a client, then an offline crack.
- **A brute-force time estimator** and a **live password-strength meter** that compares brute-force math against dictionary reality (so you see why human passwords fall fast regardless of length).
- **Dark / light theme**, the real tools used at each step, a glossary, and an honest "what this simulation simplifies" section.

## The cryptography

```
PMK   = PBKDF2-HMAC-SHA1(PSK, SSID, 4096 iterations, 256 bits)
PTK   = PRF-384(PMK, "Pairwise key expansion", min/max(MACs) + min/max(nonces))
        → KCK = PTK[0:16],  KEK = PTK[16:32],  TK = PTK[32:48]
MIC   = HMAC-SHA1(KCK, EAPOL-Key frame with MIC field zeroed)[0:16]
PMKID = HMAC-SHA1(PMK, "PMK Name" + AP_MAC + STA_MAC)[0:16]
```

The MIC is computed over a real (minimal) serialized EAPOL-Key Message-2 frame (standard RSN IE), so the exported hashcat line is structurally valid. **Verify any exported hash against your own hashcat before using it for real work.**

## Run it locally

A single self-contained file — no build, no server, no internet needed:

```bash
xdg-open index.html      # Linux  (or just double-click the file)
```

## What this simulation simplifies (honest notes)

- WPA2-**Personal** only — not Enterprise (802.1X/EAP) or WPA3 (SAE, which resists this offline attack).
- The EAPOL-Key frame is real but minimal; some optional fields use fixed values. Message ③'s GTK encryption is represented conceptually, not fully performed.
- Cracking runs on browser Web Crypto (CPU) — speeds are nothing like a dedicated GPU running real hashcat; the hardware figures in the estimator are illustrative.
- Recovering the PSK lets an attacker **join** the WLAN — not automatic access to every device (client isolation, VLANs, VPNs still apply), and not the router's admin password.

## Tech

Vanilla HTML/CSS/JavaScript, one file. Cryptography via the browser's **Web Crypto API** (`crypto.subtle`). No frameworks, no dependencies, works fully offline.

## ⚠️ Ethical use

This is an **educational tool**. It simulates the WPA2-Personal handshake and cracking locally in your browser — it does **not** touch any real network. The concepts it teaches must only be practiced on **networks you own or have explicit written permission to test**. Capturing or cracking handshakes on networks you don't own is illegal in most countries. Learn responsibly.

## Author

Subhash Vyakaranam — B.Tech Cybersecurity
