# 03 · OpenCore 配置详解

> **状态说明（2026-12-21 19:35）**：本文是历史记录，部分状态已过时；当前状态以 [README](../README.md) 与 [docs/16](./16-20261221-全硬件驱动v3.md) 为准。

这份文档把 `configs/` 三份快照里实际存在的内容讲清楚。**三份 config 是文本快照，不是能直接启动的完整 EFI**：它们引用的 `Drivers/`、`Kexts/`、`ACPI/*.aml` 不在仓库里（避免大文件）。请把它们当作“配置证据”，配合自己手里的 EFI 目录使用。

## 1. 版本、SMBIOS、SIP

| 项 | 值 |
|:---|:---|
| OpenCore | 1.0.8 RELEASE（OpenDuet / Legacy 模式） |
| SMBIOS | `MacBookPro6,1` |
| 占位三码 | Serial `W00000000001`、MLB `M0000000000000001`、UUID 全 0、ROM 5 字节 — **全是占位符，不要用于 Apple 服务** |
| `csr-active-config` | `<67 00 00 00>`（SIP 关闭，用于 El Capitan 允许未签名 kext 注入） |
| `NVRAM->WriteFlash` / `LegacyOverwrite` | true / true |

SMBIOS 用 MacBookPro6,1 是因为 10.7 Lion 与 10.11 El Capitan 都支持；它同时影响 `ApplePowerManagement` 等匹配。若未来换 SMBIOS，要重测两套系统。

## 2. Booter / Kernel Quirks（快照中的取值）

Booter Quirks 打开的有：
`AllowRelocationBlock`、`AvoidRuntimeDefrag`、`EnableSafeModeSlide`、`EnableWriteUnprotector`、`FixupAppleEfiImages`、`ProvideCustomSlide`、`SetupVirtualMap`。
其余大多数 false；`ResizeAppleGpuBars = -1`。

Kernel Quirks 中与排错有关的：`DisableLinkeditJettison=true`、`LapicKernelPanic=true`、`PanicNoKextDump=true`、`PowerTimeoutKernelPanic=true`；`AppleCpuPmCfgLock` 等为 false。
`Kernel->Emulate->DummyPowerManagement=true`（老 CPU 用）。

`Kernel->Patch` 有 13 条 **全部 Enabled=false**（来自 OpenCore 示例模板：RTC、ACPI logging、BCM57785、e1000、Bluetooth、serial panic、SurPlus random 等），本机实际**没有启用任何 code patch**。这也是后来的原则所在：需要打补丁时，应在这里加一条可回滚的 Patch，而不是改磁盘上的 kext。

## 3. UEFI Drivers

Enabled:
`OpenRuntime.efi`、`OpenCanopy.efi`、`Ps2KeyboardDxe.efi`、`HfsPlusLegacy.efi`、`OpenPartitionDxe.efi`、`OpenLegacyBoot.efi`、`OpenNtfsDxe.efi`、`ResetNvramEntry.efi`、`Ps2MouseDxe.efi`、`UsbMouseDxe.efi`。

Disabled: `OpenUsbKbDxe.efi`（早期尝试用 USB 键盘时开过；当前关闭——靠 Ps2KeyboardDxe）。
`OpenLegacyBoot.efi` 打开后，OpenCore 理论上可以探测 legacy 安装的 Windows 并生成条目；当时未验证出 XP 条目（GPT 保护 MBR 导致 `OcGetDiskMbrTable` 返回 NULL 一类的限制，见 docs/06）。

## 4. ACPI（`ACPI->Add`）

