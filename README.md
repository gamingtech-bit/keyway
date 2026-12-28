<p align="center">
  <img src="assets/icon.png" width="180" alt="Keyway icon">
</p>

<h1 align="center">Keyway</h1>

<p align="center">A sideloading store for iOS, forked and modified from SideStore. Black field, red mark, one lock.<br>
Built to get past Apple's December 2026 GrandSlam changes and then to look like our own.</p>

---

## Status

Early. Auth is fixed, the Keyway identity (name + icon) is in, the restyle is in progress.

| Area | State |
| --- | --- |
| GrandSlam `-20970` (client app identity) | Done |
| GrandSlam `-29004` (refused anisette identity) | Done — rotates identity, retries |
| Keyway name + ward-W icon | Done |
| OLED black / red theme | In progress |
| New Sideloaded Apps home (Active / Inactive, liquid-glass expand) | Planned |
| Slide-out Browse / News, App IDs tab, updates pill, Refresh All | Planned |
| `lara-f2` 3-app-limit bypass hook | Later |
| GitHub Releases | First cut once the restyle works |

## What was broken, and what this fixes

**`-20970` — "Your account information was entered incorrectly".**
Since 25 December 2026 Apple's GrandSlam endpoint requires the first sign-in request to name the app that makes it. SideStore's signer did not. Keyway sends the client identity headers (`X-Apple-Client-App-Name`, `X-Apple-I-Client-Bundle-Id`, `X-Apple-App-Info`, `X-Xcode-Version`, serial fallback `C02000000000`), `capp` in the client data, and normalizes `<macOS;` to `<Mac OS X;` (which Apple answers with HTTP 503).

**`-29004` — "possible environment mismatch".**
Apple refuses about half of all newly provisioned anisette identities (worse since 25 December), always answers the same way for the same identity, and never accepts a refused one again. Keyway provisions a **new** identity on `-29004` and retries — set up with the placeholder serial `C02000000000`, which Apple accepts where it refuses plain ones. It walks the anisette server list, skips dead and Android-ADI servers, and **stops immediately** on real account problems (wrong password, rate limit, locked account) so it cannot lock you out.

## Install

Grab a build (Actions artifact for now, Releases soon) and sign it with [iLoader](https://iloader.app/) 2.4.8+ using your own Apple ID. Builds are fake-signed; iLoader re-signs them on install.

- **Standalone:** `Keyway-*.ipa`
- **Inside LiveContainer:** `LiveContainer+Keyway-*.ipa` — LiveContainer 3.8.18 with Keyway embedded as its SideStore. Install the combined IPA; open SideStore from inside LiveContainer.

Under the hood the bundle identifier stays `com.SideStore.SideStore`, so App Groups, iLoader signing and LiveContainer's SideStore integration keep working.

First sign-in can take a while: that is the identity rotation doing its job. A real error (wrong password, rate limit) stops at once.

## Design

- **Palette:** OLED black `#000000`, accent red `#FF2B2B`. Red only on lines, buttons and active state.
- **Icon:** ward-W — two mirrored lock-ward teeth split by a keyhole slot. Source-generated at every size from one geometry (`work/keyway/` in the local bench, applied here through `patches/keyway-brand.patch`).
- **Home (planned, per sketch):** `+ ADD` and Settings at the top, `Sideloaded Apps` title with the Keyway self-update pill, `Refresh All`, two columns — **Active** (installed, `Days: xx`) and **Inactive** (files kept, slot freed, `App size: xx MB`). Tap a card and it morphs open in a liquid-glass sheet. Bottom bar: hamburger that slides My Apps away to reveal Browse + News, and a segmented pill `My apps | App IDs | bypass 3 app limit` (last one is the future lara-f2 hook).

## Repository layout

```
patches/
  auth-failover-sidesign.patch     SideSign: GrandSlam client headers, -29004 identity failover
  auth-failover-sidestore.patch    SideStore: fresh-identity retry hookup, server/client selection
  keyway-brand.patch               Keyway display name + AppIcon set (ward-W, all sizes)
  sidesign-grandslam-20970.patch   earlier standalone -20970-only SideSign patch (superseded by auth-failover)
.github/workflows/
  bench-keyway.yml                 Keyway standalone + LiveContainer+Keyway builds
  bench-lc-sidestore.yml           earlier LiveContainer + SideStore build
  bench-sidestore-20970.yml        earlier standalone -20970 build
assets/
  icon.png                         Keyway mark
```

Builds run on GitHub-hosted `xcode-27` runners with Xcode 27.2. Workflows clone SideStore at pinned commits: `SideStore/SideStore@a6cb0e7b` (standalone), `LiveContainer/SideStore@6c257acf` + `LiveContainer/LiveContainer@527ea7ec` (combined).

## Credits and license

- [SideStore](https://github.com/SideStore/SideStore) — AGPL-3.0. Keyway is a fork; all original SideStore code and the SideSign library remain under their licenses.
- [LiveContainer](https://github.com/LiveContainer/LiveContainer) — AGPL-3.0. Combined build uses the official `build_github.sh` packaging flow.
- Auth failover logic ported from [BariStore](https://github.com/barismd/BariStore) (MIT) via [itzzArshad/livecontainer-sidestore-fix](https://github.com/itzzArshad/livecontainer-sidestore-fix) (MIT).
- GrandSlam findings cross-checked against `nab138/isideload`, `SideStore/SideSign#13/#14/#15`, and `second-light/Sidelight`.

Keyway itself is AGPL-3.0 (see `LICENSE`). Private use is free; if you ship modified builds, ship the source too.
