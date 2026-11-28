# alxbl/aur

Personal PKGBUILD repository for tools that have no official or AUR package. Most are repackaged upstream binaries; some are built from source. Each directory is one package; nothing is pre-built.

> **NOTE**: This has only been tested with `paru` and may or may not work with
  other AUR package managers.

## Usage

Add to `/etc/paru.conf` or `~/.config/paru/paru.conf`:

```ini
[alxbl]
Url = https://github.com/alxbl/aur
```

`paru` reads custom `[name]` sections as PKGBUILD repositories, so this works alongside the AUR without a separate server.

### Sync

`paru` does not fetch a `Url` repository on its own. Until it has been downloaded, `paru -Sl alxbl` reports `repo alxbl not downloaded`. Download it, and refresh it to pick up new versions, with:

```sh
paru -Sy --pkgbuilds
```

Then:

```sh
paru -Sl alxbl            # list packages
paru -S alxbl/<package>   # build and install
```

Note that `-y` may also refresh the pacman sync databases. Installing after a database refresh without a full upgrade (`-u`) risks a partial upgrade, so prefer `paru -Syu`.

## Layout

```
<pkgname>/PKGBUILD   # one directory per package
<pkgname>/.SRCINFO   # generated, committed
templates/PKGBUILD-bin
update/<pkgname>.sh  # one updater per package
update/check-all.sh  # runs every updater
update/lib.sh        # helpers shared by the updaters
update/test.sh       # offline tests for the above
```

## Packages

| Package | Description |
| --- | --- |
| `istioctl-bin` | Istio command-line tool |
| `fgj-bin` | `gh`-compatible command-line client for Forgejo, the prebuilt x86_64 release from `code.segfault.me/alxbl/fgj` (checksum published with the release) |
| `fgj-git` | `gh`-compatible command-line client for Forgejo, built from the git HEAD with cargo; provides and conflicts with `fgj` |
| `crono-bin` | Command-line client for Cronometer daily nutrition totals, the prebuilt x86_64 release from `code.segfault.me/alxbl/cronometer-cli` (checksum published with the release) |
| `advanced-combat-tracker` | Advanced Combat Tracker v3 for FFXIV under wine. Run `advanced-combat-tracker --setup` once, then `advanced-combat-tracker`. It finds the XIVLauncher.Core prefix (`~/.xlcore/wineprefix`) and wine build by itself; `ACT_PREFIX` and `ACT_WINE` override. |
| `ffxiv-act-parser` | FFXIV parsing plugin for ACT, with the Deucalion network capture library |
| `act-overlay-plugin` | OverlayPlugin for ACT. The plugin downloads its own CEF browser engine on first use. |

Packages that ship a script keep its tests next to it in `<pkgname>/test.sh`.

ACT plugin packages install `plugins/<Name>/<Name>.dll` under `/usr/share/advanced-combat-tracker/`. The launcher copies each plugin into the prefix and enables it in ACT's config the first time, creating a minimal config (which also skips ACT's first-run wizard) if there is none.

A plugin package can ship a default config under `/usr/share/advanced-combat-tracker/config/<file>`. The launcher copies it into ACT's `Config/` directory only if no file of that name exists, so existing settings are never replaced.

## Keeping packages current

```sh
update/check-all.sh -n    # report out-of-date packages, change nothing
update/check-all.sh       # bump what can be bumped
update/check-all.sh <pkgname>...   # only the named packages
```

Each updater looks up the latest upstream version. If it is newer, the updater bumps `pkgver`, resets `pkgrel`, rewrites the checksums and regenerates `.SRCINFO`. When it cannot do all of that, for example because upstream publishes no checksum, it changes nothing and only reports the package as out of date. A bump still needs review and a commit.

`check-all.sh` exits 1 on an error or a package without an updater, 2 if packages are out of date and not bumped, and 0 otherwise.

### Adding a package

Every package needs a matching `update/<pkgname>.sh`, and `check-all.sh` fails until it exists. Copy `update/istioctl-bin.sh`, then define:

- `latest_version`: print the newest upstream version in `pkgver` form.
- `checksums VERSION`: print `<checksum-array> <sha256>` for each array to rewrite, or return non-zero if a hash is unavailable.

Only the first element of a checksum array is rewritten, so the upstream download must come first. Anything else, such as local files or new dependencies, belongs in a manual update; the updater should then only flag it.

Run `update/test.sh` after changing `lib.sh` or `check-all.sh`.

## Conventions

- Name packages that repackage upstream release binaries with a `-bin` suffix.
- A package built from a release tag or archive takes the upstream name (no suffix). A package built from the git HEAD takes a `-git` suffix and a `pkgver()` function; see `fgj-git`.
- Pin `sha256sums`. Never use `SKIP`, except for a git source, which cannot be pinned.
- Regenerate `.SRCINFO` after every PKGBUILD change: `makepkg --printsrcinfo > .SRCINFO`.
- Start a new package from `templates/PKGBUILD-bin`, and add its updater.
