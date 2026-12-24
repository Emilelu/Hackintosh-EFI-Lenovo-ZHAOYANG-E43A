# Hackintosh-EFI-Lenovo-ZHAOYANG-E43A

> 联想昭阳 E43A 多系统黑苹果方案、实施记录与排错手册
> 状态：🟢 **进行中**（2026-12-24 21:02）。**v11 config 已写 ESP（md5 `5c29e8e6…`，54,101 B）**：在 v9（背光 ACPIBacklight 3.0.5 + 修正 PNLF）基础上，于 `Misc->Entries` 末尾新增 `Vista Native`，并在 ESP 新建 `\EFI\VistaBoot\Boot`（Vista 原版 bootmgfw 改写 BCD 路径 + Vista 专用 BCD 已经 Vista 自带 bcdedit 验证可读 + Boot.sdi）；`xorboot.efi` 改写为指向 VistaBoot。**待重启验证：Vista Native / XORBOOT 改写版、v9 背光、XP（gopfb.sys 已修复 → `/VIDEO=GOP /BOOTLOG`）**。仍待解：右侧 USB 口（UHCI）鼠标、Ralink 扫描卡死。Ralink 桌面候选包已更正为只含官方 5.0.1.25（md5 `5a24b0e6…`，5.0.1.35 因禁用 2.4GHz 已移除）。Win8/Win7 用户已自行解决。
> 本仓库是**实验记录仓库**，不是开箱即用的 EFI 发布包；按“不要有大文件”的约定，只收 Markdown、文本配置快照和校验值，**不含** OpenCore.efi、kext、AML、字体、壁纸、DMG/ISO、日志大包等二进制。

这是一台 2009–2010 年代的联想昭阳 E43A（Core 2 Duo T4500 / 2GB / NVIDIA GT218 / Legacy BIOS）。目标是把它做成一台**能塞多少系统就塞多少系统**的多启动练习机：在 **OpenDuet 模拟 UEFI + OpenCore 1.0.8** 之上，同时保留 Windows 8.1 / 11 / 10 / 7 / Vista / 8 / XP / Longhorn，以及 macOS Lion 10.7.3、Yosemite 10.10.5 与 El Capitan 10.11.6。

## 文档导航

