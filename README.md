# WPA2 4-Way Handshake Visualizer

An interactive, animated web app that makes the invisible 2 seconds of a Wi-Fi "Connecting…" **visible** — and then shows how an attacker tries to crack it. Every value is computed with **real cryptography running live in the browser** (PBKDF2-SHA1, PRF, HMAC-SHA1) — the same math `aircrack-ng` and `hashcat` use. Nothing is faked or hard-coded.

Built as a teaching tool to explain WPA2 authentication at the cryptographic level.

## 🔗 Live demo

> After enabling GitHub Pages, paste your link here, e.g.
> **https://YOUR-USERNAME.github.io/wpa2-handshake-visualizer/**

## What it shows

- **The 4-way handshake, step by step** — both the Router (AP) and Client (phone) sides build the PMK, PTK, KCK and MIC; messages fly over the air; the signatures match (connect) or clash (wrong password).
- **A one-click Play mode** that narrates the whole handshake like a video, at adjustable speed.
- **The attacker's side** — captures the handshake (shown as a real hashcat `-m 22000` line) and runs a **genuine** dictionary crack that recomputes the crypto per guess, with live guesses-per-second.
- **PMKID clientless attack** — the attacker queries the router directly, grabs the PMKID, and cracks it (no client needed).
- **A brute-force time estimator** and a **live password-strength meter** showing why a long, random password survives.
- **Dark / light theme**, the real tools used at each step, and a glossary.

## The cryptography

```
PMK   = PBKDF2-HMAC-SHA1(password, SSID, 4096 iterations, 256 bits)
PTK   = PRF-384(PMK, "Pairwise key expansion", min/max(MACs) + min/max(nonces))
        → KCK = PTK[0:16],  KEK = PTK[16:32],  TK = PTK[32:48]
MIC   = HMAC-SHA1(KCK, EAPOL message)[0:16]
PMKID = HMAC-SHA1(PMK, "PMK Name" + AP_MAC + STA_MAC)[0:16]
```

## Run it locally

It's a single self-contained file — no build, no server, no internet needed:

```bash
# just open it in any browser
xdg-open index.html      # Linux
# or double-click the file
```

## Tech

Vanilla HTML/CSS/JavaScript, one file. Cryptography via the browser's **Web Crypto API** (`crypto.subtle`). No frameworks, no dependencies, works fully offline.

## ⚠️ Ethical use

This is an **educational tool**. It simulates the WPA2 handshake and cracking locally in your browser — it does **not** touch any real network. The concepts it teaches must only be practiced on **networks you own or have explicit written permission to test**. Capturing or cracking handshakes on networks you don't own is illegal in most countries. Learn responsibly.

## Author

Subhash Vyakaranam — B.Tech Cybersecurity
