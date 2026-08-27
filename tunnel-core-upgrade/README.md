# Tunnel-core engine upgrade (ML-KEM + device region)

This folder contains an upgrade for the Go tunnel engine
(`shirokhorshid/psiphon-tunnel-core`, branch `shirokhorshid`, base commit
`df55f0ac`).

## What it does

1. **Crypto subtree → x/crypto/ssh v0.54** (byte-for-byte upstream state):
   - ML-KEM hybrid **post-quantum** key exchange for SSH tunnels
   - SHA-1 removed from SSH KEX negotiation + other security fixes
2. **Vendor bump**: `golang.org/x/{crypto,sync,sys,term}` to the versions
   upstream uses (v0.54.0 / v0.22.0 / v0.47.0 / v0.45.0)
3. **Device region auto-detection** (new `psiphon/common/deviceregion`
   package): when the Android app doesn't send `DeviceRegion`, the engine
   derives it from timezone/locale and reports `device_region` to the
   server → better server matching → faster, more reliable connections.

Copied subtrees were verified **byte-identical** to upstream master, and
they do not overlap any Shirokhorshid-customized file, so the AAR build
(Go 1.26.5, GOPATH mode, vendored deps) is unaffected by the local
customizations.

Deliberately **not** included (they touch fork-customized files or need
server-side support — next round, with a Go toolchain to verify):
DTLS v3.1.5, uTLS ClientHello fragmentation, inproxy portmapper rework,
controller lock-contention fixes, light proxy, DSL access tokens.

## Apply it to the tunnel-core fork

`engine-upgrade.bundle` (preferred — keeps one clean commit `cdf39817`):

```sh
cd psiphon-tunnel-core                      # your clone of shirokhorshid/psiphon-tunnel-core
git fetch /path/to/engine-upgrade.bundle engine-upgrade
git push origin engine-upgrade:shirokhorshid
```

Or `engine-upgrade.patch` (plain apply, you author the commit):

```sh
cd psiphon-tunnel-core
git checkout shirokhorshid
git apply /path/to/engine-upgrade.patch
git commit -am "engine: x/crypto/ssh v0.54 (ML-KEM) + device region auto-detection"
git push origin shirokhorshid
```

> Prerequisite: the fork's `shirokhorshid` branch must still be at
> `df55f0ac` (or the patch must apply cleanly; check with
> `git apply --check`).

## Build

The Android CI in this repo builds the AAR from the tunnel-core fork:

1. **(One-time, requires repo admin)** bump the Go version in
   `.github/workflows/build.yml` line ~33:
   `go-version: '1.26.3'` → `go-version: '1.26.5'`
   (matches upstream's toolchain requirement after the crypto upgrade).
2. Push the upgrade to the fork (above).
3. Run the **"Build & Release"** workflow on this repo
   (Actions tab → Run workflow). Inputs:
   - `clean_build`: true
   - `tunnel_core_ref`: `shirokhorshid` (default)
4. The release is published with the APK + SHA-256/MD5.
