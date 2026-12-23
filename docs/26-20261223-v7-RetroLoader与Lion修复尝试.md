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

### 2.4 AHCI x64 存储驱动：已找到并离线安装 AHCINT 1.8

- 目标机 SATA = ICH9M AHCI 8086:2929；Win8.1 绑定 storahci。XP x64 镜像里只有 `atapi.sys`/`intelide.sys`/`pciidex.sys`（IDE 路线），**没有 msahci/iaStor**。XP x64 SP2 ISO 的 AMD64 目录只有 `ATAPI.SY_`、`PCIIDE.SY_`、`PCIIDEX.SY_`，无 AHCI。
- 走不通的候选：Alter UniATA 0.47a 只有 i386；Win8.1 iaStorV 8.6.2.1019 缺 3 个 XP ntoskrnl 导出（IoInitializeWorkItem/IoSizeofWorkItem/IoUninitializeWorkItem）；Vista iaStorV 6.2 的 imports 虽全，但 INF 和二进制里都找不到 2929；Vista/Win7 msahci 的 AtaPort* imports 在 XP pciidex 里没有。
- **已安装：AHCINT 1.8.0.0 amd64**（`Retro-Driver-Consortium/rdc-ahciwin` 的 `bin/2KXP/amd64/ahcint.sys`，65,616 B，SHA256 `2cf51253f2e3d5186c419d232bfcc5302fd9caf4adf0d0bb4a62a63bd9125458`）。这是 RetroLoader README 点名的 AHCINT；README 写明支持 XP x64/Server 2003 x64 的 boot AHCI，INF v1.8 的 amd64 设备表含 `PCI\VEN_8086&DEV_2929&CC_0106`（还有 0104/0180）。
- 已核对：AHCINT 的 imports 在 XP x64 上全部可解析（NTOSKRNL 18 个 0 missing；SCSIPORT.SYS 11 个 0 missing），PE subsystem 5.2、machine x86-64。README 说 x64 版为 test-signed；XP x64 不强制驱动签名（MBRGPTNT README 同结论），但仍需实测。
- 离线安装（16:35 前后，写回 `N:\WINDOWS\system32\config\system`；最终 hive md5 `C1650907E5101055355A82D1AA9305B4`，含 AHCINT 的副本 `C:\Windows\Temp\xp_system_after_v7_ahcint.hive`）：
  - 文件 `N:\WINDOWS\system32\drivers\AHCINT.sys`（65,616 B）
  - `ControlSet001\Services\AHCINT`：Type=1、Start=0、ErrorControl=1、Tag=40、Group=`SCSI Miniport`、ImagePath=`System32\drivers\AHCINT.sys`、DisplayName=`AHCINT SATA AHCI Storage Controller (x64)`
  - `...\Services\AHCINT\Parameters\PnpInterface\5`=1；另按 txtsetup.oem 的 `[Config.scsi.AHCINT]` 抄了 Tag/Type/Start/Group/ErrorControl 这些值。
  - `ControlSet001\Control\CriticalDeviceDatabase\pci#ven_8086&dev_2929&cc_0106`（另加 `cc_0104` 与不带 CC 的）：Service=`AHCINT`、ClassGUID=`{4D36E97B-E325-11CE-BFC1-08002BE10318}`（INF 的 SCSIAdapter GUID）
  - 没有为改 hive 再动 Enum\Root 的 ACL（AHCINT 不需要 PnP root 子键）。
- 其余链路仍不确定：**MBRGPTNT v1.3 x64 的源码/二进制里都没有 `RLDRGPT` 字符串**（已查），而 RetroLoader README 说 RLDR 把磁盘 GUID 放在 `RLDRGPT=` load option、MBRGPTNT v1.3 会据此把 ARC boot device 指到它的卷并给 C:。不过本轮反查 XP x64 的 ntoskrnl.exe：里面确有 **GPT 头校验代码**（3 处 `EFI PART` 字符串 + GPT header 校验逻辑），说明 XP x64 内核可能本身能读 GPT 分区（Server 2003 SP1 代码基）；RLDR 的 x64 ARC_DISK_SIGNATURE 也写了 GPT GUID 字段（IsGpt/GptSignature）。所以可能不需要 MBRGPTNT 的 RLDRGPT 就能解析 boot 卷；**需实机验证**。另外 RLDR 的 UEFI stub 在 OpenDuet 上能否拿到 BlockIo/GOP、退出 BootServices 后正常接力，也完全未实测。所以「XP 能启动」仍待验证，但缺 AHCI 驱动这个已确认的硬伤已经补上。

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
3. 选 **RetroLoader XP**：AHCINT 已装，但整条链未验证。请记录：是否出现 RLDR 菜单/日志、是否蓝屏 0x7B、是否进 XP 安装后首次启动（可能还要 PnP 认新硬件）——把屏拍下来最有用。
4. 选 **XORBOOT Vista** 和 10.11 的 USBMap 是 v6 旧账，仍待验证。
5. 若需再进 Lion 前 Windows 挂过 L:（但本轮已禁用 Hfsplus）：在该 Windows 会话里重新执行 finalize（或允许 Paragon 时按旧流程），然后不再碰 L:。


