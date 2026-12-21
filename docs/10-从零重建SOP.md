# 10 · 从零重建 SOP（方案版）

> **状态说明（2026-12-21 19:35）**：本文是历史记录，部分状态已过时；当前状态以 [README](../README.md) 与 [docs/16](./16-20261221-全硬件驱动v3.md) 为准。

> 这份是“如果今天从空白盘重来一遍，按这个顺序做”的方案。部分步骤来自本机已验证的片段；未验证的会标 `[待验证]`。它不替代 docs/00–09 里的细节与证据。

## 0. 物料清单

- Lenovo ZHAOYANG E43A（T4500/2GB/GT218/2.5" SATA SSD），BIOS 为 Legacy。
- 一个 8GB+ U 盘（做 Win8.1 安装盘 / WinPE）。
- 另一台 Windows 控制机（装 7-Zip、OpenCore 1.0.8 RELEASE、Git、可选 Paragon HFS+ 8/8.1 Free）。
- 镜像：
  - Windows 8.1（优先，做维护系统）+ 其它 Windows ISO；
  - `InstallMacOSX.dmg`（Apple 官方 El Capitan 10.11.6 6.2GB；见 docs/09 直链）；
  - Lion 10.7.3 的安装源（本机历史已装好；从零重做需另备）。
- `OpenCore-1.0.8-RELEASE.zip`、`ocvalidate.exe`。

## 1. 分区规划（GPT，12 分区）

按物理顺序建（这样 ESP 在前、维护系统靠前）：

| # | 名称 | 约大小 | 文件系统 |
|---:|---|---:|---|
| 1 | ESP | 200MB | FAT32 |
| 2 | 8.1 | 23GB | NTFS |
| 3 | Hackintosh Lion | 20GB | HFS+ |
| 4 | WinXP | 4GB | NTFS（若做 XP） |
| 5 | WIN11 | 20GB | NTFS |
| 6 | WIN10 | 18GB | NTFS |
| 7 | WIN7 | 13GB | NTFS |
| 8 | VISTA | 10GB | NTFS |
| 9 | WIN8 | 20GB | NTFS |
| 10 | DATA | 88GB | NTFS |
| 11 | ElCapitan | 32GB | HFS+ |
| 12 | LONGHORN | 余量 | NTFS |

要点：
- 用 WinPE/DiskGenius 建 GPT 分区表（**不要 MBR**；OpenDuet 要读 GPT + ESP）。
- ESP 必须在最前（本机 ESP 起始 LBA 40 的历史值）。
- 先只装 Win8.1，让 Windows 自己把 ESP 的 `EFI/Microsoft` 写好；然后再装 OpenCore。

## 2. 先装 Windows 8.1（维护系统）

1. 8.1 安装到 p2；用 U 盘/PE 正常安装。
2. 安装网卡驱动：
   - Broadcom NetLink `14E4:1698` → `k57nd60a` 15.6.0.2；
   - USB WiFi `148F:760B` → netr28ux 5.1.38.0；
   - 读卡器（Ricoh 1180:0843 / 1180:0592）。
