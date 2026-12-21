# 05 · macOS El Capitan 10.11.6 安装记录

> **状态说明（2026-12-21 19:35）**：本文是历史记录，部分状态已过时；当前状态以 [README](../README.md) 与 [docs/16](./16-20261221-全硬件驱动v3.md) 为准。

> **2026-12-20**：用户补充 10.10 安装器同样灰底+彩虹圈；当前 config 仍旧，未解。详见 docs/11。


> 目标：在 p11（32GB，HFS+，GUID `df6e047b-ad75-474d-a314-38a17602c2b8`）安装 OS X El Capitan 10.11.6。
> 2026-12-19 03:30 状态：**未完成**。已经过了 UHCI panic、imageboot、串口三个大关卡；最后停在“灰底 + 鼠标指针 + 彩虹圈（安装器窗口不出）”，随后暂停。
> 这一篇是整个项目里踩坑最多的部分；每一步都记录了现象、根因和当时的修复。

## 1. 目标与最终用的镜像

- 安装源来自 Apple 官方直链（HTTP 可下）：
  `http://updates-http.cdn-apple.com/2019/cert/061-41424-20191024-218af9ec-cf50-4516-9011-228c78eda3d2/InstallMacOSX.dmg`
- `InstallMacOSX.dmg`：**6,204,629,298 B**，MD5 `5040a59d785d7da609755244c4ed136c`。
  - 里面是 `Install OS X/InstallMacOSX.pkg`（6,208,897,868 B，xar）。
  - 从 pkg 里直接能提取到 `InstallMacOSX.pkg/InstallESD.dmg`：**6,198,647,687 B**，MD5 **`e79eea215a0f8761692a50a151064970`**。
- `InstallESD.dmg` 里（`7z l` 验证）：
  - `OS X Install ESD/BaseSystem.dmg` — 477,640,174 B
  - `OS X Install ESD/Packages/Essentials.pkg` — 5,587,875,256 B
  - `OS X Install ESD/Packages/OSInstall.mpkg`、`OSInstall.pkg`、`OSUpgrade.pkg`、`BaseSystemResources.pkg`、`X11redirect.pkg` 等
  - `OS X Install ESD/BaseSystem.chunklist`
- 提取命令（Windows 主机 + 7-Zip）：

```powershell
7z x InstallMacOSX.dmg "Install OS X\InstallMacOSX.pkg"
7z e InstallMacOSX.pkg     "InstallMacOSX.pkg\InstallESD.dmg"
```

## 2. 安装器阶段 1（.IABootFiles / OS X Install Data）

10.11 的“从 InstallAssistant 启动”不是常规的图形安装盘，而是两步：

1. 在 macOS 里 `startosinstall`/InstallAssistant 会在目标卷（原为 Lion 或 ElCapitan 卷）写 `OS X Install Data/` 和 `/.IABootFiles/`（boot.efi、com.apple.Boot.plist、prelinkedkernel、PlatformSupport.plist、.disk_label）。
2. 重启后用 `.IABootFiles/boot.efi` 启动 BaseSystem 的 kernel，`boot.efi` 再按 Boot.plist 里的 `container-dmg` / `root-dmg` 去挂镜像。

我们的 p11 上最初做过一次（后经 `IABootFiles_ec.tgz` 恢复）：

- `.IABootFiles/boot.efi` — 604,728 B
- `.IABootFiles/prelinkedkernel` — 21,618,733 B（2016-07-09）
- `.IABootFiles/PlatformSupport.plist`、`.disk_label`
- `OS X Install Data/`：`OSInstallAttr.plist`、`minstallconfig.xml`、`index.sproduct`、`ia.log`、`MacOSXInstaller.choiceChanges`

原始 `com.apple.Boot.plist`（问题源头之一）：

```xml
<key>Kernel Cache</key>
<string>/.IABootFiles/prelinkedkernel</string>
<key>Kernel Flags</key>
<string>container-dmg=file:///Applications/Install%20OS%20X%20El%20Capitan.app/Contents/SharedSupport/InstallESD.dmg root-dmg=file:///BaseSystem.dmg</string>
```

> 这条路径等于 `/Volumes/ElCapitan/Applications/Install OS X El Capitan.app/...`——后来这个 app 被清理掉了（也可能是来自已卸载的镜像），于是 imageboot 直接找不到。

**最终改好的 `com.apple.Boot.plist`**：

```xml
<key>Kernel Cache</key>
<string>/.IABootFiles/prelinkedkernel</string>
<key>Kernel Flags</key>
<string>container-dmg=file:///ecmod/InstallESD.dmg root-dmg=file:///BaseSystem.dmg</string>
```