| Path | Enabled | 说明 |
|:---|:---:|:---|
| `SSDT-EC-LAPTOP.aml` | ✅ | 笔记本 EC 设备，常规注入 |
| `SSDT-PNLF.aml` | ✅ | 背光设备 PNLF（Lion 下 AppleBacklight 能匹配它，但仍无 AppleBacklightDisplay） |
| `SSDT-UHCI-DISABLE.aml` | ❌ | 原打算从 ACPI 层禁用 UHCI 控制器；后来改用 `Kernel->Block`，这份关掉 |
| `SSDT-WIFI-DISABLE.aml` | ✅ | 禁 BCM4315 Wi-Fi 设备，原意治 60 秒 `InterfaceNamer`；**实测未解决**（后来还是 60s） |
| `SSDT-LCD1234.aml` | ❌ | 配合 GenericBrightness 给内屏加 `_HID LCD1234`；GenericBrightness 在 Lion 上 panic，已禁用并停止使用 |

`ACPI->Delete` / `Patch` 的其他细节：以当前 config 快照为准，本次文档没有逐项展开没有改动价值的标准模板段。

## 5. Kernel->Add（注入 kext）

快照（`oc-config-lion-working.plist`，`next2`）里五项都 Enabled：

| BundlePath | 作用 | 11/10.7 | 10.11 except |
|:---|:---|:---:|:---|
| `FakeSMC.kext` | SMC 模拟（黑苹果必需） | ✅ | ✅ |
| `VoodooPS2Controller.kext` | PS/2 键盘/触摸板 | ✅ | （安装器里键盘无反应，疑似此版本在 10.11 未生效；见 docs/05） |
| `AppleHDADisabler.kext` | 禁 AppleHDA（10.11 only） | ❌ | 后临时关闭 |
| `AppleACPIBatteryManager.kext` | 电池（10.11 only） | ❌ | 后临时关闭（它会刷 `getBatteryBIF/BST 0xE00002C2 failed`） |
| `VoodooHDA.kext` | 声卡（10.11 only） | ❌ | 后临时关闭（安装器不需要） |

后三者的 MinKernel/MaxKernel 都是 15.0.0–15.99.99。`oc-config-elcapitan-last-written.plist` 中三者 Enabled=false，只保留 FakeSMC + VoodooPS2Controller。

## 6. Kernel->Block（最关键的一段）

Block 的 `Strategy` 有两种：
- **Disable**：让这个 kmod 的启动代码返回失败（实现“驱动不工作”，kext 可能仍显示在 `kextstat` 里）。
- **Exclude**：把 kext 从 prelinkedkernel 里删掉（drop plist、填 0）。**老系统（Lion/El Capitan 的旧 prelinkedkernel）上用 Exclude 把系统弄坏过**：Lion 直接 `unable to find driver for this platform: "ACPI"`。所以这里一律用 **Disable**。

| Identifier | Strategy | Enabled | MinKernel | MaxKernel | 为什么 |
|:---|:---:|:---:|:---:|:---:|:---|
| `com.apple.driver.usb.AppleUSBUHCIPCI` | Disable | ✅ | 15.0.0 | 15.99.99 | El Capitan 安装器 `startEP9IOService` panic |
| `com.apple.driver.usb.AppleUSBUHCI` | Disable | ✅ | 15.0.0 | 15.99.99 | UHCI 的基类依赖；同批禁掉。**副作用：10.11 下 USB 1.1 键鼠不能用** |
| `com.Ralink.driver.RT2870USBWirelessDriver` | Disable | ✅ | 11.0.0 | 11.99.99 | Lion 的 USB WiFi `AUTH FAIL` 刷屏卡开机；限定 Lion，避免影响后来的 10.11 |
| `com.apple.driver.Apple16X50ACPI` | Disable | ✅ | 15.0.0 | 15.99.99 | 10.11 串口 UART3 bug（Apple16X50ACPI2 → IOGraphics 0x43 卡死嫌疑） |
| `com.apple.driver.Apple16X50Serial` | Disable | ✅ | 15.0.0 | 15.99.99 | 串口 kext 家族 |
| `com.apple.driver.Apple16X50UARTSync` | Disable | ✅ | 15.0.0 | 15.99.99 | 串口同步器；名称为推断补全，实际作用于 UART 子类 |
| `com.apple.driver.IOBluetoothHostControllerUARTTransport` | Disable | ✅ | 15.0.0 | 15.99.99 | 与串口抢 IOTTYSuffix=0 的蓝牙 UART transport |