| 文档 | 内容 |
|:---|:---|
| [docs/00-总览与路线.md](./docs/00-总览与路线.md) | 目标、原则、分阶段路线、当前状态总表 |
| [docs/01-硬件与磁盘布局.md](./docs/01-硬件与磁盘布局.md) | 硬件清单、12 分区 GPT 布局、8.1 下的盘符映射 |
| [docs/02-从LegacyBIOS到OpenCore.md](./docs/02-从LegacyBIOS到OpenCore.md) | 为什么用 OpenDuet、MBR boot0 / PBR boot1f32 / OpenCore 启动链、开机文件 |
| [docs/03-OpenCore配置详解.md](./docs/03-OpenCore配置详解.md) | Drivers、Kexts、ACPI、DeviceProperties、Kernel->Block、NVRAM、Entries 逐项说明 |
| [docs/04-macOS-Lion-10.7.md](./docs/04-macOS-Lion-10.7.md) | Lion 已启动状态、RT2870 卡开机、背光补丁分析、慢启动与 fsck |
| [docs/05-macOS-ElCapitan-10.11.md](./docs/05-macOS-ElCapitan-10.11.md) | El Capitan 安装全记录：UHCI panic、imageboot、串口 bug、`Strategy: Disable` 等 |
| [docs/06-Windows多系统.md](./docs/06-Windows多系统.md) | Windows 8.1 / 多 Windows、BCD、驱动、RunOnce、RDP、utilman、Paragon HFS+ 等 |
| [docs/07-踩坑速查表.md](./docs/07-踩坑速查表.md) | 症状 → 根因 → 处置 的一页速查 |
| [docs/08-后续路线图.md](./docs/08-后续路线图.md) | 解冻后的优先级和具体下手步骤 |
| [docs/09-日志与参考资料.md](./docs/09-日志与参考资料.md) | 关键日志原文、参考链接、校验值 |
| [docs/10-从零重建SOP.md](./docs/10-从零重建SOP.md) | 如果从空白盘重来一遍：分区 → Win8.1 → OpenDuet/OpenCore → 多 Windows → Lion → El Capitan 的顺序与验收清单 |
| [docs/11-20261220-远端复核与修复.md](./docs/11-20261220-远端复核与修复.md) | **最新（2026-12-20）实机复核与修复**：Vista 盘符、Win11 OOBE/RunOnce、Win8 AcpiVpc、Longhorn BCD、Quibble/XP 架构结论、Lion fsck 卷头位；与旧记录不一致处以本篇为准 |
| [docs/12-20261221-直连网络与残留NAT清理.md](./docs/12-20261221-直连网络与残留NAT清理.md) | 2026-12-21：R7000↔E43A 网线直连 1Gbps；清旧 WinNAT（OldPC/R3-WAN）、旧 IP 192.168.137.1、旧路由 192.168.137.2，双向 ping 通 |
| [docs/13-20261221-IPv4共享与Clash-TUN兼容.md](./docs/13-20261221-IPv4共享与Clash-TUN兼容.md) | E43A 经 R7000 的 IPv4 共享 + 走 Clash TUN；Wi-Fi 开 forwarding 导致 TUN 回环的根因与修法 |
| [docs/14-20261221-安装后OC配置.md](./docs/14-20261221-安装后OC配置.md) | 10.11/10.10 安装后配置：去 nv_disable、关 UHCI Block 恢复 USB、新增两个正式 boot.efi 条目 |
| [docs/15-20261221-安装后修正与清理.md](./docs/15-20261221-安装后修正与清理.md) | v2 配置：恢复 UHCI Block（10.11 再次 panic）、去重复的 10.11/10.10 自定义条目、删 Quibble/XP；10.11 USB 端口限制线索 |
| [docs/16-20261221-全硬件驱动v3.md](./docs/16-20261221-全硬件驱动v3.md) | v3（历史）:ACPI EHC1/EHC2 改名 + USBInjectAll；VoodooPS2 4 插件；VoodooHDA/AppleHDADisabler；Lilu+ECEnabler+ACPIBatteryManager 1.90.1；BCM5722D 2.3.7 |
| [docs/17-20261221-Vista换镜像.md](./docs/17-20261221-Vista换镜像.md) | Vista 换 Windows Vista Ultimate SP2 x64 Lite：DISM 应用 G:、BCD 修 path、旧驱动备份 G:\VistaDrivers |
| [docs/18-20261221-安装后实测问题与v4.md](./docs/18-20261221-安装后实测问题与v4.md) | **实测反馈 + v4**：FadtEnableReset、OC 文件日志、kext-dev-mode=1；10.11 静态 IP；Vista Lite D→H 路径修复；诊断脚本 |
| [docs/19-20261221-Lion遗留问题专项报告.md](./docs/19-20261221-Lion遗留问题专项报告.md) | **Lion 专项**：fsck 卷头位已设（勿再碰 L:）、60s 慢启动根因 DummyPowerManagement、IOGraphicsFamily Lion-only Kernel Patch 候选；v5 已写 ESP 待重启 |
| [docs/20-20261221-Vista-Lite路径修复复核.md](./docs/20-20261221-Vista-Lite路径修复复核.md) | Vista Lite 路径修复复核：全 hive 0 个 D:\ 残留，Userinit 单值，BCD 条目完好；待重启 OOBE 验证 |
| [docs/21-20261222-XPx64替换与引导.md](./docs/21-20261222-XPx64替换与引导.md) | XP x64 镜像/引导方案记录（首次重启失败，见 docs/22） |
| [docs/22-20261222-实测失败与回滚.md](./docs/22-20261222-实测失败与回滚.md) | **首次统一重启失败与回滚**：Windows bootmgfw #GP / Lion panic / boot0af error；已恢复原 MBR、v4 config、删 XP BCD 条目 |
| [docs/23-20261222-现状复核与下一步.md](./docs/23-20261222-现状复核与下一步.md) | **2026-12-22 20:20 现状复核/下一步**：host IP 修复、v4 状态确认、问题优先级、RetroLoader XP x64 评估 |
| [docs/24-20261223-XORBOOT中转与USBMap及驱动方案.md](./docs/24-20261223-XORBOOT中转与USBMap及驱动方案.md) | XORBOOT 中转 Vista 与 10.11 USBMap.kext（v6） |
| [docs/25-20261223-黑苹果驱动分项执行方案.md](./docs/25-20261223-黑苹果驱动分项执行方案.md) | 黑苹果驱动分项执行方案（触摸板/音频/背光/USB/无线） |
| [docs/26-20261223-v7-RetroLoader与Lion修复尝试.md](./docs/26-20261223-v7-RetroLoader与Lion修复尝试.md) | v7：RetroLoader XP 部署 + Lion 电源管理改动；QEMU/OVMF 与 OpenDuet 复现记录 |
| [docs/27-20261224-v8-触摸板与音频依赖修复.md](./docs/27-20261224-v8-触摸板与音频依赖修复.md) | **v8 与后续调研**：RehabMan VoodooPS2、IOAudioFamily 依赖链、背光候选、MT7601U、Lion fsck 卷锁持有、v8 符号审计、Lion 备用候选 |
| [docs/28-20261224-XP引导可行方案网上调研.md](./docs/28-20261224-XP引导可行方案网上调研.md) | **XP 引导网上调研**：RetroLoader v1.0 唯一可行；Quibble 需 CSM；ueXPfi 32-bit；XP ACPI-off 候选与 EFI\OC2 依据 |
| [docs/29-20261224-v9背光修复与XP-Vista启动调整.md](./docs/29-20261224-v9背光修复与XP-Vista启动调整.md) | **v8 实测反馈 + v9**：10.11 USB/USBMap 实测、UHCI 根因线索、ACPIBacklight 3.0.5 与 PNLF 路径修复、Vista Boot.sdi、XP GOP/BOOTLOG、Ralink 卡死证据 |
| [docs/30-20261224-1011UHCI旧驱动与MediaTek官方驱动调研.md](./docs/30-20261224-1011UHCI旧驱动与MediaTek官方驱动调研.md) | **10.11 UHCI 旧驱动调研、Ralink 官方 5.0.1.25 候选与 Vista 原生 bootmgfw 独立链（v11）**：AppleUSBUHCI 0x324/panic 反汇编、旧 656.4.1 缺 9 符号、v10 候选（未部署）；MediaTek 官方 5.0.1.25 核对（5.0.1.35 禁用 2.4GHz 已排除）、桌面可回滚包；v11 + VistaBoot 部署与回滚（Vista 自带 bcdedit 验证独立 BCD 可读）；XP 注册表与 gopfb.sys 损坏修复 |
| [configs/README.md](./configs/README.md) | OpenCore config 快照的差别与用途 |

