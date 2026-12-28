---
type: Playbook
title: apk repository
description: How the packages are built, signed and published at apk.nexumia.de, kept current, set up once by the owner, and who can publish.
resource: ../.github/workflows/publish.yml
tags: [alpine, apk, packaging, ci, pages, signing]
generated: { by: claude-code/2.1.308, at: 2026-10-28T12:40:00Z }
sources:
  - id: apk-tags
    resource: https://wiki.alpinelinux.org/wiki/Alpine_Package_Keeper
    title: Alpine wiki, Alpine Package Keeper (repository tags)
  - id: pages-domain
    resource: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site
    title: GitHub Docs, custom domain for a GitHub Pages site
  - id: environments
    resource: https://docs.github.com/en/actions/managing-workflow-runs-and-deployments/managing-deployments/managing-environments-for-deployment
    title: GitHub Docs, environments (secrets, deployment branches, required reviewers)
---

# Why

The owner's phone needs packages that the distribution does not ship,
first `android-translation-layer` built from the fork's `phosh` branch
(Alpine's package is upstream without the fork's fixes). One central,
signed apk repository serves them, like
[phosh-apps](../../phosh-toolkit/docs/app-repository.md) serves the
Flatpak apps. It needs its own repository and domain because one Pages
site has one custom domain, and `flatpak.nexumia.de` is already the
Flatpak remote's address.

# Pieces

```
<package>/APKBUILD          pinned _commit + sha512sums (Alpine style)
scripts/update.sh           moves the pin to the newest commit of the source branch
scripts/build.sh DEST       abuild for every package not yet in DEST/edge/<arch>/, dependencies first, then index (also on the phone)
scripts/fetch-published.sh DEST  the packages published now into DEST/edge/<arch>/, so they are not rebuilt
scripts/ci-build.sh         root in alpine:edge: edge/testing, apk upgrade, alpine-sdk, systemd-dev@pmos-systemd, keys, build.sh -F -r
keys/<name>.rsa.pub         public signing key

publish.yml       pull request: build with a throwaway key, publish nothing;
                  the built .apk files as artifact packages-aarch64 (7 days)
                  push to main: build in environment apk-signing, sign,
                  site = edge/aarch64/{APKINDEX.tar.gz,*.apk} + keys/ + index.html,
                  deploy to Pages → https://apk.nexumia.de/
update-check.yml  daily 03:41 UTC: scripts/update.sh per package, one pull request each
dependabot.yml    weekly: GitHub Actions SHAs
```

- Packages are built for aarch64 on `ubuntu-24.04-arm` in `alpine:edge`
  (pinned by digest, then `apk upgrade`d so packages link against
  current edge, like the devices).
- Only packages whose `<pkgname>-<pkgver>-r<pkgrel>.apk` is not yet
  published are built; the others are downloaded from the site and
  indexed again. A changed APKBUILD therefore needs a new `pkgver` or
  `pkgrel`, like in Alpine. A removed package directory drops its
  packages on the next publish. The first build of `art_standalone`
  takes most of an hour (job timeout 180 minutes); after that a publish
  rebuilds only what changed.
- The site holds only the newest build; apk keeps installed versions,
  but the repository has no older ones to downgrade to.
- The repository name is `edge` (the Alpine branch the packages are
  for), the tag on devices `@nexumia`.

# Packages

