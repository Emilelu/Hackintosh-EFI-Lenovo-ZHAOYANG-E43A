# 24 · 2026-12-23 · 参考仓库结论、XORBOOT 中转与 USBMap（v6）

## 0. 结论摘要

- 用户给出的参考仓库 `bugprogrammer/ASUS-p8z77m-pro-...` 的 XP/Vista 方案依赖 **真实 UEFI + CSM**：XORBOOT 0.25 用于链 `bootmgfw.efi`（Vista/Win7）和 rEFInd（XP，`scanfor manual,hdbios` + `uefi_deep_legacy_scan 1`），并靠 `setup_var` 改 BIOS 的 CSM video 设置；XP 在 MBR 盘上。
- 本机是 **Legacy BIOS → OpenDuet 模拟 UEFI → OpenCore 1.0.8**，没有 CSM；OpenDuet 下无法照搬 rEFInd 的 `hdbios` 扫描；XORBOOT UEFI 0.2.2 的系统类型列表里也没有 XP/NT5（只有 EFI 应用、Windows NT 6+、VHD、WIM、Linux、ISO 等）。**XP 仍然不能靠 XORBOOT UEFI 解决**。
- 已部署 XORBOOT 0.2.2 做 Vista 的「中转」试验（不改 MBR、不改 BCD，只在 ESP 放文件 + OC 加一个菜单项）。
- 已按用户要求制作 **USBMap.kext（10.11 legacy/AppleUSBMergeNub 方案）**，替换 USBInjectAll。v6 配置已写入 ESP。
- 其余硬件的可执行驱动方案见 §5–§6；排错顺序见 §7。

## 1. 参考仓库的可用结论

仓库：`https://github.com/bugprogrammer/ASUS-p8z77m-pro-Install-Hackintosh-OS-X-Mountain-Lion-to-macOS-Tahoe-and-WindowsXP-to-Windows11`

- 关键一句：**「永远不要想着在纯 UEFI 下启动 xp/vista/win7」**；他们打开 CSM，启动设备控制设 `UEFI 与 Legacy`，用 `setup_var.efi -r Setup:0x8CE=0x01/0x02` 在 UEFI/legacy video 间切换，第一、二启动项分别是 OC 与 XORBOOT。
- 其 `EFI/xorboot/xorboot.xor`（0.25，98,944 B）有 4 项：`Windows XP`→`/EFI/refind/refind_x64.efi`；`Windows Vista`/`Windows 7`→各自的 `/EFI/Microsoft/Boot/bootmgfw.efi`；`Swith To Modern`→`/EFI/OC/Tools/OpenShell.efi`。
- 其 `EFI/refind/refind.conf`：`timeout -1`、`scanfor manual,hdbios`、`uefi_deep_legacy_scan 1`、`use_nvram false`、`dont_scan_volumes "2TB"`。这是 **UEFI 固件的 CSM/legacy BIOS 扫描**，OpenDuet 没有 `EFI_LEGACY_BIOS_PROTOCOL`，不能直接复制。
- 该仓库 `EFI/xorboot/xorboot.efi.bak` 是 2019 版 XORBOOT UEFI x64（1,901,056 B）；其 `xorboot.xor` 分区/路径是对方机器的，不能直接用于本机。

## 2. 本机 XORBOOT 试验（v6，已写入 ESP，待用户重启测试）

已取得并运行 **XorBootU 0.2.2（2015-11-17）** GUI（cr173 镜像 `https://cz.197942.com/cr3/xorboot.zip` → `XorBootU.exe`，1,013,248 B，UPX 解包 1,836,032 B）。在目标机 8.1 交互桌面（计划任务，`/RU pppp /IT`）操作 GUI，新建菜单并编辑第 1 项：

- 系统类型：`Windows NT 6+`
- 文件位置：`文件位于指定磁盘的指定分区上`
- 磁盘：HD0 KINGSTON SA400S37240G
- 分区：**GPT8 = VISTA（G:，GUID 01912BC9-9909-4AC6-9D2C-2651229EFCBA）**
- 文件名：`\Windows\System32\Winload.efi`
- 菜单文本：`1. Windows Vista Lite x64`