（`file:///ecmod/...` 是 ElCapitan 卷根下的 `ecmod/`；原 plist 备份在 `.IABootFiles/com.apple.Boot.plist.bak_orig`、`.bak_ec_container`。）

## 3. 错误与修复年表（按发生顺序）

### 3.1 `AppleUSBUHCIPCI startEP9IOService` panic

- 第一次启动 10.11 安装器，内核在 `AppleUSBUHCIPCI` 的 `startEP9IOService` 里 panic。
- 最初想法（错误路线）：从 BaseSystem 里删 `IOUSBHostFamily.kext/Contents/PlugIns/AppleUSBUHCIPCI.kext` 和 `AppleUSBUHCI.kext`，再重建 `prelinkedkernel`。删好做（`ecbase_rw.dmg`），但重建碰壁：
  - Lion 上跑 Yosemite 的 `kextcache` → segfault 139。
  - 设计了一个引导 Yosemite BaseSystem 跑 `ecmod.sh` 的“Yosemite Env”自运作脚本（见 §5），社区/脚本各种没跑起来。
- **最终正解**：OpenCore `Kernel->Block`（Strategy=Disable，MinKernel 15.0.0–15.99.99）：
  - `com.apple.driver.usb.AppleUSBUHCIPCI`
  - `com.apple.driver.usb.AppleUSBUHCI`（它的依赖）
- 效果（verbose 日志）：

```
Kext com.apple.driver.usb.AppleUSBUHCI start failed (result 0x5).
Kext com.apple.driver.usb.AppleUSBUHCI failed to load (0xdc008017).
Dependency com.apple.driver.usb.AppleUSBUHCI of kext com.apple.driver.usb.AppleUSBUHCIPCI failed to load.
Can't remove kext com.apple.driver.usb.AppleUSBUHCI; services failed to terminate - 0xdc008018.
Kext com.apple.driver.usb.AppleUSBUHCIPCI failed to load (0xdc008015).
```

没有 panic，内核继续。**副作用**：10.11 下 USB 1.1 主控也没了，因此 USB 键鼠（以及依赖 UHCI 的低/全速 USB）在安装器里不可用。

### 3.2 `OCB: LoadImage failed - Not Found`

- 选择 `Install OS X El Capitan` 后停在 `OCB: LoadImage failed - Not Found`。
- 根因：自定义 Entry 的 Path 把硬盘端口写成了 `Sata(0x0,0xFFFF,0x0)`；OpenCore 的日志里 HD(11) 实际是 `Ata(Primary,Master,0x0)`。
- 修复：Path 改成：
  ```
  PciRoot(0x0)/Pci(0x1F,0x2)/Ata(Primary,Master,0x0)/HD(11,GPT,df6e047b-ad75-474d-a314-38a17602c2b8,0x15b24000,0x3bc0000)/\.IABootFiles\boot.efi
  ```
- 这条日志出现在 `.tmp-oc-log-clean.txt` 的 `OCB: Adding fs ...` 行；**端口的正确写法必须从 OC 自己的设备枚举日志抄**。

### 3.3 `imageboot_mount_image:di_root_image failed`

- 根因：Boot.plist 的 `container-dmg` 指向已经被清掉的 `Install OS X El Capitan.app/.../InstallESD.dmg`。
- 中途修复：用 `ecbase.dmg`（10.11.6 的 477,640,174B BaseSystem）做了一个 `ec_container.dmg`（里面只有 BaseSystem.dmg），能过 imageboot，但**没有 Packages，安装器无以为继**。
- 最终修复：从 Apple 的 `InstallMacOSX.dmg` 里提取出真正的 6.2GB `InstallESD.dmg`，拷到 `J:\ecmod\InstallESD.dmg`，把 `container-dmg` 改成 `file:///ecmod/InstallESD.dmg`。校验：MD5 `e79eea215a0f8761692a50a151064970`，6,198,647,687 B。
- 拷 6.2GB 过程本身也成了踩坑：网线速率只有 ~0.9MB/s → 查双工；改 100M Half 到 7.36MB/s；后来按 R3 建议试 Auto，详见 docs/06。

### 3.4 `unable to find driver for this platform: "ACPI"`

- 在第一次试用 Block 时，三条 Block 都写成了 **Strategy: Exclude**（模板里原来就是 Exclude）。结果 Lion 启动直接：
  ```
  unable to find driver for this platform: "ACPI".
  ```
