# Rumo Lite 1.0.0 · Build and component notes

[Handheld guide](README.md) · [Emulator list](EMULATORS.md) · [Recovered source kit](https://github.com/PinkisBFG/Rumo-Lite/releases/download/v1.0.0/Rumo-Lite-RG35XXH-1.0.0-recovered-source.zip)

## What is available

The release contains a full microSD image and a separate recovered patch kit. The kit contains launcher resources and disassembly, recovered Java files, native controller and power code, image tools and verification scripts. The automatic GitHub source archives cover this documentation repository only.

The kit requires the exact RC7 base image, compatible tools and the original local signing key. Neither the key nor the base image is included. This is a partial source release. It cannot independently rebuild the complete OS from scratch.

## Build process

Read `v1.0.0/BUILD.md` in the kit for commands and `rc7/BUILD.md` for tool versions. Work on a copy of the input image. The first pass checks the base and extracts the system partition. The second pass installs versioned files, checks the filesystem and compares 157 tracked payloads. The boot region and data partition are preserved. The launcher reports version 1.0.0 with Android version code 40.

## Security and signing

**Treat 1.0.0 as a dedicated gaming image.** Keep personal accounts, sensitive data and untrusted APKs off it. Leave USB debugging disabled unless needed.

- The Android 15 base identifies itself as unofficial LineageOS 22.1, January 4, 2025. It reports the December 5, 2024 security patch level, `userdebug`, `ro.debuggable=1`, `ro.secure=1` and `ro.adb.secure=1`.
- The certificate on `framework-res.apk` matches the [public AOSP platform certificate](https://android.googlesource.com/platform/build/+/refs/heads/android15-release/target/product/security/platform.x509.pem). Its SHA-256 fingerprint is `c8a2e9bccf597c2fb6dc66bee293fc13f2fc47ec77bc6b2b0d52c11f51192ab8`. Public test keys cannot establish exclusive control over platform signing. See [Android release signing](https://source.android.com/docs/core/ota/sign_builds).
- The boot configuration explicitly requests `androidboot.selinux=permissive`. The RC7 hardware log contains permissive denials and the release keeps that boot region. [Permissive SELinux](https://source.android.com/docs/security/features/selinux) logs policy violations without enforcing the denials.
- LumaDeck Lite uses a local development certificate. The 11 Emu EX APKs use Android Debug certificates. Valid APK signatures establish file integrity under those certificates, not production signing or safety.

## Components and redistribution

Rumo Lite is independent of Anbernic and LineageOS. The Android base includes `/system/etc/NOTICE.xml.gz`. See [Android licensing](https://source.android.com/docs/setup/about/licenses). [Third-party notices](NOTICES.txt) accompanies this inventory.

| Component | Evidence and licensing |
| --- | --- |
| Linux 6.11.0 | [GPL-2.0 with syscall exception](https://www.kernel.org/doc/html/latest/process/license-rules.html). The exact board kernel source, configuration and reproducible build instructions are incomplete. |
| Emu EX family 1.5.85 | All 11 APKs match the developer’s [EX-Emulators.zip](https://github.com/Rakashazi/emu-ex-plus-alpha/releases/tag/Pre-release) snapshot for [1c12fac5](https://github.com/Rakashazi/emu-ex-plus-alpha/tree/1c12fac5ce49badaadff2e2f210dcc30b89f4943). The rolling release can change. GPLv3 and component-specific terms apply. |
| Snes9x EX+ | [Non-commercial distribution and notices](https://github.com/Rakashazi/emu-ex-plus-alpha/blob/1c12fac5ce49badaadff2e2f210dcc30b89f4943/Snes9x/COPYING) apply to the core. Review the limited exception for combining the unmodified upstream sources before distribution. |
| Material Files 1.7.5 | GPLv3. Matches [app-release-fdroid.apk](https://github.com/zhanghai/MaterialFiles/releases/tag/v1.7.5) by SHA-256. |
| TV Bro 2.1.6 | Matches [the developer’s generic Gecko-excluded APK](https://github.com/truefedex/tv-bro/releases/tag/v2.1.6) by SHA-256. The [version-specific license](https://github.com/truefedex/tv-bro/blob/v2.1.6/LICENSE.md) has separate rules for modified builds. |
| PPSSPP 1.20.4 | [Source release](https://github.com/hrydgard/ppsspp/releases/tag/v1.20.4) and [license](https://github.com/hrydgard/ppsspp/blob/v1.20.4/LICENSE.TXT). GPLv2 and additional notices. APK is byte-identical to the [official Android download](https://www.ppsspp.org/files/1_20_4/ppsspp.apk). |

**Distribution review remains open.** Provide corresponding source for covered binaries, including local modifications and build scripts, and verify redistribution terms for firmware, vendor libraries and bundled artwork before making the image public. The recovered patch kit and upstream references alone do not establish compliance.

## Verification


Compare the SHA-256 digest of the downloaded archive with the [checksum list](https://github.com/PinkisBFG/Rumo-Lite/releases/download/v1.0.0/Rumo-Lite-RG35XXH-1.0.0-SHA256SUMS.txt). On Windows, run the following in the download directory.

```powershell
Get-FileHash -Algorithm SHA256 .\Rumo-Lite-RG35XXH-1.0.0.img.zip
```

The extracted image is 3,896,508,416 bytes. The ZIP was decompressed and verified against the image digest. The final image was tested on an RG35XX H. Compatibility with other boards has not been established.
