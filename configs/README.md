# configs · OpenCore 配置快照

这些是 **OpenCore 1.0.8 config.plist 的文本快照**（XML plist，43–50 KB），记录当时跑的哪套参数。它们**不是完整 EFI**：引用的 Drivers、Kexts、ACPI 文件不在仓库内（“不要有大文件”）。

> SMBIOS 字段是占位符：`MacBookPro6,1`、Serial `W00000000001`、MLB `M0000000000000001`、SystemUUID 全 0、ROM `11 22 33 44 55 66`。不要用于 iCloud/iMessage；自己生成三码别提交回仓库。

## 当前生效（按时间）

| 文件 | 大小 | MD5 | 用途 |
|:---|---:|:---|:---|
| **`oc-config-postinstall-v11-vistanative-20261224.plist`** | 54,101 | `5c29e8e6c1e5c9fb6c8d94b2cb29bae9` | **当前生效（12-24 12:15:56 目标机时间写 ESP，待重启验证）**：v9 + Misc->Entries 末尾 `Vista Native`（加载 `\EFI\VistaBoot\Boot\bootmgfw.efi`，配独立 BCD）。备份 `config.plist.bak_before_v11_20261224` = v9。见 docs/30 |
| `oc-config-postinstall-v9-backlight-20261224.plist` | 53,401 | `661327f104dab3f3f5c83706a7a394d2` | **上一版（12-24 08:23 写 ESP，被 v11 取代；= `config.plist.bak_before_v11_20261224`）**：v8 + SSDT-PNLF.aml Disabled / SSDT-PNLF-ACPIBacklight.aml Enabled（路径已修为绝对路径）+ Kernel->Add 插入 `ACPIBacklight.kext`（3.0.5，MinKernel 14.0.0、MaxKernel 15.99.99，位于 VoodooPS2 之前）。备份 `config.plist.bak_before_v9_20261224` = v8。见 docs/29 |
| `oc-config-postinstall-v10-legacy-uhci-candidate-20261224.plist` | 53,966 | `85fe041a33c0bcfcf8bd96dfdf4b34b6` | **10.11 旧 UHCI 候选（仅仓库，未写 ESP）**：v9 + Kernel->Add `LegacyUSBUHCI.kext`（x86_64，MinKernel 15.0.0、MaxKernel 15.99.99），Block 仍保留 10.11 `AppleUSBUHCIPCI`/`AppleUSBUHCI` Disable；旧 656.4.1 对 10.11 缺 9 个符号，风险高。见 docs/30 |
| `oc-config-postinstall-v8-touchpad-audio-20261224.plist` | 52,656 | `c80ec85bd19fec79edd6ffafa3e7904d` | 上一版（12-24 00:05 写 ESP，v8 实测见 docs/29；被 v9 取代）：v7 + VoodooPS2Controller 换 RehabMan 1.8.25 整包（删 VoodooInput）+ Kernel->Add 加 Libm/vecLib/IOAudioFamily（10.11，VoodooHDA 依赖链）。见 docs/27 |
| `oc-config-postinstall-v9-backlight-candidate-20261224.plist` | 52,888 | `e8766ba25e325502c8789ea78d2b28ab` | **历史候选（已被正式 v9 取代）**：v8 + PNLF 切换，不含 ACPIBacklight.kext 条目；配套的 ACPIBacklight 3.0.5 与修正后的 SSDT 见 docs/29 |
| `oc-config-v8-lion-blocksmc-candidate-20261224.plist` | 53,133 | `3a87d191b370ae1034186d681b349282` | **Lion 备用候选（仅仓库）**：v8 基础上 Emulate Min/Max 清空（DummyPowerManagement 回到全版本）+ Kernel->Block `com.apple.driver.ACPI_SMC_PlatformPlugin` 仅 Lion(11.0.0–11.99.99) Disable；若 v7 的 AppleCpuPmCfgLock 仍 panic 再上。见 docs/27 §21 |
| `oc-config-v8-xp-acpi-off-candidate-20261224.plist` | 52,663 | `22cfb1c6a6aa6077f1ce30edb690cb86` | **XP 专用候选（仅仓库）**：v8 基础上 ACPI Add/Patch/Quirks 全关（QEMU/OpenDuet 实证可消 STOP 0xA5）；只在 XP 验证窗口临时替换，勿用于 macOS。见 docs/28 §3 |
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
