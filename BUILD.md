# Rumo Lite 1.0.0 · Build and component notes

[Handheld guide](README.md) · [Emulator list](EMULATORS.md) · [Recovered source kit](https://github.com/PinkisBFG/Rumo-Lite/releases/download/v1.0.0/Rumo-Lite-RG35XXH-1.0.0-recovered-source.zip)

## What is available

The release contains a full microSD image and a separate recovered patch kit. The kit contains launcher resources and disassembly, recovered Java files, native controller and power code, image tools and verification scripts. The automatic GitHub source archives cover this documentation repository only.

The kit requires the exact RC7 base image, compatible tools and the original local signing key. Neither the key nor the base image is included. This is a partial source release. It cannot independently rebuild the complete OS from scratch.

## Build process

Read `v1.0.0/BUILD.md` in the kit for commands and `rc7/BUILD.md` for tool versions. Work on a copy of the input image. The first pass checks the base and extracts the system partition. The second pass installs versioned files, checks the filesystem and compares 157 tracked payloads. The boot region and data partition are preserved. The launcher reports version 1.0.0 with Android version code 40.

## Components and signing

- [Android Open Source Project](https://source.android.com/) and [LineageOS](https://lineageos.org/) provide the Android platform. The inherited build identifies itself as unofficial LineageOS 22.1 from January 4, 2025. Rumo Lite is independent of LineageOS and Anbernic.
- The [Emu EX Plus Alpha project](https://github.com/Rakashazi/emu-ex-plus-alpha) provides the emulator family used here. Upstream links are references. Exact source revisions for all distributed binaries have not been verified.
- The base system is a userdebug build with Android test keys. The launcher retains its development signing certificate. Consider these limitations before using personal accounts or installing sensitive data.
- Third-party components retain their own licenses. The patch kit does not include complete corresponding sources for the kernel, Android platform or bundled emulators.

## Verification

Compare the SHA-256 digest of the downloaded archive with the [checksum list](https://github.com/PinkisBFG/Rumo-Lite/releases/download/v1.0.0/Rumo-Lite-RG35XXH-1.0.0-SHA256SUMS.txt). On Windows, run the following in the download directory.

```powershell
Get-FileHash -Algorithm SHA256 .\Rumo-Lite-RG35XXH-1.0.0.img.zip
```

The extracted image is 3,896,508,416 bytes. The ZIP was decompressed and verified against the image digest. The final image was tested on an RG35XX H. Compatibility with other boards has not been established.
