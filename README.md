# trackIT Systems Homebrew Tap

Homebrew formulae for trackIT Systems tools.

## tsflash

[tsflash](https://github.com/trackIT-Systems/tsflash) flashes OS images to SD cards and Raspberry Pis connected to a USB hub, many in parallel.

```bash
brew install trackIT-Systems/tap/tsflash
```

This adds the tap and installs tsflash together with `rpiboot`. Later releases arrive with `brew upgrade`.

## Maintenance

The formula is updated by hand after each tsflash release (see "Versioning" in the [tsflash README](https://github.com/trackIT-Systems/tsflash#versioning)):

```bash
brew bump-formula-pr --no-fork --version X.Y.Z trackIT-Systems/tap/tsflash
```

This opens a pull request here that updates `url`, `sha256` and the Python resources. `.github/workflows/tests.yml` runs `brew test-bot` on it (audit, build and test on macOS and Linux); merge it once it passes, and users get the release with `brew upgrade`.