## 当前状态摘要（2026-12-24 20:20；以 docs/30 为准）

| 目标 | 状态 | 说明 |
|:---|:---:|:---|
| OpenDuet + OpenCore 1.0.8 引导 | ✅ | Legacy BIOS 进 OpenCore 菜单 |
| macOS Lion 10.7.3 (p3) | ⏳ 待重启验证（v7/v8） | Emulate 14–15.99 + AppleCpuPmCfgLock 让 Lion 用真 AICPUPM；Paragon 约 60s 会清主卷头 unmounted 位 → `lion_hold72.ps1`（pid 3876，72h）锁卷钉住 `0x80002100`，期间勿访问 L:；历史日志证实原生 ApplePS2 已识别 Synaptics v5.10；背光候选官方 ACPIBacklight 3.0.4 在桌面（v9 的 ACPIBacklight.kext 注入 MinKernel 14 不命中 Lion） |
| macOS El Capitan 10.11.6 (p11) | ⚠️ v8 实测：触摸板/音频/有线网卡/WiFi 驱动已加载；v9/v11 待重启 | v8 实测（docs/29）：VoodooPS2 1.8.25 四件、VoodooHDA 2.9.2、BCM5722D、USBMap 生效；EHCI 上指纹 1c7a:0801、无线 148f:760b 可见。**右侧口是 UHCI（鼠标 1532:0071 在 Windows 挂 UHCI 2934）**，10.11 仍 Block UHCI 防 panic → 鼠标无反应；Ralink 点 Start Scan 卡死。v9 已写 ESP：ACPIBacklight 3.0.5 + 修正后的 PNLF SSDT，待验证背光；Ralink 官方 5.0.1.25 候选包（`5a24b0e6…`，已移除 5.0.1.35）已放 J:/K: 桌面（docs/30，未执行） |
| macOS Yosemite 10.10.5 (p13) | ⏳ 待重启验证（v8/v9） | 同 v8：RehabMan VoodooPS2 + VoodooHDA（10.10 缓存自带 IOAudioFamily/vecLib/Libm），USB 走 IOUSBFamily 原生 UHCI 栈；v9 的 ACPIBacklight.kext 覆盖 10.10（MinKernel 14）；静态 IP 192.168.1.2/24；背光包在桌面 |
| Windows 8.1 (p2) | ✅ 主力维护系统 | WMI 192.168.2.8 可用（自 12-23 04:34 起未重启）；RDP/HFS+ 已配 |
| Windows 8 (p9) / 7 (p7) | ✅ 用户已自行解决 | 12-24 03:09 用户反馈；win8 任务已标 done |
| Windows 11 (p5) / 10 (p6) | ⏳ 待验证 / 部分待修 | 详见 docs/11、CHANGELOG |
| Windows Vista (p8) | ⚠️ 黑屏待 v11 验证 | GUID 已修（21ff8694…）；`S:\EFI\Microsoft\Boot` 已补 `Boot.sdi`（22d9945b…）；发现 XORBOOT 固定加载 ESP 的 `\EFI\Microsoft\Boot\Bootmgfw.efi`（Win11 版，不兼容 Vista）。20:04–20:16 已部署 v11：`S:\EFI\VistaBoot\Boot`（Vista 原版 bootmgfw 改写 BCD/bootstat 路径 `dbb5f701…` + Vista 专用 BCD `45a08c92…`（Vista 自带 bcdedit 验证可读）+ Boot.sdi）、`xorboot.efi` 改写指向 VistaBoot（`9358b9d4…`，备份 `ACE80025…`）、OC `Misc->Entries` 新增 `Vista Native`（config `5c29e8e6…`，备份 `.bak_before_v11_20261224`）。原 BCD/G:/MBR 未改；待重启验证 |
| Windows XP (p4) | ⚠️ RetroLoader 打印 log 后黑屏（有背光），ESC 无响应；**20:38 已修复 N: 的 gopfb.sys 损坏（前 128 字节全 0、PE 头丢失 → 覆盖为官方 amd64 原版 779262C6…，坏文件备份 .corrupt_bak_20261224）** | 磁盘证据：`N:\WINDOWS\system32\config\system`、`bootstat.dat` 06:19:25 被写、`wpa.dbl` 06:19:26 → 内核已运行到写盘阶段；本轮 RLDR.INI 改 `/VIDEO=GOP /BOOTLOG`（备份 `.bak_before_gop_20261224`），待重启看画面/ntbtlog |
| Longhorn 5231 (p12) | ⏳ | 见 docs/11 |
| 背光（三套 macOS） | ⚠️ v9 已写 ESP，待重启验证 | ACPIBacklight 3.0.5 在 ESP；修正后的 SSDT 已同步进 J:/K: 桌面的 `E43A_ACPIBacklight_candidate.zip` 与 `E43A_ACPIBacklight_Lion_304.zip`；Lion 需手动按脚本安装 3.0.4 包 |