- 根因：`Exclude` 会把 kext 从 prelinkedkernel 里删掉（old prelinked 上行为太粗暴），把 `AppleACPIPlatform` 也连累找不到；OpenCore 文档也写明 Exclude 有依赖风险、需要注入替代 kext。
- 修复：全部改 **Strategy: Disable**（让 kmod start 失败，不动缓存内容）；同时给 RT2870 Block 加 `MinKernel 11.0.0 / MaxKernel 11.99.99` 只限 Lion。Lion 随后 00:04:18 成功启动。
- **这是全场最重要的 OpenCore 配置教训。**

### 3.5 `IOGraphics flags 0x43` 之后没有 GUI

- 现场：`-v` 屏幕停在 `IOGraphics flags 0x43`；风景之外还出现过：
  ```
  Apple16X50ACPI2: Identified Serial Port on ACPI Device=UAR3
  Apple16X50UARTSync2: Detected 16550AF/C/CF FIFO=16 MaxBaud=115200
  ```
- 线索：tonymacx86 的 `[Solution] COM Serial Port on Gigabyte Z170X running 10.11.4` 讲得明白：El Capitan 上 `Apple16X50ACPI` 匹配 ACPI UART 后，`IOBluetoothHostControllerUARTTransport` 会按 `IOTTYSuffix=0` 抢过去当蓝牙串口，导致 hang/panic。解法是 BIOS 关串口（这台 BIOS 没有），或者在系统里干掉落这串 kext。
- 我们选 OpenCore Block（Strategy Disable，Min 15.0.0–15.99.99）：
  - `com.apple.driver.Apple16X50ACPI`
  - `com.apple.driver.Apple16X50Serial`
  - `com.apple.driver.Apple16X50UARTSync`（名字按家族推断补的）
  - `com.apple.driver.IOBluetoothHostControllerUARTTransport`（按家族推断补的）
- 效果：之后能走到 WindowServer 起来（有鼠标指针）；能看到的最后阶段从 “IOGraphics flags 0x43 不动” 变成 “灰底 + 指针 + 彩虹圈”。

### 3.6 灰底 + 指针 + 彩虹圈（当前卡点）

- 现象：WindowServer 起了（底色变灰、出现指针），指针变成转动的彩虹圈/beachball；鼠标没反应（USB 1.1 被 Block 了）；触摸板/键盘也没确认工作（PS/2 的 VoodooPS2 是否在 10.11 下工作未知）；安装器 GUI 不出现。
- 当时（`oc-config-elcapitan-no-nvdisable.plist`，带 NVIDIA 原生驱动、串口 Block）是灰底+彩虹圈。
- 后来（`oc-config-elcapitan-last-written.plist`）改回 `nv_disable=1`（+串口 Block）——这个组合**还没实际测过**；作者 03:30 战略性搁置。
- 可能的方向（按优先级）：
  1. 先测 `oc-config-elcapitan-last-written.plist`（nv_disable + serial Block）。如果还停在彩虹圈，说明不是 NVIDIA 驱动的问题；
  2. 用 `-x`（安全模式）或 `cpus=1` 试安装器；但要注意安全模式在 10.11 上的兼容性；
  3. 查 PS/2 VoodooPS2Controller 是否在 10.11 加载：换 10.11 版 VoodooPS2Controller（RehabMan 版）或临时用 USB 键盘——但 UHCI 一开就回到 panic（除非只 Block AppleUSBUHCIPCI 而保留 AppleUSBUHCI，未验证）；
  4. 看安装器为何不出现：可能它要读 `OS X Install ESD` 卷 + `OS X Install Data`，或者因为 2GB 内存+额外注入 kext 卡死；可以逐一禁用 FakeSMC/VoodooPS2 定位，或给 BaseSystem 加启动日志落盘 / 用单个 LaunchDaemon 记录 `ps`；
  5. 极端：把 BaseSystem（10.11）做成单用户模式跑 CLI 安装（需要键盘可用）。

## 4. 12 月 18–19 日的时间线（关键事件）

| 时间 | 事件 |
|:---|:---|
| 22:35 | `OCB: LoadImage failed - Not Found`，定位 Sata→Ata |
| 22:43 | Lion 转圈 3 分钟无 SSH——当时怀疑 IOGraphicsFamily 补丁；后证明主要是 RT2870 |
| 23:10 | 8.1 蓝屏（之前做 `\\.\L:` raw 扫描） |
| 23:30 | 8.1 装了 Paragon HFS+，恢复 Lion IOGraphicsFamily 为原版 |
| 23:52 | 改走 `Kernel->Block`；启用 AppleUSBUHCIPCI/USBUHCI/RT2870 |
| 00:04 | Lion 用 Disable Block 启动成功；SSH 00:05:32 通 |
| ~00:20 | 试 Install OS X El Capitan → UHCI panic 被 Block 解决，进入日志；`IOGraphics flags 0x43` 卡住 |
| ~00:40 | 加串口 Block；加 `nv_disable=1`；改 Timeout 20s |
| 01:00–01:14 | Apple 官方 InstallMacOSX.dmg 提取 InstallESD.dmg（6.2GB），以太网 7.4MB/s 传输到 p11 |
| 01:14 | Boot.plist 指向 InstallESD.dmg；config=next6（去 nv_disable，串口 Block）→ 灰底+指针+彩虹圈 |
| 01:27 | 回 8.1；写 next5（nv_disable + 串口 Block）；网卡 Auto 测试 |
| 01:30 | 重启去试 Install；之后（03:30）宣布暂停 |