保存出的 `xorboot.xor`（198,398 B，MD5 `4D90652DEF06F6F5D8B074A815452ECB`）还带有 GUI 自动扫描出的其它默认项（2. Windows 10 … 7. Efi Shell x64 …）。**测试时只选第 1 项，其它项未验证。**

`xorboot.efi` 取自 `XorBootU_unpacked.exe` 内嵌的 x64 EFI 应用（文件偏移 0x3e258；1,529,856 B，MD5 `ACE800250CDDBACDB206E7A0B938A55F`；`XORBOOT UEFI x64 ... Copyright 2009-2015 by Pauly`），与 0.2.2 菜单格式配套。

已放 ESP：

```
S:\EFI\XORBOOT\xorboot.efi   1529856 B  md5 ACE800250CDDBACDB206E7A0B938A55F
S:\EFI\XORBOOT\xorboot.xor    198398 B  md5 4D90652DEF06F6F5D8B074A815452ECB
```

v6 config 的 `Misc->Entries[4]` 新增（`Name` 用 ASCII，ocvalidate 通过）：

- Name: `XORBOOT Vista`
- Path: `PciRoot(0x0)/Pci(0x1F,0x2)/Ata(Primary,Master,0x0)/HD(1,GPT,187E69F1-A32A-4A4A-AFAA-4618522F8CE0,0x28,0x64000)/\EFI\XORBOOT\xorboot.efi`
- Enabled: true, Auxiliary: false, Flavour: Auto, TextMode: false

**测试流程**：重启 → OC 菜单选 `XORBOOT Vista` → XORBOOT 菜单选 `1. Windows Vista Lite x64` → 看能否进入 Vista 或是否仍报 `system registry contains invalid file paths`。失败就重启回 OC 菜单选 Windows 8.1（不要选 XORBOOT 里其它未验证项）。

**限制**：XORBOOT 运行在 OpenDuet 的模拟 UEFI 上，仍是 UEFI；它的 NT6+ 项直接加载 G:\Windows\System32\Winload.efi，和当前 OC 走 bootmgfw/BCD→winload.efi 的路径不同，但无法保证解决 Vista 的 OOBE 报错（该报错来自 Vista 自己的 setup.exe）。若仍失败，下一步应回到「Vista 镜像 OOBE/注册表路径」方向，或放弃 Vista。不要再用 hybrid MBR（见 docs/22）。

## 3. USBMap（10.11）—— v6 已写入

依据 10.11 诊断（`e43a_diag_J.txt` / `e43a_ioreg_J.txt`，2026-12-22）：

- 已有 ACPI Patch：EHC1→EH01、EHC2→EH02（保留）。
- EH01（fd000000，1d,7）：PR11–PR18 共 8 个 EHCI 端口；**PR13 = FingerPrinter Reader（1C7A:0801）**，按内建设备设 `UsbConnector=255`。
- EH02（fa000000，1a,7）：PR21–PR26 共 6 个；**PR23 = 802.11 n WLAN / MediaTek USB WiFi（148F:760B）**，设 `UsbConnector=255`。
- 其它端口：`UsbConnector=0`（USB2）；port-count：EH01=`08000000`、EH02=`06000000`；端口数据 PR11→1 … PR18→8，PR21→1 … PR26→6。
- 不再用 USBInjectAll（0.7.6，通用 MacBookPro6,1 映射，PR11/PR21 等 255 只是猜的）。v6 的 `Kernel->Add[3]` 由 `USBInjectAll.kext` 改为 **`USBMap.kext`**（MinKernel 15.0.0，MaxKernel 15.99.99，x86_64，ExecutablePath 空，PlistPath `Contents/Info.plist`）。
- `USBMap.kext/Contents/Info.plist`：`CFBundleIdentifier=com.corpnewt.USBMap`；两个 personality（`MacBookPro6,1-EH01` / `-EH02`）用 `IOClass=AppleUSBMergeNub`、`IOProviderClass=AppleUSBEHCIPCI`、`IONameMatch=EH01/EH02`、`IOProviderMergeProperties.ports`（legacy USBMap 格式；10.11 的 AppleUSBEHCIPCI 自带注入器正是用 `AppleUSBMergeNub` 类，见从 J: 取回的 `ehcipci.plist`）。

