# configs · OpenCore 配置快照

这些是 **OpenCore 1.0.8 config.plist 的文本快照**（XML plist，43–50 KB），记录当时跑的哪套参数。它们**不是完整 EFI**：引用的 Drivers、Kexts、ACPI 文件不在仓库内（“不要有大文件”）。

> SMBIOS 字段是占位符：`MacBookPro6,1`、Serial `W00000000001`、MLB `M0000000000000001`、SystemUUID 全 0、ROM `11 22 33 44 55 66`。不要用于 iCloud/iMessage；自己生成三码别提交回仓库。

## 当前生效（按时间）

| 文件 | 大小 | MD5 | 用途 |
|:---|---:|:---|:---|
| **`oc-config-postinstall-v3-hardware-20261221.plist`** | 50,330 | `a8207a7dd74b81868aab9d209099bc8d` | **当前生效（19:32 写 ESP）**：v2 + ACPI EHC1/EHC2→EH01/EH02 + USBInjectAll + VoodooPS2 4 PlugIns + VoodooHDA/AppleHDADisabler + Lilu/ECEnabler/ACPIBatteryManager 1.90.1 + BCM5722D。见 docs/16 |
| `oc-config-postinstall-v2-20261221.plist` | 44,702 | `f080c03a4c231b077482c9f09438db05` | 已被 v3 取代（19:06）：恢复 UHCI Block、去重复 10.11/10.10 条目、删 Quibble。见 docs/15 |
| `oc-config-postinstall-20261221.plist` | 46,860 | `201716ab88b2dcd078c039f34126b87f` | 已被 v2 取代（18:49）：去 nv_disable、关 UHCI Block（引来 panic）、加重复条目。见 docs/14 |

## 更早（Lion 时期，历史）

| 文件 | 大小 | MD5 | 用途 |
|:---|---:|:---|:---|
| `oc-config-lion-working.plist` | 43,826 | `4339e1245aab24b6003af4ccacbd5356` | Lion 实测能启动（oc_esp_next2） |
| `oc-config-elcapitan-last-written.plist` | 45,621 | `f4656190e60f44aa9aa54068c821a168` | 最后写入的 El Capitan 尝试版（oc_esp_next5，nv_disable=1+串口 Block） |
| `oc-config-elcapitan-no-nvdisable.plist` | 45,608 | `b5ee68d5b690fe1fc8bf08a0ffc451ba` | 去 nv_disable 的 El Capitan 版（oc_esp_next6，灰底+彩虹圈） |

## 还原提示

1. 放进自己的 EFI 目录（Drivers/Kexts/ACPI 要齐；v3 还要 `Lilu.kext`、`ECEnabler.kext`、`USBInjectAll.kext`、`ACPIBatteryManager.kext`、`BCM5722D.kext`）。
2. `ocvalidate.exe config.plist` 校验。
3. 自己生成 SMBIOS 三码替换占位。
4. 磁盘/分区路径以你机器 OpenCore 日志的 `OCB: Adding fs ...` 为准。