## 5. 走过的支线：Yosemite Env + ecmod.sh（已废弃）

为了在“不能从 Lion 跑 Yosemite kextcache”的前提下重建 `ecbase_rw.dmg` 的 prelinkedkernel，曾经搭了一条颇为折腾的支线：

- `ecbase_rw.dmg`（2.14GB UDRW，来自 `ecbase.dmg` 477MB）：删 `IOUSBHostFamily/.../PlugIns/AppleUSBUHCIPCI.kext`、删 `AppleUSBUHCI.kext`、删 `System/Library/PrelinkedKernels/prelinkedkernel`；备份 `ecmod/backup/prelinkedkernel_ec_orig`。
- `yosbase_rw.dmg`（1.33GB）：Yosemite BaseSystem 的读写副本，加入 `com.ecmod.run.plist`（LaunchDaemon）和 `/ecmod.sh`（v4→v5）：开机睡 15s → 挂载 ecbase_rw → 找带 IOUSBHostFamily 的卷 → 删 UHCI kext → `kextcache -u` → 复制 prelinkedkernel 到 `$WS/prelinkedkernel_new` 与 `$WS/../.IABootFiles/prelinkedkernel`。
- `container_yos.dmg` / `/ecmod_yos.dmg`（544MB）：把 yosbase_rw 压缩后包进 container；用 Lion 的 `/.IABootFiles`（Yosemite boot.efi 的副本）和 `Boot.plist` 的 `container-dmg=file:///ecmod_yos.dmg` 引导。
- 结果：Yosemite Env 能起来（灰屏、指针，然后黑屏休眠），但 `J:\ecmod` 下始终**没有** `run.log`/`ecmod_done`/`prelinkedkernel_new`；`ecmod.sh` 实际没跑过。可能因 `$WS` 选卷逻辑/权限/launchd 加载问题。
- 结论：ecmod 方案**废弃**；后来直接用 `Kernel->Block` 屏蔽 UHCI，根本不需要改 prelinkedkernel。
- 留下的文件（未入库）：`J:\ecmod\ecbase.dmg`、`ecbase_rw.dmg`、`yosbase_rw.dmg`、`container_yos.dmg`、`yos_BaseSystem_mod.dmg`、`ec_container.dmg`、`IABootFiles_ec.tgz`、`cont/BaseSystem.dmg` 等（这些占了 p11 十几 GB）。

## 6. 这个安装器目前具备的文件（p11）

- `.IABootFiles/`：boot.efi(604728)、prelinkedkernel(21618733)、PlatformSupport.plist、.disk_label、`com.apple.Boot.plist`（container_dmg→`file:///ecmod/InstallESD.dmg`）
- `OS X Install Data/`：上述小文件
- `ecmod/`：archive 镜像 + `InstallESD.dmg`（6.2GB，MD5 e79eea...）
- 卷上**没有** `Applications/Install OS X El Capitan.app`（这个 app 从来不在最终卷上/被清掉了）
- 目标盘系统尚未安装——目前只是“引导安装器的盘”。

## 7. 还原最小可重复步骤（未来想重做时）

1. 用 Apple 原版 `InstallMacOSX.dmg` 解出 `InstallESD.dmg`，放到 `p11/ecmod/InstallESD.dmg`；把 `.IABootFiles/Boot.plist` 的 `container-dmg` 指向 `file:///ecmod/InstallESD.dmg`。
2. config 的 `Kernel->Block`：AppleUSBUHCIPCI、AppleUSBUHCI（Disable，15.x）；Apple16X50*、IOBluetoothHostControllerUARTTransport（Disable，15.x）；RT2870（Disable，11.x）。
3. `Install OS X El Capitan` 条目 Path 用 **Ata** 的 HD(11)。
4. `-v` +（可选）`nv_disable=1`；`Kernel->Add` 只留 FakeSMC + VoodooPS2（安装阶段），把 `AppleACPIBatteryManager`、VoodooHDA、AppleHDADisabler 关掉。
5. 用键盘选条目；观察是否进安装器。还不行看 08 的排障建议。
