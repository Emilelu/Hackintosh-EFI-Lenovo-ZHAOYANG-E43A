# 06 · Windows 多系统

> **状态说明（2026-12-21 19:35）**：本文是历史记录，部分状态已过时；当前状态以 [README](../README.md) 与 [docs/16](./16-20261221-全硬件驱动v3.md) 为准。

> **2026-12-20 更正**：本文的 Windows 现状以 [11-20261220-远端复核与修复.md](./11-20261220-远端复核与修复.md) 为准。Vista「登录/账户」的实因是盘符残留（注册表仍写 D:\，实际自己的盘是 H:\），已修待验证；Win11 登录卡死已清 OOBE 残留 + RunOnce；Win8 已禁用 ACPIVPC 驱动；XP 的 Quibble 失败是 x86/x64 架构不匹配。


## 1. Windows 版图

| 分区 | 卷标 | 盘符（8.1 下） | 状态与备注 |
|---:|---|---|---|
| 2 | 8.1 | C: | **维护系统**。Windows Embedded 8.1 Industry Enterprise；可远程 WMI/RDP |
| 4 | WinXP | N: | boot.ini 已由 partition(3) 改为 partition(4)（`boot.ini.bak` 备份）。Quibble 要 CSM → OpenDuet 无 CSM，失败；混合 MBR 试验失败 |
| 5 | WIN11 | W: | 已安装；有用户 pppp；账户问题：曾有 OOBE 卡“请稍等”，已回滚 ImageState+删 unattend；之后仍有 Administrator-only 的记录待核 |
| 6 | WIN10 | E: | 已安装；OOBE 标记完整（UnattendCreatedUser=1）；离线 DISM 注入失败 → 用 RunOnce |
| 7 | WIN7 | F: | 已安装；无原装 utilman/sethc → 用 cmd.exe 拷成 sethc.exe/utilman.exe |
| 8 | VISTA | G: | 已安装；OOBE 被重置成 GENERALIZE_RESEAL_TO_OOBE+unattend 后登录界面只显示 Other user，pppp/1015 登录不进；utilman→cmd 已换 |
| 9 | WIN8 | H: | 已安装。12/16 蓝屏 0x7A（KERNEL_DATA_INPAGE_ERROR）；12/18 又一次蓝屏没留 dump；驱动注入用 DISM 5228 行 |
| 10 | DATA | I: | 数据 |
| 12 | LONGHORN | K: | 5231；ntoskrnl.exe（从 ntkrnlmp.exe 复制，5,285,888B）与 ci.dll（从 Vista `G:\Windows\System32\ci.dll` 复制，380,392B，MD5 57D469…）已补；BCD 条目的 device/osdevice 指向 K:，winload.efi；未启动测试 |

BCD 曾用 PE 的 `bcdboot`（脚本 `81_rebuild_bcd.cmd`）重建，条目包括 8.1（默认，原为 Vista）、Win8、Win7、Win10、Win11、Vista、Longhorn 5231；BCD 文本与备份见当时 ESP 的 `EFI/Microsoft/Boot/BCD`。Windows Boot Manager 条目由 OpenCore 扫描 `EFI/Microsoft/Boot` 自动生成。

## 2. Windows 8.1 维护系统

### 2.1 硬件驱动

| 设备 | 处理 |
|:---|:---|
| 有线 Broadcom NetLink `14E4:1698` | 装 `k57nd60a` 15.6.0.2（`devcon updateni "PCI\VEN_14E4&DEV_1698"` 一类的办法），设备管理器显示 `oem16.inf` |
| Ricoh SD/MMC `1180:0843` | `Rimmptsk.inf` |
| Ricoh Memory Stick `1180:0592` | `rimsptsk.inf` v6.10.01.05（带 `rimspx64.cat`） |
| USB WiFi MT7601 `148F:760B` | MediaTek 5.1.38.0（Microsoft Update Catalog）`netr28ux` 驱动；用 devcon enable；连 SSID Emilelu |
| 内置 BCM4315 Wi-Fi | 用户确认后来自己好了（之前 0x2800B 认证超时）；802.11g 54Mbps |

### 2.2 有线网卡：插拔、双工与速率的完整故事

这是 8.1 上最花时间的一段，结论要连起来看：

