@../phosh-toolkit/agents/core.md

# aports

Alpine packages (APKBUILDs) of nexumia-de, built by CI and published as
one signed apk repository on GitHub Pages: `https://apk.nexumia.de/edge`,
added on devices with the tag `@nexumia`. Like Alpine's own aports, the
sources stay in their repositories; each APKBUILD pins an exact commit.
Knowledge of this repository: [docs/index.md](docs/index.md).

## Rules

- One directory per package with its `APKBUILD`, in Alpine's style.
  Pin `_commit` and `sha512sums`; `scripts/update.sh` moves the pin.
- A distribution's package rebuilt with a change (`pcsc-lite`,
  `networkmanager`) follows the rules in
  [docs/repository.md](docs/repository.md#distribution-packages-with-a-change);
  never edit `networkmanager/APKBUILD` by hand, change
  `scripts/update-networkmanager.sh`.
- Never commit the private signing key; it lives in the secret
  `APK_SIGNING_KEY`. The public key in `keys/` must keep the name the
  workflow's `KEY_NAME` uses.
- Before a pull request, build the changed package on the phone with
  `scripts/build.sh` (see [docs/repository.md](docs/repository.md)).
