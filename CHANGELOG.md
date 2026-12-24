# CHANGELOG

## 2026-12-19 — 初始归档（战略性搁置）

- 项目暂停；把 E43A 的方案、路线与踩坑记录整理入库。
- 新增 docs/00–09：
  - 总览与路线、硬件与分区、Legacy BIOS → OpenDuet → OpenCore、OpenCore 配置详解
  - Lion 10.7（Block 解决 RT2870、背光分析、慢启动/fsck）
  - El Capitan 10.11（UHCI panic / imageboot / 串口 / `Strategy: Disable` 全记录）
  - Windows 多系统与 8.1 维护（含网卡双工、Paragon HFS+ 安装、DSE/驱动注入）
  - 踩坑速查表、后续路线图、日志与参考资料
- 新增三份 config 文本快照：Lion working、El Capitan last-written（next5）、El Capitan no-nvdisable（next6）。
- 仓库不包含任何二进制/镜像（遵守“不要有大文件”）。

## 2026-12-20 — 远端复核与修复（不重启）

- 新增 `docs/11-20261220-远端复核与修复.md`，以 192.168.2.8 实机 WMI/SMB 检查为准，覆盖旧摘要里与现状冲突的描述。
- Vista：修复 D:\ -> H:\ 盘符残留（SOFTWARE/SYSTEM/Administrator NTUSER）；Win11：清 OOBE 残留/自动登录/RunOnce DrvInject；Win8：禁用 ACPIVPC 驱动；Longhorn BCD 补 nointegritychecks 等键。
- 结论更新：Quibble x64 不能启动 32 位 XP（非配置问题）；Lion fsck 根因是 HFS+ 卷头 0x100 位缺失（未写入成功）；10.10/10.11 灰底问题未解。

## 2026-12-21 00:30–01:00 — 续查：回退无效假设，替换不兼容 FakeSMC，补 Vista OOBE / Longhorn loader

- Win8：旧 0x7A dump 模块表无 AcpiVpc；回退 12-20 的 ACPIVPC 禁用与驱动改名，重新找根因（需要新的 dump）。
- Vista：把仍为 GENERALIZE_RESEAL_TO_OOBE 的 ImageState 改 COMPLETE，移走 Panther\Unattend.xml，Userinit 去重成一份 H: 路径。
- Longhorn：BCD path 指向 `System32\Boot\winload.efi`（签名 6.0.6002.18005），不再用 System32 里未签名的 5384.4。
- macOS：审计 EFI Kexts；FakeSMC 3.5.6（最低 10.13）替换为 3.5.3 release 242（最低 10.7）；VoodooPS2 2.3.7 / VoodooInput 1.1.6 可按 release note 支持 10.10+。
- XP：用户同意改用 64 位 XP，待安装。

## 2026-12-21 01:20–01:40 — Win8 蓝屏回滚 8.1 全量驱动注入

- 证实在 12-18 10:35/10:37 对 H: 运行了 `DISM /add-driver /driver:C:\Windows\System32\DriverStore\FileRepository /recurse`，Win8 的 OEM 驱动 INF 从 1 个变成 651 个（650 个 10:36–10:40 新建）；同一操作 10:45 也注入了 F:（Win7，488 个新包）。
- 用 DISM /Remove-Driver 删除 Win8 oem1–oem651 共 650 个包，只保留原有 oem0.inf；把 31 个被 PnP 覆盖成 6.3.9600 的 System32\drivers\*.sys 从 DriverStore 中 6.2.8400.0 原件恢复，6.3 残留归零。备份/日志在 C:\Windows\Temp\pre_fix_20261221\h_drivers_63_backup 与 h_*rollback*.log。
- F: 的同类注入未动。Win8 仍待一次重启验证。

## 2026-12-21 17:40 — 直连网络与残留 NAT 清理

- R7000 ↔ E43A 网线直连（1 Gbps）后两边 ping 不通：清掉旧 WinNAT `OldPC`/`R3-WAN`、Ethernet 旧 IP `192.168.137.1`、旧持久路由 `192.168.1.0/24 → 192.168.137.2`、关 Forwarding；补 `192.168.1.0/24` on-link 路由（含 persistent）；加入站 ICMPv4 allow 规则。双向 ping 通（`192.168.1.1 ↔ 192.168.1.2`）。新增 `docs/12-20261221-直连网络与残留NAT清理.md`。

## 2026-12-21 18:20 — E43A 共享上网 + Clash TUN 兼容

- 新增 `docs/13-20261221-IPv4共享与Clash-TUN兼容.md`：`E43A-Direct` WinNAT（192.168.1.0/24）+ Ethernet Forwarding Enabled；**Wi-Fi IPv4 Forwarding 必须 Disabled**（否则 Windows tcpip.sys 忽略 IP_UNICAST_IF 导致 mihomo 出站回环 TUN、全机断网，clash-verge-rev#8117 / mihomo#3581）；Ethernet metric 恢复 500。验证 E43A 经 TUN 上网（清华 100MB 2.5s=40MB/s）、直连 97.3MB/s、Cloudflare 限制约 10MB/s 的来源。

## 2026-12-21 18:50 — 安装后 OC 配置（10.11.6 / 10.10.5 已装到 p11/p13）

- 新增 `configs/oc-config-postinstall-20261221.plist`（md5 201716ab…，ocvalidate 通过）并写入 ESP。
- 去 `nv_disable=1` 恢复 NVIDIA；关 UHCI 两条 Block 恢复 USB；停用旧 Install/Yosemite Env 条目，新增 `El Capitan 10.11`（p11）与 `Yosemite 10.10`（p13）的 `/System/Library/CoreServices/boot.efi` 条目。
- 待验证：10.11 UHCI panic 是否回来（若回来需 Kernel->Patch），触摸板 VoodooPS2 是否加载。

## 2026-12-21 19:05 — 安装后 v2 配置修正 + Quibble 清理

- 10.11 取消 UHCI Block 后再次 `AppleUSBUHCIPCI` panic → 恢复两条 Block；去 `nv_disable` 保留。
- OpenCore 默认识别 10.11/10.10 分区，删除自加的两个重复条目；停用旧 Install/Yosemite Env；保留 Lion 条目。
- 删除 Quibble/XP：config 的 Entries/Tools + ESP `EFI/Quibble`、`OC/Tools/Quibble`、`freeldr.ini`、`font.ttf`。
- 新 config `configs/oc-config-postinstall-v2-20261221.plist`（md5 f080c03a…）；发现 10.11 `AppleUSBEHCIPCI` 对 MacBookPro6,1 只放行 PRT1（端口限制），USB 修复需另做。

## 2026-12-21 19:32 — 全硬件驱动 v3（10.10.5 / 10.11.6）

- 新 config `configs/oc-config-postinstall-v3-hardware-20261221.plist`（md5 a8207a7d…，ocvalidate 0）写入 ESP，备份 config.plist.bak_before_v3_hardware_20261221。
- USB 10.11：ACPI Patch EHC1→EH01/EHC2→EH02 + USBInjectAll 0.7.6（MinKernel 15）；UHCI Block 保持（否则 AppleUSBUHCIPCI panic）；VoodooPS2 4 PlugIns（VoodooInput/Keyboard/Mouse/Trackpad，MinKernel 14）。
- 全硬件：AppleHDADisabler+VoodooHDA 启、MinKernel→14；Lilu 1.7.2 + ECEnabler 1.0.6 + ACPIBatteryManager 1.90.1（停用旧 1.0）；BCM5722D 2.3.7（BCM5784M 14e4:1698）。新 kext 5 个已放 ESP\OC\Kexts。

## 2026-12-21 20:16 — Vista 换 Windows Vista Ultimate SP2 x64 Lite

- G: 格式化并 DISM 应用 `Windows Vista Lite x64.iso`（1.58GB，md5 26760286…，Index 1）→ exit 0；BCD Vista 条目 path 改回 `\Windows\system32\winload.efi`、description 改 `Microsoft Windows Vista Lite x64`。
- 原 DriverStore 备份 `I:\VistaLite\old_driverstore` → 复制 `G:\VistaDrivers`（DISM 6.3 不支持 Vista 离线 Add-Driver，exit 50）。
- 先试的 x86 Lite 只有 winload.exe 不能配 UEFI 链（放弃）。详见 docs/17。

## 2026-12-21 22:00 — v3 实测反馈与 v4

- 用户实测 v3：10.11/10.10 触摸板都不工作；10.11 USB 仍不可用；重启黑屏不复位；有线无线都不通；背光不能调；Vista Lite 首次启动报 invalid file paths。
- v4（`configs/oc-config-postinstall-v4-hardware-20261221.plist`, md5 b09c69c1…）：FadtEnableReset=true；Misc.Debug.Target=0x43 写文件日志；boot-args 加 kext-dev-mode=1。
- 10.11 BCM5722D 已加载且 link 1000M，但 Ethernet 是 DHCP 得 169.254 → 改静态 192.168.1.2/24，网关 .1；10.10 无 BCM 加载日志，先加 kext-dev-mode=1 并预建同一 Ethernet 服务。
- Vista Lite 的 SOFTWARE/SYSTEM/DEFAULT 仍残留 D:\ 路径（3097+36 / 731 / 2）→ 全量换 H:\，移走 .LOG1/.LOG2；ImageState=UNDEPLOYABLE、OOBE 未跑完，待重启。
- 新增 macOS 诊断 LaunchAgent（~/e43a_diag.sh → Desktop/e43a_diag.txt + e43a_ioreg.gz）收集 kextstat/ioreg/USB/网络状态。
- 未改背光/无线（BCM4315、USB 148f:760b 均无驱动）；触摸板/USB 根因待诊断文件。

