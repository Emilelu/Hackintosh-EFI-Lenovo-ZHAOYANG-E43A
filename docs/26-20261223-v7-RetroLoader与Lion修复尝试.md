# 26 · 2026-12-23 · v7：RetroLoader XP x64 部署 + Lion 60s 慢启动修正尝试

> 状态：**文件/注册表已落地，未重启验证**。当前 live config 已从 v6 (md5 97FA904C…) 换为 **v7 (md5 5A1B99B5…，51,580 B)**。
> 回滚：`S:\EFI\OC\config.plist.bak_before_v7_20261223`（= v6），或更早 `bak_before_v6…`（v4）。MBR/BCD 未动。

## 1. v7 config 变更（相对 v6）

1. `Misc->Entries` 新增第 6 条（Enabled=true）：
   - Name `RetroLoader XP`；Path
     `PciRoot(0x0)/Pci(0x1F,0x2)/Ata(Primary,Master,0x0)/HD(1,GPT,187E69F1-A32A-4A4A-AFAA-4618522F8CE0,0x28,0x64000)/\EFI\RetroLoader\BOOTX64.EFI`
   - 其他 5 条（Lion boot.efi、XORBOOT Vista、两个 disabled 安装项等）保持 v6。
2. Lion 的 60s 慢启动/panic 新假设：
   - `Kernel->Emulate->MinKernel=14.0.0`、`MaxKernel=15.99.99`（同 v5：Lion 不再套 DummyPowerManagement；10.10/10.11 维持 v4/v6 的 dummy 行为）
   - `Kernel->Quirks->AppleCpuPmCfgLock=true`（**v5 没开**；OC 会遍历 AppleIntelCPUPowerManagement 里 `mov ecx,0xE2` 后的 `wrmsr` 并 NOP。本地 Lion 的 `AICPUPM64.bin` 里扫到 21 个 `B9 E2 00 00 00`，其中 16 个后 40 字节内有 `0F 30`，pattern 存在 → 值得一试）
   - **没有**把 v5 的 `Kernel->Patch`（IOGraphicsFamily）带回来：v5 是两个变量同改，这次先只验证电源管理这一组（Emulate 范围 + AppleCpuPmCfgLock）；v7 的 `Kernel->Patch` 里没有任何 Enabled=true 的条目。
3. `ocvalidate` 1.0.8：No issues found；config 本地快照 `configs/oc-config-postinstall-v7-retroloader-lionfaster-20261223.plist`（51,580 B，md5 `5a1b99b51a8331e6c5f67539fce37757`）。ESP 回读 md5 一致。备份 `S:\EFI\OC\config.plist.bak_before_v7_20261223` 回读 = v6 `97FA904C6EA1F736C15BFA08AA09D78E`；`bak_before_v6_20261223` = v4 `B09C69C1E82C9FB1355CBB8808674381`。

## 2. RetroLoader XP x64 已落地部分

### 2.1 磁盘（p4）转换——只动 p4 内数据，**不动 MBR/BCD/GPT**

- 原：`xp64.img`（整盘 MBR 镜像，NTFS 分区从第 63 扇区 = 32,256 B 开始）被 raw 写在 p4 起始处。p4 开头是 MS-MBR boot 扇区，RLDR 在 GPT 里看不到 NTFS 卷头。
- 已做：把 `C:\Windows\Temp\xp64.img` 的 [32256, +4,285,338,624 B) 复制到 `\\.\PhysicalDrive0` 的 p4 起始 offset **53,226,766,336**（`xp64b_shift_vol.ps1`：先对 `\\.\N:` LOCK+DISMOUNT，再 raw 写；回读首 512B 以 `EB 52 90 4E 54 46 53` = NTFS VBR 开头；脚本日志 `xp64b_shift_vol.log`）。
- 结果：p4 现在直接是 NTFS 卷；`mountvol N: \\?\Volume{213089b6-…}\` 后 `N:\boot.ini`、`N:\WINDOWS\system32\ntoskrnl.exe` 都在。原镜像 `C:\Windows\Temp\xp64.img` 仍在（回滚用）。
- `boot.ini` 还是旧的 `partition(1)`，但 RLDR 读的是它自己旁边的 `RLDR.INI`，不用 boot.ini。

### 2.2 ESP 文件（S:）

- `S:\EFI\RetroLoader\BOOTX64.EFI`：RetroLoader `bin/BOOTX64.EFI`，123,904 B，SHA256 `cb2995d3d90e80fbd71c25e8d442169700e6bd12c86ccb3d31c2d038e3db54ff`。UEFI stub 自带 RLDR payload（不用 `RLDR` 文件）。
- `S:\EFI\RetroLoader\RLDR.INI`（CRLF，241 B）：

```
[boot loader]
timeout=10
default=multi(0)disk(0)rdisk(0)partition(4)\WINDOWS