## 5. fsck 最终状态（本轮最后一步，勿再访问 L:）

- 目标机日志时间 **08:17:45**（`C:\Windows\Temp\lion_finalize_fsck.log` 的 START）最后一次运行 `lion_finalize_fsck.ps1`：
  - journal clean（magic 0x4A4E4C78，start=end=3682304）；
  - BEFORE PRI `0x80002000` / ALT `0x80002100` → LOCK=True、DISMOUNT=True、PRI write=True → **FINAL PRI `0x80002100` / ALT `0x80002100`**，DONE。
- 此前 08:07:46 的一次也成功把 PRI 写回 0x80002100，但之后为了找 AHCI 驱动做了 `Get-PSDrive` 枚举，Paragon 又把 PRI 清回 0x80002000（08:13 raw 读确认）。所以 **08:17:45 这次是最终一次**；此后没有再用 Get-PSDrive/Get-Volume/Explorer 访问 L:（也不再做 raw 读——脚本已打印 FINAL）。
- `Hfsplus`/`HfsplusRec` 的 Start 均已是 4：下次启动 Windows 8.1 时 Paragon 不再加载，L: 不会自动挂载，也不会再清 unmounted 位。恢复方法见 §3。
- 用户下一步：**重启后直接选 Hackintosh (Lion)** 测试 v7（60s 是否消失 / 是否还 panic）；在此之前不要打开 L: 或用任何会挂载它的工具。若先回 8.1 验证其它项，L: 不会自动挂载（Start=4），但也不会再清位。

## 6. 2026-12-23 傍晚 QEMU/OVMF 实测：RLDR 的 NTFS 目录 run 上限与修复

> 这是本轮最有价值的验证：在本地 QEMU + OVMF（不是 OpenDuet）用 GPT 测试盘走通到 Windows XP x64 启动画面。

### 6.1 测试盘

- 本地镜像 `/private/tmp/retro-test/retro-test.img`（GPT、4.37 GB）：
  - p1 ESP 64 MB FAT32（`newfs_msdos -F 32`，`hdiutil` 挂载后写入）
  - p2/p3 各 10 MiB 假分区（Microsoft basic data，凑成 p4 的 GPT 第 4 项）
  - p4 = 4,285,338,624 B 的 XP 卷副本（来自 `xp64.vol.img`，已 ntfscp 进目标最终 `xp_system_after_v7_ahcint.hive` 和 AHCINT/gopfb/mbrgptnt 三个 .sys）
- ESP：`/EFI/BOOT/BOOTX64.EFI`（sha256 cb2995d3…，与目标机同一文件）+ 同目录 `RLDR.INI`（同目标机内容：timeout=10、partition(4)、/noexecute=optin /fastdetect /VIDEO=AUTO）。
- QEMU 10.0.3：`-machine pc -m 1024 -smp 1 -cpu qemu64`，OVMF `edk2-x86_64-code.fd` + 全新 `edk2-i386-vars.fd` 副本作 pflash；IDE 磁盘；QMP screendump 每 10–30 s 抓图。

### 6.2 第一轮：RLDR 找不到 ntoskrnl（不是 hive 修改造成）

- RLDR 打印 `RLDR 1.0 (UEFI x64)`、`UEFI mode...`、`partitions: 4`、读到 `EFI\BOOT\RLDR.INI`，显示 `arc=multi(0)disk(0)rdisk(0)partition(4) root=\WINDOWS ...`，随后：

  ```
  boot.ini: \WINDOWS\SYSTEM32\ntoskrnl.exe not found, probing
  part0 fs=FAT start=0x800
  part3 fs=NTFS start=0x2a800
  (reached end of current stage) halting.
  ```

- 用**原始未改**的 `xp64.vol.img` 做同样测试，报错完全相同 → 不是 ntfscp/hive/驱动导致。
- 本地把 RLDR 的 `src/ntfs.c` 编成 64 位测试 harness（`/private/tmp/ntfs-harness`），调用 `ntfs_mount`/`ntfs_open`：`\WINDOWS`、`\SYSTEM32` 可以找到（目录没 $DATA 所以 open 返回 -1 正常），`hal.dll`/`config\system`/`boot.ini` 都可打开，**只有 `ntoskrnl.exe` 查不到**（`dir_lookup` 对 system32 返回 ~0）。内存/读取逻辑本身正常。
- 解析 $MFT 记录 29（system32 目录）：它的 `$INDEX_ALLOCATION`（270,336 B = 66 簇）runlist 有 **64 个 run**（大量 1 簇离散块，LCN 从 403,234 到 515,938 再到 108,078/145,548）。RLDR 的 `dir_lookup` 里是 `RUN runs[32]; parse_runs(..., 32);` → 只读前 32 个 run（约前一半 index 块），`ntoskrnl.exe` 的索引条目在后半 → 找不到。这解释了 README 表格里 XP x64 只列「FAT32 测试」而不是 NTFS。