> 2026-12-24 20:20：**当前生效 config = `configs/oc-config-postinstall-v11-vistanative-20261224.plist`（md5 `5c29e8e6…`，54,101 B，12-24 12:15:56 目标机时间写 ESP）**；备份 `S:\EFI\OC\config.plist.bak_before_v11_20261224` = v9 `661327f1…`。ESP 另新增 `S:\EFI\VistaBoot\Boot\{bootmgfw.efi,BCD,Boot.sdi}`，`S:\EFI\XORBOOT\xorboot.efi` 已改写（备份 `.bak_before_vistanative_20261224` = `ACE80025…`）。另：`S:\EFI\Microsoft\Boot\Boot.sdi`（3,170,304 B，22d9945b…）、`S:\EFI\RetroLoader\RLDR.INI`（249 B，2cea019b…，`/VIDEO=GOP /BOOTLOG`）、`S:\EFI\OC\ACPI\SSDT-PNLF-ACPIBacklight.aml`（489 B，79b2f5d9…）；桌面 `J:/K: E43A_Ralink_50125_official_EICapitan.zip`（1,222,068 B `5a24b0e6…`，仅 5.0.1.25）。Lion 卷锁 holder（pid 3876）每次重启后需重新 demand/start hfsplus 才能读 J/K；**仍请勿访问 L:**。