[operating systems]
multi(0)disk(0)rdisk(0)partition(4)\WINDOWS="Windows XP Professional x64 Edition (RetroLoader)" /noexecute=optin /fastdetect /VIDEO=AUTO
```

  - `partition(4)` = GPT 第 4 项（p4，`N:`）。RLDR 在纯 GPT 时自动把磁盘 GUID 以 ` RLDRGPT=<32hex>` 加到 load options（`src/ntload2.c:arc_gpt_option`，ntload64 同样调用；不需要照搬 BIOS 示例的 `/RLDRGPT=N`）。
  - `/VIDEO=AUTO`：先找显卡 legacy VGA option ROM，再 GOP VBE shim，再 VGA 寄存器（README uefi 说明）。本机是 OpenDuet（Legacy BIOS 上模拟 UEFI），GOP/ROM/ACPI/BlockIo 是否都满足 RetroLoader 的假设 **需实测**。

### 2.3 XP 离线驱动/注册表（在 N: 的 SYSTEM hive 上，备份 `C:\Windows\Temp\xp_system_before_mbrgptnt_gopfb_v7.hive`）

已复制到 `N:\WINDOWS\system32\drivers`：
- `mbrgptnt.sys` x64 v1.3，133,632 B，SHA256 `d5ed6c72…a2d9c0`（MBRGPTNT v1.3 repo `x64/mbrgptnt.sys` 同文件）
- `gopfb.sys` amd64，2,560 B，SHA256 `779262c6…87894810`（RetroLoader `gopfb/gopfb.sys`）

已写 `ControlSet001`（XP 的 Current=1）：
- `Services\mbrgptnt`：Type=1，Start=0，ErrorControl=1，ImagePath=`System32\Drivers\mbrgptnt.sys`（无 Group；按 mbrginst 做法）
- `Enum\Root\MBRGPTNT\0000`：Service=mbrgptnt，ClassGUID=`{4D36E97D-E325-11CE-BFC1-08002BE10318}`，Class=System，DeviceDesc=`MBRGPTNT GPT Volume Bus`，HardwareID=`root\mbrgptnt`，ConfigFlags=0；`Enum\Root\MBRGPTNT\NextInstance=1`
  - XP 的 `Enum\Root` ACL 只给了 SYSTEM FullControl/Everyone ReadKey → 普通管理员 reg add 被拒。用 .NET `OpenSubKey(..., ChangePermissions|ReadPermissions)` 对此**离线副本的 Enum\Root** 添加 Administrators FullControl（继承），再创建的 node 才成功；这改了 XP hive 里 Enum\Root 的 security descriptor（已随 hive 写回；若在意可回滚备份）。
- `Services\gopfb`：Type=1，Start=1，ErrorControl=0，Group=Video，ImagePath=`System32\drivers\gopfb.sys`
  - `Services\gopfb\Device0`：InstalledDisplayDrivers=`framebuf.dll`（REG_MULTI_SZ），DefaultSettings 1280×800×32@60，Flags/XPanning/YPanning=0，Device Description=`RLDR GOP Frame Buffer`
  - 依据 `retro/gopfb.reg`；分辨率按本机 1280×800。若 RLDR 实际 GOP 模式不同，AUTO 走 option ROM 时这个驱动可能根本不用。

验证：用 Python Registry 读回 `C:\Windows\Temp\xp_system_after_v7.hive`（从 N: 复制出的最终 hive）确认以上键值都在。hive md5 最终 `0553C2DEF14343B414B235C4F48ADFDC`（写回 N: 之后）。

### 2.4 还差的关键一环：AHCI x64 存储驱动（未解决）

- 目标机 SATA = ICH9M AHCI，8086:2929；Win8.1 绑定 storahci。XP x64 镜像里只有 `atapi.sys`/`intelide.sys`/`pciidex.sys`（IDE 路线），**没有 msahci/iaStor**。XP x64 SP2 ISO 的 AMD64 目录只有 `ATAPI.SY_`、`PCIIDE.SY_`、`PCIIDEX.SY_`，无 AHCI。
- 试过/查过（都还不可用）：
  - Alter UniATA 0.47a（`BusMaster_v47a.rar`）：里面的 `uniata.sys` 是 **PE32 i386**，包内无 x64，不能给 XP x64。
  - Win8.1 DriverStore 的 `iaStorV.sys` 8.6.2.1019 x64（412,000 B）：imports 与 XP x64 ntoskrnl 对比缺 **3 个** `IoInitializeWorkItem`、`IoSizeofWorkItem`、`IoUninitializeWorkItem`（Vista+ API）；不能加载。
  - Vista 的 `iaStorV.sys` 6.2.0.1019 x64（290,872 B）：113 个 ntoskrnl imports 在 XP x64 全都有（0 missing），**但它的 INF 只列 ICH7/ICH8 等，无 2929（0 处）**；是否在二进制内部支持 2929 未知（2007 年驱动，`strings` 也无 ICH9）。→ 未集成。
  - Vista/Win7 的 `msahci.sys`（6.0/6.1 x64）：imports 来自 `PCIIDEX.SYS` 的 20–21 个 `AtaPort*`（Vista 的 ATA port 驱动栈），而 XP x64 的 `pciidex.sys` 只导出 4 个 `PciIdeX*` 函数 → 不能加载。
- 结论：**现在还缺 XP x64 能用的 ICH9 AHCI 驱动**（最有希望的是 XP 时代的 Intel Matrix Storage Manager 8.x/7.5 x64 `iaStor.sys`；本轮主机的 GitHub/外网断断续续，没拿到安装包）。在拿到并离线集成（`Services\iaStor` Start=0 Group=SCSI Miniport + `CriticalDeviceDatabase` 2929 条目）之前，选 RetroLoader XP **预计会 0x7B INACCESSIBLE_BOOT_DEVICE**；不要把它当作「XP 已能启动」。
- 另外：MBRGPTNT v1.3 x64 的源码和二进制里都**没有 `RLDRGPT` 字符串**（已 strings/源码双向查过），而 RetroLoader README 说「RLDR passes RLDRGPT= … MBRGPTNT v1.3 points the kernel's ARC boot device」。两者怎么对接未验证——可能靠 \SystemRoot/ARC 名称解析的其它路径，也可能是上游不同实现。这是第二个不确定点，需实机（或 QEMU+OVMF）验证。

## 3. Lion 遗留项（v7，待用户实测）

- **60s 慢启动 / panic**：v7 只改 Lion 的电源管理这一组：`Emulate MinKernel=14.0.0 / MaxKernel=15.99.99`（Lion 不再被 DummyPowerManagement 替换 AICPUPM::start）+ `Kernel->Quirks->AppleCpuPmCfgLock=true`。依据：v4 的 Lion 每次 boot 的 kernel.log 都有 `ACPI_SMC_PlatformPlugin::start - waitForService(AppleIntelCPUPowerManagement) timed out`（约 60s）→ 怀疑 DummyPowerManagement 把 AICPUPM::start 补成 `mov eax,1; ret` 后不发布资源；v5 放开真 AICPUPM 后仍 60s + panic，而 v5 **没开** AppleCpuPmCfgLock（BIOS CFG 锁下 AICPUPM 写 MSR 0xE2 会崩）。本轮在本地 Lion 的 `AICPUPM64.bin` 里按 OC 1.0.8 的算法模拟：21 个 `mov ecx,0xE2`，其中 10 个在 32 字节窗口内遇到 `wrmsr` → OC 的 patch 应该能命中至少 1 个并返回成功。**能否启动/是否仍 panic 需用户重启实测**。
  - 若 Lion 仍 panic：保留 panic 屏文字/照片，先回滚 v6（见下），下一候选是 `Kernel->Block com.apple.driver.ACPI_SMC_PlatformPlugin`（保留 DummyPowerManagement=true），或去掉 v7 的 Emulate 范围只留 AppleCpuPmCfgLock 等逐变量试验。
- **fsck 1 分钟**：根因是 HFS+ 卷头 unmounted bit 被 Paragon 每次挂载清掉。本轮已做：
  - 把 `HKLM\SYSTEM\CurrentControlSet\Services\Hfsplus` 与 `HfsplusRec` 的 **Start 从 3/2 改为 4（禁用）**（目标机日志时间 08:04 左右；两服务当前会话里仍是 Running——驱动已加载停不掉，设置要下次启动 8.1 才生效）；这样下次 Windows 不再挂 L:、不再清位。
  - 目标机日志时间 08:07:46 重新运行 `C:\Windows\Temp\lion_finalize_fsck.ps1`：journal clean；BEFORE PRI 0x80002000 / ALT 0x80002100 → **FINAL PRI 0x80002100 / ALT 0x80002100**（LOCK+DISMOUNT 后只改 attributes 位）。
  - 注意：之后一次 `Get-PSDrive` 枚举（我们的驱动查找脚本）又让 Paragon 把 PRI 清回 0x80002000（08:13 raw 读确认）。所以**最后一步又以 FINAL 结果再跑一次 finalize**（见本条末尾时间戳），之后不能再访问 L:、不能用 Get-PSDrive/Get-Volume/Explorer 点 L:。用户重启进 Lion 之前请勿打开 L:。
  - 要恢复 Windows 读 HFS+：`Set-ItemProperty HKLM:\SYSTEM\CurrentControlSet\Services\Hfsplus -Name Start -Value 3`、HfsplusRec=2（或 `sc config`），重启后再用 L:；但下次进 Lion 前又要重跑 finalize。
  - **最终 finalize 结果**：见文档末尾「fsck 最终状态」。
- **背光**：v7 不含 IOGraphics patch（见 docs/25 §2.2）；Lion 的 60s/panic 解决前不叠加背光变量。10.11 的 `AppleBacklightDisplay` 依旧未认领（需单独实测扩 MaxKernel 或用 ACPIBacklight）。
- **重启黑屏**：v4 起 `ACPI->Quirks->FadtEnableReset=true` 保留（方向正确但未实测）。**睡眠**未测，建议等上面稳定后再做。
- **v7 回滚**：`Copy-Item S:\EFI\OC\config.plist.bak_before_v7_20261223 S:\EFI\OC\config.plist -Force`（回 v6）；v7 的 XP 文件/驱动/RLDR.INI/新菜单项不会影响 8.1/10.11/Lion 的正常启动（只多一个菜单项；Emulate 门槛只在 Lion 变化，且 v7 不带 Kernel->Patch）。

## 4. 用户下一次重启的验证顺序建议

1. 打开 OC 菜单：先选 **Windows（8.1）** 确认一切正常；检查 `S:\EFI\OC\config.plist` md5=5A1B99B5…。
2. 选 **Hackintosh (Lion)**：v7 的 60s/panic 是否改善（先看时间与屏）。若 panic，请拍照并记录；回滚 v6 即可（8.1 仍可进）。
3. 选 **RetroLoader XP**：预期会因缺 AHCI x64 驱动失败（0x7B/蓝屏），请记录错误码；若出现 RLDR 菜单/日志，则可回传屏照，帮助定位 OpenDuet 兼容性。
4. 选 **XORBOOT Vista** 和 10.11 的 USBMap 是 v6 旧账，仍待验证。
5. 若需再进 Lion 前 Windows 挂过 L:（但本轮已禁用 Hfsplus）：在该 Windows 会话里重新执行 finalize（或允许 Paragon 时按旧流程），然后不再碰 L:。


## 5. fsck 最终状态（本轮最后一步，勿再访问 L:）

- 目标机日志时间 **08:17:45**（`C:\Windows\Temp\lion_finalize_fsck.log` 的 START）最后一次运行 `lion_finalize_fsck.ps1`：
  - journal clean（magic 0x4A4E4C78，start=end=3682304）；
  - BEFORE PRI `0x80002000` / ALT `0x80002100` → LOCK=True、DISMOUNT=True、PRI write=True → **FINAL PRI `0x80002100` / ALT `0x80002100`**，DONE。
- 此前 08:07:46 的一次也成功把 PRI 写回 0x80002100，但之后为了找 AHCI 驱动做了 `Get-PSDrive` 枚举，Paragon 又把 PRI 清回 0x80002000（08:13 raw 读确认）。所以 **08:17:45 这次是最终一次**；此后没有再用 Get-PSDrive/Get-Volume/Explorer 访问 L:（也不再做 raw 读——脚本已打印 FINAL）。
- `Hfsplus`/`HfsplusRec` 的 Start 均已是 4：下次启动 Windows 8.1 时 Paragon 不再加载，L: 不会自动挂载，也不会再清 unmounted 位。恢复方法见 §3。
- 用户下一步：**重启后直接选 Hackintosh (Lion)** 测试 v7（60s 是否消失 / 是否还 panic）；在此之前不要打开 L: 或用任何会挂载它的工具。若先回 8.1 验证其它项，L: 不会自动挂载（Start=4），但也不会再清位。