| Package | Source | Notes |
|---|---|---|
| `android-translation-layer` | `nexumia-de/android_translation_layer`, branch `phosh`, as GitHub archive of the pinned commit | Follows Alpine's APKBUILD and upstream's nightly one: JDK 17, maven and `-Ddownload_tool_deps=true` (`options="net"`) for `tools/jni_upcall_gen`; `gtk4-layer-shell-dev` for the on-screen keyboard. `checkdepends` has `gst-plugins-good`: the test `player` plays a WAV file through GStreamer. Dependencies `art_standalone`, `bionic_translation` and `libopensles-standalone` from this repository. Version `0_git<commit time, UTC>`. |
| `art_standalone` (with `libandroidfw`, `adbd`, `-dev`) | `nexumia-de/art_standalone`, branch `phosh`, as GitHub archive of the pinned commit | APKBUILD from Alpine's `testing/art_standalone` (alpinelinux/aports `f35539597b0e`). The fork's `phosh` is upstream plus three fixes as commits: wolfssljni ignores sessions freed on connection close when setting the TLS session timeout (`IllegalStateException: Object has been freed` crashed F-Droid), wolfssljni guards its session store with a lock (`ConcurrentModificationException` crashed F-Droid while downloading), and `LambdaMetafactory` builds libcore's own lambdas with `java.lang.reflect.Proxy` (dx keeps their `invokedynamic`; `java.time.format.DateTimeFormatter` failed for DB Navigator). No `-dbg`. Version `0_git<commit time, UTC>`, above Alpine's `0_git<date>` of the same upstream state. |
| `bionic_translation` (with `-dev`, `-dbg`) | `nexumia-de/bionic_translation`, branch `phosh`, as GitHub archive of the pinned commit | APKBUILD from Alpine's `testing/bionic_translation` (alpinelinux/aports `f35539597b0e`). The fork's `phosh` is upstream plus `__register_atfork` (what the NDK's `pthread_atfork` calls) and `__strncat_chk`, without which Hermes (React Native) and Akamai's library fail to load. aarch64 only. Version like `art_standalone`. |
| `ifdnlnfc` | `nexumia-de/ifdnlnfc`, branch `phosh`, as GitHub archive of the pinned commit | pcscd IFD handler for kernel NFC devices (netlink + `AF_NFC`); installs `/usr/lib/libnlnfc.so` and `/etc/reader.conf.d/libnlnfc` (`CHANNELID 0` = `nfc0`). pcscd needs `CAP_NET_ADMIN` (a drop-in on the device). The fork's `phosh` is upstream (`jurajsarinay/ifdnlnfc`, `main`) plus one change: it polls for Type 2 tags (MIFARE Ultralight, NTAG) too and shows them as PC/SC storage cards (ATR of PC/SC part 3, UID through `FF CA`, raw frames through the transparent exchange `FF C2`), which ATL's `android.nfc` needs for NDEF tags. Version like `art_standalone`. |
| `pcsc-lite` (and its subpackages) | Alpine's `main/pcsc-lite` (alpinelinux/aports `2db26b3af596`), release tarball | Only change: `-D libsystemd=true` (and `systemd-dev` instead of `eudev-dev`). Alpine builds without libsystemd but ships `pcsc-lite-systemd` (socket unit, `--auto-exit`); such a pcscd ignores the socket, creates its own world-writable one, deletes it on exit and gets restarted in a loop by the socket unit. `systemd-dev` comes from postmarketOS' `extra-repos/systemd` (tag `@pmos-systemd`, key `keys/pmos/`), installed by `scripts/ci-build.sh`. `pkgrel` 100+ (above Alpine's); `scripts/update.sh` follows Alpine's `pkgver`. Drop the package when Alpine or postmarketOS builds pcscd with libsystemd. |
| `networkmanager` (and its subpackages) | postmarketOS' `extra-repos/systemd/networkmanager` (pmaports commit in `_pmaports`), release tarball | One patch, `wwan-disconnect-own-bearer.patch`: see [Distribution packages with a change](#distribution-packages-with-a-change). Version `9999<upstream>` like postmarketOS', `pkgrel` theirs plus 101. `networkmanager-wwan` provides `networkmanager-ims-safe`. |
| `libopensles-standalone` (with `-dev`, `-dbg`) | `android_translation_layer/libopensles-standalone` on GitLab, branch `known_working_desktop_build` (upstream's only branch), as GitLab archive of the pinned commit | APKBUILD from Alpine's `testing/libopensles-standalone` (alpinelinux/aports `3044a813`), which is stuck at upstream's 2025-09-13 state; upstream has since added an SDL `AudioRecorder` backend (recording through OpenSL ES from native code; Java's `AudioRecord` in ATL uses ALSA and does not go through it). No fork, as there are no fixes to carry; one is made when a fix is needed. aarch64 only. Version like `art_standalone`. |

# From a fix to the phone

`libopensles-standalone` carries no fixes and is pinned straight to
upstream on GitLab: only step 3 below applies to it, and
`scripts/update.sh` reads GitLab's public API without a token.

The other three packages are built from a fork in `nexumia-de` with the same
branches: `master` identical to upstream on GitLab, `phosh` (default)
upstream plus the fork's fixes as commits. These packages carry no
patches here, so a fix is a pull request in the fork, not a `.patch`
file in this repository. The exception is a distribution's own package
rebuilt with a small change, see
[below](#distribution-packages-with-a-change).

1. Upstream changes: the fork's `.github/workflows/sync-upstream.yml`
   (daily 02:17 UTC) mirrors GitLab's `master` and opens a pull request
   `master` -> `phosh`; the firm merges it with a merge commit.
2. Fixes: a pull request into the fork's `phosh`; the firm (GitHub
   account `identical7`) reviews and merges it
   ([decision](https://github.com/nexumia-de/phosh-toolkit/blob/main/docs/decisions/agents-merge.md)).
3. `update-check.yml` (daily 03:41 UTC) pins the newest commit of each
   package's source branch in a pull request `update/<package>`; the firm
   merges it. For an immediate update run `scripts/update.sh <package>`
   on such a branch and open the pull request by hand.
4. The push to `main` publishes; devices get it with `apk upgrade`.

A changed upstream build (new dependency, new file to install) shows up
as a failing build of the pin pull request; Alpine's APKBUILD in
`testing/` is the reference for the fix.

# Distribution packages with a change

`pcsc-lite` and `networkmanager` are not nexumia-de software: each is
the distribution's package, rebuilt with one change the phone needs
until the distribution or upstream has it. Rules for such a package:

- The APKBUILD and its files are the distribution's, unchanged except
  for the change, a header that names it, and the `pkgrel` (theirs plus
  101, or from 100 where theirs is not followed). No fork: a fork of a
  project this size would have to be kept in step for one line. The
  change is a build option (`pcsc-lite`) or one `.patch` file
  (`networkmanager`).
- `scripts/update.sh` follows the distribution, so the package is never
  older than theirs: `pcsc-lite` takes Alpine's `pkgver`;
  `networkmanager` is rebuilt whole by
  `scripts/update-networkmanager.sh` from the newest pmaports commit
  that touched the package (files downloaded, the four edits applied,
  the commit recorded in `_pmaports`). A change that no longer fits
  fails the script or the build of the pull request, and nothing is
  published.
- On the device the package is installed with the tag, for
  `networkmanager` every installed subpackage
  (`apk add networkmanager@nexumia networkmanager-wwan@nexumia …`), so
  apk prefers this repository's build.
- Where another package needs the change, the changed package provides
  a capability and the other depends on it: `networkmanager-wwan`
  provides `networkmanager-ims-safe`. apk then keeps this build rather
  than upgrade to one without the change, so an update cannot remove
  the fix silently; the upgrade is held until this repository has
  followed.
- The change goes upstream; the package is dropped here once the
  distribution ships it.

`networkmanager`'s patch: at a deactivation of the WWAN connection
(mobile data switched off, and every suspend) NetworkManager 1.58 calls
ModemManager's `Simple.Disconnect` with an empty bearer path, which
disconnects all bearers of the modem, also the IMS PDN that a VoLTE
daemon (imsd on the Fairphone 6) created. VoLTE is then gone until the
daemon notices. With the patch NetworkManager passes the path of the
bearer its own connection brought up, and disconnects nothing when it
has none. Upstream: NetworkManager work item 2050 (open). Checked on
the Fairphone 6 on 2026-12-11 with a build of this APKBUILD without the
`provides` line: `nmcli device disconnect` and a suspend end the
internet bearer only, the IMS bearer and imsd's registration stay;
before, both bearers ended.

# Building on the phone

With the makedepends installed (as `claude`, `-d` skips the check of the
runtime dependency `libopensles-standalone`):

```sh
scripts/fetch-published.sh /tmp/apkrepo   # optional: only build what is not published
scripts/build.sh /tmp/apkrepo -d
```

`build.sh` builds in `mktemp -d`. On the phone `/tmp` is a 3.6 GB RAM
disk, which `art_standalone` fills while packaging ("No space left on
device" after about an hour); build it with
`TMPDIR=$HOME/build-tmp` (on the disk) instead.

The package lands in `/tmp/apkrepo/edge/aarch64/`. The final index step
fails unless the signing key's public part is in `/etc/apk/keys`
("UNTRUSTED signature"); the package itself is complete.

# One-time setup by the owner

Done on 2026-10-28: repository `nexumia-de/aports`, DNS `CNAME`
`apk.nexumia.de` → `nexumia-de.github.io`, Pages source "GitHub Actions"
with custom domain `apk.nexumia.de`[^pages-domain], key pair
`nexumia-de-20261028.rsa` (RSA 4096, created by the owner; public part in
`keys/`), and the environment `apk-signing` with deployment branch
`main` and the environment secret `APK_SIGNING_KEY`[^environments].
Pull request #1 was merged and published the first package; the
published `edge/aarch64/APKINDEX.tar.gz` verifies with the public key
(`apk --keys-dir <dir> verify`) and is untrusted without it.

Still to do:

1. In `apk-signing`: the owner as required reviewer, and "Allow
   administrators to bypass configured protection rules" off (the
   agent's token acts as the owner's admin account). Not confirmed on
   2026-10-28.
2. "Enforce HTTPS" in the Pages settings once the certificate exists.
3. Optional: secret `UPDATE_TOKEN` (see `update-check.yml`) so CI builds
   the update pull requests; otherwise the setting "Allow GitHub Actions
   to create and approve pull requests" must be on.
4. On the device, as root (the owner runs root commands with `sudo`):
   ```sh
   wget -O /etc/apk/keys/nexumia-de-20261028.rsa.pub https://apk.nexumia.de/keys/nexumia-de-20261028.rsa.pub
   echo "@nexumia https://apk.nexumia.de/edge" >> /etc/apk/repositories
   apk add android-translation-layer@nexumia
   ```
   A device that already has Alpine's `libopensles-standalone` switches
   once with `apk add libopensles-standalone@nexumia`.
   apk takes packages from a tagged repository only when they are
   requested with the tag, and keeps them there on `apk upgrade`, even if
   the distribution has a newer version.[^apk-tags]

# Trust

Installing a package runs its install scripts as root, so whoever can
publish here can run code as root on the devices. The agent works with a
token of the owner's own GitHub account: on GitHub it acts as the owner,
so "only the firm merges" is a rule, not a barrier. The barriers are:

- The token has no access to secrets or Pages settings (`403`, checked
  2026-10-28), so the agent can neither read nor set the key.
- With the environment `apk-signing` (deployment branch `main`, required
  reviewer), only jobs on `main` see the key, and each publish waits for
  the owner's approval in GitHub. Without it, any workflow run on a push
  can read a repository secret, including one the agent could write
  with workflow permission.
- Every published package comes from a commit in `main` and a public CI
  run; the index page links the commit.

Rotation: new key pair with a new date, new secret, new file in `keys/`,
`KEY_NAME` in `publish.yml`, and the new public key on every device.