1. **“开机要插网线才 link up”**：全新驱动装好、重启后，`k57nd60a` 初始化成功，但 4 秒后事件是 `Network link is down. Check to make sure the network cable is properly connected.`；用户手动拔插后才 `Network controller configured for 100Mb full-duplex link.`。
2. **强制 100M Full Duplex 暂时消除“必须插拔”**：23:02 设 `SpeedDuplex=4`（100 Mbps Full Duplex）并 `WireSpeed=Disable`；之后 15:10 / 15:27 / 15:44 / 15:56 几次重启都是 driver init 后 2 秒内 link up。**但**之后实测吞吐只有 **0.89 MB/s**。
3. **0.89 MB/s 根因是双工不匹配**：R3 的 LAN1 日志出现 `port 1 link up (100Mbps/Half duplex)`——网卡被强制 Full，而对端 R3 LAN1 是自协商，产生并行检测回退半双工 → 大量碰撞重传。同一时间 WiFi（802.11n 72Mbps，192.168.2.x）能到 4.27MB/s；改 `SpeedDuplex=3`（100M Half）后，**100MB 从 13.6s = 7.36MB/s**，链路显示 100Mbps FullDuplex=True（属性显示）但实际是 half。
4. **正确的终态应是 Auto ↔ Auto**：R3 的 LAN 口没做单边强制，主机（控制机）的 Ethernet 也是 Auto、100M Full。把笔记本恢复 `SpeedDuplex=0 (Auto Negotiation)`、`WireSpeed=Enable` 后，**运行中接口变成 `Disconnected 0 bps`**（等了数十秒，甚至 `Disable-NetAdapter/Enable-NetAdapter` 也没恢复）；这说明该驱动在开机后没有正确重新协商，需要**物理拔插一次网线**或继续查驱动/交换机/电缆。**这个“Auto 后不插拔就不 link”问题未完全解决**。
5. 结论：万不得已的临时方案是 100M Half（7.36MB/s，且每次冷启动能 link）；长期应修 Auto。R3 的结论：`100Mbps/Half duplex` 是笔记本单边强制的结果，不是 R3 的配置问题。
6. 这条链路后来用于从控制机下载 6.2GB 的 `InstallESD.dmg`：7.4–8.0MB/s，约 13 分钟。

> **Windows 8.1 上的事件证据**：`k57nd60a` 的事件 ID 15（Driver initialized successfully）、9（configured for 100Mb full-duplex link）、4（network link is down）。对比 14:51 与 15:27 的日志即可看出。

### 2.3 HFS+ 读写（Paragon HFS+ for Windows 8/8.1 Free Edition）

这是整个项目另一个转折点：有了它，才能从 8.1 直接修 Lion / ElCapitan 的 HFS+ 盘。