### 6.3 修复：把 system32 的索引分配搬到连续簇（本机同样已打）

- 本地脚本 `/private/tmp/retro-test/fix_index.py`：
  - 解析卷头（512 B/扇区、8 扇区/簇=4096 B、MFT LCN 262144、MFT 运行连续 2148 簇、MFT 记录 1024 B）；
  - 把记录 29 的 66 个 INDEX_ALLOCATION 块按 VCN 顺序读出，复制到连续空闲段 **LCN 72182..72247（66 簇）**；
  - 改写记录 29 的 `$INDEX_ALLOCATION` runlist 为单个 run（字节 `31 42 f6 19 01 00`，即 runlist 长度=66 簇、LCN=72182），重算记录 USA fixup；
  - 更新 `$Bitmap`（记录 6 的 $DATA，run 523125 起 32 簇）清旧 64 run 位、置新 66 簇位。
- 之后 harness：`\WINDOWS\SYSTEM32\ntoskrnl.exe => 0 size=4496896` 通过。
- 重新 run QEMU：RLDR 打印了 PAGE 列表（含 AHCINT、mbrgptnt、atapi、Disk、Ntfs 等）与 `ntload: kernel architecture AMD64`、`pe: ntoskrnl.exe ...`，然后 **Windows XP x64 启动画面（1024×768）出现**。在 TCG 下 300 s 仍停在启动画面（可能只是慢，或某个驱动卡住；尚未到登录桌面）。
- **同样的索引补丁已应用到目标机的 p4**（raw 写，先 `\\.\N:` LOCK+DISMOUNT）：
  - 先读了 pre 区域；第一次做时发现 MFT 记录 29 在 pre-read 与 patch 之间被 Windows NTFS 元数据更新改了 USN/时间戳（pre hash 不一致 → 安全中止、未写入）；重新读取后用「当前」记录重新计算补丁。
  - 通过的 pre→post SHA256：
    - MFT 记录 29 @ 卷内 1,073,771,520：`bda1a4db…` → `89e7e0e690ab7bc337ca3455269f976211592c3aab3be215515646c5d35e9716`
    - $Bitmap @ 2,142,720,000：`f3cbc02b…` → `d08679afbcf28ee5becf37d0bf14d566d8ce6a39892c741c544cfa9c9193e0e4`
    - 新索引区 @ 295,657,472：`7c4ad501…` → `97aea440bcae198e42696f66457ab4328fa463ad30b59032dfecf2f1fa5aac44`
  - 绝对物理偏移 = p4 起始 53,226,766,336 + 上述卷内偏移。
- 这说明：**OpenDuet 兼容性和真正的 AHCINT/AHCI 硬件路径仍未验证**（该轮 QEMU 用 `-machine pc` 的 IDE 盘，RLDR 只显示了 AHCINT 驱动列表，未证明它在 AHCI 上工作），但 RLDR 的 UEFI 路径、GPT/RLDR.INI 解析、ntoskrnl 加载在 OVMF 上已被证实；这条补丁是让目标机 NTFS XP 能继续加载的必要前置。

### 6.4 Q35 + AHCI 的 OVMF 复测

- 用 `-machine q35` + `-device ide-hd,bus=ide.0`（ICH9 AHCI，QEMU 的 device id 是 2922 而非目标 2929）启动同一测试盘，换全新 OVMF vars（否则会落 UEFI Shell，因为旧 Boot0001 是 IDE 路径）。结果：**蓝屏 STOP 0x000000A5（ACPI_BIOS_ERROR）**——"The BIOS in this system is not fully ACPI compliant..."。这是在磁盘驱动之前/早期的 ACPI 兼容问题，Q35+OVMF 的 ACPI 表与这份 XP x64 不兼容，**没走到 AHCINT**。所以 AHCINT 在真正 ICH9 AHCI 上的行为仍只能靠目标机/其他环境实测。IDE 机器的 QEMU 测试（§6.3）已经证明 RLDR stub、GPT、RLDR.INI、ntoskrnl 加载和 Windows 启动画面这段链路。