## 几条硬经验（详细在 docs 里）

- **不修改系统 kext 文件；一律走 OpenCore `Kernel->Block` / `Kernel->Patch`。** 历史上对 `IOGraphicsFamily` 与 `RT2870USBWirelessDriver` 做过文件层操作，均已回滚或用 Block 取代。OpenCore 的 Block 在 kernelcache 之前生效，可以挡住“kernelcache 里还有旧 kext”的问题。
- **老版本 prelinkedkernel 上 `Strategy` 用 `Disable`，不要用 `Exclude`。** 用 `Exclude` 去掉 kext 后，Lion 直接报 `unable to find driver for this platform: "ACPI"`；`Disable` 只是让目标 kext 的 start 返回失败，不动缓存内容（`docs/04`、`docs/05` 有完整对比）。
- **OpenCore 的 `Misc->Entries` Path 必须和 OC 自己打印的设备路径一致。** `Install OS X El Capitan` 条目最初写成 `Sata(0x0,0xFFFF,0x0)`，OC 日志里这块盘实际是 `Ata(Primary,Master,0x0)` → `OCB: LoadImage failed - Not Found`；改成 Ata 就过。
- **El Capitan 安装器只需要“完整的 InstallESD.dmg + 正确的 Boot.plist”。** 只放 BaseSystem.dmg 的容器虽然能过 imageboot，但没有 `Packages/`，安装器无法继续；`/Applications/Install OS X El Capitan.app` 被清掉后 Boot.plist 还指着旧路径，就会得到 `imageboot_mount_image:di_root_image failed`。
- **10.11 的 `IOGraphics flags 0x43` 之后没 GUI：疑似串口 UART 坑。** 画面里有 `Apple16X50ACPI2: Identified Serial Port on ACPI Device=UAR3` 就中招（Apple16X50ACPI + IOBluetoothHostControllerUARTTransport 抢 UART）。已用 4 条 Block 屏蔽，见 docs/05。
- **USB 1.1 与 UHCI 是两难：** 不 Block `AppleUSBUHCIPCI` 会在 10.11 安装器 panic；Block 掉 UHCI 后 USB 键鼠也没了。10.11 下要么把 PS/2 键盘/trackpad 跑起来，要么另找 10.11 兼容的 USB 方案。
- **有线网卡：**“开机要插拔”与“只有 ~1MB/s”是两个叠加问题。强制 100M Full 会和交换机自动协商产生并行检测/半双工回退，实测掉到 0.89MB/s；改 100M Half 变 7.36MB/s，但正确终态应是两端 Auto 协商 100M Full（R3 侧结论，待本机验证 re-plug 行为）。
- **Windows 8.1 上不要做 raw 卷扫描（`\\.\L:` 之类）。** 用它找 IOGraphicsFamily 文件头时 8.1 蓝屏，没留下 minidump。对 HFS+ 的读写请用 Paragon HFS+。
- **Paragon HFS+ for Windows 8/8.1 Free Edition 的安装两个坑：** MSI 的 `WithSerialNumber` 属性要改成 `No` 跳过序列号；默认安装目录带两个尾空格导致 DIFxApp “no driver packages found”，要加 `INSTALLDIR=C:\\ParagonHFS\\`。

## 相关仓库 / Acknowledgements

同一个作者的另两台黑苹果（文档结构与写法参考了它们）：