## 2026-12-21 23:05 — Lion 遗留问题专项（v5）

- lion-fix 完成：fsck 卷头主/备已写 0x80002100（须勿再访问 L:，否则 Paragon 重挂会清位）；60s 慢启动根因=DummyPowerManagement 全局生效，v5 用 Emulate MinKernel=14.0.0/MaxKernel=15.99.99 做 Lion-only 修复；新增 Lion-only IOGraphicsFamily Kernel->Patch（Find 11B→90 90）候选。
- v5 config 已写 ESP（md5 a5664c0af4b4a28d72b2bfc73d7d493f，备份 config.plist.bak_before_v5_lion_20261221）。详见 docs/19。

## 2026-12-21 23:12 — Vista Lite 路径修复复核（vista2）

- 复核 v9 快照：SOFTWARE/SYSTEM/DEFAULT/4 个用户 hive 全部无 D:/d:\ 残留；SystemRoot=PathName=H:\Windows、Userinit 单值、MountedDevices H:=p8；BCD Vista 条目完好。未改 OC config(v5)/BCD；未重启，OOBE 待验。详见 docs/20。

## 2026-12-21 23:15–2026-12-22 00:45 — p4 换 XP x64 与 BCD 引导（xp64b）

- XP x64 SP2 VL ISO 648MB 下载校验 SHA1 cd9479…；QEMU TCG 完整安装到 4GB 镜像（首启到桌面），raw 写入 p4 并回读 SHA256 一致。旧 N: 仅备份 boot.ini 和目录清单。
- 上游确认 XP x64 仍不能由 Quibble/无 CSM 的 OpenDuet 直接启动。改走 OpenCore OpenLegacyBoot：混合 MBR（XP slot0 + 原 EE），ESP 放 OpenCoreXP64BootApp.efi（OpenCore.efi 的 PE subsystem 10→16 + 绕过 previous-image 检查的副本），BCD 新增 {52e6da52-…} 指向它（device S:, osdevice N:），displayorder 加末位。未改 v5 config。
- Longhorn 条目 {4bfedee1-…} 已从 BCD 删除，枚举确认 0；原 BCD raw 备份 C:\Windows\Temp\xp64_work\BCD.before_xp64_entry_20261221.rawbak。
- 未重启：BCD→第二 OpenCore→legacy→PBR/NTLDR→XP 整链未实测；回滚见 docs/21。报告 docs/21。

## 2026-12-22 01:00–01:15 — 首次统一重启失败并回滚到 v4

