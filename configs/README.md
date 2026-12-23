# configs · OpenCore 配置快照

这些是 **OpenCore 1.0.8 config.plist 的文本快照**（XML plist，43–50 KB），记录当时跑的哪套参数。它们**不是完整 EFI**：引用的 Drivers、Kexts、ACPI 文件不在仓库内（“不要有大文件”）。

> SMBIOS 字段是占位符：`MacBookPro6,1`、Serial `W00000000001`、MLB `M0000000000000001`、SystemUUID 全 0、ROM `11 22 33 44 55 66`。不要用于 iCloud/iMessage；自己生成三码别提交回仓库。

## 当前生效（按时间）

| 文件 | 大小 | MD5 | 用途 |
|:---|---:|:---|:---|
| **`oc-config-postinstall-v8-touchpad-audio-20261224.plist`** | 52,656 | `c80ec85bd19fec79edd6ffafa3e7904d` | **当前生效（12-24 00:05 写 ESP）**：v7 + VoodooPS2Controller 换 RehabMan 1.8.25 整包（删 VoodooInput）+ Kernel->Add 加 Libm/vecLib/IOAudioFamily（10.11，VoodooHDA 依赖链）。见 docs/27 |
| `oc-config-postinstall-v7-retroloader-lionfaster-20261223.plist`** | 51,580 | `5a1b99b51a8331e6c5f67539fce37757` | 上一版（12-23 16:00 写 ESP，随后被 v8 取代）：v6 + Misc->Entries `RetroLoader XP` + Kernel->Emulate MinKernel=14.0.0/MaxKernel=15.99.99 + Kernel->Quirks->AppleCpuPmCfgLock=true；**无 v5 的 IOGraphics patch**。见 docs/25、docs/26 |
| `oc-config-postinstall-v6-xorboot-usbmap-20261223.plist` | 50,947 | `97fa904c6ea1f736c15bfa08aa09d78e` | 上一版（12-23 15:00 写 ESP，随后被 v7 取代）：v4 + Kernel->Add USBInjectAll→USBMap.kext（10.11）+ Misc->Entries `XORBOOT Vista`；见 docs/24。备份 `config.plist.bak_before_v7_20261223` 等于它 |
| `oc-config-postinstall-v4-hardware-20261221.plist` | 50,346 | `b09c69c1e82c9fb1355cbb8808674381` | 上一版（12-21 14:19 写 ESP）：v3 + FadtEnableReset + Debug.Target=0x43 + kext-dev-mode=1；v5 已回滚；v6 备份为 config.plist.bak_before_v6_20261223 |
| `oc-config-postinstall-v5-lion-20261221.plist` | 51,218 | `a5664c0af4b4a28d72b2bfc73d7d493f` | **已回滚（Lion panic）**：DummyPowerManagement Lion-only + IOGraphics patch，别用（docs/22） |
| `oc-config-postinstall-v3-hardware-20261221.plist` | 50,330 | `a8207a7dd74b81868aab9d209099bc8d` | 已被 v4 取代（19:32）：：v2 + ACPI EHC1/EHC2→EH01/EH02 + USBInjectAll + VoodooPS2 4 PlugIns + VoodooHDA/AppleHDADisabler + Lilu/ECEnabler/ACPIBatteryManager 1.90.1 + BCM5722D。见 docs/16 |
| `oc-config-postinstall-v2-20261221.plist` | 44,702 | `f080c03a4c231b077482c9f09438db05` | 已被 v3 取代（19:06）：恢复 UHCI Block、去重复 10.11/10.10 条目、删 Quibble。见 docs/15 |
| `oc-config-postinstall-20261221.plist` | 46,860 | `201716ab88b2dcd078c039f34126b87f` | 已被 v2 取代（18:49）：去 nv_disable、关 UHCI Block（引来 panic）、加重复条目。见 docs/14 |

## 更早（Lion 时期，历史）

| 文件 | 大小 | MD5 | 用途 |
|:---|---:|:---|:---|
| `oc-config-lion-working.plist` | 43,826 | `4339e1245aab24b6003af4ccacbd5356` | Lion 实测能启动（oc_esp_next2） |
| `oc-config-elcapitan-last-written.plist` | 45,621 | `f4656190e60f44aa9aa54068c821a168` | 最后写入的 El Capitan 尝试版（oc_esp_next5，nv_disable=1+串口 Block） |
| `oc-config-elcapitan-no-nvdisable.plist` | 45,608 | `b5ee68d5b690fe1fc8bf08a0ffc451ba` | 去 nv_disable 的 El Capitan 版（oc_esp_next6，灰底+彩虹圈） |

## 还原提示

1. 放进自己的 EFI 目录（Drivers/Kexts/ACPI 要齐；v4 还要 `Lilu.kext`、`ECEnabler.kext`、`USBInjectAll.kext`、`ACPIBatteryManager.kext`、`BCM5722D.kext`）。
2. `ocvalidate.exe config.plist` 校验。
3. 自己生成 SMBIOS 三码替换占位。
4. 磁盘/分区路径以你机器 OpenCore 日志的 `OCB: Adding fs ...` 为准。
