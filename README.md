# Rumo Lite · Android firmware for the Anbernic RG35XX H

**Rumo Lite** boots from microSD directly into **LumaDeck Lite**, a controller-first launcher for the Anbernic RG35XX H. It runs Android 15 based on LineageOS 22.1 and brings your ROM folders and Android apps together on the handheld’s 640 × 480 display.

[**Download 1.0.0 · 815 MiB ZIP**](https://github.com/PinkisBFG/Rumo-Lite/releases/download/v1.0.0/Rumo-Lite-RG35XXH-1.0.0.img.zip) · [SHA-256 checksums](https://github.com/PinkisBFG/Rumo-Lite/releases/download/v1.0.0/Rumo-Lite-RG35XXH-1.0.0-SHA256SUMS.txt) · [Release notes](https://github.com/PinkisBFG/Rumo-Lite/releases/tag/v1.0.0)

<p align="center"><img src="rumo-lite-boot.gif" width="400" alt="Rumo Lite startup animation preview"></p>

[Installation](#installation) · [Emulators](EMULATORS.md) · [Controls](#controls) · [Screen recording](#screen-recording) · [Power](#power-and-usb) · [Build guide](BUILD.md)

## On the handheld

- Browse games by system, set cover art, pin favorites and return to recently played titles. Keep Android games next to your ROM folders.
- Launch games with eleven bundled emulators. Genesis and NES controls have been tested in gameplay on the RG35XX H.
- Use the physical F button for screenshots, recording and a virtual pointer in apps that expect touch.
- Choose English, Russian, Spanish or German. Adjust the launcher sounds, pick background music or open the full-screen Rumo companion.

## Installation

**Target hardware** · Anbernic RG35XX H with Allwinner H700. The final image was tested on this model. Other devices are unverified, even if a matching setup profile appears.

1. Back up your saves and keep your working card. **Writing this image erases every partition on the destination card.**
2. Download the file ending in `.img.zip` from the release. GitHub’s automatic source archives contain the repository documents. Compare the ZIP with the checksum file before extracting it.
3. Extract the single IMG (3,896,508,416 bytes). Use a disk image writer with verification enabled. Double-check the destination and decline any Windows prompts to format the new partitions.
4. With the handheld off, insert the card into **TF1**. Boot and let setup finish. Choose **RG35XX H** if prompted.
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

## Before you install

This independent community build uses Android **userdebug** and **test-keys**. Keep USB debugging off unless you need it. Read the [build and component notes](BUILD.md) for signing and source limitations.

Looking for the Powkiddy Q20 Mini? Use [Rumo Micro](https://github.com/PinkisBFG/Rumo-Micro). The two images target different hardware.
