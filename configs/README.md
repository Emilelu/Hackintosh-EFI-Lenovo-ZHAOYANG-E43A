# configs · OpenCore 配置快照

这三份都是 **OpenCore 1.0.8 config.plist 的文本快照**（XML plist，43–46 KB），用来记录当时到底跑了哪套参数。它们**不是完整 EFI**：引用的 Drivers、Kexts、ACPI 文件不在仓库内（遵守“不要有大文件”的约定）。

> 三份文件中的 SMBIOS 字段是占位符：`MacBookPro6,1`、Serial `W00000000001`、MLB `M0000000000000001`、SystemUUID 全 0、ROM `11 22 33 44 55 66`。不要拿它用于 iCloud/iMessage 等；自己生成三码时不要提交回仓库。

| 文件 | 大小 | MD5 | 当时用途 |
|:---|---:|:---|:---|
| `oc-config-lion-working.plist` | 43,826 | `4339e1245aab24b6003af4ccacbd5356` | **Lion 实测能启动**（对应 `oc_esp_next2.plist`） |
| `oc-config-elcapitan-last-written.plist` | 45,621 | `f4656190e60f44aa9aa54068c821a168` | **最后写入 ESP** 的 El Capitan 尝试版（对应 `oc_esp_next5.plist`，nv_disable=1 + 串口 Block） |
| `oc-config-elcapitan-no-nvdisable.plist` | 45,608 | `b5ee68d5b690fe1fc8bf08a0ffc451ba` | 去掉 nv_disable 的 El Capitan 版（对应 `oc_esp_next6.plist`，出现灰底+指针+彩虹圈） |

## 差异速查

| 项目 | Lion-working (next2) | ElCap-last-written (next5) | ElCap-no-nvdisable (next6) |
|:---|:---|:---|:---|
| boot-args | `-v keepsyms=1 npci=0x2000` | `-v nv_disable=1 keepsyms=1 npci=0x2000` | `-v keepsyms=1 npci=0x2000` |
| Timeout | 5 | 20 | 20 |
| Kernel->Block：UHCI / UHCI-PCI | ✅ Disable（15.0–15.99） | ✅ | ✅ |
| Kernel->Block：RT2870 | ✅ Disable（11.0–11.99） | ✅ | ✅ |
| Kernel->Block：Apple16X50* + IOBluetooth UART | ❌ 未加 | ✅（15.x） | ✅（15.x） |
| Kernel->Add：AppleHDADisabler / AppleACPIBatteryManager / VoodooHDA | ✅ Enabled（10.11 only） | ❌ Disabled | ❌ Disabled |
| 结果 | Lion 00:04:18 启动成功（SSH 00:05:32） | 最后写入但未完成验证（暂停时） | 走到 WindowServer：灰底+指针+彩虹圈 |

三份 config 的 ACPI、Drivers、Tools、Misc->Entries、SMBIOS、csr-active-config 等其余部分基本相同，详见 [docs/03-OpenCore配置详解.md](../docs/03-OpenCore配置详解.md)。

## 还原提示

在 OpenCore `config.plist` 上使用前请先：

1. 放进你自己的 EFI 目录（Drivers/Kexts/ACPI 要齐）。
2. 用 `ocvalidate.exe config.plist` 检查（本仓库三份当时都过）。
3. 自己生成 SMBIOS 三码替换占位值。
4. 把自己的磁盘/分区路径替换 `Misc->Entries` 里的 GUID、起止扇区（**以你机器 OpenCore 日志的 `OCB: Adding fs ...` 为准**）。