- 先装过 **Apple Boot Camp 5.1.5769 的 AppleHFS.sys + AppleMNT.sys**（services AppleHFS/AppleMNT, Start=0）——能读，但**只读**。
- 试过 Paragon HFS+ 的 trial / free 原版 MSI：
  - `msiexec` 返回 1603，日志：`CustomMessage: Invalid Serial Number!`，`VerifySerial returned 1603`。
  - 又试 `WithSerialNumber=No` 命令行——被 msiexec 属性名大小写规范影响，`Property(S): WITHSERIALNUMBER = No` 与 `Property(S): WithSerialNumber = Yes` 并存，仍 1603。
  - 用 WindowsInstaller COM 直接改 MSI 的 `Property` 表：`WithSerialNumber` = `No`（此免费版的设计；据实记录）。
  - 再装：过了序列号，但 `MsiInstallDrivers64` 失败：`DIFXAPP: ERROR: no driver packages found in C:\\Program Files (x86)\Paragon Software\HFS+ for Windows 8 Free Edition  \hfsplusrec\`——默认目录名后面有**两个尾空格**，DIFxApp 找不到 inf。
  - 加参数 **`INSTALLDIR=C:\\ParagonHFS\\`**（短路径、无空格）后，`msiexec` exit code **3010（成功，需重启）**。
- 重启后 `Hfsplus`、`HfsplusRec`、`apmwin` 驱动 Running；`L:` 写测试 `WRITE OK`。随后用它：
  - 把 Lion 的 `IOGraphicsFamily` 从 `.orig_blfix` 还原成原版（md5 FE17D7A5…）；
  - 把 `RT2870USBWirelessDriver.kext` 改名改回等（文件名操作现已被 Block 取代）。
- 小结：**免费版可用，但安装包要动 Property 表 + 自定义安装目录**。这是离线改 HFS+ 的最实用路径。

### 2.4 离线维护技巧（在 8.1 里对其他 Windows 动手术）

- **RDP + 防火墙**：离线加载 H/F/E/W/G 的 SYSTEM hive（`reg load`），设置
  `fDenyTSConnections=0`、`TermService=2`、`EnableFirewall=0`。
- **utilman / sethc → cmd**：
  - H/E/W 的 `utilman.exe` 换为 `cmd.exe`（原版 `.bak`）；G (Vista) 同样；
  - F (Win7) 原本没有 utilman/sethc → 用 cmd.exe 新建 `utilman.exe`、`sethc.exe`；
  - 目的：登录界面按 Win+U 或 Shift×5 弹 SYSTEM cmd。**只在本机实验用**。
- **Win8 蓝屏转储配置**：Hive 里 `CrashControl`: `CrashDumpEnabled=7`、`AutoReboot=1`、`Overwrite=1`、`DumpFile=%SystemRoot%\MEMORY.DMP`、`MinidumpDir=%SystemRoot%\Minidump`。
  - 12/16 有 minidump `121626-19406-01.dmp`（295,632 B）；解析得 BugCheck **0x7A (KERNEL_DATA_INPAGE_ERROR)**，参数 `0xfffff6fc4000ea88, 0xffffffffc000000e, 0x000000007969d860, 0xfffff88001d51c48`（dump 头 0x38 偏移是 BugCheckCode=0x7A）。
  - 12/18 那次没留 dump；事件日志里“检测错误”的 1001 记录也只有 12/16 旧的一条。
  - **Win11**：曾经设 `ImageState=GENERALIZE_RESEAL_TO_OOBE`+unattend 导致 OOBE 卡“请稍等”，后来已回滚 `IMAGE_STATE_COMPLETE` 并删 `W:\Windows\Panther\unattend.xml`。
  - **Vista**：设过 OOBE reset 但 login 只显示 Other user，pppp/1015 登录失败（后来没解决）。
- **XP**：`N:\boot.ini` 的 `partition(3)` → `partition(4)`（boot.ini.bak 备份）。
- **Longhorn**：见上表；ntoskrnl 和 ci.dll 已补。

### 2.5 驱动注入

| 系统 | 做法 | 状态 |
|:---|:---|:---|
| Win8 (H:) | 在线 DISM `add-driver /recurse`，`get-drivers` 5228 行 | ✅ |
| Win7 (F:) | 677 个包，1 个错 50 | 大体完成 |
| Win10 (E:) / Win11 (W:) | 离线 Dism 报 50/1812/0x800401F0 → 改成把 `C:\drv` 复制到 `E:\drv`、`W:\drv`，离线写 `HKLM\...\RunOnce` 的 `DrvInject=cmd /c dism /online /add-driver /driver:C:\drv /recurse` | ⏳ 等对应系统首次登录执行；2026-12-19 00:10 复核：E:/W: 的 SOFTWARE hive 里 RunOnce 值都在，drv 各 32 个文件 |

### 2.6 8.1 自身的一次蓝屏

- 23:10 左右：8.1 蓝屏。在那之前我们做了两件可疑的事：
  1. 设置了 SpeedDuplex=100M FD + WireSpeed=Disable（23:02）；
  2. 用 PowerShell P/Invoke 直接对 `\\.\L:` 做全卷 raw 读扫描（想找 IOGraphicsFamily 文件头）（23:06–23:09）。
- 蓝屏后 `C:\Windows\Minidump` 为空，没留下 dump；原因无法定论。此后**停止在 8.1 对 HFS 卷做 raw 扫描**。
- 另：Win8 的 0x7A 旧 dump 就是 12/16 那次；不要和 8.1 的蓝屏混为一谈。

### 2.7 WOL / 睡眠

- 8.1 网卡 `*WakeOnMagicPacket=1`、`MSPower_DeviceWakeEnable=True`；从控制机发过魔术包（Python 脚本）；实际 S5 关机后没唤醒。BIOS 里没有找到 WOL/睡眠选项；S3 未试。

## 3. 多 Windows 的安装顺序 / 经验

- 8.1 分区在物理最前面（p2），是维护入口；其它 Windows 在各自分区。OpenCore 的 Windows Boot Manager 条目负责最终选择。
- 把 BCD 做对（`bcdboot`，重建后默认项是 8.1）比把 Windows 本身装上更容易出问题，尤其是老系统（Vista/Longhorn）。
- 老 Windows 的 OOBE/账户问题（Vista、Win11）最好逐个单独解决，不要再用“重置 OOBE + unattend”的批量招式——在 Vista 上留下了 `Other user` 的坑。
- 没有 CSM 的 OpenDuet 上，XP 的 Quibble/legacy 方案走不通；要另行设计（Clover legacy / grub4dos 等），见 08。

## 4. 未完成（Windows 侧）

- [ ] Win11 账户（是否只有 Administrator 待核）
- [ ] Vista OOBE/账户登录
- [ ] XP legacy 引导方案
- [ ] Longhorn 启动测试
- [ ] E:/W: RunOnce 驱动注入的实际执行结果
- [ ] 8.1 有线 Auto 协商的稳定化（Auto 后需插拔）
- [ ] 8.1 蓝屏后没有 dump，可考虑加 CrashControl/核验
- [ ] Longhorn / Vista 驱动注入
