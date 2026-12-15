# Directory Update Log

## 2026-11-08
* **Update**: `AGENTS.md` imports only `agents/core.md` from phosh-toolkit instead of its whole `AGENTS.md`, so the GTK app rules and the list of rules that do not apply are gone (toolkit decision "lean agent rules", to use fewer tokens per session).

## 2026-10-28
* **Creation**: [apk repository](repository.md) with `android-translation-layer` from `nexumia-de/android_translation_layer` (branch `phosh`), published at `https://apk.nexumia.de/edge` with the tag `@nexumia`; daily update check and Dependabot for the Actions.
* **First publish**: `android-translation-layer-0_git20261028094753-r0` is live at `https://apk.nexumia.de/edge`; the signing key moved to the environment `apk-signing` ([apk repository](repository.md)).
* **Fixes for DB Navigator**: `art_standalone` gets `lambda-metafactory.patch` (lambdas inside the Java core library, e.g. `java.time`), and `bionic_translation` is added with `__register_atfork` and `__strncat_chk` (React Native, Akamai). Both temporary until Alpine has them ([apk repository](repository.md)).
* **art_standalone with the wolfssljni fix**: Alpine's `art_standalone` plus a one-line backport from upstream wolfssljni, without which F-Droid crashes in ATL; temporary until Alpine has it. Publishing now downloads the packages already published and builds only new versions (`scripts/fetch-published.sh`), so the long ART build runs once per version ([apk repository](repository.md)).
* **art_standalone r102**: `wolfssljni-session-store-lock.patch` guards wolfssljni's session store with a lock; F-Droid crashed with `ConcurrentModificationException` in `WolfSSLAuthStore.updateTimeouts` while downloading over several connections ([repository](repository.md#packages)).

## 2026-10-29
* **ATL with libadwaita**: `android-translation-layer` builds with `libadwaita-dev`, needed from nexumia-de/android_translation_layer pull request #20 on (the page that asks before installing an opened APK).
* **Forks instead of patches**: `art_standalone` and `bionic_translation` are built from the forks `nexumia-de/art_standalone` and `nexumia-de/bionic_translation` (branch `phosh`, the former patches as commits), pinned and updated by `scripts/update.sh` and the daily update check like `android-translation-layer`; no more `pkgrel=10x`. Each fork mirrors upstream daily and opens a pull request into `phosh`. `scripts/build.sh` builds dependencies first ([apk repository](repository.md#from-a-fix-to-the-phone)).

## 2026-11-02
* **libopensles-standalone from upstream**: built here from upstream's newest commit on GitLab (branch `known_working_desktop_build`) instead of Alpine testing's 2025-09-13 snapshot, without a fork. `scripts/update.sh` learns GitLab sources, so the daily update check moves the pin; `scripts/build.sh` builds it before `android-translation-layer` ([apk repository](repository.md#packages)).

## 2026-12-02
* **Pull request packages as artifact**: `publish.yml` uploads the `.apk` files a pull request built (throwaway key) as the artifact `packages-aarch64` for 7 days, so the phone test installs them with `--allow-untrusted` instead of rebuilding `art_standalone` on the phone ([apk repository](repository.md)).

## 2026-12-11
* **networkmanager with the own-bearer patch**: postmarketOS' `networkmanager` rebuilt with `wwan-disconnect-own-bearer.patch`, so a suspend or switching mobile data off no longer disconnects the IMS PDN (VoLTE) on the Fairphone 6; `scripts/update-networkmanager.sh` follows pmaports, `networkmanager-wwan` provides `networkmanager-ims-safe`. New section [Distribution packages with a change](repository.md#distribution-packages-with-a-change), which also covers `pcsc-lite`.

## 2026-12-15
* **Install scripts that are symlinks**: `pcsc-lite.pre-upgrade` and `networkmanager.pre-upgrade` are symlinks at the distributions, but came here as text files holding the target's name, so apk reported `execve: Exec format error` and left the package marked as failed at every later run. They are symlinks again (`pcsc-lite` r101, `networkmanager` r103); `scripts/update-networkmanager.sh` restores such links, and `networkmanager`'s `pkgrel` is now theirs plus 101 ([apk repository](repository.md#distribution-packages-with-a-change)).
