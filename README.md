# StarFG

《远行星号》Windows x64 显示与渲染扩展。支持高刷新率、分场景限帧、战斗帧生成和 Java 堆内存管理。

## 下载 1.2.2

按游戏版本选择一个安装包，完整解压后使用。GitHub 自动生成的 Source code 压缩包只含仓库文档。

| 游戏版本 | 安装包 |
| --- | --- |
| 0.98a 系列 | [StarFG-1.2.2-0.98a.zip](https://github.com/derivedzyz/StarFG/releases/download/v1.2.2/StarFG-1.2.2-0.98a.zip) |
| 0.985a 系列（含 0.98.5a） | [StarFG-1.2.2-0.985a.zip](https://github.com/derivedzyz/StarFG/releases/download/v1.2.2/StarFG-1.2.2-0.985a.zip) |

[版本更新说明](CHANGELOG.md) · [SHA-256 校验值](SHA256SUMS.txt) · [中文论坛原帖](https://www.fossic.org/thread-22345-1-1.html)

## StarFG 1.2.2 更新说明

适用于远行星号 0.98a 和 0.985a。

- 启动器新增自动更新。首次升级至 1.2.2 需手动安装。此后打开 StarFG 时自动检查正式版，仅检测到新版本时弹出更新进度。直连 GitHub 失败时自动尝试 gh-proxy.org，无需配置本机代理。两条通道均不可用时仍可启动当前版本。
- 更新前验证发布签名、安装包 SHA-256 和游戏版本。安装时备份被替换的文件，保留原有设置和已导入的图形组件。
- 启动器根据已导入的图形组件和驱动检测结果显示可用后端及帧生成倍率。更换后端后，超出当前能力的倍率会自动调整。
- 延迟控制随所选后端切换。NVIDIA 帧生成提供 Reflex 和 Reflex + Boost。使用 FSR 时，支持 Anti-Lag 2 的 AMD 显卡在驱动检测通过后默认启用，玩家可在「图形」页关闭或重新开启 Anti-Lag 2，并随配置方案保存。XeSS 帧生成使用 XeLL。其他后端不再显示 Reflex 选项。
- 修正 FSR 插帧调度计数和 XeSS 缓冲区重建后的自检计数。FSR 调度次数不代表显示器实际呈现的帧数。

## StarFG 1.2.1 更新说明

适用于远行星号 0.98a 和 0.985a。请按游戏版本下载对应的安装包，退出游戏和启动器后运行「安装到游戏目录.cmd」。沿用 StarFG120 安装目录，保留原有配置。

- 战斗、星域和主菜单的帧率上限新增「无限制」。该选项解除游戏侧的帧率限制，实际帧率仍受垂直同步、驱动设置、节能策略和硬件性能影响。
- 0.98a 和 0.985a 均新增 SSOptimizer Standalone 0.3.0 战斗帧生成支持。请另行安装 SSOptimizer，在 StarFG 启动器中选择「SSO + 补帧」。该模式使用 SSOptimizer 自带的 Java 25 和内存设置，并在独立配置中关闭渲染线程分离，避免因渲染线程不匹配而退回原生画面。请勿同时启用 Fast Rendering。
- 已在 0.98a 和 0.985a 的原版战斗中使用 RTX 5060 Laptop 和 DLSS 4.5 的 4 倍设置验证帧生成。尚未验证全部模组组合。
- 「图形」页新增 DLSS 版本选择，提供 DLSS 4.5、4、3 和 2，默认使用 DLSS 4.5。启动和兼容性检查时，根据显卡驱动返回的能力，在所选大版本内优先匹配较新的可用组件。DLSS 2 仅支持画面重建。
- 修复启用 NVIDIA 帧生成时，StarFG 可能将原版 LWJGL 误判为渲染接口不匹配的问题。对未知接口仍保留原生渲染。
- 修复部分环境下兼容性检查结果读取不完整的问题。报告仅列出本次发现的问题，未发现时显示「无兼容性问题」。

首次使用 NVIDIA 功能需在「诊断」页导入 Streamline 2.14.16 官方压缩包。其他组件经确认后按需下载并校验。

## 安装与升级

1. 退出游戏和启动器，将安装包解压到独立目录。
2. 运行 StarFG120 目录中的「安装到游戏目录.cmd」，选择包含 starsector.exe 和 starsector-core 的游戏根目录。从 1.1.1 升级时保留原目录并迁移有效配置。
3. 打开游戏根目录中的 StarFG 快捷方式，选择「保存并启动」。无需在游戏模组列表中勾选。

仅使用原生高刷或内存管理时，无需导入帧生成组件。两个版本的「自动混合」内存方案均可使用原生渲染器。满足启动参数、分页文件和资源条件时，启动器按预检结果选择 4、5 或 6 GiB 的 Java 堆上限。「内存不足保护」默认值为 300 MiB，可在「性能」页修改。

## 0.98a 的 Fast Rendering 与 Mikohime

1. 将 [Fast Rendering 0.9.5](https://github.com/Halke1986/starsector-render/releases/tag/v0.9.5) 的 7 个文件放入 starsector-core，确保 fr.jar 与 fr.agent.jar 出自同一版本。
2. 如需试用 Java 28，将 [Temurin 28+13 EA](https://github.com/adoptium/temurin28-binaries/releases/tag/jdk-28%2B13-ea-beta) 的 Windows x64 JDK 文件夹和 [Mikohime 配置器 0.8.1](https://github.com/GaiusCassiusL/Starsector_Mikohime-Unofficial-Java28-Configurator/releases/tag/v0.8.1) 解压到游戏根目录。JDK 目录名以 jdk-28 开头。运行 Configure_Me.cmd，选择 Java 28、推荐内存、开启 Fast Rendering、关闭大页、Prepatcher 和额外的资源缓存代理，日志选择 Reduced 或 Full。
3. 在 StarFG 启动器顶部选择对应的 jdk-28 目录，并在「性能」中开启 Fast Rendering。使用独立配套环境时，原有的「Mikohime 28 EA」入口继续使用独立目录内的渲染器。
4. [VramOptimizer](https://github.com/DeCEll-1/VramOptimizer/releases) 由游戏模组列表启用。调整内容模组后先检查能否进入主菜单，再关闭游戏，用对应版本的 DDSCreator 处理贴图。更换版本时请按作者说明处理缓存。

## 战斗帧生成

按显卡选择对应的官方组件，下载完整 ZIP 后通过「诊断 → 导入图形组件」导入。组件需单独获取，使用前请阅读相应许可。

- [NVIDIA Streamline 2.14.16](https://github.com/NVIDIA-RTX/Streamline/releases/tag/v2.14.16)
- [AMD FSR SDK 2.4.0](https://gpuopen.com/amd-fsr-sdk/)
- [Intel XeSS SDK 3.0.2](https://github.com/intel/xess/releases/tag/v3.0.2)

默认按 Ctrl + F7 查看监控，Ctrl + F8 打开战斗设置，Ctrl + F9 切换帧生成，Ctrl + F10 切换倍率。帧生成不会加快战斗模拟。

## 反馈

请在 [Issues](https://github.com/derivedzyz/StarFG/issues) 中说明游戏版本、Java 环境、显卡型号、相关模组及复现步骤。可附上启动器导出的脱敏故障报告，请勿公开个人路径和存档。