已放 ESP：

```
S:\EFI\OC\Kexts\USBMap.kext\Contents\Info.plist   md5 047CE57A65E386135809361140518A77
S:\EFI\OC\config.plist (v6)                        md5 97FA904C6EA1F736C15BFA08AA09D78E
S:\EFI\OC\config.plist.bak_before_v6_20261223       (原 v4)
```

**仍然 Block 的**：`com.apple.driver.usb.AppleUSBUHCIPCI`、`com.apple.driver.usb.AppleUSBUHCI`（10.11，Min/Max 15）。所以 USBMap 只管 EHCI（USB2.0）端口；接到 UHCI companion 的低速/全速设备（很多 USB 1.1 键鼠）仍不会工作。最新日志里 UHCI 是 `start failed (result 0x5)`（被 Block 导致依赖失败），不是 panic。若以后要试 UHCI：先单独做可回滚的 config，勿与 USBMap 改动混在一起。

## 4. v6 config 变更点（相对 v4）

- `Kernel->Add[3]`：`USBInjectAll.kext` → `USBMap.kext`（其余项不变）。
- `Misc->Entries` 追加 `XORBOOT Vista`（见 §2）。
- 其余 v4 内容不变（ACPI Patch、Kernel Block、boot-args、FadtEnableReset=true、Debug.Target=0x43 等）。
- v4 MD5 `B09C69C1E82C9FB1355CBB8808674381` → v6 MD5 `97FA904C6EA1F736C15BFA08AA09D78E`；ocvalidate 1.0.8：`No issues found`。
- 回滚：`copy /y S:\EFI\OC\config.plist.bak_before_v6_20261223 S:\EFI\OC\config.plist`（或把 v4 快照写回）；`S:\EFI\OC\Kexts\USBMap.kext` 与 `S:\EFI\XORBOOT` 可留可删。

## 5. 其余硬件：10.11 实测状态（据 e43a_diag_J / J_system_v4）

| 部件 | 现状 | 下一步 |
|---|---|---|
| 触摸板 | VoodooPS2Controller 2.3.7 全套已加载；`ApplePS2SynapticsTouchPad` 已匹配，VoodooInput 1.1.6 已 attach；日志：`AppleMultitouchDevice::_cacheDeviceProperties Error: reportID 0x00 is 126 bytes long, 4 bytes remaining`、`Unrecognized reportID 0x02`；用户仍说不能用 | 优先换 VoodooInput 旧版（1.0.x/1.1.0）或整套 VoodooPS2Controller 2.2.x 测试（10.11 与 VoodooInput 1.1.6 的 HID report 描述符兼容性）；一次只换一个 kext，保留 v4 备份 |
| 声卡 | v4 的 Kernel Add 里 AppleHDADisabler 2.9.2? 已开，但 kextstat 中 **没有** VoodooHDA / AppleHDADisabler / AppleHDA；`J_system_v4.log` 只有旧 AppleHDAController sound assertion | 先查 OC 启动日志里 VoodooHDA 的注入结果/`kextstat | grep -i voodoo`；确认 HDEF（pci 8086:293e）与 codec；可试 AppleALC（10.11 支持，需 layout-id，移除 AppleHDADisabler）或换 VoodooHDA 2.9.2 可用版本；先小步回滚 |
| 有线 | BCM5722D 1.0.3 已加载（BCM5784 NetLink），en0 静态 192.168.1.2/24，链路 1000baseT；但 `netstat -rn` 只有 192.168.1 link#4 UC，**无 default 路由** | 系统偏好设置→网络→以太网→高级→TCP/IP 填路由器 192.168.1.1 与 DNS；或 `sudo route add default 192.168.1.1`；再查 `/Library/Preferences/SystemConfiguration/preferences.plist` 的 Router 是否落盘；10.10 需重取 diag 再判断 |
| 电池 | AppleSmartBatteryManager 1.90.1 已加载，AppleSmartBattery 存在 | 读 `ioreg -l | grep -E 'Battery|CycleCount|MaxCapacity'` 看数值是否正常；异常再查 ECEnabler/ACPI 电池设备 |
| 背光 | AppleBacklight + AppleBacklightExpert 已加载，但无 AppleBacklightDisplay 认领（IOGraphicsFamily 的 display 连接 flags 缺 kIOConnectionBuiltIn）；PNLF 设备存在 | 10.11/10.10 可再评估 IOGraphicsFamily 补丁或 SSDT-PNLF；**不要用 v5 的 Lion-only 补丁**（已回滚）；先确认用户是否只需亮度键 |
| 无线 | BCM4315（内置）10.10/10.11 无驱动；USB MT7601U（148F:760B）已在 EH02 PR23 枚举但无驱动 | 可选 USB WiFi 驱动（RT2870USBWirelessDriver / MT7601 版本，需 10.11 兼容）；或换黑苹果免驱 mini-PCIe 网卡；与 USBMap 的 PR23=255 不冲突 |
| 重启 | v4 已设 FadtEnableReset=true；v4 后没有明确「重启成功」记录 | 下次 10.11 测试时点「重新启动」确认；若仍黑屏，先用 OC 菜单 ResetNvramEntry 或电源键，另案处理 |
| 10.10 | 无 Desktop/e43a_diag.txt（LaunchAgent 没生成），K: system.log 最后到 12-22 01:17；USB/网卡状态缺证据 | 下次进 10.10 登录后确认 `~/e43a_diag.sh` 是否存在并运行；重新取 e43a_diag.txt |