- 换 `-machine pc` + `-device ich9-ahci,id=ahci`（QEMU 的 ICH9 AHCI，PCI 8086:2922）+ `-device ide-hd,drive=hd0,bus=ahci.0` 的复测：另建 `xpvol-ahci.img`（xpvol-test.img 的克隆上 ntfscp 一份只给测试的 hive：CriticalDeviceDatabase 加 `pci#ven_8086&dev_2922&cc_0106`、`pci#ven_8086&dev_2922`、`pci#cc_010601` → Service=AHCINT；md5 8087923E…，目标机不改）。串口日志显示 RLDR 枚举 4 分区、21/21 boot drivers 含 `AHCINT.sys`、`ntload kernel entry 0x0143e0e0` → `jumping to kernel`；屏幕从 t=30s 到 480s 全是 1024×768 的 4e36d9f887 帧（与 IDE 测试的 XP 启动画面同 hash）——没有 STOP A5，也没到桌面。结论：i440FX 上挂 ich9-ahci 不会触发 q35 的 ACPI STOP A5，能走到 XP splash；但和 IDE 一样停在那里，**AHCINT 是否真的接管 2922 仍未证实**（真机才是判据）。
- 平行 15 分钟（900 s）IDE 长测（全新 OVMF vars）：t=90s 到 900s 一直是同一 XP splash 帧。QEMU/TCG 下这份 XP x64 只到 splash 到不了桌面（IDE 也如此），不能以 QEMU 未到桌面判 AHCINT 失败。

### 6.5 2026-12-23 18:05–18:23 — `/BOOTLOG` 证明 XP 内核已跑起来；`/VIDEO=GOP` 到 1280×800 splash

- `/SOS` 加到 RLDR.INI 的选项里：屏幕仍是 XP splash，没有出现驱动名单（不再用）。
- `/BOOTLOG` 有效：用 `retro-bootlog.img`（`retro-test.img` 的克隆，ESP 换成 `esp_bootlog.img`，p4 重新 dd 回 `xpvol-test.img`）启动后，p4 上写出 `\WINDOWS\ntbtlog.txt`（8,752 B，UTF-16LE，85 行，时间戳 10:07:13Z = 18:07 CST）。日志从 ntoskrnl/hal/KDCOM、ACPI/pci 开始，经过 atapi、**AHCINT**、disk、**mbrgptnt**、Ntfs、NDIS 等，最后一行是 `Loaded driver \SystemRoot\system32\DRIVERS\ndisuio.sys`；中间有若干 `Did not load driver`（NDProxy/Sfloppy 等）。说明 XP x64 内核确实在 RLDR 交接后运行起来了：ACPI、PCI、ATAPI、AHCINT、mbrgptnt、NTFS 全部加载，ntbtlog.txt 本身已写到 NTFS 卷（GPT 卷经 mbrgptnt 可读写）。没有蓝屏，屏幕仍停在 splash（尚未证明 ndisuio.sys 就是挂起点，ntbtlog 可能缓冲）。
- `/VIDEO=GOP`（强制 Class 3 路径）：串口 `UEFI: VBE 0x00000200, mode 0x00000141: 1280x800x32, LFB 0x80000000, pitch 5120`、`display: GOP frame buffer + VBE shim (Class 3)`；从 t=120s 起屏幕是 **1280×800** 的 XP x64 启动画面（hash 00fbce5617；此前 AUTO/ROM 路径是 1024×768 的 4e36d9f887）。到 480s 仍停 splash，没到桌面。
- 核对了 XP hive 里 gopfb 注册与 upstream `gopfb.reg` 一致（Type 1、Start 1、ErrorControl 0、Group Video；Device0 InstalledDisplayDrivers=framebuf.dll、1280x800x32@60、Device Description=RLDR GOP Frame Buffer）。GOP+BOOTLOG 的 ntbtlog 里第 66 行有 gopfb.sys（见 §6.6），GOP 路径下 gopfb 确实加载了。
- 目前 QEMU 复现的上限：RLDR 加载 ntoskrnl 与 21 个 boot drivers → XP 内核运行、加载驱动、写 ntbtlog → 停在 splash。ROM 与 GOP 两条显示路径都到 splash 后停住（TCG、QEMU ACPI 或某驱动/显示切换都有可能），只能等真机重启验证。


### 6.6 2026-12-23 18:25–19:22 — 对照实验：RLDR 引导 XP x64/NTFS 停在 ndisuio.sys，与新增驱动/hive 无关

