# Grizzly Assistant releases

Public **macOS downloads** for Grizzly Assistant by Color+Light.

This repository does **not** contain application source. It exists so anyone can download a notarized build without access to the private codebase.

**Download site:** [grizzly.colorandlight.art](https://grizzly.colorandlight.art) (also [GitHub Pages](https://colorandlight.github.io/grizzly-assistant-releases/))

## Install

1. Open the [download page](https://grizzly.colorandlight.art) or the latest [Release](https://github.com/colorandlight/grizzly-assistant-releases/releases).
2. Download `Grizzly-Assistant-x.y.z-arm64.dmg`.
3. Open the disk image and drag **Grizzly Assistant** into Applications.

The app is Developer ID signed and notarized.

In the app: **Grizzly Assistant → Check for Updates…**. Automatic checks run in the background but never install without confirmation.

## Firmware flasher

[grizzly.colorandlight.art/firmware](https://grizzly.colorandlight.art/firmware) installs the single Grizzly controller image over USB in Chrome, Edge, or Firefox.

The page ships one build (currently **0.4.14**, board revision 3.1). To publish a new build, replace the binaries in `firmware/` and the version in `firmware/index.html` and `firmware/manifest.json`. Flash offsets match the PlatformIO rev 3.1 build: bootloader `0x1000`, partitions `0x8000`, `boot_app0` `0xe000`, application `0x10000`.

## Support

Color+Light — [colorandlight.art](https://colorandlight.art)