## 6. 排错顺序（每次只改一项，失败回 v4）

1. 8.1 下确认当前 config md5 = `97FA904C…`、USBMap.kext 与 XORBOOT 文件都在（§2/§3 清单）。
2. 重启 → OC 菜单 → 先测 `XORBOOT Vista`（选 1. Windows Vista Lite x64）；失败即回 8.1，不动 BCD/MBR。
3. 进 10.11：`kextstat | grep -i USBMap` 应看到 `com.corpnewt.USBMap`（codeless 可能只在 ioreg 有）；`ioreg -p IOUSB -l` 看 EH01/EH02 的 ports 与 PR13/PR23 的 UsbConnector=255；插 U 盘测 EHCI 口（USB2.0）。
4. 10.11 触摸板：换 VoodooInput/VoodooPS2 版本测试，保留 v4 可回滚。
5. 10.11 有线：补 Router/DNS → `netstat -rn` 看 default。
6. 10.11 声卡：按 §5 查注入失败原因后再改 kext。
7. 10.11 重启/背光/电池：读状态后再决定是否做 IOGraphics 补丁。
8. 进 10.10 取 diag（先确认 LaunchAgent 已运行），再复测有线/USB。
9. 任何一步改 config 都先备份，改后本地 `ocvalidate` 通过再写 ESP；绝不改 MBR。

## 7. 文件清单

```
ESP S:\
├─ EFI\XORBOOT\xorboot.efi         (1529856 B, md5 ACE800250CDDBACDB206E7A0B938A55F)
├─ EFI\XORBOOT\xorboot.xor         (198398 B, md5 4D90652DEF06F6F5D8B074A815452ECB)
├─ EFI\OC\Kexts\USBMap.kext\Contents\Info.plist   (md5 047CE57A65E386135809361140518A77)
├─ EFI\OC\config.plist              (v6, md5 97FA904C6EA1F736C15BFA08AA09D78E)
└─ EFI\OC\config.plist.bak_before_v6_20261223     (原 v4, md5 B09C69C1E82C9FB1355CBB8808674381)
本地仓库:
├─ configs/oc-config-postinstall-v6-xorboot-usbmap-20261223.plist
├─ configs/oc-config-postinstall-v4-hardware-20261221.plist
└─ docs/23-20261223-XORBOOT中转与USBMap及驱动方案.md
```

## 8. 其它

- 目标机上为操作 XorBootU 创建的临时计划任务（Xorb*）已删除，临时 .ps1 已清理；XorBootU 残留进程（PID 256/2416，session 1）在 kill 时报 access denied，可能需重启/注销后自然消失，不影响启动。
- XorBootU 0.2.2 的 xorboot.xor 不是 0.25 格式；`ref_xorboot.efi`（0.25）与它不配套，不要混用。

