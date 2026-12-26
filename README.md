<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/logo-light.svg">
    <img alt="UniXNU" src="assets/logo-light.svg" width="200">
  </picture>
</p>

<p align="center">
  <a href="https://unixnu.com"><img alt="Documentation" src="https://img.shields.io/badge/docs-unixnu.com-2A5BD7?logo=readthedocs&logoColor=white"></a>
  <a href="https://t.me/unixnu"><img alt="Telegram" src="https://img.shields.io/badge/Telegram-@unixnu-26A5E4?logo=telegram&logoColor=white"></a>
  <a href="https://qun.qq.com/universal-share/share?ac=1&authKey=Pubz23DOCY76nxjlGuSms2zesk4jRvas4zrXJRYk7omf7CprXbGQigLEI%2BCoYR8D&busi_data=eyJncm91cENvZGUiOiIxMTI2MTE2NzU5IiwidG9rZW4iOiJwSHJsUDN1UnN2Vi8yM210TjJRbzBIcERmcUpyOS9lb0hHVVpadWdvVFdScVpSYUFLT1YzTk5TWC9mN2xWYmtIIiwidWluIjoiMzE1MTEwOTc0MSJ9&data=_cJgr-jX9yJ2-GXwVjRN5FOhDyk5B-HAfIk5LSunbW_XkkmKqNXbpH33wzP93J0p9DI1fbjgBUrUfTVhwDcxjg&svctype=4&tempid=h5_group_info"><img alt="QQ Group" src="https://img.shields.io/badge/QQ%20Group-join-12B7F5?logo=qq&logoColor=white"></a>
  <a href="https://x.com/UniXNU_new"><img alt="X" src="https://img.shields.io/badge/X-@UniXNU__new-000000?logo=x&logoColor=white"></a>
</p>

<p align="center">
  English | <a href="README.zh-CN.md">简体中文</a>
</p>

# macOS 27.3 on Lenovo TB520FU

This [UniXNU](https://github.com/UniXNU/UniXNU) port runs macOS 27.3 (26C5035r) on the Lenovo Yoga Tab Plus / YOGA Pad Pro (`TB520FU`, codename `lapis`). The test unit has a Snapdragon 8 Gen 3 (SM8650), Adreno 750 graphics and a 2944 × 1840 Tianma LCD.

**The tablet boots to the desktop with touch, active pen input, native Wi-Fi and Bluetooth.** This is a development build. Opening Weather can freeze the tablet. The test image temporarily blocks the app from launching.

## Where to start

| Goal | Source |
| --- | --- |
| Build the TB520FU boot image | [Linux / WSL2 build guide (in Chinese)](https://github.com/nfe613920-cmyk/UniXNU-tb520fu-device/blob/dev/BUILD.md) |
| Browse device drivers and board patches | [TB520FU device repository · dev](https://github.com/nfe613920-cmyk/UniXNU-tb520fu-device/tree/dev) |
| Check board settings and kernel options | [board.toml](https://github.com/nfe613920-cmyk/UniXNU-tb520fu-device/blob/dev/board.toml) · [Kernel configuration](https://github.com/nfe613920-cmyk/UniXNU-tb520fu-device/blob/dev/configs/tb520fu_macos_defconfig) |
| Find build tools and Linux host changes | [This repository · dev](https://github.com/nfe613920-cmyk/UniXNU-TB520FU/tree/dev) |
| Learn how UniXNU works | [Build and boot](docs/building.md) · [Port a device](docs/porting/index.md) |

The `main` branch contains the shared framework. The results below cover development builds using [framework `3de9aa3`](https://github.com/nfe613920-cmyk/UniXNU-TB520FU/commit/3de9aa3c3f7d85db5a03e8f38a7c7552c939a116) and [device `9e010f6`](https://github.com/nfe613920-cmyk/UniXNU-tb520fu-device/commit/9e010f66e6b539bae6ff83649f35b23c550b1069). Reproducing this setup requires both repositories and local build inputs.

## On-device results

| Component | Verified | Limitations |
| --- | --- | --- |
| Boot and storage | UEFI boots macOS from APFS on internal UFS | Tested with prepared system and Data volumes |
| Display and graphics | Native resolution, 120 Hz, brightness control and NativeMetal acceleration | Some apps still trigger GPU stability issues |
| Input | Touch, active pen, hardware buttons, magnetic keyboard and trackpad | The active pen stops working at 144 Hz, so 120 Hz remains the default |
| Wi-Fi | Native menu, scanning, WPA2, DHCP, automatic reconnection and wireless SSH | Two broadcasting networks are now correctly identified. Hidden access points still need hardware testing |
| Bluetooth | Native discovery, pairing, stereo playback and reconnection after wake | W820NB microphone recordings are intelligible but sound poor. Two-way calls remain untested |
| Speakers and battery | Speaker playback, volume, mute, menu bar battery level and charging status | Speaker protection limits remain enabled |
| Power management | CPU frequency scaling, thermal control, light sleep and power-button wake | Deep sleep and long-duration standby power still need validation |

## Building and testing

- Builds require matching OS and SDK inputs, device firmware and supporting assets. The framework guides cover the shared build process. A complete TB520FU installation procedure is still pending.
- Hardware tests use temporary boot. Startup components can still write to the Data volume. Back up your data before testing. Do not flash test images or erase partitions.
- See [CONTRIBUTING.md](CONTRIBUTING.md) to contribute. For bug reports, include both commit IDs, the panel model, reproduction steps and redacted logs.

## Upstream projects and license

[UniXNU](https://github.com/UniXNU/UniXNU) provides the build tools, XNU patches and UEFI loader. Graphics support builds on [Adreno740](https://github.com/UniXNU/Adreno740) and [NativeMetal](https://github.com/UniXNU/NativeMetal).

BSD-2-Clause-Patent. See [LICENSE](LICENSE). The macOS 27 profile builds on kernel and Data seed ideas from [macOS-DroidVM](https://github.com/Droid-VM/macOS-DroidVM).