3. 开 RDP、关防火墙、开 WMI（远程维护用；密码不要入库）。
4. 装 Paragon HFS+ 8/8.1 Free：MSI 的 `WithSerialNumber` 改 No + `INSTALLDIR=C:\ParagonHFS\`（见 docs/06 §2.3）。
5. 备份：8.1 的 BCD、ESP 的 `EFI/Microsoft`、注册表等。

## 3. 装 OpenDuet + OpenCore（“模拟 EFI”）

1. 挂 ESP：`mountvol S: /S`。
2. 把 OpenCore 的 `EFI` 目录拷到 ESP：`S:\EFI\BOOT\BOOTx64.EFI` + `S:\EFI\OC\...`（ACPI/Drivers/Kexts/Resources/Tools/config.plist）。
3. 放入 OpenDuet 的 legacy 引导件：
   - 磁盘 MBR 第一扇区写 `boot0`；
   - ESP 分区引导扇区写 `boot1f32`；
   - ESP 根放 `\boot` 文件（`bootX64-blockio` 的拷贝，**是文件不是目录**）与 `\boot-x64-nonblockio`。
4. config 基础：
   - `Misc->Boot`：ShowPicker true、PickerMode External、PickerVariant `Acidanthera\Syrah`、PickerAttributes 17、Timeout 20；
   - `UEFI->Drivers`：OpenRuntime、OpenCanopy、Ps2KeyboardDxe、HfsPlusLegacy、OpenPartitionDxe、OpenNtfsDxe、OpenLegacyBoot、ResetNvramEntry、Ps2MouseDxe、UsbMouseDxe；`OpenUsbKbDxe` 视键盘路线开/关；
   - `Kernel->Add`：FakeSMC、VoodooPS2Controller；10.11 的 AppleHDADisabler/AppleACPIBatteryManager/VoodooHDA（安装阶段先关）；
   - `ACPI->Add`：SSDT-EC-LAPTOP、SSDT-PNLF（SSDT-WIFI-DISABLE 试过没证实有效；SSDT-UHCI-DISABLE / SSDT-LCD1234 关）；
   - `NVRAM->Add`：`boot-args`、`csr-active-config=0x67`；
   - SMBIOS：MacBookPro6,1 + 自己生成三码。
5. 先不设自定义 macOS 条目，用 OpenCore 的自动扫描/Windows 条目把 8.1 启动确认；再逐条加 macOS Entry。
6. 每次改完 config：备份 + `ocvalidate` + md5；保留 `config.plist.bak_*`。

## 4. 其它 Windows 的顺序

1. 在 8.1 里用 PE 或镜像把 Win11/10/7/Vista/8 各自装到 p5–p9（顺序随意，注意不要覆盖 ESP 的 OpenCore 目录；若 Windows 安装程序改写 `EFI/BOOT/BOOTX64.EFI`，把 OpenCore 放回去）。
2. 每次装完用 PE 的 `bcdboot <卷>:\Windows /s S: /f UEFI` 把引导项加回 BCD，确认默认项是 8.1（`bcdedit /default`）。
3. 老 Windows（Vista/Longhorn）：
   - Longhorn 5231 需从 ntkrnlmp.exe 复制出 ntoskrnl.exe、从 Vista 补 ci.dll；
   - Vista 不要批量重置 OOBE + unattend（踩过的坑）。
4. XP：OpenDuet 没 CSM，Quibble 需要 CSM，混合 MBR 也失败。从零不建议再做 XP；若一定要，评估 Clover legacy / grub4dos（见 docs/08）。

## 5. macOS Lion 10.7.3（p3）

1. 准备 Lion 安装源；装到 p3，HFS+ 日志式。
2. 加 OpenCore 条目 `Hackintosh (Lion)` → `p3/System/Library/CoreServices/boot.efi`。
3. 首次启动若卡 RT2870：加 `Kernel->Block`（`com.Ralink.driver.RT2870USBWirelessDriver`，Disable，MinKernel 11.0.0–11.99.99）。
4. WiFi（BCM4315）：用 IO80211Family 310.6（历史做法；注意备份原版）。
5. 背光：SSDT-PNLF + AppleBacklight；若仍无 AppleBacklightDisplay，**用 OC `Kernel->Patch`** 重试，不要改文件。
6. 慢启动：查 `InterfaceNamer` 60 秒；SSDT-WIFI-DISABLE/kextcache 都试过未解。

## 6. macOS El Capitan 10.11.6（p11）

1. 从 `InstallMacOSX.dmg` 提取 `InstallESD.dmg`（6.2GB，MD5 e79eea21…）→ 放 p11 的 `ecmod/InstallESD.dmg`。
2. 生成 `.IABootFiles` + `OS X Install Data`（在 macOS 上用 InstallAssistant/startosinstall；本机是历史产物）。把 `.IABootFiles/com.apple.Boot.plist` 改成：
   ```
   container-dmg=file:///ecmod/InstallESD.dmg root-dmg=file:///BaseSystem.dmg
   ```
3. OpenCore config：
   - `Kernel->Block`（Disable，15.0.0–15.99.99）：AppleUSBUHCIPCI、AppleUSBUHCI、Apple16X50ACPI、Apple16X50Serial、Apple16X50UARTSync、IOBluetoothHostControllerUARTTransport；
   - `Kernel->Add`：仅 FakeSMC + VoodooPS2Controller；AppleHDADisabler/AppleACPIBatteryManager/VoodooHDA 关；
   - 自定义条目 `Install OS X El Capitan` Path 用 **Ata** + HD(11)；
   - boot-args：`-v nv_disable=1 keepsyms=1 npci=0x2000`（先试）。
4. 键盘选条目 → 等安装器 GUI。
   - 当前卡点：灰底+指针+彩虹圈（docs/05 §3.6）。解决前不要继续后面的“安装到 p11”。
5. 若出 GUI：磁盘工具抹 p11 → 安装 → 首次启动验证 → 再补声卡/电池/背光等 post-install。

## 7. 验收清单（全部通过才算“收尾”）

- [ ] OpenCore Picker 显示所有条目（Win/8.1/Lion/ElCap/…），键盘可选。
- [ ] 8.1 进系统：有线（Auto 100M Full 或可接受方案）、WiFi、RDP。
- [ ] Lion 进系统：SSH、en1、无 MT 刷屏；慢启动/背光按需。
- [ ] El Capitan 进安装器 → 安装完成 → 从 p11 进桌面。
- [ ] 各 Windows 都能从 OpenCore 进入（至少 8.1/Win10/Win11/Win7/Win8）。
- [ ] XP/Longhorn/Vista 明确“能/不能”的最终结论。
- [ ] 仓库只含文本、无大文件；config 快照可回滚。

## 8. 回滚策略

- ESP 里的 config 永远保留至少一份 `config.plist.bak_*`；实在不行用旧快照覆盖。
- macOS 系统盘不要手动改 kext 文件；如必须，先 `.orig` 备份并记录 md5。
- 每完成一个阶段：记录“改了什么、证据在哪、结果怎样”到 docs 的对应章节。
