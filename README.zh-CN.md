<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/logo-light.svg">
    <img alt="UniXNU" src="assets/logo-light.svg" width="200">
  </picture>
</p>

<p align="center">
  <a href="https://unixnu.com"><img alt="文档" src="https://img.shields.io/badge/docs-unixnu.com-2A5BD7?logo=readthedocs&logoColor=white"></a>
  <a href="https://t.me/unixnu"><img alt="Telegram" src="https://img.shields.io/badge/Telegram-@unixnu-26A5E4?logo=telegram&logoColor=white"></a>
  <a href="https://qun.qq.com/universal-share/share?ac=1&authKey=Pubz23DOCY76nxjlGuSms2zesk4jRvas4zrXJRYk7omf7CprXbGQigLEI%2BCoYR8D&busi_data=eyJncm91cENvZGUiOiIxMTI2MTE2NzU5IiwidG9rZW4iOiJwSHJsUDN1UnN2Vi8yM210TjJRbzBIcERmcUpyOS9lb0hHVVpadWdvVFdScVpSYUFLT1YzTk5TWC9mN2xWYmtIIiwidWluIjoiMzE1MTEwOTc0MSJ9&data=_cJgr-jX9yJ2-GXwVjRN5FOhDyk5B-HAfIk5LSunbW_XkkmKqNXbpH33wzP93J0p9DI1fbjgBUrUfTVhwDcxjg&svctype=4&tempid=h5_group_info"><img alt="QQ 群" src="https://img.shields.io/badge/QQ%20Group-join-12B7F5?logo=qq&logoColor=white"></a>
  <a href="https://x.com/UniXNU_new"><img alt="X" src="https://img.shields.io/badge/X-@UniXNU__new-000000?logo=x&logoColor=white"></a>
</p>

**本项目始终免费、自由、开源，遵循 BSD-2-Clause-Patent 协议，且不分发 Apple 或任何厂商的私有二进制与固件。请勿分发或销售包含受版权保护镜像的预编译包。**

<p align="center">
  <a href="README.md">English</a> | 简体中文
</p>

# Lenovo TB520FU 上的 macOS 27.3

本项目基于 [UniXNU](https://github.com/UniXNU/UniXNU)，将 macOS 27.3（26C5035r）移植到联想 Yoga Tab Plus / YOGA Pad Pro（`TB520FU`，代号 `lapis`）。测试设备搭载骁龙 8 Gen 3（SM8650）、Adreno 750 和 2944 × 1840 天马 LCD。

**目前可以进入桌面，使用触控、主动笔、原生 Wi-Fi 和蓝牙。** 项目仍处于开发阶段。打开「天气」可能导致整机无响应，测试镜像临时禁用了该应用。

## 从哪里开始

| 目标 | 入口 |
| --- | --- |
| 构建 TB520FU 引导镜像 | [Linux / WSL2 构建教程](https://github.com/nfe613920-cmyk/UniXNU-tb520fu-device/blob/dev/BUILD.md) |
| 查看设备驱动和板级补丁 | [TB520FU 设备仓 · dev](https://github.com/nfe613920-cmyk/UniXNU-tb520fu-device/tree/dev) |
| 查看硬件配置和内核选项 | [board.toml](https://github.com/nfe613920-cmyk/UniXNU-tb520fu-device/blob/dev/board.toml) · [内核配置](https://github.com/nfe613920-cmyk/UniXNU-tb520fu-device/blob/dev/configs/tb520fu_macos_defconfig) |
| 查看构建工具和 Linux 适配 | [本仓库 · dev](https://github.com/nfe613920-cmyk/UniXNU-TB520FU/tree/dev) |
| 了解 UniXNU 框架 | [构建与启动](docs/zh/building.md) · [设备移植](docs/zh/porting/index.md) |

本仓库的 `main` 保留通用框架。下表对应[框架 `3de9aa3`](https://github.com/nfe613920-cmyk/UniXNU-TB520FU/commit/3de9aa3c3f7d85db5a03e8f38a7c7552c939a116) 和[设备仓 `9e010f6`](https://github.com/nfe613920-cmyk/UniXNU-tb520fu-device/commit/9e010f66e6b539bae6ff83649f35b23c550b1069) 的开发测试组合。仅下载本仓库的 `main` 无法复现这套设备环境。

## 真机验证进度

| 模块 | 已验证 | 已知限制 |
| --- | --- | --- |
| 启动与存储 | UEFI 引导，从内置 UFS 上的 APFS 卷进入桌面 | 使用已准备好的系统和 Data 卷 |
| 显示与图形 | 原生分辨率、120 Hz、背光调节、NativeMetal 加速 | 部分应用仍有 GPU 稳定性问题 |
| 输入 | 触控、主动笔、实体键、磁吸键盘和触控板 | 144 Hz 下主动笔失效，默认保持 120 Hz |
| Wi-Fi | 原生菜单、扫描、WPA2、DHCP、自动重连、无线 SSH | 两个公开热点的隐藏网络误报已修复，真正隐藏的热点尚未实测 |
| 蓝牙 | 原生搜索、配对、立体声播放和唤醒重连 | W820NB 麦克风本地回放可辨，音质欠佳，双向通话未验收 |
| 扬声器与电池 | 扬声器播放、音量、静音、菜单栏电量和充电状态 | 扬声器保留保护限幅 |
| 电源管理 | CPU 动态调频、温控、系统浅睡眠与电源键唤醒 | 深度睡眠与长时间待机功耗仍待验证 |

## 构建与测试注意事项

- 构建需要匹配的系统、SDK、设备固件和配套资源。通用构建文档不包含完整的 TB520FU 安装流程。
- 真机验证使用临时引导。即使临时引导，启动时的附加组件仍可能写入 Data 卷。请先备份数据，勿将测试镜像刷入设备或擦除分区。
- 欢迎通过 [贡献指南](CONTRIBUTING.md) 提交改进。反馈问题时请附上两个仓库的提交号、面板型号、复现步骤和脱敏日志。

## 上游项目与许可

[UniXNU](https://github.com/UniXNU/UniXNU) 提供共享构建工具、XNU 补丁和 UEFI 加载器。图形栈基于 [Adreno740](https://github.com/UniXNU/Adreno740) 与 [NativeMetal](https://github.com/UniXNU/NativeMetal)。

BSD-2-Clause-Patent，详见 [LICENSE](LICENSE)。macOS 27 配置参考了 [macOS-DroidVM](https://github.com/Droid-VM/macOS-DroidVM) 的内核补丁与 Data 种子方案。