- `/VIDEO=GOP /BOOTLOG`（`retro-gopblog.img`）：ntbtlog 86 行，**第 66 行有 `Loaded driver \SystemRoot\System32\drivers\gopfb.sys`** → GOP 路径下 gopfb 确实被加载；仍停在 ndisuio.sys。
- 禁用 gopfb（Start=4，`retro-nogopfb.img`）：ntbtlog 85 行，同样停在 ndisuio.sys → 不是 gopfb。
- 禁用 AHCINT（Start=4，`retro-ahcintoff.img`）：ntbtlog 83 行（少了 AHCINT 及其 2 行），同样停在 ndisuio.sys → 不是 AHCINT。
- **原始 hive 对照**（`xpvol-pristine.img` = 原 `xp64.vol.img` 的 hive，仅对 system32 做同样的 index 搬运，无 gopfb/AHCINT/mbrgptnt）：ntbtlog 82 行，同样停在 ndisuio.sys → 不是我们的 hive 修改/后加驱动。
- **NTLDR 正常启动基线**（原 `xp64.img` 克隆 + boot.ini `/BOOTLOG`，SeaBIOS，同 QEMU/TCG 参数）：**30 秒到 Windows 登录界面（Administrator 密码框）**，ntbtlog 91 行；`ndisuio.sys` 之后继续加载：`Did not load rdbss.sys`、`Did not load mrxsmb.sys`、`Loaded mrxdav.sys`、`CdaC15BA.sys`、`CdaD10BA.sys`、`HTTP.sys`、`secdrv.sys`、`srv.sys`、`Did not load ipnat.sys`。RLDR 启动的 ntbtlog 恰恰在 ndisuio.sys 之后就没有这些“SCM 启动服务”阶段的记录了。
- QEMU 寄存器采样（启动 100–240 s，QMP `info registers`）：RIP 在 `hal.dll` 的 `retq`/空闲路径与另一段 `cpuid` 例程间变化，**HLT=1（CPU halted）、IF=1，RAX/RCX/RDX 随时间变化**，RSP/返回地址在 ntoskrnl 的 KiIdleLoop 一带 → 不是死循环或蓝屏，是内核初始化后半段“空转等不到事件”的状态。
- 结论：RLDR + XP x64（NTFS + GPT + OVMF）能载入 ntoskrnl、加载 21 个 boot drivers 并写出 ntbtlog，但在进入 Session Manager/服务启动阶段前后停住；**与 gopfb、AHCINT、mbrgptnt 以及我们修改的 hive 无关**。上游 README 里 XP x64 只标了“FAT32 tested”，NTFS 可能正是未覆盖的路径（待查）。真机（OpenDuet）是否同样停住仍需重启验证。

### 6.7 2026-12-23 19:34–19:43 — 纯 GOP（Class 3：`-vga none -device bochs-display`）越过 ndisuio，直到 srv.sys

- 为贴近上游 README 里“XP x64 到桌面”的已测配置，改用 Class 3：`-vga none -device bochs-display`（不再有传统 VGA；其余参数与 6.6 的 GOP 测相同，盘仍是 `retro-gopblog.img`，ESP 带 `/VIDEO=GOP /BOOTLOG`，p4=`xpvol-test.img`）。
- 同一份 `\WINDOWS\ntbtlog.txt` 第二次启动（11:35:18，追加 93 行）显示：从 KDCOM 起含 AHCINT、mbrgptnt、gopfb、SCSIPORT 等；**第 83 行 ndisuio.sys 之后继续** `Did not load rdbss.sys`、`Did not load mrxsmb.sys`、`mrxdav.sys`、`CdaC15BA.sys`、`CdaD10BA.sys`、`HTTP.sys`、`secdrv.sys`、`srv.sys`、`Did not load ipnat.sys`——与 NTLDR 基线 91 行的末尾完全对齐（差集：多了 ahcint/gopfb/mbrgptnt/scsiport，少了 e1G5132e.sys、vgapnp.sys）。
- 但 480 s 截图仍停在 1280×800 XP splash（hash 00fbce5617），未到登录画面。
- 与 6.6 的 `-vga std` + `/VIDEO=GOP` 跑（ntbtlog 86 行，停在 ndisuio）对比，唯一改变是显示设备：去掉传统 VGA 后 PCI 上 bochs-display 占 device 2、e1000 网卡挪到 device 2 位置；该跑里 **e1G5132e.sys 与 vgapnp.sys 都没有加载**。即“VGA 硬件存在与否（以及随之缺的 vgapnp/e1G 驱动）”会影响 RLDR 引导能走到哪。
- 下一步对照：`-vga std -nic none` 去掉网卡（看是否 NIC 驱动是 ndisuio 之后停住的变量）；结果随后补。

### 6.8 2026-12-23 19:49–19:56 — 去掉网卡（`-nic none`）也越过 ndisuio：变量是 e1G5132e（E1000）驱动

