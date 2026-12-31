# KirraPlay — the player

![KirraPlay icon](icon.svg)

**Part of the [KirraPlay Suite](https://github.com/KirraSyncAU/KirraPlaySuite)** — KirraPlay (player), KirraMedia (library) and KirraCast (speakers), bundled as one. No subscription, no cloud account.


<!-- kirra-e8-security -->
## 🛡 Security first — Essential Eight aligned

![Security first](https://img.shields.io/badge/Security-first-6d28d9) ![Essential Eight aligned](https://img.shields.io/badge/Essential%20Eight-aligned-0f766e) ![Password recovery](https://img.shields.io/badge/Password-recovery%20added-16a34a) ![No backdoor](https://img.shields.io/badge/No-backdoor%20%2F%20no%20default%20password-b91c1c)

**KirraPlay is built security-first, following the Australian Cyber Security Centre (ACSC) Essential Eight.** Security is not an add-on: it is part of the KirraSyncAU Build SOP applied to every project — secure sign-in, least-privilege access, patching, backups, audit logging, and plain-English guidance for normal users. *(Essential Eight aligned/followed — this is a design and build standard, not a formal ACSC certification.)*

- **No separate app password to steal or forget** — access is protected by KirraNAS Gatekeeper with one KirraNAS login (SSO), per-app allow/deny ACLs, and the same secure sign-in screen shown below.
- **Password recovery added at the KirraNAS layer** — one-use recovery codes shown once at setup (copy / download / print, saved-securely tick), TOTP two-factor authentication, NAS-admin reset, and local console recovery for the owner. **No backdoor and no default/master password.**
- **Account protection** — failed-login lockout, sessions cleared on reset, and recovery attempts audit-logged.
- **Essential Eight in practice** — application control and patching guidance, restricted admin privileges, multi-factor authentication, regular backups with restore testing, and hardening defaults are built into setup, Pre-Install/Post-Install and Help guidance across KirraSyncAU apps.

![KirraPlay secure sign-in — password eye, strength meter, Essential Eight card and password recovery](docs/screenshots/login-essential-eight.svg)

📖 Full guide: [docs/ACCOUNT-RECOVERY.md](docs/ACCOUNT-RECOVERY.md) — recovery codes, 2FA, SSO/console reset, and what to do if you are locked out.
<!-- /kirra-e8-security -->

## What it does

Play your music in the app: queues, playlists, shuffle/repeat, resume where you left off, local files, drag & drop and open streams. Installable PWA, dark/light, keyboard shortcuts, and “Play on…” hand-off to any KirraCast room.

## How it fits

KirraPlay is the client half of the suite: it talks to a KirraMedia server (see the KirraMedia repo), or install all three apps together from KirraPlaySuite.

Version **0.7.7** (build 0.7.7+20261230). Sibling repos: [KirraPlay](https://github.com/KirraSyncAU/KirraPlay) · [KirraMedia](https://github.com/KirraSyncAU/KirraMedia) · [KirraCast](https://github.com/KirraSyncAU/KirraCast) · [KirraPlaySuite](https://github.com/KirraSyncAU/KirraPlaySuite)

## Help → About

In the app, **Help → ⭐ About KirraPlay** (no separate About tab) shows version/build, links to [this repo](https://github.com/KirraSyncAU/KirraPlay), the [KirraSyncAU organisation](https://github.com/KirraSyncAU), [releases/updates](https://github.com/KirraSyncAU/KirraPlay/releases), the [changelog](CHANGELOG.md) and [issue reporting](https://github.com/KirraSyncAU/KirraPlay/issues), plus **Copy system info** (no passwords, tokens or secrets). The small version in the header/footer opens it.

## Credit

Concept, idea, product vision and project management — **Rasel Mahmud** (founder, KirraSyncAU). Developers: Ashi and Arizrah on his team.

KirraSyncAU builds open, secure, subscription-free software. Copyright contact: KirraSyncAU@gmail.com

MIT licence — see LICENSE.