- 首次选第一项 Windows → bootmgfw X64 Exception (#GP)；Lion 在 v5 下仍卡60秒后 panic；选 Windows (legacy) 卡住、强制重启后 boot0af error。
- 根因指向 hybrid MBR（bootmgfw 早崩）+ OpenCore 选 legacy 把 XP 分区置 active；v5 Lion 改动有害。用户恢复原 MBR 后进回 8.1。
- lead 回滚：config 从 v5 备份恢复为 v4 (B09C69C1…)，bcdedit 删除 XP 条目 {52e6da52…}；MBR 已与 mbr_before 一致；XP64 镜像留在 p4 无引导。见 docs/22。

## 2026-12-22 20:20 — 现状复核与下一步（docs/23）

- 修回 host Ethernet 192.168.1.1/24（此前只有 192.168.137.1）→ ping/WMI 192.168.1.2 恢复。
- 复核 E43A：live config= v4 B09C69C1…；BCD 6 项（无 XP/Longhorn）；MBR=原始；p4 XP x64 在但无入口；J diag 在、K diag 缺。
- 记录下一步优先级与 RetroLoader（ages2001/RetroLoader）纯 UEFI XP x64 方案评估（bugprogrammer 的 xorboot/CSM 路线在 OpenDuet 不适用）。


## 2026-12-23 14:30 — 参考仓库结论 + XORBOOT Vista 中转 + USBMap（v6）

- 参考 `bugprogrammer/ASUS-p8z77m-pro-...`：XP/Vista 的 xorboot/rEFInd 路线依赖真实 UEFI+CSM 与 MBR，本机 OpenDuet 无 CSM，不能照搬（docs/24 §1）。
- 新增 `configs/oc-config-postinstall-v6-xorboot-usbmap-20261223.plist`（md5 97FA904C6EA1F736C15BFA08AA09D78E，ocvalidate 0）并写入 S:\EFI\OC\config.plist；备份 config.plist.bak_before_v6_20261223。
- v6 改动：Kernel->Add[3] USBInjectAll.kext → USBMap.kext（10.11 legacy AppleUSBMergeNub，EH01 PR11-18 / EH02 PR21-26，PR13/PR23=255）；Misc->Entries 加 `XORBOOT Vista`（路径 …HD(1,GPT,187E69F1…,0x28,0x64000)/\EFI\XORBOOT\xorboot.efi）。
- 已放 S:\EFI\XORBOOT\xorboot.efi（0.2.2 内嵌，1,529,856 B，md5 ACE80025…）与 xorboot.xor（198,398 B，md5 4D90652D…；第 1 项 Windows Vista Lite x64 → GPT8 \Windows\System32\Winload.efi）。
- USBMap.kext Info.plist md5 047CE57A…；UHCI 两条 Block 保留。XORBOOT UEFI 不支持 XP/NT5；XP 仍无解。
- 驱动方案/排错顺序/文件清单：`docs/24-20261223-XORBOOT中转与USBMap及驱动方案.md`。未重启；待用户实测 v6。


## 2026-12-23 16:20 — RetroLoader XP x64 预置 + Lion 电源管理候选（v7）+ fsck 收尾

- v7 写 ESP（md5 `5A1B99B51A8331E6C5F67539FCE37757`，51,580 B，ocvalidate 1.0.8 无问题；备份 `config.plist.bak_before_v7_20261223` = v6 `97FA904C…`）。相对 v6 只差：Misc->Entries 加 `RetroLoader XP`（`\EFI\RetroLoader\BOOTX64.EFI`）；`Kernel->Emulate` MinKernel=14.0.0 / MaxKernel=15.99.99（Lion 不再套 DummyPowerManagement）；`Kernel->Quirks->AppleCpuPmCfgLock=true`；**没有** v5 的 IOGraphics patch（避免同改多变量）。
- XP x64：p4 的 NTFS 卷已从 p4+32256 移到 p4 起始（raw 写 4,285,338,624 B；N: 可挂载，boot.ini/ntoskrnl 在）。ESP 放 `S:\EFI\RetroLoader\BOOTX64.EFI`（sha256 cb2995d3…）+ `RLDR.INI`（partition(4)、/noexecute=optin /fastdetect /VIDEO=AUTO）。N: 的 XP SYSTEM hive 离线加入 MBRGPTNT v1.3 x64 服务 + Enum\Root\MBRGPTNT\0000（改过该 hive 的 Enum\Root ACL 让 Administrators 可写）+ gopfb 服务（1280×800）；拷贝 mbrgptnt.sys / gopfb.sys 到 drivers。备份 `C:\Windows\Temp\xp_system_before_mbrgptnt_gopfb_v7.hive`。
- **XP 仍未可启动**：缺 XP x64 AHCI 驱动。Win8.1 的 iaStorV 8.6.2.1019 缺 3 个 XP ntoskrnl 导出；Vista iaStorV 6.2 imports 通过但 INF/二进制无 2929；Vista/Win7 msahci 需 AtaPort（XP 无）；UniATA 0.47a 只有 i386。MBRGPTNT 里也找不到 README 说的 RLDRGPT 字符串。预计 0x7B，需实测确认。
- Lion fsck：`Hfsplus`/`HfsplusRec` Start 由 3/2 改为 4（禁用，重启生效；当前会话仍 Running 停不掉）；运行 `lion_finalize_fsck.ps1` 把 p3 主/备卷头写回 0x80002100（journal clean；16:07 一次，之后因 Get-PSDrive 枚举又被清回，最终再跑一次，结果见 docs/26）。
- 新增 `docs/25-20261223-黑苹果驱动分项执行方案.md`（按用户 6 节提纲：硬件确认/触摸板/背光/有线/无线/顺序/最小风险/10.7–10.11 差异/需实测清单）与 `docs/26-20261223-v7-RetroLoader与Lion修复尝试.md`。未重启；待用户按 docs/26 §4 验证。

## 2026-12-23 16:38 — XP x64 AHCI 驱动补齐：AHCINT 1.8（ages2001）

- 找到 `Retro-Driver-Consortium/rdc-ahciwin`（AHCINT）：`bin/2KXP/amd64/ahcint.sys`，65,616 B，SHA256 `2cf51253…125458`，v1.8.0.0；INF amd64 逐项含 `PCI\VEN_8086&DEV_2929&CC_0106`。
- imports 核对：XP x64 ntoskrnl 18 个、scsiport 11 个均 0 missing；subsystem 5.2 x64。
- 已拷到 N:\WINDOWS\system32\drivers\AHCINT.sys，并离线写 XP SYSTEM hive：Services\AHCINT（Type=1 Start=0 ErrorControl=1 Tag=40 Group=SCSI Miniport ImagePath=…）+ Parameters\PnpInterface\5=1 + CriticalDeviceDatabase `pci#ven_8086&dev_2929&cc_0106` 等三条（Service=AHCINT, ClassGUID {4D36E97B-…}）。最终 hive md5 C1650907E5101055355A82D1AA9305B4；副本 xp_system_after_v7_ahcint.hive。
- 仍未验证：MBRGPTNT v1.3 无 RLDRGPT 字符串的对接疑点、OpenDuet 上 RLDR 的 BlockIo/GOP/ExitBootServices 是否可用、AHCINT test-signed 驱动在 XP x64 能否加载。需用户重启实测。

## 2026-12-23 17:10 — RLDR NTFS 目录 run 上限实锤 + QEMU/OVMF 到 XP 启动画面 + 目标补丁

- 本地 QEMU+OVMF GPT 测试盘（ESP 64MB FAT32 + p4 XP 卷）：RLDR 一开始找不到 `\WINDOWS\SYSTEM32\ntoskrnl.exe`；同一现象在未修改的 xp64.vol.img 上也复现。自己编译 RLDR `ntfs.c` harness 定位：system32 的 `$INDEX_ALLOCATION` 有 64 个 run，而 RLDR `dir_lookup` 的 `RUN runs[32]/parse_runs(...,32)` 只读前 32 个。
- 写 `fix_index.py`：把 system32 的 66 个 index 簇搬到连续 LCN 72182，改 MFT 记录 29 runlist 为单 run，更新 `$Bitmap`；harness 通过。QEMU 重跑：RLDR 显示 PAGE 列表（含 AHCINT/mbrgptnt）与 `ntload: kernel architecture AMD64`，随后出现 Windows XP x64 启动画面（1024×768，TCG 300s 仍在 splash，未到桌面）。
- 同一索引补丁已 raw 写到目标 p4（N: LOCK+DISMOUNT；pre→post SHA256 记于 docs/26 §6）。首次因 NTFS 元数据改过 MFT 记录导致 pre hash 不符而安全中止，重建补丁后成功。
- 仍未验证：OpenDuet 上的 RLDR stub；Q35/AHCI 下 AHCINT 是否接管；XP 桌面。docs/26 §6。

- Q35+OVMF 复测：XP x64 蓝屏 STOP 0x000000A5（ACPI_BIOS_ERROR），未到 AHCINT；AHCINT 真 AHCI 仍待目标机实测。

## 2026-12-23 17:52 — QEMU i440FX + ich9-ahci 到 XP splash；Clash Verge 切节点后 push

- 加 `-device ich9-ahci,id=ahci`（8086:2922）+ 测试版 CDD hive：RLDR 21/21 boot drivers 含 AHCINT → XP splash（1024×768 4e36d9f887），480s 不变、无 STOP A5；IDE 900s 长测同。仍不能证 AHCINT 真接管。
- 本机 Clash Verge：当前 profile [TW&SG] 落云（136 节点 99 活）可用；节点从存盘上的死节点 纯净住宅家宽₄ 切到 纯净住宅家宽₆（6 次全 200，中位 0.58s；香港 ₁ 偶发 5–20s 已弃），写回 profiles.yaml selected。egress 36.225.45.243 Taiwan Banqiao。
- git: origin/main 5dcc901 与本地一致（已 push）；随后 docs/26 §6.4 更新 commit 再 push。

## 2026-12-23 18:20 — XP x64 `/BOOTLOG` 落盘 + `/VIDEO=GOP` 到 1280×800 splash

- `ntbtlog.txt` 已从 QEMU 的 XP 卷读出（85 行）：ntoskrnl/hal/ACPI/pci/atapi/AHCINT/disk/mbrgptnt/Ntfs 等加载，末行 ndisuio.sys。证明 RLDR 交接后 XP x64 内核确实运行且能经 mbrgptnt 读写 GPT 卷。
- `/VIDEO=GOP`：VBE shim 1280x800x32 LFB 0x80000000 pitch 5120；XP splash 变 1280×800（hash 00fbce5617），480s 仍停 splash。gopfb hive 注册与上游 gopfb.reg 一致。
- /SOS 无输出。docs/26 §6.5。

## 2026-12-23 19:22 — 对照实验：RLDR 引导 XP x64/NTFS 停在 ndisuio.sys 与新增驱动/hive 无关

- GOP+BOOTLOG：ntbtlog 有 gopfb.sys（第 66 行）；禁用 gopfb → 同停 ndisuio.sys；禁用 AHCINT → 同停；原始 hive+index 搬运 → 同停。
- NTLDR/SeaBIOS 基线（原 xp64.img + /BOOTLOG）：30 秒到登录界面，ntbtlog 91 行，ndisuio 之后还有 mrxdav/HTTP/secdrv/srv 等服务启动阶段。
- QMP 寄存器：HLT=1、IF=1、RIP 在 hal 空闲路径 → 内核空转而非崩溃。docs/26 §6.6。

## 2026-12-23 19:43 — Class 3 纯 GOP 路径越过 ndisuio：ntbtlog 与 NTLDR 基线对齐

- `-vga none -device bochs-display`（GOP 帧缓冲，无传统 VGA）重跑 `retro-gopblog.img`：ntbtlog 第二次启动 93 行，ndisuio.sys 之后继续到 mrxdav/HTTP/secdrv/srv/ipnat，与 NTLDR 基线末尾一致；480 s 仍停 1280×800 XP splash。
- 该配置缺 vgapnp.sys、e1G5132e.sys（无 VGA，PCI 槽位变化后网卡驱动未加载）。对比 `-vga std`+GOP 的 86 行停在 ndisuio。故 VGA/网卡驱动存在是变量；下一步 `-vga std -nic none` 对照。docs/26 §6.7。

## 2026-12-23 19:56 — `-nic none` 也过 ndisuio：变量是 e1G5132e（QEMU e1000）驱动

- `-vga std -nic none`：ntbtlog 94 行（vgapnp+gopfb 有，e1G5132e 无），过 ndisuio 到 srv/ipnat；截图 t=120 起为 640×480 XP 启动徽标（hash 4bac9aac23）到 480 s 不变。
- 与 Class 3 跑的共同点：均未加载 e1G5132e.sys。有网卡的 std-VGA 跑则加载并在 ndisuio 停住 → 卡点=e1000 网卡驱动（服务 E1000 Start=3）。正在做“网卡在、E1000 Start=4”的精确对照。docs/26 §6.8。

## 2026-12-23 20:07 — E1000 服务 Start=4 对照：确认 e1G5132e 驱动是 ndisuio 卡点

- 目标机 reg load 改 hive 副本 E1000 Start 3→4（回读 4），生成 retro-e1000off.img：ntbtlog 94 行无 e1G5132e，过 ndisuio 到 srv/ipnat；屏幕 00fbce5617 大 splash 到 480 s（noNIC 才是 4bac9aac23 小徽标）。
- 真机硬件：Broadcom NetLink 1698 + Broadcom 4315 无线、NVIDIA NVS 3100M、AHCI 2929 → 无 Intel e1000，e1G 卡点不会在真机出现。docs/26 §6.9。

## 2026-12-23 20:17 — noNIC + gopfb 禁用：回到 1280×800 大 splash

- retro-nonnicngf.img（xpvol-nogopfb 的 p4，-vga std -nic none）：ntbtlog 93 行无 gopfb 无 e1G，过 ndisuio 到 srv/ipnat；截图 00fbce5617 大 splash 到 480 s。
- 说明 4bac9aac23 的 640×480 小徽标（noNIC 6.8）是 gopfb 加载后的显示切换。docs/26 §6.10。

## 2026-12-23 20:38 — noNIC+gopfb 1200 s 长测仍停 640×480 小徽标

- 13 张截图 t=120–1200 s 均 4bac9aac23 → 不是慢，是停住。QEMU 最远到“过 srv/ipnat 的小徽标”，未到登录屏。docs/26 §6.11。

## 2026-12-23 21:27 — FAT32 卷对照：没到登录屏，反停在 ndisuio

- 制作 4.28GB FAT32 XP 卷（hdiutil+newfs_msdos -F 32，cp -R 2.6GB）→ retro-fat32.img；Class 3 跑 ntbtlog 84 行（fastfat.sys，无 ntfs.sys，无 e1G），停 ndisuio，屏幕 dd9dc85a85 黑屏光标；1200s 长测同。
- 未复现上游“XP x64 FAT32 到桌面”。docs/26 §6.12。

## 2026-12-23 22:20 — OpenDuet 在 QEMU 复现成功（OpenCore 菜单）；RetroLoader 条目 DevicePath 没对上

- S: ESP（33MB zip）→ 200MB OpenDuet 盘（boot0+boot1f32）→ QEMU SeaBIOS 显示完整 OpenCanopy 菜单；send-key Right×2+Enter 选 RetroLoader XP → 退回；日志 OCB: LoadImage failed - Not Found。
- 3 种 Path 尝试均 NotFound；OpenShell map 黑屏。下一步按真机 GPT GUID 造盘。docs/26 §6.13。

## 2026-12-23 22:41 — OpenDuet 复现打通：Pci(0x1,0x1) DevicePath + 单盘 GPT → RLDR 进内核 → STOP 0xA5

- Path 前缀改 QEMU PIIX3 的 Pci(0x1,0x1) 后 OpenCore 能加载 RLDR；但 2 盘时 RLDR 只枚举 1 分区 halting。造单盘 GPT 布局 gptod.img（p1=200MB 0x28/0x64000/GUID 187E69F1；p4 移到 450600）→ od12：RLDR 21/21 驱动→内核；ntbtlog 94 行到 srv/ipnat（gopfb 1、e1g 0）。
- 之后 640×480 STOP 0x000000A5 ACPI_BIOS_ERROR（SeaBIOS/OpenDuet ACPI 表）。docs/26 §6.14。

## 2026-12-23 23:10 — 0xA5 根因=OpenCore ACPI 注入；纠正 6.14 的 ntbtlog 误读

- 0xA5: P1=0x11/P2=0x8 DSDT 加载失败；pmemsave 见 RSDT 里 OpenCore Add 的 SSDT-EC-LAPTOP/PNLF/WIFI-DISABLE。config 关闭 ACPI Add/Patch/Quirks → 0xA5 消失，1024×768 XP splash。
- 更正：6.14 的 94 行 ntbtlog 是旧日志（v7 无 /BOOTLOG）。加 /BOOTLOG 重测：od15(默认e1000) 85 行 ndisuio；od16(-nic none,AUTO) 84 行；od17(-nic none,GOP) 85 行 gopfb True e1g False 仍停 ndisuio（OVMF 同配置 93 行）。
- 真机 v7 config 的 ACPI Add 会让 XP 走 OpenCore 时 0xA5。docs/26 §6.15。

## 2026-12-23 23:25 — 0xA5 A/B：单独 Add 或单独 Patch/Quirks 都不复现

- A（Add 关、Patch/Quirk 开）od18：无 A5；B（Add 开、Patch/Quirk 关）od19：无 A5，ntbtlog 85 行 ndisuio gopfb1 e1g0；原样全开 od12 才 A5 → 可能需组合。docs/26 §6.16。


## 2026-12-24 00:05 — 黑苹果 v8：触摸板换 RehabMan VoodooPS2 1.8.25；VoodooHDA 依赖链 Libm→vecLib→IOAudioFamily

- 用户 23:10 叫停 XP，RetroLoader XP 线暂停；转黑苹果问题。
- 触摸板：S:\EFI\OC\Kexts\VoodooPS2Controller.kext 整体换 RehabMan 2016-1208 v1.8.25 整包（无 VoodooInput，8 文件）；config 删 v7 的 VoodooInput 条目，Controller+3 插件 MinKernel 14.0.0–15.99.99（Lion 不动）。
- 音频根因（旧 OC 日志 opencore-2026-12-17-173414.txt）：`OCAK: Dependency com.apple.iokit.IOAudioFamily was not found for kext org.voodoo.driver.VoodooHDA` → `Prelinked injection VoodooHDA.kext - Invalid Parameter`。解码 J: prelinkedkernel（LZVN，42,876,928 B）确认无 IOAudioFamily / vecLib / Libm。
- v8 Kernel->Add 新增（都限 10.11）：Libm.kext → vecLib.kext → IOAudioFamily.kext（10.11 原文件）→ 原 VoodooHDA 前。config v8 md5 c80ec85b… 52,656 B，ocvalidate 0 issue；备份 config.plist.bak_before_v8_20261224（v7 5a1b…）、Kexts\VoodooPS2Controller.kext.bak_before_v8。docs/27。

## 2026-12-24 00:10 — 10.10 缓存核查：已含 IOAudioFamily/vecLib/Libm（v8 音频链仅限 10.11）

- 解码 K: prelinkedkernel（15,266,436 B，md5 8C4239C5… → 40,411,136 B）：IOAudioFamily 203.3 / vecLib 1.2.0 / Libm 1 均在缓存内；还见旧 VoodooHDA 2.7.3 标识（S/L/E 现无此 kext）。10.10 不属缺依赖；v8 三条音频 kext MinKernel=15.0.0 不影响 10.10。docs/27 §4。

## 2026-12-24 00:19 — macOS 有线网络改回 DHCP（192.168.1.2 静态已过时）

- 现状复核：局域网为 192.168.2.0/24（主机 Wi-Fi 192.168.2.6，网关/DHCP 192.168.2.1；E43A 8.1 走 USB Wi-Fi 192.168.2.8）。12-21 写入 J:/K: 的静态 192.168.1.2/网关 192.168.1.1 不在同一网段，作废。
- J:（10.11）8A248925…(5,746 B) → BBC534F6…(5,384 B)；K:（10.10）CBFCF77F… → 6A3F9F11…；en0 服务 IPv4=DHCP、DNS={}，其余服务与 ServiceOrder 不变；plutil OK；SMB 读回一致。
- 备份：两卷 `preferences.plist.bak_before_dhcp_20261224`（= 改前）；目标机仍未重启（BOOT 12-23 04:34）。docs/27 §5。

## 2026-12-24 00:29 — 10.10 v4 日志复核：BCM5722D 已加载 + Link up；触摸板同 10.11 报错

- `K:\privatear\log\system.log` 最后一次 BOOT_TIME 1797873376（Dec 21 09:16:16 PST = 12-22 01:16 CST，v4 后）：`BCM5722D (Build date/time: Oct 25 2018)` → `Model: BCM5784` → `Loaded successfully` → `Link up: 1000 MBps, full duplex`。更正 docs/18「10.10 没有 BCM5722D」为 v3 结论；v4 的 kext-dev-mode=1 后已加载。
- 同次启动 VoodooPS2 2.3.7 仍报 Identify TouchPad failed / ALPS E6 E7 → Synaptics 5.10 starting；v8 RehabMan 1.8.25（MinKernel 14.0.0–15.99.99）同时覆盖 10.10。
- 10.10 日志 VoodooHDA/IOAudioFamily/Disabler/AppleHDA 0 行；桌面 e43a_diag.txt 仍缺（LaunchAgent 存在）。docs/27 §6。

## 2026-12-24 00:37 — OpenCore 1.0.8 源码核对：prelink 依赖只按 identifier 查、不比版本；vtable 失败是缺依赖后果

- `PrelinkedKext.c` ~1090–1113：`InternalCachedPrelinkedKext(Context, DependencyId)` 按 CFBundleIdentifier 查，缺则 log `Dependency ... was not found` 并 `continue`；不比较 OSBundleLibraries 版本（VoodooHDA 的 1.1fc9 vs IOAudioFamily 204.4 不挡）。
- `Link.c` ~1808 `InternalPatchByVtables` 失败 → `Vtable patching failed` → EFI_LOAD_ERROR → 上层 `Prelinked injection ... Invalid Parameter`。与旧日志逐行吻合；v8 的 Libm→vecLib→IOAudioFamily→VoodooHDA 顺序可解析符号。docs/27 §7。

## 2026-12-24 00:54 — 纠正：E43A 网口直连 R7000，必须静态 IP；J:/K: 已恢复 192.168.1.2 静态配置

- 用户 00:52 明确“e43a 现在网口是和我另一台 r7000 的电脑网口相连的，所以要配静态 ip；现在 e43a 在黑苹果要联网只能靠两张无线网卡之一”。
- 00:19 的 DHCP 改动系误判，已用 12-21 静态原样恢复：J: `8A248925…`（5,746 B）、K: `CBFCF77F…`（5,746 B）；WMI 读回 Manual=True / 192.168.1.2 / Router 192.168.1.1 / DHCP=False。
- docs/27 §5 重写为“保留静态”，§6 引用同步；后续查无线方案（BCM4315 / MT7601U）写入 §8。

## 2026-12-24 01:22 — 无线：按“找现成方案”查得 MT7601U 的 El Capitan 驱动包并放到 J:/K: 桌面；BCM4315 仅旧方案且受 SSDT-WIFI-DISABLE 影响

- 用户 00:52：E43A 网口与另一台 R7000 直连需静态 IP（§5 已恢复 192.168.1.2）；macOS 上外网只能靠 BCM4315 或 USB MT7601U 之一。
- MT7601U：chris1111/Wireless-Ralink-Panel-Utility V2（README 称支持 10.6.8–10.15，含 MT7601），从 release 正文 files/4242877 下载（19,180,391 B，md5 bc74b1dc…）；包内 Driver/EICapitan/RT2870USBWirelessDriver.kext 5.0.1.28（x86_64，DTSDK 10.10，Build 15G31，Team ZG5MN8MJ6A，含 148f:7601/760b personality，History 提到 10.11.6）；postinstall 按 uname -r 15. 选 EICapitan 装到 S/L/E + StartupItems + PrefPane + Applications。上游 DWA-160 README 警告勿用 bootloader 注入 RT2870（会冲突）。同作者新版 Wireless-MTUSBLegacy-WIFI 仅 Big Sur+、MT7601UFix 仅 macOS 13+，不适用。
- 已复制到 J:/K: 桌面：Wireless-Ralink-Panel-Utility.pkg（两卷 md5 均 bc74b1dc… 回读一致）与拆出的 E43A_MT7601U/ 备用件（EICapitan 驱动 bin md5 b0df608a…、Info 5af9169e… 等，回读一致）。ESP/config 未改（仍 v8 C80EC85B…）。
- BCM4315：InsanelyMac 310394/312448 需换 SL 的 IO80211Family + AirPort.framework + 停 airportd + Aerodrome，附件 403 需登录；khronokernel IO80211-Patches 无 4315；且 SSDT-WIFI-DISABLE 将 RP04.PXSX _STA 置 0 → 暂不动。docs/27 §8。

## 2026-12-24 01:42 — 背光调研：Dortania SSDT-PNLF/WhateverGreen 为 Intel 路线；RehabMan ACPIBacklight 只取到 3.0.4（早于 10.11+ 的 3.0.5 改动）；未改 ESP

- 10.11 AppleBacklight/AppleBacklightExpert 已加载、SSDT-PNLF 已启用；`AppleBacklightDisplay::probe` @0x175e 先查 gIOFBHaveBacklight（0x1772），0x17ee testb 0x8/je 0x1818 检查 builtin 位；diag IODisplayConnectFlags=<84410000> 缺 0x800。
- 网上方案：Dortania 用 PNLF(APP0002)+WhateverGreen（Intel iGPU，不适用本机 NVIDIA Tesla）；RehabMan ACPIBacklight（com.darwin.driver.ACPIBacklight，IONameMatch=backlight/IOACPIPlatformDevice），仓库 2015-10-18 bump 3.0.5、2015-10-31 install to /L/E on 10.11+；Wayback 只找到 2015-1001 zip（3.0.4，2015-10-02，DTSDK 10.8，md5 f30b08b6…/7ca32a78…），无 3.0.5+ 二进制，未安装。
- 自研候选仅记录：9B `f645c9087424498b07`→`f645c9089090498b07` 在 10.11 bin @0x17ee/kernelcache 0xee57ee、10.10 bin @0x1c6e/kernelcache 0xe12c6e 各 1 次；因 gIOFBHaveBacklight 前置条件且非网上验证方案，不写入 config。docs/27 §9。

## 2026-12-24 01:46 — Ralink pkg 安装器注意：两个 choice 均 start_selected=false，需手勾“Wireless-Ralink-Panel-Utility”

- `Distribution`：`customize="always"`，choice36（安装）与 choice41（Uninstall）均 `start_selected="false"`；`auth="root"`、`onConclusion="RequireRestart"`。docs/27 §8.4。

## 2026-12-24 02:30 — 背光候选：官方 ACPIBacklight 3.0.5 源码本机编译成功 + 官方 graphics_PNLF-ACPI100 补丁编译为独立 SSDT，已放 J:/K: 桌面，未装未写 ESP

- 预编译 3.0.5+ 找不到（Bitbucket 410、Wayback 只有 3.0.4）；clone RehabMan/OS-X-ACPI-Backlight master（219bae6），Xcode 26.5 `SDKROOT=macosx` 覆盖构建 BUILD SUCCEEDED：bin md5 83bc2d37…（80,992 B）、Info.plist aeb71879…（3.0.5）。仅 2 个 Dispatch 符号动态查找。docs/27 §10。
- iasl（MaciASL 1.6.5 dmg 内 iasl-stable）反编译 DSDT：_SB.PCI0.GFX0._DOS；GFX0.DD02._BCL/_BCM/_BQC → IBCL(13 项 5–100)/IBCM→LPCB.EC0.BLVL/EBRL。官方 graphics_PNLF-ACPI100.txt 生成独立 SSDT-PNLF-ACPIBacklight.aml（416 B md5 6ca224fc…，XOPT=0，停用原 SSDT-PNLF 才能用）。
- 10.11 风险：issue #12 RehabMan 称 10.11 ACPI 写寄存器无效、改走 IntelBacklightHandler（仅 Intel ID，NVIDIA 无 handler）；issue #19 用户称 El Capitan 最新版可用。GenericBrightness 依赖 IOBacklightDisplay 认领，而 10.11 未认领，不采用。两卷桌面已放 E43A_ACPIBacklight_candidate.zip（md5 b8a94689…）并解压回读一致。

## 2026-12-24 02:34 — v9 背光候选配置（仅本地仓库）：ACPI->Add 停用 SSDT-PNLF、启用 SSDT-PNLF-ACPIBacklight；ocvalidate 通过；ESP 未动

- `configs/oc-config-postinstall-v9-backlight-candidate-20261224.plist` 52,888 B md5 e8766ba2…；仅 ACPI->Add 变更（SSDT-PNLF.aml False + 新增 SSDT-PNLF-ACPIBacklight.aml True），Kernel->Add 15 条/Quirks 不变；ocvalidate No issues found。docs/27 §11。
- aml 尚未写入 ESP，S: 仍为 v8 C80EC85B…；启用需三步齐做（拷 aml、写 config、macOS 内装 ACPIBacklight.kext 重建缓存）。目标机 BOOT 仍 12-23 04:34，未重启。

## 2026-12-24 02:37 — 诊断脚本升级为 v8 复检版并部署到 J:/K:（旧版留 bak，未运行）

- `Users\emilelu\e43a_diag.sh` 557 B（b14fd1e1…）→ 1,164 B（4d9ef545…，ASCII/LF，sh -n 通过，两卷回读一致）；备份 `e43a_diag.sh.bak_before_v8_20261224`。新增 kextstat 过滤（voodoo/IOAudio/vecLib/Libm/RT2870/ACPIBacklight 等）、csrutil、nvram boot-args、ioreg brightness/RawBrightness/AppleBacklightDisplay。docs/27 §12。

## 2026-12-24 03:03 — round 22：候选 SSDT-PNLF-ACPIBacklight.aml 已入 S: ESP ACPI（未被 v8 引用）；用户安装脚本放两卷桌面；ACPIBacklight 3.0.5 复现构建一致，347 个未定义符号全为 dynamically looked up

- `S:\EFI\OC\ACPI\SSDT-PNLF-ACPIBacklight.aml` 416 B md5 6CA224FC…；config 仍 v8 C80EC85B… 不含该条目。
- `Desktop\E43A_ACPIBacklight\install_acpibacklight.sh` 1,070 B md5 a0009d86…（J:/K: 一致），装 /Library/Extensions、kextcache -i /，带 uninstall。
- 10.8 SDK 头注入构建得 81,088 B e9acdb7a…（349 符号含 2 个 Dispatch(IORPC)）；默认 SDKROOT=macosx 干净重建仍为 80,992 B 83bc2d37…（347 符号）。nm -m 两版全部 dynamically looked up；选用 83bc2d37…。docs/27 §13。

## 2026-12-24 03:07 — round 23：USBMap 端口与 ioreg 对照一致；OpenCore Link.c 对未解析符号容忍（注释 matching KXLD）；3.0.4/3.0.5 缺符号同为 RESERVED/Dispatch 占位符

- USBMap EH01 8 口 PR11–18、EH02 6 口 PR21–26 与 ioreg 完全对应；PR13（指纹）、PR23（MT7601U）UsbConnector=255 internal；SMBIOS MacBookPro6,1 匹配。docs/27 §14。
- OpenCore Link.c `InternalSolveSymbolNonWeak` 注释：missing symbol 不报错（可能由 VTable patch 处理，matches KXLD）；n_desc 0xfe00 非 weak，仍以 kextstat 为准。

## 2026-12-24 03:22 — XP 引导可行方案：网上调研（docs/28）— 首选仍是 RetroLoader v1.0；Quibble 需 CSM 不可用；uexXPfi 只 32-bit

- Quibble：README/issue #89 作者说 XP 需 CSM，无 CSM 不做；#93 XP x64 CSM 下黑屏 open；#134 no-CSM 为第三方魔改。
- RetroLoader v1.0 release RLDR-1.0.zip（1,599,779 B md5 64c40b8c…）的 BOOTX64.EFI 与 ESP 现有文件 sha256 完全一致（cb2995d3…）。README：UEFI Class 3 no-CSM 的 XP x64 tested with GOPFB（QEMU OVMF），pure GPT 需 MBRGPTNT v1.3。
- OpenLegacyBoot（已在 Drivers）需 MBR 分区项+PBR 且会改 MBR active → GPT 下不直接用；uexXPfi 0.1 ISO 只有 bootia32.efi（ReactOS FreeLoader）+32-bit GenericFramebuffer；slobobi123 只 README 经验帖；hzyry2046 只有 x86 步骤。
- 下一步：等用户重启验证三套 macOS 的 v8/v7；若 RetroLoader 真机 0xA5 → 用「ACPI 注入全关」的 XP 专用最小 OpenCore 配置/第二实例。

## 2026-12-24 03:43 — Lion fsck 根因复现与卷锁持有：无锁时 Paragon 约 60s 把主卷头写回 0x80002000；lion_hold.ps1 持锁+卸载后主/备保持 0x80002100 ≥150s；ACPIBacklight 3.0.4 对 Lion 缓存 347 符号 0 缺失

- 只读 raw 查 p3 主卷头又回 0x80002000；重跑 finalize 后 ~60s 被写回；sc stop 1052。新脚本 C:\Windows\Temp\lion_hold.ps1（4,770 B md5 0f7dc358…）LOCK+DISMOUNT+写位并保持句柄，pid 1016，后台 720×15s 心跳，日志 lion_hold.log；03:40:28 起到 03:42:58 心跳全 0x80002100。期间勿访问 L:。
- 3.0.4 官方二进制对 Lion kernelcache 缺 0 符号，3.0.5 缺 6 个；10.10/10.11 均缺 2 个占位符。docs/27 §15。

## 2026-12-24 03:50 — Lion 卷锁 holder 改为 12 小时版（pid 1588）

- 3 小时版 pid 1016 心跳到 540s 均 0x80002100 后停止；12 小时版 lion_hold.ps1 4,788 B md5 3a27f97b…（2880×15s）03:49:49 启动 pid 1588：LOCK+DISMOUNT+写主卷头 0x80002100，ALT 已设，03:50:04 心跳双 0x80002100。期间勿访问 L:。docs/27 §15.1。

## 2026-12-24 04:04 — round 26：v8 kext 符号级核对（10.10/10.11）——依赖链自洽；10.11 VoodooPS2Keyboard 的 3 个 IOHIKeyboard 符号仅 vtable 引用，OC vtable patch 处理，不改 v8

- 10.11 VoodooHDA 190 缺失符号全由注入 IOAudioFamily/vecLib/Libm 提供；IOAudioFamily `_vDSP_vadd`→vecLib；vecLib 9 个→Libm；ECEnabler 9→Lilu+2 占位；其余 2 占位。10.10 VoodooHDA/IOAudioFamily 0 缺失。
- VoodooPS2Keyboard 1.8.25 在 10.11 缺 3 个 IOHIKeyboard 方法（10.11 IOHIDFamily 2.0.0 未导出；10.10 有）；1.8.28 同样；otool 无直接调用，OC Link.c 注释 missing symbol 不报错 + Vtables.c patch。docs/27 §16。

## 2026-12-24 04:05 — Lion 背光官方 ACPIBacklight 3.0.4 候选包已放 J:/K: 桌面

- E43A_ACPIBacklight_Lion_304.zip 17,596 B md5 2cf2125b…；官方 3.0.4（binary 7ca32a78…, Info f30b08b6…）+ SSDT 6ca224fc… + install_acpibacklight_lion.sh 40194e4d…（S/L/E，kextcache -update-volume / 回退）。需 v9 候选 config（e8766ba2…）；未安装，ESP 仍 v8。docs/27 §17。

## 2026-12-24 04:13 — round 27：Lion 历史 kernel.log 证实用原生 ApplePS2（ApplePS2Trackpad Synaptics v5.10 已识别），v8 不向 Lion 注入 VoodooPS2 与现状一致

- 12-18～12-21 Lion 日志 23 处 ps2 全是 ApplePS2Controller/ApplePS2Trackpad/ApplePS2Mouse 原生消息；无 VoodooPS2 格式（"VoodooPS2Trackpad starting: ... reports version"）与 org.rehabman。VoodooPS2 1.8.25 对 Lion 缓存仅缺 Controller 提供的 PS2RequestC2Ev，可放宽但当前不做。docs/27 §18。

## 2026-12-24 04:17 — round 28：J/K 日志里的 ACPI_SMC_PlatformPlugin 超时仅 10–15s 启动期消息，loginwindow 14–22s 出现，无 60s 卡顿

- J_system.log / K_system.log 各 2 次启动含该超时（DummyPowerManagement 预期副作用）；10.11 boot→loginwindow 22s（+14/15s 到超时行），10.10 14s（+11/12s）。无 InterfaceNamer/quiesce、无 panic。v8 Emulate 14–15.99 不变。docs/27 §19。

## 2026-12-24 04:28 — round 30：XP 专用 ACPI 全关 config 候选（22cfb1c6…，ocvalidate 通过，仅仓库）+ 源码确认 EFI\OC2 第二实例可行

- configs/oc-config-v8-xp-acpi-off-candidate-20261224.plist 52,663 B md5 22cfb1c6a6aa6077f1ce30edb690cb86：仅关 ACPI Add[0/1/3]、Patch[3/4]、Quirks FadtEnableReset/ResetLogoStatus 共 7 项；Kernel/Emulate/Entries/Drivers 同 v8。未写 ESP。
- Bootstrap.c 相对路径规则 + OpenCore.c StorageRoot=OpenCore.efi 父目录 → EFI\OC2 独立 config/ACPI/Drivers；ACPI Add/Patch 无 MinKernel 字段。docs/28 §3–§4。

## 2026-12-24 04:32 — round 31：ACPIBacklight 3.0.5 脚本按 Darwin 版本分 S/L/E 与 /L/E；zip 3c034a79 已覆盖 J/K 桌面

- 官方 Makefile 规则：<Darwin 15 → S/L/E，>=15 → /L/E。新 install_acpibacklight.sh 1,758 B md5 f869cd88…；zip 20,770 B md5 3c034a797ffd045e1def30019fb212b1；J/K 桌面回读一致。docs/27 §20。

## 2026-12-24 04:46 — round 32–35：v5 归档日志证 IOGraphics 补丁 Not Found（panic 源自 Emulate 改真 AICPUPM）；AppleCpuPmCfgLock 在 Lion 有 10 个可打站点；新增 Lion 备用候选（Block ACPI_SMC_PlatformPlugin）

- 12-21-165212 归档 OC 日志：IOGraphicsFamily patch 13 Not Found ×2；FakeSMC/VoodooPS2 的 Invalid Parameter 非致命（12-17 全日志最终 Success）。
- AppleCpuPmCfgLock 模拟：Lion AICPUPM64.bin 与 kernelcache 各 10 个 mov ecx,0xE2→wrmsr 可打站点。
- configs/oc-config-v8-lion-blocksmc-candidate-20261224.plist 53,133 B md5 3a87d191b370ae1034186d681b349282：Emulate Min/Max 清空 + Kernel->Block ACPI_SMC_PlatformPlugin Lion(11.0.0–11.99.99) Disable；ocvalidate OK；仅仓库，未写 ESP。docs/27 §21。

## 2026-12-24 04:57 — round 36–37：Lion 卷锁 holder 升级 72h（pid 3584，md5 da7a5d84…）；重启前 ESP 终检通过

- 12h 版 pid 1588 停止（心跳 3945s 正常）；72h 版 20:55:50 启动 pid 3584：LOCK+DISMOUNT+写 PRI/ALT 0x80002100，心跳 150s 仍 0x80002100。覆盖至约 12-27 04:55 CST。
- 终检：CFG C80EC85B… 不变；Kexts 15 目录齐全；ACPI 6 文件含 6ca224fc…；v7 备份 5a1b99b5…；RLDR/RLDR.INI 与桌面包哈希全对。docs/27 §22。

## 2026-12-24 04:59 — round 38：v8 逐条路径终检通过（15 条 Kernel->Add + 3 条 ACPI->Add 全部存在，missing=0）

- 核对 BundlePath/PlistPath/ExecutablePath 存在；CFG md5 C80EC85B…；holder pid 3584 心跳 225s 0x80002100。docs/27 §23。

## 2026-12-24 05:08 — round 39：ACPIBacklight 3.0.5 的 Dispatch(IORPC)×2 仅 vtable 引用（otool 直接调用 0 次）；3.0.5 维持 10.11/10.10 候选

- nm -m 两个符号均 dynamic lookup；otool -tv 0 处引用；10.11/10.10 缓存无 IORPC 字符串。docs/27 §24。

## 2026-12-24 05:13 — round 40：Ralink 安装包 EICapitan/Yosemite 驱动核对通过（含 148f:760b/7601，仅缺占位符；EICapitan 有签名、Yosemite 无签名靠 kext-dev-mode=1）

- EICapitan x86_64 exe 1,286,496 B md5 b0df608a…、Info 5af9169e…，509 undef 仅缺 4 占位；Yosemite fat exe 2,696,428 B md5 4c761c36…、Info 90af52ff…，508 undef 仅缺 8 占位。postinstall 按 uname -r 前两位选驱动拷到 S/L/E。docs/27 §25。

## 2026-12-24 05:25 — round 41：XNU 源码证 VoodooHDA 的 IOAudioFamily>=1.1fc9 与注入版 204.4/compat 1.0 兼容（isCompatibleWithVersion 只要求 aVersion<=CFBundleVersion）

- 取回 xnu OSKext.cpp（main 515,920 B 与 xnu-3248.60.10 两版）：行 3099–3123 compat<=version 校验；行 9638 调 isCompatibleWithVersion；行 5014–5022 判定 `compat<=version && aVersion<=version`。aVersion 1.1fc9 ≤ 204.4、compat 1.0 ≤ 204.4 → true。J/K 原生版本：J IOAudioFamily 204.4（=注入版）、K 203.3；vecLib 1.2.0、Libm 1。v8 音频链不动。docs/27 §26。

## 2026-12-24 05:44 — round 42：OpenCore 预留注入空间按 config 动态计算；v8 15 条 kext 估算 ReservedExeSize≈1.86 MB（远低于 256 MiB 上限），544,768 只是 v6 时代数值

- 源码：OcKernelLoadKextsAndReserve/PrelinkedReserveKextSize/MachoGetExpandedImageSize 计算，OcKernelReadAppleKernel 以 ReservedInfoSize+ReservedExeSize+LinkedExpansion 扩容内核缓冲；不足时 EFI_BUFFER_TOO_SMALL。docs/27 §27。

## 2026-12-24 05:50 — round 43：新线索 NTDEV Windows XP UEFI Patch X64 实为 i386 PE32（machine 0x14c / PE32 0x10b），不适用于 x86_64 OpenDuet

- 下载 archive.org windows-xp-efi-patch-x64 ISO 1,021,952 B md5 d54c29e9…；内含 bootx64.efi 323,072 B fc1a1f54…、winload.efi 308,736 B 47d9a933…、boot.ini（/USENEWLOADER）。objdump -f => coff-i386。排除。docs/28 §5。

## 2026-12-24 05:55 — round 44：新路线 CSMWrap（USOS：OVMF 无 CSM 把 XP x64 到 GUI Setup）；需 MBR 启动代码 + legacy VBIOS，我们 GPT 保护 MBR 不适用；ReBIOS 需 VT-x/EPT 老机不行

- 来源 universal-service-os docs/research/csmwrap.md + docs/nt52-2003-xp64-2026-09-27.md；CSMWrap 3.1.2（LGPL-2.1）已 deprecated→ReBIOS。docs/28 §6。仅作后备研究，未部署。

## 2026-12-24 05:56 — round 45：CSMWrap 3.1.2 资产哈希本地核验一致（csmwrapx64.efi 479232 B sha256 96fdb387…a02745，PE32+ x86-64）；README：仅 1 逻辑 CPU 不支持、建议 MBR；GPT 保护性 MBR 仍不可用 → 只作后备。


## 2026-12-24 14:10 — 重启验证：XORBOOT「选 Vista 却进 8.1」根因与修复

- 12-24 13:42 用户重启进 Windows 8.1（BOOT 20261224054212）；ESP config 仍为 v8 C80EC85B…；新 opencore-2026-12-24-054158.txt 全零。
- 根因：xorboot.xor 第 1 项「1. Windows Vista Lite x64」（条目 @0x80）分区 GUID 实际是 C:（0675ec39-…=8.1），Vista G: 的 GUID（01912bc9-…）只在第 5 项「5. Windows Vista」；选第 1 项即启动 8.1 的 Winload.efi。另条目 2 标签 Windows 10 指向 Win11 分区，GUI 自动扫描条目不可靠。
- 已备份 xorboot.xor 为 .bak_before_guidfix_20261224，并仅把第 1 项 0x94..0xa3 的 16 字节改为 G: GUID；新 md5 21FF8694565126663ADE9D8C988C7F38，大小不变；未动 config.plist/BCD/MBR。ESP 回读一致。待重启选 XORBOOT → 1 项验证。
- Lion 72h holder（pid 3584）随本次重启退出，末次心跳 PRI/ALT 0x80002100；当前 8.1 未见 Paragon HFS 进程/服务。docs/24 复盘。

## 2026-12-24 17:00 — 用户重启实测反馈 + v9 背光落地（PNLF 路径 bug 修复）+ Vista Boot.sdi + XP GOP/BOOTLOG

- 用户实测：选 Vista 黑屏有背光、ESC 回 XORBOOT；RetroLoader XP 打印 log 后黑屏有背光、ESC 无响应；10.11 鼠标无反应（USB 总线仅指纹与无线）、背光仍调不了、Ralink 点 Start Scan 系统卡死；已回 8.1。详见 docs/29。
- 10.11 v8 实测（J 卷 diag md5 bc6c7432…）：Lilu 1.7.2/ECEnabler/VoodooPS2 1.8.25 四件/Libm→vecLib→IOAudioFamily 204.4→VoodooHDA 2.9.2/ACPIBatteryManager/BCM5722D 均加载；USBMap 生效（EH01 PR11–PR18、EH02 PR21–PR26 全注册，PR13 指纹 1c7a:0801、PR23 无线 148f:760b）。
- USB 右侧口根因线索：Windows 拓扑显示鼠标 1532:0071 挂 UHCI 2934（1d,0）Root Hub Port 1，指纹/无线挂 EHCI 293A/293C；本机 6×UHCI（2934–2939）+2×EHCI（293A/293C）。10.11 为防 panic 仍 Block `AppleUSBUHCIPCI`+`AppleUSBUHCI`（Min 15.x）→ UHCI 设备完全不可见。二进制核对：`__ZN12AppleUSBUHCI5startEP9IOService` 在 `AppleUSBUHCI.kext`（导入 `_panic`），旧文档写的 `AppleUSBUHCIPCI startEP9IOService` 是误记；`AppleUSBUHCIPCI` 不导入 panic。今日搜索限流，未见 10.11 ICH9 UHCI 现成修复；本轮未改 USB 配置。
- 背光：ESP 写 v9 config `661327f1…`（53,401 B，备份 `.bak_before_v9_20261224` = v8 `c80ec85b…`；ocvalidate 通过），`S:\EFI\OC\Kexts\ACPIBacklight.kext` 放 RehabMan 3.0.5（二进制 `83bc2d37…`，Info `aeb71879…`）。发现原 `SSDT-PNLF-ACPIBacklight.aml`（416 B `6ca224fc…`）方法写 `^^DD02`/`^^_DOS`，从 PNLF 上溯两级落到 `\_SB.PCI0` 而非 `\_SB.PCI0.GFX0` → 修为绝对路径并重编译（489 B `79b2f5d9…`，反汇编核对），已写 ESP 并备份 `.bak_before_absfix_20261224`；J:/K: 桌面两个候选 zip 同步更新（`85e37783…` / `4f97fe11…`）。
- Vista：GUID 修复版 xorboot.xor 未再动；解析 xorboot.efi 确认它找 `\EFI\Microsoft\Boot\Bootmgfw.efi` 与 `\EFI\Microsoft\Boot\Boot.sdi`（`Locating boot.sdi...`/`Error: File boot.sdi not found!`）。从 G: 复制 Vista 原版 `boot.sdi`（3,170,304 B `22d9945b…`，头 `$SDI0001`）到 ESP `S:\EFI\Microsoft\Boot\Boot.sdi`。BCD 被系统挂为 `HKLM\BCD00000000` 无法复制，改用 `reg save` 备份为 `C:\Windows\Temp\bcd_hive_20261224.bin`（65,536 B `f2e342cc…`，本机 `/private/tmp/bcd_hive_20261224.bin`）；`bcdedit /enum` 复核 Vista 条目仍 partition=G:、winload.efi；本轮未改 BCD/MBR。
- XP：磁盘证据 `N:\WINDOWS\system32\config\system`、`bootstat.dat` 06:19:25 被写、`wpa.dbl` 06:19:26 被写（内核已运行到写盘阶段）；`RLDR.INI` 改 `/VIDEO=GOP /BOOTLOG`（249 B `2cea019b…`，备份 `.bak_before_gop_20261224` 241 B `a2c24cea…`）；`gopfb.sys`/`framebuf.dll`/`vga.dll` 均在，`ntbtlog.txt` 尚未生成。
- Ralink：10.11 已装 V2 包（RT2870 5.0.1.28 EICapitan、面板/启动项/预置面板齐全）；system.log 到 `RT_OID_802_11_SET_COUNTRY_REGION` 截止，无扫描日志；网上未见现成修复；未改系统文件。
- Lion holder：重启后为读 J/K 执行 `sc config hfsplus start= demand`+`sc start hfsplus`（Start 4→3），06:35:10 起新 72h holder pid 3876，心跳至目标机 09:02:30 HB 8835s `PRI/ALT 0x80002100` 正常；未访问 L:。

## 2026-12-24 19:25 — 网上调研：10.11 UHCI 旧驱动审计与 MediaTek 官方 RT2870 候选包（未改 ESP）

- 目标机仍停在 Windows 8.1（BOOT `20261224062806`），ESP config 仍为 v9 `661327f1…`，v9 背光 / Vista Boot.sdi / XP GOP+BOOTLOG 均未实测；本轮只调研与交付桌面候选，未改 ESP、BCD、MBR 或 J:/K: 系统文件。
- UHCI：反汇编 10.11 `AppleUSBUHCI 1.0.1`，`start`/`Reset` 共 11 处 `_panic`，失败路径检查对象偏移 `0x324` 的内部状态/errata 标志；10.10 旧 `AppleUSBUHCI 656.4.1`（134,464 B `8bb5c7b7…`）不导入 `_panic`，对 10.11 kernel+IOUSBFamily+IOUSBHostFamily+IOPCIFamily 仍缺 9 个符号（IOLockLock/Unlock、IOSimpleLockLock/TryLock/Unlock、IODMACommand RESERVED3–6），ABI 风险高。OpenCore 源码确认 Block 先于 Add；生成 v10 候选 config（53,966 B `85fe041a…`，仅加 `LegacyUSBUHCI.kext` 15.x Add，ocvalidate 通过），**仅存仓库未部署**。社区 Disable_AppleUSBUHCI / FastTrackUltra / spakk 方案均不适用或需改系统 kext；带 TT 的 USB2 hub 挂 EHCI 口仅记录为硬件绕行。
- Ralink：下载 archive.org MediaTek 2015-12 官方包 `MT7612_7610U_5.0.1.25_..._20151209.dmg`（9,401,419 B `82785339…`），其 `EICapitan` 驱动为 5.0.1.25（x86_64，1,276,400 B `e675e8e0…`，2015-12-07 构建，签名有效，支持 148f:760b）；配套 UI 5.0.0.27 / RaWLAPI / CommandServer 为 i386。chris1111 V8–V11 资产相同，均为 5.0.1.35（1,286,496 B `2271dbd8…`），其 History 载明 5.0.1.32 修 10.11 Rescan 扫描耗时/断连。BearExtender 5.4 仅 4.2.9.5 且无 148f:760b，已排除。
- 交付桌面 `J:/K: E43A_Ralink_50125_official_EICapitan.zip`（1,841,044 B `59a0a14c…`）：含官方 5.0.1.25 kext + 官方 UI/框架/启动项、5.0.1.35 kext，以及带备份的 `install_50125_official.sh`、`install_50135_kext_only.sh`、`restore_from_backup.sh`（均 `bash -n` 通过，未在 10.11 实机执行）。
- XP：RLDR 源码确认 `/BOOTLOG` 作为 LoadOptions 传给内核；N: 注册表仅见标准 VGA + `gopfb`（无 NVIDIA 显示服务），`gopfb` 与 `vgasave` 同为 Start=1 是否冲突待验证。Vista：ESP `S:\EFI\Microsoft\Boot\bootmgfw.efi` 是 Win11 版（1,780,232 B `FC9948D9…`），G: 自带 Vista 版为 550,376 B `8F98A9F9…`；XORBOOT 可能加载前者，列为待验证假设，未替换。
- 新增 `docs/30-20261224-1011UHCI旧驱动与MediaTek官方驱动调研.md`。

## 2026-12-24 20:20 — v11 部署：Vista 原生 bootmgfw 独立链（\EFI\VistaBoot\Boot + xorboot.efi 改写）；Ralink 候选包更正为仅 5.0.1.25

- 目标机仍停在 8.1（BOOT `20261224062806`，目标机时间 12:18 心跳 HB 20610s 正常）；20:05–20:08 SMB 短暂超时/Host down 后恢复，20:09 首次部署成功，20:15:56 覆盖为最终 v11。
- 网上证据：MDL「Vista UEFI boot fails with 0x0000001E」与 Superuser「Why Windows 10 Boot Manager can't load Windows Vista?」表明 Win8+/Win10+ 的 bootmgr 不能引导 Vista，需用 Vista 自带 bootmgfw 独立路径启动；Superuser「How does the Windows Boot Manager locate the BCD?」与 Vista bootmgfw 二进制确认其固定查找 `\EFI\Microsoft\Boot\BCD`。本地核对 xorboot.efi 仅一处 `\EFI\Microsoft\Boot\Bootmgfw.efi`（@0x1f550）与 `\EFI\Microsoft\Boot\Boot.sdi`（@0x1f598），ESP 上该 bootmgfw 是 Win11 版（FC9948D9…），Vista 自带为 550,376 B 8F98A9F9…（G:\Windows\Boot\EFI\bootmgfw.efi）。
- 已部署（可回滚）：`S:\EFI\VistaBoot\Boot\bootmgfw.efi` = Vista 原版仅改 `\EFI\Microsoft\Boot\BCD`、`...\bootstat.dat` → `\EFI\VistaBoot\Boot\...`（12 字节差异，DBB5F7012ACAF8DD94DC8957A679D9AE）；`S:\EFI\VistaBoot\Boot\BCD` = 当前 ESP BCD 导出后 default=Vista、displayorder 只留 {default}、{bootmgr} path 指向 VistaBoot（57,344 B，A36FD4DA079B21DB66CD601715BFCA75）；`Boot.sdi` 复制自 ESP（22D9945B…）；`S:\EFI\XORBOOT\xorboot.efi` 改写两处路径指向 VistaBoot（9358B9D4332B5C10F762F803949BB7CB，备份 `.bak_before_vistanative_20261224` = ACE80025…）；`S:\EFI\OC\config.plist` = v11 5C29E8E6C1E5C9FB6C8D94B2CB29BAE9（54,101 B，ocvalidate 通过，Misc->Entries 末尾 `Vista Native`，备份 `.bak_before_v11_20261224` = v9 661327F1…）。`xorboot.xor`（21FF8694…）、`S:\EFI\Microsoft\Boot` 原文件、原 BCD、MBR、G: 均未改。
- Ralink 更正：chris1111 `Wireless-MTUSBLegacy-WIFI` 文档指出 5.0.1.35（TP-Link 构建）没有 2.4GHz 信道表、只认 5GHz；5.0.1.35 History 亦写 "Disable 2.4G band in MAC driver"。我们的 MT7601U（148f:760b）为纯 2.4GHz，5.0.1.35 不适用，已从桌面候选包移除并重打包（install_50135_kext_only.sh 一并删除）。新包 `J:/K: E43A_Ralink_50125_official_EICapitan.zip` 1,222,068 B md5 5A24B0E68CD782D20CD4DE01311A91DA（旧 1,841,044 B 59A0A14C… 作废），只含官方 5.0.1.25 整套 + 安装/回滚脚本；已上传 J:/K: 并回读一致。
- 文档：`docs/30-…md` 重写为完整版（含 v11 部署/回滚、5.0.1.35 排除依据）；README/configs/README 更新。

## 2026-12-24 20:40 — 发现 N: 的 gopfb.sys 损坏（PE 头 128 字节被清零）并修复；RetroLoader 源码/二进制核对

- 目标机仍 8.1 BOOT `20261224062806`（目标机 12:39 HB 21840s，PRI/ALT 0x80002100）。
- 检查 `N:\WINDOWS\System32\drivers\gopfb.sys`：2,560 B md5 `BA55AD21…` SHA256 `6A87EDFC…`，**前 128 字节全 0、无 MZ/PE 头（PE 偏移 -1）**，但大小与官方 v1.0 amd64 `gopfb.sys` 相同（2,560 B md5 `902A9B2B…` SHA256 `779262C6…87894810`，MZ `4D 5A 78 00`、PE@0x78）。docs/26 §2.3 记的 SHA256 正是 779262C6…，说明 12-23 07:46 写 N: 时文件头被清零（离线写入损坏）。→ 这能解释 XP 在 `/VIDEO=GOP` 下黑屏：gopfb 无法作为 PE 驱动加载。
- 已修复：坏文件备份为 `N:\WINDOWS\System32\drivers\gopfb.sys.corrupt_bak_20261224`（2560 B BA55AD21…），用 `/private/tmp/retro/gopfb.sys`（= 官方 v1.0 amd64）覆盖 `N:\WINDOWS\System32\drivers\gopfb.sys`（2560 B 902A9B2B… / SHA256 779262C6…，mtime 12:38:41，头 4D 5A 78 00）。AHCINT.sys/mbrgptnt.sys/vga.sys/vgapnp.sys 的 MZ 头均正常未动。
- RetroLoader 上游核对：ESP BOOTX64.EFI = 上游 v1.0 bin md5 179AAF72…；RLDR 源码 /VIDEO=GOP 走 VBE shim，gopfb 从 C000:0000 的 RLDRGOP 头取帧缓冲；/BOOTLOG 作为 LoadOptions 原样传给内核（它不自己解析）。RLDR.INI 仍 `/VIDEO=GOP /BOOTLOG`（249 B 2CEA019B…，备份 `.bak_before_gop_20261224` = 241 B A2C24CEA…，旧值 VIDEO=AUTO）。
- 待用户重启验证 XP 画面/ntbtlog。

## 2026-12-24 21:05 — 核对 VistaBoot 原生链：Vista 自带 bcdedit 可正确解析独立 BCD；G: winload/字体齐全

- 目标机仍 8.1 BOOT `20261224062806`（目标机 13:02 HB 23235s；21:01 HB 23190s），未重启。
- 用 `cmd /c` 调 `G:\Windows\System32\bcdedit.exe`（6.0.6001.18000）读取 `C:\Windows\Temp\vbcd_test.bin`（`S:\EFI\VistaBoot\Boot\BCD` 的副本）成功：`{bootmgr}` path=`\EFI\VistaBoot\Boot\bootmgfw.efi`，default/displayorder=`{default}`，timeout 3，displaybootmenu Yes。注意 PowerShell 直接调用旧 exe 的 `/store` 会误读系统 store，必须经 `cmd /c`，且 `C:\Windows\Temp\orig_live_bcd_copy.bin` 复制为 0 字节（源 BCD 被占用），未用于判断。
- `bcdedit` 枚举会回写 store：`S:\EFI\VistaBoot\Boot\BCD` 从 `A36FD4DA…`（12:12:38）变为 `45A08C92AB63FE81902BCD173F89C67F`（57,344 B，12:53:02）；已备份 `C:\Windows\Temp\vistaboot_bcd_before_cleanup_20261224.bin`（同 md5）。store 内仍有 8.1/8/7/10/11 及 resume 残留对象，但不在 default/displayorder 引用链，未清理。
- 核对 G:：`winload.efi` 在 `system32` 与 `system32\boot` 均存在（1,078,232 B，6.0.6002.18005，MZ）；`G:\Windows\Boot\EFI\bootmgfw.efi` 6.0.6002.18005；ESP `\EFI\Microsoft\Boot\Fonts\wgl4_boot.ttf` 50,084 B。patched bootmgfw 内除 BCD/bootstat 外仅剩 `\EFI\Microsoft\Boot\Fonts` 未改写，ESP 目录齐全。
- 本轮未改任何引导文件（只读取/枚举 BCD，枚举回写导致 md5 变化），未重启目标机。

## 2026-12-24 21:22 — 复核 Ralink 桌面候选包完整性与 10.11 SIP 设置（无文件改动）

- 目标机仍 8.1 BOOT `20261224062806`（目标机 13:20 HB 24315s，`PRI/ALT 0x80002100` 正常），未重启。
- 解压 `E43A_Ralink_50125_official_EICapitan.zip`（1,222,068 B `5A24B0E6…`）复核：`RaWLAPI.framework` 4 个符号链接完整（指向 `Versions/Current` 与 `A`）；kext 为 Mach-O 64-bit x86_64，Info.plist 版本 5.0.1.25 / `com.Ralink.driver.RT2870USBWirelessDriver`；`WirelessUtility`、`CommandServer` 为 i386；`unzip -tq` 无错误。J: 现装 `S/L/E/RT2870USBWirelessDriver.kext` 为 **5.0.1.28**（可执行文件 1,286,496 B，12-24 14:25 写入），桌面安装脚本会先 kextunload 并备份移走。
- v11 config 的 `csr-active-config`=`0x67`（10.11 常用全关 SIP 值，含 `CSR_ALLOW_UNTRUSTED_KEXTS`），`SecureBootModel=Disabled`；脚本写 `S/L/E`、`/Library/Frameworks` 与 `kextcache` 不会被 SIP 阻挡。
- 本轮未改任何引导/系统文件，仅补记 docs/30 与 CHANGELOG。

## 2026-12-24 21:24 — 检查 OpenCore 文件日志：S:\opencore-*.txt 全为 262144 B 零字节，无诊断价值

- 目标机仍 8.1 BOOT `20261224062806`（13:22 HB 24435s），未重启。
- 发现 S:\ 根目录自 12-17 起有 20 个 `opencore-*.txt`（262,144 B 定长）；最新 `opencore-2026-12-24-062754.txt` 亦全零字节。尽管 v11 config `Misc.Debug.Target=67` 包含 File 位，实际文件日志为空，不能用作启动回溯。已记 docs/30 §4 备注。
- 本轮无文件配置改动。