- `-vga std -nic none`（其余同 6.7，盘仍 `retro-gopblog.img`，带 `/VIDEO=GOP /BOOTLOG`）：新一段 ntbtlog（11:49:53 起）94 行，**有 vgapnp 和 gopfb，但没有 e1G5132e.sys**；过 ndisuio 之后继续到 mrxdav/CdaC15BA/CdaD10BA/HTTP/secdrv/srv、`Did not load ipnat.sys`。
- 截图：t=90 还是 RLDR 文本控制台，t=120 起变成 640×480 的 Windows XP 启动徽标（1280×800 画布黑底中央，hash 4bac9aac23），到 480 s 不变 → 过了 ndisuio，但还没到登录画面（NTLDR 基线 30 s 到）。
- 6.7（Class 3，无 VGA）和本次（无 NIC）两个能过 ndisuio 的跑法共同点是：**都没有加载 e1G5132e.sys**（Class 3 里 e1000 在 device 2，驱动未载；noNIC 里网卡不存在）。`-vga std` 有网卡时 e1G5132e 加载，停在 ndisuio → 卡点是 QEMU 的 e1000 驱动 `e1G5132e.sys`（服务名 E1000，Start=3，Group=NDIS）。
- 精确验证（进行中）：把 hive 的 `ControlSet001\Services\E1000` Start 改 4（目标机 `reg load` 改副本，`xp_hive_e1000off_out.hive`），网卡仍在，跑 `-vga std`。

### 6.9 2026-12-23 19:58–20:07 — 精确对照：网卡在、仅 E1000 服务 Start=4 也越过 ndisuio（卡点=e1G5132e 驱动）

- 用目标机 `reg load` 改 hive 副本 `ControlSet001\Services\E1000` 的 Start 3→4（回读 Start=4；`xp_hive_e1000off_out.hive` md5 005ebb49…），`ntfscp` 进 `xpvol-e1000off.img`，再 dd 到 `retro-e1000off.img` 的 p4 槽（其余同 `retro-gopblog.img`：/VIDEO=GOP /BOOTLOG，`-vga std` 且网卡仍在）。
- 结果：ntbtlog 94 行（12:00:32 起），**e1G5132e 未加载**，vgapnp/gopfb 有；过 ndisuio 到 mrxdav/…/srv、Did not load ipnat → 确认 ndisuio 前的卡点就是 e1G5132e 驱动本身（不是“网卡存在”）。
- 截图：t=120 起 00fbce5617（1280×800 大 splash）到 480 s 不变，与 noNIC 的 4bac9aac23（640×480 小徽标）不同。即过了 ndisuio 后还有一层分叉：无网卡配置才显示小徽标画面，有网卡（哪怕服务禁用）仍停大 splash。疑与网卡硬件的 PnP 枚举/未知设备有关，待查。
- 目标机真机硬件（WMI）：NIC = Broadcom NetLink 1698 (14E4:1698) + Broadcom 802.11g 4315 (14E4:4315)，GPU = NVIDIA NVS 3100M (10DE:0A6C)，AHCI 2929（8086:2929）。**没有 Intel e1000** → QEMU 的 e1G 卡点真机不会遇到；但真机有 Broadcom 网卡（XP 若无驱动就是“无驱动网卡设备”），仍需用户重启看。

### 6.10 2026-12-23 20:09–20:17 — noNIC + gopfb 禁用：回到 1280×800 大 splash（小徽标画面需 gopfb）

- 盘 `retro-nonnicngf.img` = `retro-gopblog.img` 的 p4 换成 `xpvol-nogopfb.img`（gopfb Start=4），`-vga std -nic none`。
- ntbtlog 93 行（12:10:54）：无 gopfb、无 e1G5132e，有 vgapnp；过 ndisuio 到 srv/ipnat。
- 截图 t=120 起为 00fbce5617 大 splash（1280×800）到 480 s → 与 noNIC（有 gopfb）的 4bac9aac23 小徽标（640×480）不同。**640×480 小徽标是 gopfb 加载后才出现的显示切换**；没有 gopfb 就回到大 splash。
- 目前唯一出现小徽标的配置 = noNIC + gopfb（6.8）。继续 1200 s 长测看它是否只是慢/能否到登录屏。

### 6.11 2026-12-23 20:17–20:38 — noNIC+gopfb 1200 s 长测：仍停 640×480 小徽标

- 同 6.8 配置（`-vga std -nic none` + `retro-gopblog.img`，有 gopfb）跑 1200 s：13 张截图从 t=120 到 1200 s 全部 4bac9aac23（640×480 小徽标）→ 不是“慢”，是又停住。
- 至此 QEMU 能到的最远处就是「过 srv.sys/ipnat 后的小徽标画面」，未到登录屏（NTLDR 基线 30 s 到 1024×768 登录屏）。
- 已排除的变量链：ndisuio 卡点=e1G5132e（E1000 驱动）；过它后，小徽标画面只在 noNIC+gopfb 出现（其它组合停 1280×800 大 splash）。下一层卡点未定位。

### 6.12 2026-12-23 20:48–21:27 — FAT32 卷对照：仍到不了登录屏，反而先停在 ndisuio

