# 02 · 从 Legacy BIOS 到 OpenDuet + OpenCore

> **状态说明（2026-12-21 19:35）**：本文是历史记录，部分状态已过时；当前状态以 [README](../README.md) 与 [docs/16](./16-20261221-全硬件驱动v3.md) 为准。

## 1. 为什么需要“模拟 EFI”

E43A 是纯 Legacy BIOS 机器：没有原生 UEFI，BIOS 只认 MBR 引导扇区。而现代 macOS 的 `boot.efi`、OpenCore、Windows 的一些启动路径都需要 UEFI 环境。

解决办法是 OpenCore 官方提供的 **OpenDuet**：它在 BIOS 之上铺一层最小 UEFI 运行时，让 OpenCore 以为自己在 UEFI 固件上运行。整个启动链：

```
BIOS
  └─ MBR 的 boot0（OpenDuet 的 legacy 引导代码，写在磁盘第一扇区）
       └─ ESP 的 PBR：boot1f32（FAT32 引导扇区）
            └─ ESP 根目录的 \boot（bootX64-blockio，文件）
                 └─ OpenDuet → UEFI 环境
                      └─ \EFI\BOOT\BOOTx64.EFI    （OpenCore 1.0.8）
                           └─ OpenCore Picker（OpenCanopy / Syrah 主题）
                                ├─ Hackintosh (Lion)        → p3 的 boot.efi
                                ├─ Install OS X El Capitan  → p11 的 .IABootFiles\boot.efi
                                ├─ Yosemite Env             → p3 的 .IABootFiles\boot.efi（实验）
                                ├─ Quibble (XP)             → \EFI\Quibble\quibble.efi
                                ├─ Windows Boot Manager      → \EFI\Microsoft\Boot\...
                                └─ ...（其余由 OpenCore 自动扫描的 Windows 条目）
```

关键 EFI 分区文件（当时的状态）：