未启用的 Block（模板残留）：`com.apple.driver.AppleTyMCEDriver`（Disable）、`com.apple.iokit.IOSkywalkFamily`（Exclude，Min 23.0.0）。
注意：后两个“串口家族”标识符（`Apple16X50Serial`/`Apple16X50UARTSync`）的准确性只用了主要两个（ACPI/Serial）的已知值，其余为防漏；如未来发现无效，以能看到 `XProtect` 名单或 `kextstat` 里的真实标识符为准。

## 7. DeviceProperties

GPU 注入路径：`PciRoot(0x0)/Pci(0x1,0x0)/Pci(0x0,0x0)`（GT218）：

| Key | Value | 说明 |
|:---|:---|:---|
| `model` | `GeForce GT 220` | 仅显示名（真实 GT218） |
| `VRAM,totalsize` | `00000020 00000000` = 0x20000000 = 512MB | 修掉此前报 2048MB |
| `device_type` | `NVDA,Parent` | NVIDIA 原生驱动匹配 |
| `@0,@1` | `NVDA,NVMac` / `display` / `NVDA,Display-A/B` | 显示输出名 |
| `NVCAP` | 20 字节 `05 ... 0f ... 0f ...` | 原卡 NVCAP 缺失时补 |
| `rom-revision` | `1.0` | 外观 |

音频路径 `PciRoot(0x0)/Pci(0x1b,0x0)`：`layout-id` = `01000000`（1）。

这些 DeviceProperties 在 Lion（10.7）用 `NVDANV50HAL`/`NVDAResktop` 驱动；10.11 下测试时见 docs/05。

## 8. NVRAM / boot-args

Common `7C436110-AB2A-4BBB-A880-FE41995C9F82`：

- `boot-args` 的几种状态：

| 状态 | boot-args | 用于 |
|:---|:---|:---|
| Lion 工作版（next2） | `-v keepsyms=1 npci=0x2000` | Lion 启动 + SSH 验证 |
| 试验 `-f` 版 | `-v -f keepsyms=1 npci=0x2000` | 试图绕过损坏/旧的 kernelcache，效果不可靠，已弃用 |
| El Cap 最后写入（next5） | `-v nv_disable=1 keepsyms=1 npci=0x2000` | 灰底+彩虹圈之前的 pending 组合 |
| El Cap 去 nv_disable（next6） | `-v keepsyms=1 npci=0x2000` | 出现灰底+指针+彩虹圈的版本 |

- `csr-active-config` = `g` (`0x67`)。
- `NVRAM->Delete`：对 `7C436110...` 删 `boot-args`、`ForceDisplayRotationInEFI`；`4D1EDE05...` 删 `DefaultBackgroundColor`；`4D1FDA02...` 删 `rtc-blacklist`。
- `WriteFlash=true`、`LegacyOverwrite=true`（在 OpenCore 层覆盖 NVRAM）。

> 经验：`-f`（强制从磁盘读 kext）在 Lion 上并没有让改名后的 RT2870 真正消失（还是会刷 `MT=> AUTH FAIL`）。**能稳定拦住 kernelcache 里 kext 的只有 `Kernel->Block`**。

## 9. Misc->Boot / Security / Entries

- `ShowPicker=true`、`PickerMode=External`、`PickerVariant=Acidanthera\Syrah`、`PickerAttributes=17`、`Timeout=20`（后期由 5 改）。
- `HideAuxiliary=false`。
- `AllowSetDefault=true`（允许 Ctrl+Enter/默认项之类的默认项设定；曾改过）。
- `Misc->Entries` 详见 [02-从LegacyBIOS到OpenCore.md](./02-从LegacyBIOS到OpenCore.md)。

## 10. 配置快照一览

见 [configs/README.md](../configs/README.md)。三份文件：lion-working（next2）、elcapitan-last-written（next5）、elcapitan-no-nvdisable（next6）。它们都是 XML plist 文本，约 43–46KB；**不是**一份可直接套用的通用 EFI。