- 为复现上游唯一标“XP x64 到桌面”的配置（FAT32），用 macOS hdiutil 挂 NTFS 卷只读 + `newfs_msdos -F 32 -b 4096` 的 4,285,338,624 B FAT32 卷（1044181 簇），`cp -R` 整棵 XP 文件树（2.6 GB，10 分钟）；`retro-fat32.img` = gopblog ESP（/VIDEO=GOP /BOOTLOG）+ 该 FAT32 p4。
- Class 3（`-vga none -device bochs-display`）跑：ntbtlog 84 行，**fastfat.sys 替代 ntfs.sys**、无 e1G5132e，仍停在 ndisuio；屏幕 dd9dc85a85（1280×800 黑屏+光标）到 480 s。
- 1200 s 长测：13 张截图全 dd9dc85a85 → 不是慢，是停住。
- 结论：FAT32 没复现“到桌面”，比 NTFS Class 3（93 行到 srv）更早停。本地 QEMU/OVMF 与上游测试条件仍有差别（安装来源/驱动集/QEMU 版本等）；本轮起不再在 QEMU 深挖，待用户重启真机看。

### 6.13 2026-12-23 21:28–22:20 — OpenDuet 环境在 QEMU 复现：OpenCore 菜单出现，但 RetroLoader 条目 DevicePath 未对上

- 从目标机把 S: ESP 打包（.NET ZipFile→C:\Windows\Temp\s_esp.zip，33.4 MB，解压 375 个文件 / 56 MB）取回本地（`s_esp`）。
- 按 OpenCorePkg `Utilities/LegacyBoot/QemuBuild.command`（macOS 流程）造 200MB OpenDuet 盘：hdiutil create 200m UNIVERSAL HD → diskutil partitionDisk MBR fat32 → /dev/rdisk9 写 boot0 (446 B) + PBR 写 boot1f32（保留 3..89 原字节、496..509 随机）+ 活动位 0x80 → 拷入 S: 全部内容 → `openduet.raw`。
- QEMU SeaBIOS（-machine pc -m 1024 -vga std，无 OVMF）启动：**OpenCore 1.0.8 OpenCanopy 菜单出现**（Screenshot：Windows / Hackintosh (Lion) / XORBOOT Vista / RetroLoader XP / Reset NVRAM）→ OpenDuet 环境复现成功。
- 把本地 config 副本的 Lion/Vista 条目 enabled=false、Timeout=60，菜单变 Windows / ESP / RetroLoader XP / Reset NVRAM；用 QMP send-key（qcode 对象）Right×2 + Enter 选中 RetroLoader XP：菜单渐隐 1.75 s → 退回菜单。OpenCore 日志 `OCB: LoadImage failed - Not Found`（20 行内唯一错误）。
- 试过 3 种 Path 都 NotFound：原真机 GPT 设备路径（HD(1,GPT,187E69F1…,0x28,0x64000)）；短路径 `\EFI\RetroLoader\BOOTX64.EFI`；MBR 全路径 `…/HD(1,MBR,0x00000000,0x3F,0x63F9C)/\EFI\RetroLoader\BOOTX64.EFI`。
- 试把 OpenShell.efi 拷成 \boot 进 UEFI Shell 查 map：屏幕切成 720×400 文本模式但全黑（无输出），没拿到设备路径。下一步：按真机磁盘的 GPT 分区布局/同一 GUID 造盘，或从 OpenCore 源码确认 OpenDuet 下的 device path 文本。

### 6.14 2026-12-23 22:21–22:41 — OpenDuet 复现打通：DevicePath 前缀 Pci(0x1,0x1) + 单盘 GPT → RLDR 进内核，STOP 0xA5

- 6.13 的 LoadImage 失败根因：Path 前缀沿用真机 ICH9 的 `Pci(0x1F,0x2)`；QEMU i440FX PIIX3 的 IDE 在 **`Pci(0x1,0x1)`**。改成 `PciRoot(0x0)/Pci(0x1,0x1)/Ata(Primary,Master,0x0)/HD(1,MBR,…)/\EFI\RetroLoader\BOOTX64.EFI`（od10）→ OpenCore 成功加载 RLDR 控制台；但 RLDR serial：`UEFI mode: 2 disk(s)... partitions: 1 ... part0 fs=FAT start=0x3f ... (reached end of current stage) halting.` → 第二块 GPT 盘的分区没被 OpenDuet 的 BlockIo 枚举到。
- **单盘 GPT 重布局** `gptod.img`（4,516,085,760 B）：在 retro-gopblog GPT 上改 p1 为真机同型 [0x28,0x64000]（200MB，GUID 187E69F1-A32A-4A4A-AFAA-4618522F8CE0，attr 0x4）并写入 S: 的 FAT32 内容（含 boot1f32 PBR）；p2 409640–430119、p3 430120–450599；**p4 移到 450600–8820401** 搬 Xp 卷；主/备 GPT 头 CRC 重算；MBR 写 boot0(446B)、保护项改 total-1。
- 单盘 od12：OpenCore 菜单只剩 3 项 **Windows / RetroLoader XP / Reset NVRAM** → QMP send-key Right×1+Enter → RLDR 显示控制台（serial: `ntload: loaded 21/21 boot drivers`…`entering long mode and jumping to kernel`）。
- 显示走的是 `UEFI: built-in Bochs VGA BIOS ... display: virtual VGA ... (stock vga.sys)`（-vga std 的 option ROM 路径，非 GOP）。
- ~~XP 卷 ntbtlog 最新段 94 行：gopfb True、e1g False，列出到 srv.sys / Did not load ipnat.sys——和之前 noNIC 最优同型（越过 ndisuio 到 srv）。~~ **【6.15 更正】此句是误读：v7 的 RLDR.INI 没 /BOOTLOG，94 行是 xpvol-test 的旧日志（12:19:19.500），不是 od12 的。**
- 随后 640×480 蓝屏 **STOP 0x000000A5 (ACPI_BIOS_ERROR)**： “The BIOS in this system is not fully ACPI compliant…” → QEMU SeaBIOS/OpenDuet 的 ACPI 表问题（类似早前 Q35 OVMF 的 A5 结果），不是 RLDR/我们的 hive。真机 OpenDuet 走真 BIOS 的 ACPI 表，待真机验证。

