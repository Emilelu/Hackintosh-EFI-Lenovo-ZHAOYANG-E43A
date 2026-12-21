# 04 · macOS Lion 10.7.3

> **状态说明（2026-12-21 19:35）**：本文是历史记录，部分状态已过时；当前状态以 [README](../README.md) 与 [docs/16](./16-20261221-全硬件驱动v3.md) 为准。

> **2026-12-20**：fsck 根因已定位为 HFS+ 卷头 attributes=0x00200080 缺 unmounted 位 0x100（主/备卷头）；fsck_hfs 与 .real MD5 相同未被掉包。详见 docs/11。


> 分区 p3（20GB，卷名 `Hackintosh`）。Darwin 11.3.0（`xnu-1699.24.23~1/RELEASE_X86_64`）。2026-12-19 00:04:18 启动成功，00:05:32 SSH 22 通。

## 1. 当前状态一览

| 项目 | 状态 | 备注 |
|:---|:---:|:---|
| 启动 | ✅ | `Hackintosh (Lion)` 条目 → `boot.efi`；OpenCore 1.0.8 + OpenDuet |
| 登录/桌面 | ✅ | 用户名 `emilelu`；SSH 22（密码不入库） |
| 有线 en0 | ✅ | BCM57780/NetLink 一系；DHCP |
| 内置 WiFi en1（BCM4315） | ✅ | IO80211Family 310.6；可扫 AP（`airport -s`） |
| USB WiFi en2（RT2870 / MT7601） | 🚫 | RT2870USBWirelessDriver 5.0.1；**Block Disable 后 inactive**，不再卡开机 |
| 背光 | ❌ | AppleBacklight 加载，但无 AppleBacklightDisplay、无 slider |
| 启动时间 | ⚠️ | 约 1 分钟；`InterfaceNamer` 超时（见 4） |
| 关机/重启 | ✅（正常关机时） | 强关后会 fsck 数分钟（见 5） |
| 声卡 | ⚠️ | VoodooHDA（Lion 下曾工作；本仓库未细测） |

## 2. 历史安装与修复

- Lion 是最早装上的 macOS。它装在 p3，20GB；OpenCore 的 `Hackintosh (Lion)` 自定义条目指向 `\System\Library\CoreServices\boot.efi`。
- **WiFi**：内置 BCM4315 用改版 `IO80211Family.kext` 310.6（来自 10.6.8）后 `IO80211Family + AirPortBrcm43xx` 加载，en1 出现；原版备份 `IO80211Family.kext.412bak`。
- **电池**：`AppleACPIBatteryManager.kext.disabled`、`AppleSmartBatteryManager.kext.disabled` 留在 Extensions 里（历史禁用）。
- **GenericBrightness**：这个 kext 在 Lion 上会 panic，已停用；`SSDT-LCD1234.aml`（给内屏加 `_HID LCD1234`）也关掉。

## 3. RT2870 USB WiFi：把 Lion 卡死的真凶

### 症状

选 Lion 后一直转圈，`-v` 屏幕被下面两行反复刷屏：

```
MT=>CntlWaitAuthProc => CNTL - AUTH FAIL, try again...
MT=>SYNC - ScanNextChannel() allocate memory fail, Status=3
```

`system.log` 在 `UserEventAgent` 之后就没有新行；4 分钟后 `spindump` 报 `CGSLookupServerRootPort: Failed to look up the port for "com.apple.windowserver.active"`。也就是 WindowServer 还没起来就被拖死。

### 走过的弯路

1. 先把 `/System/Library/Extensions/RT2870USBWirelessDriver.kext` 改名成 `...kext.disabled_20261218`，旁边还有原本的 `RT2870USBWirelessDriver.kext.bak.1797280123`。
2. 加 `-f` 从磁盘读 kext，试图绕过 kernelcache。
3. **都不稳**：只要开机还是加载旧 kernelcache，MT 刷屏照旧；`kextstat` 里仍能看到 `com.Ralink.driver.RT2870USBWirelessDriver (5.0.1)`。

### 正解：OpenCore Kernel->Block（Disable）

- Bundle ID：`com.Ralink.driver.RT2870USBWirelessDriver`（eclecticlight 的 XProtect 黑名单页有这个名字）。
- config 里加：

```xml
<dict>
  <key>Arch</key><string>Any</string>
  <key>Enabled</key><true/>
  <key>Identifier</key><string>com.Ralink.driver.RT2870USBWirelessDriver</string>
  <key>MinKernel</key><string>11.0.0</string>
  <key>MaxKernel</key><string>11.99.99</string>
  <key>Strategy</key><string>Disable</string>
</dict>
```

- 关键点：
  - **Strategy = Disable**（不是 Exclude）。Disable 让 kmod 启动失败；kext 仍可能在 `kextstat` 里出现，但不会真的接管硬件。
  - **MinKernel/MaxKernel 限定 11.x**，只作用于 Lion，不影响后来的 El Capitan。
  - 改完的文件名要**恢复原名**（按“不改系统文件”的原则），由 Block 负责拦截。
- 结果：00:04:18 启动，00:05:32 SSH 通；`dmesg` 有 35 条 `MT=>` 初始化日志（`LoadAndesFW`、`AsicRFOn` 等），**没有 `AUTH FAIL`、没有 `ScanNextChannel`**；`en2: inactive`。
- 回滚：把该 Block 的 Enabled 置 false（注意 MinKernel 限制）。不需要动任何 kext。

## 4. 60 秒慢启动（未解）