## 复盘（12-24）：选 Vista 却进 8.1 的根因与修复

- 12-24 13:42 CST（目标机 05:42）用户重启，最终进入 Windows Embedded 8.1 Industry Enterprise，`BOOT 20261224054212`；ESP 的 v8 config 未被改动（md5 `C80EC85BD19FEC79EDD6FFAFA3E7904D`）。本次新 `S:\opencore-2026-12-24-054158.txt`（262,144 B）为全零（md5 `ec87a838931d4d5d2e94a04644788a55`），无法从日志看菜单选择。
- **根因**：`S:\EFI\XORBOOT\xorboot.xor`（198,398 B，md5 `4D90652DEF06F6F5D8B074A815452ECB`）的条目从 0x80 开始、每项 0x190：
  - 第 1 项（标签在 0x3282：`1. Windows Vista Lite x64`）：disk GUID（0x84）= `0675ec37-f8db-11f1-827b-60eb6939713b`（KINGSTON 整盘）；**分区 GUID（0x94..0xa3）= `0675ec39-f8db-11f1-827b-60eb6939713b` = C:（Windows 8.1）**，路径 `\Windows\System32\Winload.efi`。
  - Vista 分区 G: 的 GUID 是 `01912bc9-9909-4ac6-9d2c-2651229efcba`（GPT 分区 8，10 GB，label VISTA）；它只出现在第 5 项（基线 0x6c0，0x6d4 起的 16 字节），标签在 0x17482：`5. Windows Vista`。
  - → 在 OpenCore 选 `XORBOOT Vista`、再在 XORBOOT 选「1. Windows Vista Lite x64」时，XORBOOT 实际按 C: 的分区 GUID 去找 8.1 的 Winload.efi，所以进的是 8.1；与 OpenCore/OpenDuet 本身无关。
  - 旁证：GUI 自动扫描出的第 2 项标签 `2. Windows 10` 指向 W:（Win11 分区），第 3 项 `3. Windows 10` 才指向 E:（Win10）；自动扫描条目的标签/分区并不可靠。
  - 另：ESP 的 `S:\EFI\Microsoft\Boot\BCD` 默认项仍为 Windows 8.1（`{4aaaab7b-f999-11f1-9d03-942154e96beb}`，displayorder 中 8.1 第一、Vista Lite x64 `{4bd656a4-...}` 第二）；按约束未改 BCD。
- **修复（已写 ESP 并回读核对）**：
  - 备份 `S:\EFI\XORBOOT\xorboot.xor` → `S:\EFI\XORBOOT\xorboot.xor.bak_before_guidfix_20261224`（198,398 B，md5 `4D90652DEF06F6F5D8B074A815452ECB`）。
  - 仅把第 1 项分区 GUID 16 字节（0x94..0xa3）由 C: GUID 改为 G: GUID：`c9 2b 91 01 09 99 c6 4a 9d 2c 26 51 22 9e fc ba`。其余字节不动（diff=16 字节，范围 0x94–0xa3）。
  - 新 md5 `21FF8694565126663ADE9D8C988C7F38`，大小 198,398 B；ESP 回读一致。未改 `config.plist`、BCD、MBR。
- **下一步**：重启 → OpenCore → `XORBOOT Vista` → 选 `1. Windows Vista Lite x64`（现在指向 G:）。若仍进 8.1，则需查 XORBOOT 的 `Preparing BCD file...` / `boot.sdi` 逻辑（当前 `S:\EFI\Microsoft\Boot` 顶层无 `boot.sdi`）以及是否受 ESP BCD 默认 8.1 影响；不要再使用其它未修正的自动扫描项。
- **Lion 卷锁**：重启后 72h holder（pid 3584）已随 Windows 关闭（HOLDER-ALIVE 0），最后心跳目标机 2026-12-24 05:41:36 `HB 31530s PRI 0x80002100 ALT 0x80002100`。当前 8.1 会话里未见 Paragon HFS 进程/服务；仍需下次进 Lion 看 `/var/log/fsck_hfs.log` 验证。
