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
| Theme | Alpha 6 — **Clean** native default (follows Light/Dark, neutral cards, system red); **Keyway Red** kept as a switch in Settings → Theme Manager. Alpha 8: the accent colour now tints every window, the iPad sidebar / floating tab bar icons, the Keyway home controls and dialogs |
| Sideloaded Apps home | Active / Inactive columns, swipeable pages, glowing cards in Keyway Red / neutral cards in Clean, glass expand; App IDs page; iPad layout |
| Sources | Alpha 6 — News and Browse removed from Keyway; Sources kept (sidebar tab on iPad, Sources-only sheet on iPhone/compact) |
| `lara-f2` 3-app-limit bypass | Alpha 4+ — ANE F2 exploit runs in-process inside Keyway, escapes sandbox, clears Apple's per-app free-profile flag; Alpha 6 adds per-app result rows and full `ds_fini` teardown + background cancellation; Alpha 7 adds real app names in results; Alpha 8 clears the blocking APFS directory flags (`UF_IMMUTABLE` / `UF_APPEND` / `SF_*`) before `removexattr` and restores original owner/mode/flags afterwards — fixes the `EPERM` failures on StikDebug / Madeira |
| GitHub Releases | Alpha 8 out — [v0.7.0-alpha.8](https://github.com/gamingtech-bit/keyway/releases/tag/v0.7.0-alpha.8) |

## What was broken, and what this fixes

**`-20970` — "Your account information was entered incorrectly".**
Since 25 December 2026 Apple's GrandSlam endpoint requires the first sign-in request to name the app that makes it. SideStore's signer did not. Keyway sends the client identity headers (`X-Apple-Client-App-Name`, `X-Apple-I-Client-Bundle-Id`, `X-Apple-App-Info`, `X-Xcode-Version`, serial fallback `C02000000000`), `capp` in the client data, and normalizes `<macOS;` to `<Mac OS X;` (which Apple answers with HTTP 503).

**`-29004` — "possible environment mismatch".**
Apple refuses about half of all newly provisioned anisette identities (worse since 25 December), always answers the same way for the same identity, and never accepts a refused one again. Keyway provisions a **new** identity on `-29004` and retries — set up with the placeholder serial `C02000000000`, which Apple accepts where it refuses plain ones. It walks the anisette server list, skips dead and Android-ADI servers, and **stops immediately** on real account problems (wrong password, rate limit, locked account) so it cannot lock you out.

## Install

Grab a build from [Releases](https://github.com/gamingtech-bit/keyway/releases) (Alpha 8: `v0.7.0-alpha.8`) and sign it with [iLoader](https://iloader.app/) 2.4.8+ using your own Apple ID. Builds are fake-signed; iLoader re-signs them on install.

- **Standalone:** `Keyway-*.ipa`
- **Inside LiveContainer:** `LiveContainer+Keyway-*.ipa` — LiveContainer 3.8.18 with Keyway embedded as its SideStore. Install the combined IPA; open SideStore from inside LiveContainer.

To update the combined build, install the new `LiveContainer+Keyway-*.ipa` over the existing app with iLoader — your LiveContainer apps and data stay in place. Don't Refresh/Delete the LiveContainer row inside Keyway; it's the host, not a SideStore-managed app.

Under the hood the bundle identifier stays `com.SideStore.SideStore`, so App Groups, iLoader signing and LiveContainer's SideStore integration keep working.

First sign-in can take a while: that is the identity rotation doing its job. A real error (wrong password, rate limit) stops at once.

## Repository layout

```
patches/
  auth-failover-sidesign.patch     SideSign: GrandSlam client headers, -29004 identity failover
  auth-failover-sidestore.patch    SideStore: fresh-identity retry hookup, server/client selection
  keyway-brand.patch               Keyway display name + AppIcon set (ward-W, all sizes)
  keyway-theme.patch               OLED black + red restyle, glass controls, tab tweaks
  keyway-home.patch                Sideloaded Apps home, App IDs page, feeds sheet, credits
  keyway-bypass.patch              in-process lara-f2 ANE F2 exploit, 3-app bypass, Clean/Keyway Red themes, iPad layout, Sources only, teardown, refresh self-heal
  sidesign-grandslam-20970.patch   earlier standalone -20970-only SideSign patch (superseded by auth-failover)
.github/workflows/
  bench-keyway.yml                 Keyway standalone + LiveContainer+Keyway builds
  bench-lc-sidestore.yml           earlier LiveContainer + SideStore build
  bench-sidestore-20970.yml        earlier standalone -20970 build
assets/
  icon.png                         Keyway mark
```

Builds run on GitHub-hosted `xcode-27` runners with Xcode 27.2. Workflows clone SideStore at pinned commits: `SideStore/SideStore@a6cb0e7b` (standalone), `LiveContainer/SideStore@41ced8cb` (ships BariStore's GrandSlam sign-in fix; combined job skips the auth patches) + `LiveContainer/LiveContainer@527ea7ec` (combined). The combined job runs after the standalone job (`needs: keyway`) so the two don't compete for the single free runner.

## Credits and license

- [SideStore](https://github.com/SideStore/SideStore) — AGPL-3.0. Keyway is a fork; all original SideStore code and the SideSign library remain under their licenses.
- [LiveContainer](https://github.com/LiveContainer/LiveContainer) — AGPL-3.0. Combined build uses the official `build_github.sh` packaging flow.
- Auth failover logic ported from [BariStore](https://github.com/barismd/BariStore) (MIT) via [itzzArshad/livecontainer-sidestore-fix](https://github.com/itzzArshad/livecontainer-sidestore-fix) (MIT).
- GrandSlam findings cross-checked against `nab138/isideload`, `SideStore/SideSign#13/#14/#15`, and `second-light/Sidelight`.
- 3-app bypass and in-process ANE F2 exploit engine vendored from [lara-f2](https://github.com/Ping-2o/lara-f2) (GPL-3.0 / AGPL-3.0 components; notices under `VendorLicenses/lara-f2`, including Terminus, XPF, libgrabkernel2 and ChOma).

Keyway itself is AGPL-3.0 (see `LICENSE`). Private use is free; if you ship modified builds, ship the source too.