- 症状：20:46 那次成功启动的日志里，`configd[17]: InterfaceNamer: timed out waiting for IOKit to quiesce`，`Busy services:` 下最初有
  `MacBookPro6,1/.../AppleACPIPCI/RP04@1C,3`（BCM4315 内置 WiFi 的父总线），后来只剩 `MacBookPro6,1 [112789, 4519387380 ms]`。
- 从 20:46:06 boot 到 20:48:08 loginwindow，正好 ~2 分钟：其中 60 秒是 `InterfaceNamer` 等待，另有一次 fsck。
- 试过：
  - `kextcache -system-caches` 重建系统缓存（消除 `KextIdentifiers.plist.gz is out of date`）→ **未生效**。
  - `SSDT-WIFI-DISABLE.aml`（禁 BCM4315 设备）在 config 里 Enabled=true，但 00:04 boot 从 00:04:18 到 SSH 00:05:32 仍 ~74 秒，**没有证明修好**；该 SSDT 是否真正除掉了设备也未核对。
  - 换 SMBIOS 等还没试。
- 仍待查：`/var/log/system.log` 中 `InterfaceNamer` 段落（每次开机的时间点）、是否真是 IOKit quiesce 的 60 秒硬等待，还是其它服务拖的。

## 5. 背光：AppleBacklight 有、AppleBacklightDisplay 无

### 现象
- 10.7.3 能启动、能调音量等，但**屏幕亮度没有滑块**，`AppleBacklight` 能匹配 `PNLF`（IONameMatched PNLF）。
- 20:46 的 ioreg：`IODisplayConnectFlags=0x4184`，`AppleDisplayType=2`，`AppleSense=1854`，屏幕分辨率 1280×800@100Hz（当时 Display Asleep Yes）。
- `AppleDisplay`（score 2000）赢了，`AppleBacklightDisplay` 没认领 display0。

### 反汇编结论
- IOGraphicsFamily 2.3.2（x86_64 slice）里 `AppleBacklightDisplay::probe`（@0x1c1c）条件：
  1. `gIOFBHaveBacklight != 0`
  2. `IODisplay::probe` 返回 this
  3. 对每个 connection：`getAttributeForConnection(i,'flgs')==0`；`flags & 0x800 (kIOConnectionBuiltIn)`；`getAppleSense` 的 displayType ∈ {2,14,20}（mask 0x104004）
- 本机 `flags=0x4184` 不含 0x800 → 失败。
- 因此曾直接在 `/System/Library/Extensions/IOGraphicsFamily.kext/IOGraphicsFamily` 的 x86_64 slice 文件偏移 `0x2ca1` 把 `74 2b`（je 0x1cce）改成 `90 90`（跳过 BuiltIn 判断），并重建 kextcache。
- **后来已恢复原版**：`IOGraphicsFamily` 原版 md5 `FE17D7A5A36345C5218EBA700B2DD6A3`；打补丁版备份 `IOGraphicsFamily.bak_patched`，md5 `6209C06CCE9ABF658E4653B25AA50954`（616,724 字节）。
- **教训：不要重蹈文件补丁。** 未来如果要重试背光，请用 OpenCore `Kernel->Patch` 对 `IOGraphicsFamily` 做同等的 2 字节补丁（注意 x86_64 slice / 文件偏移与内存地址的换算），并在 config 里留注释和可开关的 Enabled。

### 当前结论
- 背光问题**未解决**；`SSDT-PNLF` 还在，也加载了 AppleBacklight，但缺 AppleBacklightDisplay（是否还会因该 class 缺失导致别的问题，未证）。
- 以前修改过的 IOGraphicsFamily 已被回滚，Lion 可正常启动。

## 6. fsck_hfs 与强关

- 只要不是正常关机（长按/断电/kernel panic），下次启动 boot.efi 前会跑一次只读 fsck，20GB 卷要数分钟。日志 `/var/log/fsck_hfs.log` 里能见到多次：

```
/dev/rdisk0s3: fsck_hfs run at Sat Dec 19 00:04:19 2026
/dev/rdisk0s3: ** Root file system
   Executing fsck_hfs (version diskdev_cmds-540.1~25).
```

- 曾发现存在 `/sbin/fsck_hfs` 与 `/sbin/fsck_hfs.real`（两者都是 516928B 的 Mach-O universal）。如果要“绕过 fsck”，必须先把 wrapper 线索核对清楚（本仓库没有继续做）。
- **别在 fsck 时强行关机**；等它跑完。如果是在 Lion 里正常 `sudo shutdown -r now`，下一轮通常不需要 fsck。
- 另：曾有过排查慢启动时替换 `/sbin/fsck_hfs` 的记录，恢复状态未彻底核实——解冻后先 `ls -l /sbin/fsck_hfs*` 并用 `file` 检查。

## 7. Lion 的正常关机/重启

- 正常路径：SSH `/Users/emilelu` → `echo <password> | sudo -S shutdown -r now`（密码不入库）。系统会正常发 shutdown 通知并重启。
- 若 SSH 在注销过程中卡住（banner 能回、认证超时）→ 只能强关。

## 8. 未完成清单（详见 08）

- [ ] 60 秒慢启动的原因和修复
- [ ] 背光：用 OC `Kernel->Patch` 重试 `IOGraphicsFamily`，或找更正统的 AppleBacklightDisplay 方案
- [ ] fsck 每次出现的原因（是否只是强关；若正常关机仍跑，查卷/日志）
- [ ] 重启卡在注销阶段（22:02 那次的 sshd banner 能通、认证超时）
- [ ] 睡眠/WOL（S5 无效）未测
