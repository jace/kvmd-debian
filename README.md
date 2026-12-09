# kvmd-debian

Debian packages for [PiKVM](https://pikvm.org)'s [kvmd](https://github.com/pikvm/kvmd) and
[ustreamer](https://github.com/pikvm/ustreamer), for Debian 13 (trixie) and Raspberry Pi OS, built
against Debian's own Python.

## Scope

**Packaging of upstream only.** Patches here exist only to make upstream run on Debian, never to add
features. Today that is:

- `kvmd`: a build step that adds `from __future__ import annotations` to every module when building
  with Python older than 3.14 (upstream targets 3.14's lazy annotations), and patch 0001, which makes
  `kvmd-otg` tolerate kernels without PiKVM's CD-ROM inquiry-string patch.
- `ustreamer`: no patches; built with systemd support only (no GPIO, DRM pass-through or Janus).

Site-specific configuration (overrides, EDIDs, extra tools) belongs in the machine's own repository.

## Packages

| Package | From |
|---|---|
| `ustreamer`, `python3-ustreamer` | ustreamer, tag and commit in `versions.env` |
| `kvmd` | kvmd (Python, architecture-independent) |
| `kvmd-platform-v2-hdmi-rpi4` | kvmd's per-board configuration: Raspberry Pi 4 with a TC358743 HDMI-to-CSI bridge |

Services are installed but not enabled. The boot configuration (`dtoverlay=tc358743`,
`dtoverlay=dwc2,dr_mode=peripheral`) is left to the administrator.

## Installing

Each [release](https://github.com/jace/kvmd-debian/releases) has the four `.deb` files for arm64. With [deb-get](https://github.com/wimpysworld/deb-get), which also upgrades them later (`deb-get upgrade`):

```
echo https://raw.githubusercontent.com/jace/kvmd-debian/main/kvmd-debian | sudo tee /etc/deb-get/kvmd-debian.repo
deb-get update
deb-get install ustreamer python3-ustreamer kvmd kvmd-platform-v2-hdmi-rpi4
```

The `kvmd-debian/` folder is that deb-get repository: its `manifest` lists the packages, and each file in `packages/` tells deb-get where the latest release's file is.

## Releases

`.github/workflows/release.yml` follows upstream: every day it moves `versions.env` to the newest kvmd and ustreamer tags (`scripts/bump-upstream`, which starts a changelog entry at revision `0kvmd1`), builds on an arm64 runner, installs the packages in a clean Debian 13 and checks they run (`scripts/smoke-test`). Only when all of that passes does it commit the bump and publish a release, tagged `kvmd-<version>_ustreamer-<version>`. A push that changes the packaging releases the same way, so a packaging fix needs a new changelog entry (a new revision) to be released. When upstream breaks the build or the test, the workflow fails and nothing is released.

## Building

```
./build.sh ustreamer      # on an arm64 host with Docker (arm64 packages)
./build.sh kvmd
```

Each build runs in a clean `debian:trixie` container, checks that the pinned tag resolves to the
pinned commit, and leaves the `.deb` files in `out/`.

## Licence

GPL-3.0, as upstream.