### 6.15 2026-12-23 22:45–23:10 — 0xA5 根因=OpenCore ACPI 注入；改正 6.14 的 ntbtlog 误读；OpenDuet 下仍停 ndisuio

- 【更正 6.14】od12 的「ntbtlog 94 行」是误读：真机 v7 RLDR.INI 没有 `/BOOTLOG`；那份 94 行是 xpvol-test 上的旧日志（Service Pack 12:19:19.500）。od12 的实际驱动清单没有日志证据。
- 0xA5 参数（微软文档）：P1=0x11「无法进入 ACPI 模式」、P2=0x8「ACPI 加载 DDB(DSDT) 失败」、P3=表指针、P4=creator revision。QMP `pmemsave 0x3f800000+4MB`：RSDT@0x3fa66000（BOCHS，64 B）里除 FACP 与 3 个 SSDT 外，还有 OpenCore `ACPI->Add` 的 3 个 SSDT：RAPID（SSDT-EC-LAPTOP 190B）、HACK（SSDT-PNLF 128B）、OC（SSDT-WIFI-DISABLE 90B）；FACP/SSDT 校验和不等于 0（被 OC 改过）。
- gptod 的 config 副本：`ACPI->Add` 3 条 Enabled=false、`ACPI->Patch` 5 条 Enabled=false、`ACPI->Quirks` 全 false → 重跑 od14：**0xA5 消失**，画面 1280×800→640×480→1024×768（bd3d7a9b）→4e36d9f8（XP x64 splash），480 s 不变。
- 给 gptod 的 RLDR.INI 加 `/BOOTLOG` 后（ACPI off）：
  - od15（默认 e1000、-vga std、VIDEO=AUTO）：新段 85 行停 ndisuio，e1g True，gopfb False。
  - od16（-nic none、VIDEO=AUTO）：84 行停 ndisuio，gopfb False，e1g False。
  - od17（-nic none、/VIDEO=GOP）：85 行停 ndisuio，gopfb True，e1g False；屏幕 2560×1600 RLDR 控制台→黑屏。
- 即 OpenDuet 下躲开 A5、去掉 e1G、上 gopfb 后仍停 ndisuio（85 行）；OVMF 同配置 93 行到 srv → OpenDuet/SeaBIOS 环境还有别的差异。
- **真机影响**：v7 config 的 `ACPI->Add`（SSDT-EC-LAPTOP、SSDT-PNLF、SSDT-WIFI-DISABLE）会让 XP x64 经 OpenCore 启动时 STOP 0xA5。要在真机用 RetroLoader XP 前需处理（例如临时禁这 3 个 ACPI 注入；但 SSDT-WIFI-DISABLE 等原为 Lion 60 秒等待而设，需权衡）。

### 6.16 2026-12-23 23:06–23:25 — 0xA5 的 A/B：单开 Add 或单开 Patch/Quirks 都不复现（需组合）

- A（Add 关；Patch/Quirks 原样开，Patch enabled 2 条）od18（-nic none、/VIDEO=GOP）：无 A5，屏幕序列同 od17（到 a417d21f 黑）。
- B（Add 开；Patch/Quirks 关）od19：无 A5；ntbtlog 新段（15:06:59）85 行到 ndisuio，gopfb True、e1g False（同 od17 全关）；屏幕 2560×1600 停在 RLDR 控制台样式 8105a09a。
- 原样全开（od12）才有 0xA5 → 不是单独 Add，也不是单独 Patch/Quirks，可能是组合（如 `ACPI->Quirks::FadtEnableReset` 等 + SSDT）。需再细分才有定论。
- od19 serial：RSDT @0x3fa67000（Add 生效后）；od17 全关 @0x3fa6a000。都正常 `entering long mode and jumping to kernel`。

