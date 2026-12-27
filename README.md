[README.md](https://github.com/user-attachments/files/36897643/README.md)
# 脚步均衡 · GameLEQ

把 Windows 自带的**响度均衡**和**低音增强**接入任意播放设备。适合《三角洲行动》这类游戏：轻声（脚步、换弹）相对更清楚，突然变响的枪声、爆炸被收住，同时可以按需加强低频。

> 它处理的是 Windows 音频引擎里的波形处理，不是系统音量滑块。应用后系统音量保持原样。

![GameLEQ 主界面](docs/screenshot-main.png)

![GameLEQ 设备选择](docs/screenshot-devices.png)

*设备列表会显示系统默认、原厂音效链与 Windows 音效状态；选择设备后即可应用。*

## 它和音量限幅器的区别

VolumeGuard 通过读取峰值、降低系统音量来限幅。这样枪声小了，脚步、语音、音乐也会一起变小，无法得到“脚步相对更大”的效果。

GameLEQ 使用 Windows 10/11 内置的 **Loudness Equalization APO** 做动态范围压缩，并使用同一套 Windows APO 的 **Bass Boost** 做低音增强。很多耳机驱动会在“声音属性 → 增强”里隐藏这些开关，本工具负责把它们接入指定输出设备的音效链，并调整可调参数。

## 功能

- 列出已连接的播放设备，默认选中系统默认输出设备（例如 MCHOSE V9 Turbo+）。
- **响度均衡**独立开关。
  - 释放时间（Windows 的 release time）2–7 可调：**2 最快，适合 FPS**；7 最慢，适合影视。
  - 不会改变系统音量。
- **低音增强**独立开关。
  - 强度 3–24 dB，步进 3 dB。
  - 频率 50–600 Hz。
  - 使用 Windows 自带的 Bass Boost APO。
- 接入方式：
  - **保留原厂**：在原厂音效链中加入 Windows 音效组件，尽量保留 C-Media / M HUB 等原厂音效。
  - **仅 Windows**：用 Windows 音效链替换原厂链；兼容方式听不出效果时使用，会停用原厂 EQ、虚拟环绕等效果。
- Windows 11 同时写入旧版扁平属性和每实例 `User` 属性存储，并补上 Windows APO 的上下文关联；只写旧版扁平值时，Windows 11 的音频引擎可能不会生效。
- 修改前自动备份该设备的音效属性（包括 Windows APO 上下文和 User 存储），可随时恢复。
- 试听测试音约 9 秒：轻 → 响 → 轻 → 低频扫频（50→200 Hz），方便同时对比响度均衡和低音增强。
- 提权助手只负责写注册表、等待音效实例并重启 Windows Audio；主界面本身以普通权限运行。
- 不安装虚拟声卡或驱动，不修改游戏文件，也不常驻后台。
- 不联网、不录音；配置、备份和日志只保存在本机。

## 系统要求

- Windows 10 1803+ 或 Windows 11，64 位。
- 应用音效时需要管理员权限（点击“应用设置”后弹出 UAC）。
- 设备驱动必须提供音效接口（`FxProperties`）；当前这套 Windows 版本的 `WM audio LFX/GFX APO` 组件必须存在。
- 如果驱动完全用独占方式接管音效，或者系统启用了会接管处理链的空间音效/第三方音效应用，仍可能听不出变化。可先关闭空间音效或其他音效软件再试。

## 快速开始

1. 运行 `GameLEQ.exe`，确认顶部选中的输出设备是你的耳机（例如 MCHOSE V9 Turbo+）。
2. 响度均衡先保持开启，释放时间选 `2 · 最快`；低音增强可以先不开，或从 `6 dB`、`100 Hz` 开始。
3. 接入方式先选 `保留原厂`。
4. 点 **应用设置**，在 UAC 提示中允许管理员授权。Windows Audio 服务会重启，所有声音会中断几秒。首次给原厂驱动设备增加 Windows APO 时，助手可能需要等待 Windows 创建音效实例，等待时间会比普通应用更长；必要时 Windows Audio 会被再重启一次。
5. 如果游戏正在运行，建议退出并重新进入游戏，让游戏重新打开音频流。应用成功后可以直接关闭本工具；配置保存在系统中，不需要后台常驻。
6. 用页面的**试听测试音**或进游戏试听：
   - 枪声被压住、脚步相对更清楚：响度均衡有效。
   - 低频部分更沉：打开低音增强后对比。听不到差别可以逐步提高强度。
   - 听不出变化：切换到 `仅 Windows`，再次点击应用。
7. 想关闭时，选择同一设备，点 **还原原始设置**。这会还原本工具首次修改前的音效相关状态。

## 响度均衡可以调什么？

Windows 自带 Loudness Equalization 对外暴露的参数只有：

- 开 / 关；
- 释放时间 2–7。

**压缩强度、阈值、压缩比、启动时间等参数由 Microsoft 固定，无法通过 Windows 自带 APO 的属性直接调整。** 本工具不会假装提供不存在的强度滑块。

低音增强则使用 Windows Bass Boost APO，强度和频率都是真正可调的。

如果你需要“压缩强度/阈值/压缩比”可调，那需要另一套方案：虚拟声卡 + 自研或第三方 DSP。你机器上已有的 Voicemeeter VAIO 可以用于这种后续扩展，但需要额外配置音频路由。本版本没有内置该路径。

## 接入方式说明

| 方式 | 做什么 | 什么时候用 |
| --- | --- | --- |
| 保留原厂 | 在原厂 SFX/MFX 链中加入 Windows APO；保留 C-Media 等原厂组件 | 默认先试这个，保留 M HUB 的 EQ、虚拟 7.1 等能力 |
| 仅 Windows | 用 Windows 的 SFX/MFX 链替换原厂链 | 兼容方式听不出变化时使用；原厂音效可能被停用 |

切换方式后需要再次点击“应用设置”。每次应用都会从该设备首次修改前的备份重新计算，不会把效果重复叠加。兼容模式会保留原厂 APO 组件及其子键里的参数；强制模式只从根键音效链里移除原厂组件。

## 释放时间（release time）

数值越小，压低之后恢复得越快，对枪声出现的瞬间反应越快：

- `2`：最快，FPS 听声辨位推荐
- `3`：较快
- `4`：Windows 默认风格
- `5–7`：越来越平缓，适合影视，不建议用于竞技 FPS

## 低音增强参数

- **强度**：3–24 dB。默认从 6 dB 开始；游戏耳机可以尝试 9–12 dB。过高可能发轰、发闷或更容易削波。
- **频率**：50–600 Hz。数值越低越偏超低频，数值越高会影响更多中低频。常见起点是 100–150 Hz。
- Windows Bass Boost 会为了防削波而降低高频增益，所以开启后可能需要把系统音量稍微提高一点。

## 试听测试音

测试音由程序在内存中生成，不写入磁盘，约 9.1 秒：

1. 低音量中频音；
2. 三下短促的响亮声音；
3. 低音量中频音；
4. 50→200 Hz 低频扫频。

请先调低系统音量。这个测试音不能替代实际游戏听感，但可以快速判断处理是否生效以及低频是否被明显抬起。

## 工作原理

针对每个播放设备，程序在下面这个位置维护少量音效属性：

```text
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\MMDevices\Audio\Render\{设备GUID}\FxProperties
```

写入的内容包括：

- 把 Windows 11 的 `WM audio LFX APO`、`WM audio GFX APO` 加入 SFX/MFX 音效链，或替换原厂链；
- 设置增强页 CLSID，使声音属性中可以看到 Windows 增强；
- 写入 Loudness Equalization 的启用位和释放时间；
- 写入 Bass Boost 的启用位、强度和频率；
- 取消设备级的“禁用所有系统音效”标记。

Windows 11 还会使用每个 APO 的独立设置存储：

```text
...\FxProperties\{B13412EE-07AF-4C57-B08B-E327F8DB085B}\User
```

其中 `{B13412EE-...}` 是 Microsoft 文档中公开的 WM SFX/MFX APO 上下文 GUID。程序会：

- 保留原有驱动提供的上下文关联；如果设备没有该上下文，则按 Microsoft 文档的通用方式补建；
- 把响度均衡和低音增强参数同时写入旧版扁平属性和该 `User` 存储；
- 在备份中记录这两个位置，还原时一起恢复。

写完后重启 `Windows Audio` 服务（`audiosrv`），让音频引擎重新加载端点音效。主界面不持有管理员权限，写入动作由同一 exe 以 `--apply` 参数提权后执行；提权助手不做界面。

备份保存在：

```text
%LOCALAPPDATA%\GameLEQ\backups\<设备GUID>.json
```

日志保存在：

```text
%LOCALAPPDATA%\GameLEQ\logs\GameLEQ.log
```

备份只包含本工具会修改的那组音效相关值，不是整块驱动的完整备份。还原时会把这些值恢复为首次修改前的状态；如果设备原本没有 Windows APO 上下文，程序会删除自己写入的关联和设置值。

## 重要限制与提醒

- **使用的是 Windows 自带的响度均衡和低音增强，不是游戏专用的脚步声分离算法。** 它会压缩/提升所有经过该设备的音频，使轻声相对更响、枪声相对更轻；不会把“脚步声”从枪声里单独分离出来，也不会只处理三角洲行动。
- **可能影响原厂音效。** “仅 Windows”模式会替换原厂音效链，可能停用 M HUB 的 EQ、虚拟 7.1 等效果。请先用兼容模式，并保留备份。
- **需要管理员权限。** 点击应用/还原时会弹 UAC；如果当前 Windows 账号不是管理员，需要输入管理员凭据。拒绝授权不会修改任何注册表。
- **程序未做代码签名。** 如果首次启动出现 Windows SmartScreen 提示，请先确认文件来源；只有信任这个构建时才选择继续运行。
- **会重启音频服务。** 所有正在播放的声音会中断几秒，部分语音软件或游戏可能需要重新打开音频或重启。首次补建 Windows 11 APO 上下文时可能等待更久或再重启一次。
- **不是所有驱动都支持系统 APO 注入。** 如果设备没有 `FxProperties`、FxProperties 为空、驱动用特殊方式接管音效，或者 Windows 不允许创建 APO 上下文，可能无法生效。此时请还原设置。
- **空间音效/其他音效软件可能接管处理链。** 如果开启了 Windows Sonic、Dolby Atmos 等空间音效，或安装了第三方音效增强软件，可能覆盖或绕过本工具的设置。听不出变化时可以先关闭它们再排除验证。
- **独占模式的音频流可能绕过共享音效链。** 如果游戏使用独占模式输出，请先在游戏/Windows 中切成共享模式再尝试。
- **Windows 更新、重装驱动、换 USB 接口或重新插拔后，端点/音效配置可能变化。** 重新打开本工具确认状态，必要时再次应用。
- 如果重启音频服务后出现无声、音量变成 100% 或个别程序的音量滑块异常，先试试点“还原原始设置”；仍然异常时重启电脑或重新插拔耳机。
- 本工具不改动游戏文件、不注入游戏进程，也不监听游戏音频；它修改的是 Windows 音频端点属性。是否在具体游戏/反作弊环境中使用，请自行评估。

## 常见问题

**听不出变化？**

1. 确认选中的是实际发声的设备（默认设备名旁边有“默认”）。
2. 确认状态条显示“响度均衡已开启”或“低音增强已开启”；服务重启后等待几秒，或重新打开游戏。
3. 切到“仅 Windows”再次应用。
4. 在 Windows“设置 → 系统 → 声音 → 该输出设备 → 音频增强”确认没有设为“关闭”；本工具也会在应用时恢复设备级关闭标记。
5. 关闭 Windows Sonic / Dolby Atmos 等空间音效，并暂时退出其他音效增强软件。
6. 使用测试音和低音增强对比；如果兼容模式、强制模式都没有变化，通常是驱动或 Windows 的 APO 策略不接受这种注入，可还原后考虑虚拟声卡 + 自定义 DSP。

**低音增强没感觉？**

- 先把强度提到 9–12 dB、频率放到 100–150 Hz 附近再对比。
- 有些耳机的物理低频能力有限，或者游戏本身的低频不多；可以把频率提高到 200 Hz 左右试试。
- 如果发轰、发闷，降低强度或把频率降到 80–100 Hz。

**开启后原厂 EQ / 7.1 没了？**

使用“仅 Windows”会替换原厂链。切回“保留原厂”并重新应用，或直接“还原原始设置”。

**设备上没有“增强”选项卡？**

这是本工具要解决的问题之一。Windows 11 更新后，不少声卡/耳机的“增强”页会被隐藏；程序直接写入 Windows 音效组件和设置，不依赖该页面出现。也可以用“打开声音面板”自行查看。

**能只对三角洲行动生效吗？**

不能。Windows 设备级 APO 对输出到该设备的全部声音生效。要只处理一个进程，需要虚拟声卡 + 自定义 DSP 管线，那不属于本版本。

**之前的 VolumeGuard 呢？**

VolumeGuard 是系统音量限幅器，仍然适合做“总音量护栏”，但无法实现脚步声相对变大。本程序是独立的新工具，可以同时保留。

## 验证范围

本项目已用自动测试验证了这些部分：

- 交互界面：设备切换、独立开关、滑块、接入方式、应用按钮可用状态与设置持久化（Windows UI Automation）；
- 兼容/强制两种模式的配置推导，以及还原计划（`selftest`）；
- 真实设备读取：开发机上的 MCHOSE V9 Turbo+ 使用 C-Media 原厂链，EDIFIER 等设备使用 Windows 原生链；
- 备份文件读写、旧备份字段迁移与正确性判断；
- Windows 11 APO 上下文与 `User` 存储字段的推导和读取优先级；
- 提权助手 payload 的压缩、解压、白名单与损坏数据校验；
- 原生注册表值的 P/Invoke 往返（字符串、多字符串、二进制、DWORD、QWORD、删除）以及嵌套效果实例子键读写；
- 未提权助手会拒绝写入并返回 `AccessDenied`。

开发环境为 Windows 11 26100。**本会话无法代替用户点击 UAC，因此 1.1.0 新增的 Windows 11 `User` 存储/上下文写入和最终听感需要由你在目标机器上确认。** 1.0.0 的提权写入和还原本机有实际使用记录，但它只写旧版扁平属性；如果你在 1.0.0 听不出变化，1.1.0 新增的 User 存储与上下文写入正是针对这个问题的修复，请应用后再次确认。如果兼容模式与强制模式仍然都听不出变化，请还原并考虑虚拟声卡 + 自定义 DSP 的方案。

## 构建

需要 .NET SDK 10。

```powershell
dotnet build GameLEQ.sln -c Release
dotnet publish src\GameLEQ\GameLEQ.csproj -c Release -r win-x64 `
  --self-contained true -p:PublishSingleFile=true `
  -p:IncludeNativeLibrariesForSelfExtract=true `
  -p:EnableCompressionInSingleFile=true `
  -p:DebugType=None -p:DebugSymbols=false `
  -o dist\GameLEQ-win-x64
```

## 目录

```text
src/GameLEQ/           WPF 界面、提权助手入口、图形
src/GameLeq.Core/      音频设备、FxProperties、配置计划、备份、提权写入
tools/GameLeq.Diag/    诊断、计划输出和自动自测
tools/generate-icons.ps1
tools/capture-window.ps1
docs/                  界面截图与图标预览
dist/                  发布包
```

## 致谢与参考

实现过程中参考了社区对 Windows FxProperties 音效链和 Windows 11 APO 设置存储的公开研究：

- [Falcosc/enable-loudness-equalisation](https://github.com/Falcosc/enable-loudness-equalisation)
- [Falcosc/enable-bass-boost](https://github.com/Falcosc/enable-bass-boost)
- [Ey4n9/Loudness_Equalization](https://github.com/Ey4n9/Loudness_Equalization)
- [GetEnjoyZhang/LoudnessEqualizer](https://github.com/GetEnjoyZhang/LoudnessEqualizer)
- [captainyyds/logitech-loudness-eq](https://github.com/captainyyds/logitech-loudness-eq)
- [0xEthano/Force-Loudness-EQ](https://github.com/0xEthano/Force-Loudness-EQ)
- [ardenden/loudeq](https://github.com/ardenden/loudeq)
- [ArtIsWar/LEQControlPanel](https://github.com/ArtIsWar/LEQControlPanel)
- [Microsoft: Windows 11 APIs for Audio Processing Objects](https://learn.microsoft.com/windows-hardware/drivers/audio/windows-11-apis-for-audio-processing-objects)

仅使用公开记录的属性名、CLSID 和通用技术思路；没有复制这些项目的源代码。详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

## 版本历史

- **1.1.0**：
  - 响度均衡改为独立开关，界面明确显示可调的释放时间 2–7；
  - 新增 Windows Bass Boost 低音增强：独立开关、3–24 dB 强度、50–600 Hz 频率；
  - 写入 Windows 11 每实例 APO `User` 存储，并补建/保留 APO 上下文关联，尽量解决旧版“注册表已写入但听不出变化”的问题；
  - 测试音加入 50→200 Hz 低频扫频；
  - 备份支持旧版本字段迁移，并纳入 Windows 11 上下文与 User 存储；
  - 重构操作区，适配两种增强同时开启与更完整的应用/还原状态提示。
- **1.0.0**：首个版本。支持设备选择、保留原厂音效/仅 Windows 音效两种接入方式、释放时间 2–7、设备级备份与还原、试听测试音。

## 许可

MIT。测试音和界面图形为本项目原创。Windows APO 与 .NET 运行时按各自许可提供。
