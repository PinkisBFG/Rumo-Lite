# Rumo Lite 1.0.0 Demonstrate

**Android 15 for Allwinner H700 handhelds** · Tested on the Anbernic RG35XX H.

This edition uses the unofficial LineageOS 22.1 build `22.1-20250104-UNOFFICIAL-35xxsp` (`AP4A.241205.013`). Rumo Lite is an independent community project. Future releases will move away from LineageOS. Our next target is an AOSP-based Generic System Image (GSI) for handhelds.

> The [recovered source kit](BUILD.md) is partial. Matching kernel sources and some third-party redistribution terms remain unverified.

**Rumo Lite** boots from microSD directly into **LumaDeck Lite**, a controller-first launcher for Anbernic’s H700 family. It runs Android 15 based on LineageOS 22.1 and brings your ROM folders and Android apps together in one library.

[**Download 1.0.0 · 815 MiB ZIP**](https://github.com/PinkisBFG/Rumo-Lite/releases/download/v1.0.0/Rumo-Lite-RG35XXH-1.0.0.img.zip) · [SHA-256 checksums](https://github.com/PinkisBFG/Rumo-Lite/releases/download/v1.0.0/Rumo-Lite-RG35XXH-1.0.0-SHA256SUMS.txt) · [Release notes](https://github.com/PinkisBFG/Rumo-Lite/releases/tag/v1.0.0)

**Tested on the RG35XX H only.** Check [your model](#h700-compatibility) before flashing. This community build uses public Android test keys and permissive SELinux. Keep sensitive data and personal accounts off the device. See [security and licensing](BUILD.md).

<p align="center"><img src="rumo-lite-boot.gif" width="400" alt="Rumo Lite startup animation preview"></p>

[Screenshots](#inside-lumadeck-lite) · [Compatibility](#h700-compatibility) · [Installation](#installation) · [Emulators](EMULATORS.md) · [Controls](#controls) · [Screen recording](#screen-recording) · [Power](#power-and-usb) · [Build guide](BUILD.md)

## On the handheld

- Browse games by system, set cover art, pin favorites and return to recently played titles. Keep Android games next to your ROM folders.
- Launch games with twelve bundled emulators, including PPSSPP for PSP. Genesis and NES controls have been tested in gameplay on the RG35XX H.
- Use the physical F button for screenshots, recording and a virtual pointer in apps that expect touch.
- Choose English, Russian, Spanish or German. Adjust the launcher sounds, pick background music or open the full-screen Rumo companion.

## Inside LumaDeck Lite

Captured from the release APK in an Android 9 emulator at 640 × 480. The firmware runs Android 15. The library uses sample titles for illustration. No ROMs are included.

| Game library | Cover search |
| --- | --- |
| ![Eight demo games grouped by console](lumadeck-home.png) | ![Search by title and platform or choose a local image](lumadeck-cover.png) |

| App catalog | Add games |
| --- | --- |
| ![Browse controller-friendly games and utilities](lumadeck-catalog.png) | ![Import a folder or select an individual ROM](lumadeck-add.png) |

| Settings | Rumo |
| --- | --- |
| ![Adjust the launcher with the D-pad](lumadeck-settings.png) | ![Meet the full-screen cartridge companion](lumadeck-rumo.png) |

## H700 compatibility

Rumo Lite recognizes these 11 Anbernic profiles. Version 1.0.0 loads `RUMO-H.DTB` before Android starts. The setup menu changes the device identity after boot. It cannot change the panel driver, board wiring or power management. The RG35XXH part of the filename identifies that boot configuration.

| Anbernic handheld | Rumo Lite 1.0.0 | Hardware checks |
| --- | --- | --- |
| **RG35XX H** | **Tested on hardware** | Reference device for the controls below |
| RG35XX Plus | Untested | Panel revision and controls without sticks |
| RG35XX (2024) | Untested | Board revision and button mapping |
| RG35XX SP | Untested | Lid switch, suspend and resume |
| RG35XX Pro | Untested | Both sticks and button mapping |
| RG28XX | Untested | Panel initialization and controls |
| RG34XX | Untested | 720 × 480 panel and scaling |
| RG34XX SP | Untested | 720 × 480 panel, lid switch and sticks |
| RG40XX H | Untested | Panel, sticks and audio |
| RG40XX V | Untested | Panel, single stick and button mapping |
| RG CubeXX | Untested | 720 × 720 panel and square layout |

**Untested** means boot may fail or the display, controls and charging may behave differently. The original RG35XX and the RG35XX (2024) are different devices. Check the exact model before selecting an image.

Hardware references · [REG Linux device inventory](https://reglinux.org/wiki/release/) · [RG34XX SP](https://anbernic.com/products/rg34xxsp) · [RG34XX](https://anbernic.com/products/rg34xx) · [RG CubeXX](https://anbernic.com/products/rg-cubexx)

## Installation

1. Back up your saves and keep your working card. **Writing this image erases every partition on the destination card.**
2. Download the file ending in `.img.zip` from the release. GitHub’s automatic source archives contain the repository documents. Compare the ZIP with the checksum file before extracting it.
3. Extract the single IMG (3,896,508,416 bytes). Use a disk image writer with verification enabled. Double-check the destination and decline any Windows prompts to format the new partitions.
4. With the handheld off, insert the card into **TF1**. Boot and let setup finish. If prompted, choose your exact model.
5. Connect Wi-Fi and check the clock. Copy your games over USB, then open **Add** in LumaDeck Lite and select the parent folder. See the [library guide](EMULATORS.md).

To return to your original setup, power down and swap back to the original card.

## Controls

**F** is the physical function button on the top edge of the RG35XX H.

| Press | Action |
| --- | --- |
| D-pad · A · B | Move, confirm, go back |
| L2 / R2 | Switch launcher sections |
| Tap F | Home |
| Hold F for 0.6 seconds and release | Recent apps |
| F + L1 | Screenshot |
| F + R1 | Screen recording panel |
| F + X | Toggle pointer mode. F + Y is a configurable alternative |

In pointer mode, move with the stick or D-pad, click with A and go back with B. Turn it off before playing with the gamepad.

## Screen recording

Open **Settings → Screen recording** or press **F + R1**. Press A to start. B hides the panel while recording continues. Reopen it and press A to stop and save. Clips are silent 640 × 480 MP4 files in `Movies/LumaDeck`. Recording stops automatically after three minutes.

## Power and USB

Use a data cable and select **File transfer** in Android. Wait for transfers to finish before unplugging. USB transfers can continue with the display off.

Standby uses suspend-to-idle. For long breaks, shut down the handheld. A tilde before the percentage marks an estimate when the battery reading stalls after charging. Android still uses the controller reading for low-battery warnings and shutdown.

## Related projects

Looking for the Powkiddy Q20 Mini? Use [Rumo Micro](https://github.com/PinkisBFG/Rumo-Micro). The two images target different hardware.
