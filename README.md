# CrownOS for Apple Silicon Macs — everything in one clone

```sh
git clone --recurse-submodules https://github.com/aarav50/crownos-mac-full.git
cd crownos-mac-full
git submodule update --remote   # move both parts to their newest main
```

| Folder | What it is |
|---|---|
| [`crownos-mac`](https://github.com/aarav50/crownos-mac) | GitHub Actions that compile CrownOS for aarch64 and layer it on top of the newest Aurora Alarm image, with a first-boot "Installing CrownOS" screen. Publishes the image and its signed catalog. |
| [`crownos-mac-installer`](https://github.com/aarav50/crownos-mac-installer) | The CrownOS Installer macOS app, based on the Aurora Installer by Aurora Silicon (MIT). Installs that image. |

## How the pieces connect

1. `crownos-mac` → **CrownOS packages** action compiles the CrownOS workspace
   (`Crown-OS/crownos`, `main`) into pacman packages.
2. `crownos-mac` → **CrownOS image** action puts those packages and the first-boot installer on top
   of Aurora's image, signs a catalog with the CrownOS catalog key and publishes the release
   marked latest.
3. The app reads
   `https://github.com/aarav50/crownos-mac/releases/latest/download/catalog.signed.json`,
   checks it against the public key it carries, and installs the image.
4. On the Mac's first start, after Aurora's disk encryption and account setup, CrownOS installs
   itself offline and the next sign-in opens the CrownOS desktop.

## First-time setup

1. Make the catalog key (once; keep the printed secret safe):
   ```sh
   cd crownos-mac && python3 scripts/make-catalog-key.py
   ```
   Add the printed line as the `CROWNOS_CATALOG_KEY` secret of `aarav50/crownos-mac`, commit
   `keys/crownos-catalog.ed25519.pub`, and copy it into `crownos-mac-installer` as its README says.
2. Run the **CrownOS packages** action, then **CrownOS image**, in `aarav50/crownos-mac`.
3. Build the app on a Mac (or take the artifact of its **Build app** action) and install it as its
   README says. There is no paid Apple Developer ID: the app is ad-hoc signed.

## Running the installer app

Download `CrownOS-Installer.dmg` from
[crownos-mac-installer releases](https://github.com/aarav50/crownos-mac-installer/releases) (or the
**Build app** action's artifact), drag it to Applications, then:

```sh
xattr -dr com.apple.quarantine "/Applications/CrownOS Installer.app"
```

or open it once and allow it in System Settings → Privacy & Security → Open Anyway.

CrownOS is not provided or endorsed by Aurora Silicon, Arch Linux or Arch Linux ARM.
