# StarFG

《远行星号》Windows x64 显示与渲染扩展。支持高刷新率、分场景限帧、战斗帧生成和 Java 堆内存管理。

## 下载 1.2.4

按游戏版本选择一个安装包，完整解压后使用。GitHub 自动生成的 Source code 压缩包只含仓库文档。

| 游戏版本 | 安装包 |
| --- | --- |
| 0.98a 系列 | [StarFG-1.2.4-0.98a.zip](https://github.com/derivedzyz/StarFG/releases/download/v1.2.4/StarFG-1.2.4-0.98a.zip) |
| 0.985a 系列（含 0.98.5a） | [StarFG-1.2.4-0.985a.zip](https://github.com/derivedzyz/StarFG/releases/download/v1.2.4/StarFG-1.2.4-0.985a.zip) |

[版本更新说明](CHANGELOG.md) · [SHA-256 校验值](SHA256SUMS.txt) · [中文论坛原帖](https://www.fossic.org/thread-22345-1-1.html)

## StarFG 1.2.4 更新说明

适用于《远行星号》0.98a 和 0.985a，Windows x64。

- 修复 SSOptimizer 全屏启动时战斗视口比例异常，导致帧生成无法正常输出的问题。
- 修复部分全屏环境下帧生成已生效，游戏自带计数器仍显示原生帧率的问题。取得有效的显示统计后，计数器显示实测帧率和 FG 标记，保留原有 Idle 数值。暂停、窗口失焦或统计不可用时恢复原生读数。
- 修复 SSOptimizer 批量绘制与舰船尾迹粒子的 OpenGL 状态冲突，保留烟雾与发光尾迹各自的混合方式。
- 调整 NVIDIA 帧生成运行中的缓冲区管理，避免因调整并行处理帧数而重建显示链，降低补帧中断风险。
- 在系统有可用分页文件时，启动 NVIDIA 帧生成前一并检查设备初始化与图像缓冲区所需的内存余量，减少内存不足时的重复初始化。原有内存保护设置保持不变。

## 战斗帧生成与帧率显示

- NVIDIA DLSS 帧生成使用分层场景数据。按 14 个战斗绘制阶段逐像素记录图层变化，结合视口、舰体、武器、护盾和光束的运动计算相对深度与运动矢量，并分开提交界面绘制前的场景和最终画面。
- 追踪 12 组引擎粒子。记录位置、大小和旋转变化，每帧最多追踪 3072 个粒子。暂停、切换战术地图、窗口重建或镜头跳变后重置历史数据。
- 游戏自带的战斗帧率计数器在确认帧生成生效且取得有效显示统计后，以 `FPS:240 FG` 的形式显示包含生成帧的实测帧率。Idle 沿用游戏原有统计。暂停、失焦或统计不可用时恢复原生读数。

### 渲染器与模组兼容性

- 两个游戏版本均支持原版渲染、Fast Rendering 1.0.10 和 SSOptimizer Standalone 0.3.0。三种渲染方式请任选其一。
- 选择「SSO + 补帧」时，若检测到已适配的 VramOptimizer 1.0.48，本次启动暂停 DDS 贴图替换，使用原始贴图，保留既有缓存，以规避贴图初始化时的 VarHandle 异常。
- 对已匹配的 QoLPack 舰船方向指示器绘制代码补齐 OpenGL 属性保存操作。修正 0.98a 战斗界面特定分支的绘制结束调用。以上调整仅在游戏运行期间生效。

### 使用范围

逐像素分层需要 OpenGL 4.5 及以上，会增加显存占用和 GPU 开销。相对深度反映二维绘制顺序，同层遮挡、透明叠加及自定义特效仍可能出现误差。开发阶段已在 RTX 5060 Laptop GPU 上对两个游戏版本的三种渲染方式进行战斗测试，结果仅覆盖所测环境。

## 图形设置

启动器根据已导入的组件和驱动检测结果显示可用的后端及倍率。NVIDIA 提供 Reflex 和 Reflex + Boost。使用 FSR 时，支持 Anti-Lag 2 的 AMD 显卡在检测通过后默认开启此功能，可在「图形」页更改。XeSS 帧生成使用 XeLL。

首次使用 NVIDIA 功能需在「诊断」页导入 Streamline 2.14.16 官方压缩包。其他组件经确认后按需下载并校验。

## 安装与升级

已安装 1.2.2 或 1.2.3 的玩家可在退出游戏后打开游戏目录中的 StarFG 启动器，联网自动更新。手动安装或升级请按以下步骤操作。

1. 退出游戏和启动器，将安装包解压到独立目录。
2. 运行 StarFG120 目录中的「安装到游戏目录.cmd」，选择包含 starsector.exe 和 starsector-core 的游戏根目录。从 1.1.1 升级时保留原目录并迁移有效配置。
3. 打开游戏根目录中的 StarFG 快捷方式，选择「保存并启动」。无需在游戏模组列表中勾选。

仅使用原生高刷或内存管理时，无需导入帧生成组件。两个版本的「自动混合」内存方案均可使用原生渲染器。满足启动参数、分页文件和资源条件时，启动器按预检结果选择 4、5 或 6 GiB 的 Java 堆上限。「内存不足保护」默认值为 300 MiB，可在「性能」页修改。

## 渲染器与可选组件

- 原版渲染可在常规启动中关闭 Fast Rendering。
- 使用 [Fast Rendering](https://github.com/Halke1986/starsector-render/releases) 时，选用 1.0.10，将官方压缩包内的 6 个文件放入 starsector-core。请先备份并移走旧版 fr.agent.jar，1.0.10 只需 fr.jar。0.985a 的适配已在 RC10 上验证。
- 使用 SSOptimizer Standalone 0.3.0 时，另行安装该组件，在启动器中选择「SSO + 补帧」。此模式使用 SSO 自带的 Java 和内存设置，并关闭渲染线程分离。请勿同时启用 Fast Rendering。

### 0.98a 的 Mikohime 与贴图优化

1. 如需试用 Java 28，将 [Temurin 28+13 EA](https://github.com/adoptium/temurin28-binaries/releases/tag/jdk-28%2B13-ea-beta) 的 Windows x64 JDK 文件夹和 [Mikohime 配置器 0.8.1](https://github.com/GaiusCassiusL/Starsector_Mikohime-Unofficial-Java28-Configurator/releases/tag/v0.8.1) 解压到游戏根目录。JDK 目录名以 jdk-28 开头。运行 Configure_Me.cmd，选择 Java 28、推荐内存、开启 Fast Rendering、关闭大页、Prepatcher 和额外的资源缓存代理，日志选择 Reduced 或 Full。
2. 在 StarFG 启动器顶部选择对应的 jdk-28 目录，并在「性能」中开启 Fast Rendering。使用独立配套环境时，原有的「Mikohime 28 EA」入口继续使用独立目录内的渲染器。
3. [VramOptimizer](https://github.com/DeCEll-1/VramOptimizer/releases) 由游戏模组列表启用。调整内容模组后先检查能否进入主菜单，再关闭游戏，用对应版本的 DDSCreator 处理贴图。更换版本时请按作者说明处理缓存。

## 战斗帧生成

按显卡选择对应的官方组件，下载完整 ZIP 后通过「诊断 → 导入图形组件」导入。组件需单独获取，使用前请阅读相应许可。

- [NVIDIA Streamline 2.14.16](https://github.com/NVIDIA-RTX/Streamline/releases/tag/v2.14.16)
- [AMD FSR SDK 2.4.0](https://gpuopen.com/amd-fsr-sdk/)
- [Intel XeSS SDK 3.0.2](https://github.com/intel/xess/releases/tag/v3.0.2)

默认按 Ctrl + F7 查看监控，Ctrl + F8 打开战斗设置，Ctrl + F9 切换帧生成，Ctrl + F10 切换倍率。帧生成不会加快战斗模拟。

## 反馈

请在 [Issues](https://github.com/derivedzyz/StarFG/issues) 中说明游戏版本、Java 环境、显卡型号、相关模组及复现步骤。可附上启动器导出的脱敏故障报告，请勿公开个人路径和存档。