| 路径 | 说明 |
|:---|:---|
| `\boot` | **必须是文件**，不能是目录；`bootX64-blockio` 的拷贝 |
| `\boot-x64-nonblockio` | 备用（non-blockio 版） |
| `\EFI\BOOT\BOOTX64.EFI` | OpenCore 主程序 |
| `\EFI\OC\config.plist` | 当前生效的 OC 配置 |
| `\EFI\OC\Drivers\` | OpenRuntime、OpenCanopy、HfsPlusLegacy、OpenPartitionDxe、OpenNtfsDxe、OpenLegacyBoot、ResetNvramEntry、Ps2KeyboardDxe、Ps2MouseDxe、UsbMouseDxe、OpenUsbKbDxe（禁用）等 |
| `\EFI\OC\Kexts\` | FakeSMC、VoodooPS2Controller、AppleHDADisabler、AppleACPIBatteryManager、VoodooHDA |
| `\EFI\OC\ACPI\` | SSDT-EC-LAPTOP、SSDT-PNLF、SSDT-UHCI-DISABLE、SSDT-WIFI-DISABLE、SSDT-LCD1234 |
| `\EFI\OC\Tools\` | `OpenShell.efi`、memtest86、ResetSystem.efi、`Quibble\quibble.efi` |
| `\EFI\Microsoft\Boot\` | Windows Boot Manager 与 BCD；由 `bcdboot` 重建 |
| `\EFI\Quibble\` | quibble.efi + freeldr.ini（XP 用；最终没走通） |

> 说明：OpenDuet 的文件命名/打包版本在不同 OpenCore 版本里有差异；本机实际落盘的是上表这些文件。写文档时只记录**已验证存在的路径**，不推断不存在的文件。

## 2. MBR boot0 与 ESP PBR

- 用 rawdisk 方式把 **boot0** 写进磁盘 MBR（这段代码负责在 MBR 分区表里找活动分区并跳到它的 VBR），把 **boot1f32** 写进 ESP 的分区引导扇区（负责 FAT32 引导并加载 `\boot` 文件）。
- ESP 是 GPT 的 EFI System Partition；Windows 8.1 下没有盘符，需 `mountvol S: /S` 才看到。
- 注意：
  - `mountvol` 的挂载在 WMI 的 PowerShell 进程结束后会消失；每个脚本里第一件事都该是 `cmd /c "mountvol S: /S"` 再 `Test-Path S:\\EFI\\OC\\config.plist`。
  - 修改 config 前先备份：实测过完整链路 `cp config.plist config.plist.bak_xxx` → 写入新文件 → `Get-FileHash -Algorithm MD5` 比对。
  - `ocvalidate.exe <config>` 在 Windows 主控机上跑，写之前先过校验。

## 3. OpenCore Picker：看得见，点不了

- `Misc->Boot`：`ShowPicker=true`，`PickerMode=External`，`PickerVariant=Acidanthera\Syrah`，`PickerAttributes=17（0x11）= volume icon + pointer control`。
- **鼠标在 OpenCore 界面没有反应**：`PickerAttributes` 已包含 `0x10 OC_ATTR_USE_POINTER_CONTROL`，`Ps2MouseDxe.efi`/`UsbMouseDxe.efi` 也 enabled；但 OpenDuet 环境下鼠标指针没有工作（可能驱动与 USB/PS2 实现有关）。结论：**用键盘**（方向键 + 回车）操作 Picker；不要依赖鼠标。
- `Timeout` 最初 5 秒；因为老是没看见菜单就默认进 8.1，改成 **20 秒**。记住：如果 20 秒不选，它会走默认条目（当时是 8.1 优先）。
- 一次误判：以为 `PickerAttributes=17` 没开鼠标；查 Configuration.pdf 后确认 0x10 就是 pointer control。所以**不是配置 bit 没开**，是环境里指针没动。不要在这上面浪费时间反复改 config。

## 4. 自定义条目（Misc->Entries）

| 名称 | Enabled | Path（摘要） | 说明 |
|:---|:---:|:---|:---|
| `CustomOS` | false | NVMe 示例路径 | OpenCore 默认示例，未用 |
| `Quibble (XP)` | true | `\EFI\Quibble\quibble.efi` | 试图引导 XP；Quibble 需要 CSM，OpenDuet 没有 → 失败 |
| `Install OS X El Capitan` | true | `PciRoot(0x0)/Pci(0x1F,0x2)/Ata(Primary,Master,0x0)/HD(11,GPT,df6e047b-ad75-474d-a314-38a17602c2b8,0x15b24000,0x3bc0000)/\.IABootFiles\boot.efi` | El Capitan 安装阶段 1 |
| `Hackintosh (Lion)` | true | `.../Ata(Primary,Master,0x0)/HD(3,GPT,0675EC3B-F8DB-11F1-827B-60EB6939713B,0x3B24800,0x2800000)/\System\Library\CoreServices\boot.efi` | 正式 Lion 启动 |
| `Yosemite Env` | true | 同 HD(3)，`\.IABootFiles\boot.efi` | 实验用 Yosemite BaseSystem（后来放弃） |

### 4.1 `OCB: LoadImage failed - Not Found`

- 现象：选 `Install OS X El Capitan` 后停在 `OCB: LoadImage failed - Not Found`。
- 原因：条目 Path 的磁盘端口写成了 `Sata(0x0,0xFFFF,0x0)`，而 OpenCore 日志里这块盘实际枚举为：

```
OCB: Adding fs 7F1B3098 (E:0|L:0|P:Success) - PciRoot(0x0)/Pci(0x1F,0x2)/Ata(Primary,Master,0x0)/HD(11,GPT,DF6E047B-AD75-474D-A314-38A17602C2B8,0x15B24000,0x3BC0000)
```

- 修复：把该条目 Path 的 `Sata(0x0,0xFFFF,0x0)` 换成 `Ata(Primary,Master,0x0)`，其他字节（GUID、起止扇区）保持；改完 `ocvalidate` 过。**判设备路径永远以 OC 日志的 `OCB: Adding fs ...` 行为准**，不要靠 `diskutil`/`diskpart` 的感觉。

### 4.2 Windows 条目

OpenCore 会通过 `EFI/Microsoft/Boot` 自动发现 Windows Boot Manager；BCD 里注册了 8.1（默认）、Win8、Win7、Win10、Win11、Vista、Longhorn 5231 等。`bootmgr` 的具体问题见 docs/06。

## 5. OpenCore 版本与小工具

- **OpenCore 1.0.8 RELEASE**（`OpenCore-release.efi` / `OpenCore-debug.efi` 两个版本都曾在手）。
- `ocvalidate`（OpenCore 包里的 Utilities/ocvalidate）用于配置校验；每次改 config 必跑：
  ```powershell
  .\.tmp-oc\ocv\Utilities\ocvalidate\ocvalidate.exe .\config.plist
  ```
- 版本升级/OC 更新不在本次收尾范围；若未来升级，先备份 1.0.8 的 config 与整套 EFI。

## 6. 启动时能看到什么

- OpenCore Picker（图形/文本）；选系统后进入对应的 `boot.efi`。
- macOS 默认给 `-v` 的 verbose 输出；Lion 成功启动的日志见 09。
- **`Kernel->Block` 的 Disable 生效时**，verbose 里会看到目标 kext 的 start 失败（例如 `AppleUSBUHCI start failed (result 0x5)`）并继续，而不是 panic——见 docs/05 的日志摘录。