- [Hackintosh-EFI-Lenovo-Legion-R7000-2020-Legion5-15ARH05-Ryzen-7-4800H](https://github.com/Emilelu/Hackintosh-EFI-Lenovo-Legion-R7000-2020-Legion5-15ARH05-Ryzen-7-4800H)
- [Hackintosh-EFI-HP-15s-dy0xxx](https://github.com/Emilelu/Hackintosh-EFI-HP-15s-dy0xxx)

以及用到的上游资料：Acidanthera OpenCorePkg、Dortania OpenCore Guide、tonymacx86 论坛的串口/El Capitan 安装讨论、eclecticlight 的 RT2870 黑名单记录等，链接见 docs/09。

## 目录

```
.
├── README.md
├── CHANGELOG.md
├── LICENSE
├── docs/
│   ├── 00-总览与路线.md … 10-从零重建SOP.md   # 基础记录（历史）
│   ├── 11-20261220-远端复核与修复.md
│   ├── 12-20261221-直连网络与残留NAT清理.md
│   ├── 13-20261221-IPv4共享与Clash-TUN兼容.md
│   ├── 14-20261221-安装后OC配置.md          # v1（已推翻，历史）
│   ├── 15-20261221-安装后修正与清理.md      # v2（已被 v3 取代）
│   ├── 16-20261221-全硬件驱动v3.md
│   ├── 17-20261221-Vista换镜像.md
│   ├── 18-20261221-安装后实测问题与v4.md
│   ├── 19-20261221-Lion遗留问题专项报告.md
│   ├── 20-20261221-Vista-Lite路径修复复核.md
│   ├── 21-20261222-XPx64替换与引导.md
│   ├── 22-20261222-实测失败与回滚.md
│   ├── 23-20261222-现状复核与下一步.md
│   ├── 24-20261223-XORBOOT中转与USBMap及驱动方案.md
│   ├── 25-20261223-黑苹果驱动分项执行方案.md
│   ├── 26-20261223-v7-RetroLoader与Lion修复尝试.md
│   ├── 27-20261224-v8-触摸板与音频依赖修复.md
│   ├── 28-20261224-XP引导可行方案网上调研.md
│   ├── 29-20261224-v9背光修复与XP-Vista启动调整.md
│   └── 30-20261224-1011UHCI旧驱动与MediaTek官方驱动调研.md
└── configs/
    ├── README.md
    ├── oc-config-postinstall-v11-vistanative-20261224.plist         # ★ 当前生效（待重启验证，54,101 B）
    ├── oc-config-postinstall-v9-backlight-20261224.plist          # 上一版（= v11 前的备份，53,401 B）
    ├── oc-config-postinstall-v8-touchpad-audio-20261224.plist   # 上一版（= v9 前的备份）
    ├── oc-config-postinstall-v7-retroloader-lionfaster-20261223.plist
    ├── oc-config-postinstall-v6-xorboot-usbmap-20261223.plist
    ├── oc-config-postinstall-v9-backlight-candidate-20261224.plist    # 历史候选（已被正式 v9 取代）
    ├── oc-config-v8-lion-blocksmc-candidate-20261224.plist            # Lion 备用候选（未写 ESP）
    ├── oc-config-v8-xp-acpi-off-candidate-20261224.plist              # XP ACPI 全关候选（未写 ESP）
    ├── oc-config-postinstall-v10-legacy-uhci-candidate-20261224.plist # 10.11 旧 UHCI 候选（仅仓库，未写 ESP）
    ├── oc-config-postinstall-v4-hardware-20261221.plist
    ├── oc-config-postinstall-v5-lion-20261221.plist       # 已回滚（Lion panic）
    └── （v1–v3 与更早快照见 configs/README.md）
```

## 免责 / 注意

- 所有操作都在作者自己的机器上完成；仓库内容仅作技术记录。不同批次 E43A 的 BIOS、屏、网卡可能不同，请自行核对。
- configs 里的 SMBIOS 序列号、MLB、ROM 都是**占位值**，不是可用于 Apple 服务的身份；不要拿它登录 iMessage 等。
- 不要长期把网卡固定在 100M Half Duplex，那只是诊断用绕行；正确终态是 Auto ↔ Auto。
