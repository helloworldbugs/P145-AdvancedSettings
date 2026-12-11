# 高级设置（2025 款吉利银河星舰 7 车机 Hook 控制台）

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL%20v3-blue.svg)](LICENSE)
[![Gitee](https://img.shields.io/badge/Gitee-magiskalive%2FP145--AdvancedSettings-c71d23)](https://gitee.com/magiskalive/P145-AdvancedSettings)
[![GitHub](https://img.shields.io/badge/GitHub-helloworldbugs%2FP145--AdvancedSettings-181717)](https://github.com/helloworldbugs/P145-AdvancedSettings)

> **许可证**：GNU AGPL-3.0（见 [LICENSE](LICENSE)）
> 衍生作品必须同样以 AGPL-3.0 开源并保留原作者署名；**商业使用请先联系作者获得授权**。
> 作者：**神楽（magiskalive）** · 更新源：[Gitee](https://gitee.com/magiskalive/P145-AdvancedSettings/releases) / [GitHub](https://github.com/helloworldbugs/P145-AdvancedSettings/releases)

**2025 款吉利银河星舰 7**（Flyme Auto / Android 9 / MTK）上自用的一套**系统级工具集**，
把车机改造、调试、监控能力收进一个可视化控制台：

- **Frida Hook** —— 按需改变 App 运行时行为，目标进程重启后自动补挂
- **本机 root 通道** —— 平台签名 + 直连 adbd，不依赖 su / Magisk / 第三方 App
- **常驻守护** —— 前台服务定时巡检，开机自动接管，端口防火墙自动放行
- **可视化面板** —— 状态、性能、命令、更新都在同一块屏上

- 包名：`com.p145.advancedsettings`
- 当前版本：**2.5.0**（versionCode 18，以 `AndroidManifest.xml` 为准）
- APK 体积：约 22 MB（内嵌 frida-inject16 16.7.19，装完即用）
- 目标设备：Android 9（API 28）、1920×1080、density 160、adbd 常驻 root

具体能力见下方「[功能一览](#一功能一览)」，会随版本持续增加。

---

## 一、功能一览

| 功能 | 说明 |
|---|---|
| 屏蔽巡航退出播报 | Hook DuerOS `SpeechManagerImpl.speakTts(String, boolean, int)`，命中「智能巡航已退出」直接 return：不合成、不播放、不抢音频焦点 |
| 音量锁媒体 | 三个入口分别 hook，车机音量键 / 方向盘按键 / 旋钮都只改「媒体组」(group 0) |
| 后台守护 | 前台服务每 N 秒巡检（默认 5s），目标进程重启后自动补挂 hook |
| 开机自启 | 监听 `BOOT_COMPLETED` / `LOCKED_BOOT_COMPLETED` + 车厂广播，开机自动拉起守护并注入 |
| **端口防火墙自愈** | 车机 `setup_eth.sh` 每次开机封 5555，本 App 走 IPv6 回环绕过并定期删规则，外部 adb / scrcpy 直接可用 |
| **性能监控** | 任务管理器风格表格：整机 CPU、内存 PSS、存储已用/总量、上下行实时速率，点表头排序 |
| **命令终端** | Apps 内以 root 执行任意 shell 命令，输出可复制；支持从剪贴板粘贴、自动剥离 `adb shell` 前缀；可配置开机自启脚本 |
| **检查更新** | 读 Gitee 的 `version.json`，有新版直接下载并 `pm install -r` 静默安装 |
| 广播 / 命令文件 | `am broadcast -a com.p145.adv.XXX`，或往 `/data/local/p145adv/cmd` 写一行命令 |
| 状态可视化 | ADB 通道 / Root / Frida 运行时 / 防火墙 / 每个目标进程的注入状态与 PID |
| **内嵌 Frida，装完即用** | APK 自带 `frida-inject16` 16.7.19（51 MB，压缩后 22 MB），首次启动自动解到工作目录，无需手动 push |
| **Frida 冲突检测** | 发现目标进程里已有别人的 agent（如 EVCC 的 frida）只告警、不抢注，避免两套 agent 打架把 DuerOS 打崩 |


**音量组编号**：`0` 媒体 · `1` 通话 · `2` 语音 · `3` 系统提示 · `4` 导航

**三个 hook 点**：

| 入口 | 目标进程 | Hook 的方法 |
|---|---|---|
| 车机音量键 | `com.android.car` | `CarAudioService.getSuggestedAudioUsage()` → 恒返回 1 |
| 方向盘按键 | `com.flyme.auto.keyserver` | `CarAudioManagerWrapper.getCurrentActiveStreamEntity(Context)` → 恒返回媒体实体 |
| 旋钮 | `com.flyme.auto.knobservice` | `CarAudioManager.setGroupVolume(int,int,int)` → 非 0 组改 0 |

---

## 二、它是怎么拿到 root 的（关键设计）

本机 adbd 常驻 root（`adb shell id` → `uid=0`），`ro.adb.secure=0`（免密钥认证），
且 adbd 监听 `:::5555`（含 loopback）。

所以 App 内置了一个**极简 ADB 协议客户端**（`core/AdbClient.java`，约 250 行）：
直接对 `127.0.0.1:5555` 说 ADB 协议（`CNXN → OPEN shell:... → WRTE`），拿到一个 root shell。
**所有操作（部署脚本、`pidof`、注入、kill 进程）都走这条通道**，App 自身不需要 root、不需要 su。

平台签名（`keys/platform.pk8` + `platform.x509.pem`，CN=Android）的意义：
拿到 signature 级权限、后续想扩展 `WRITE_SECURE_SETTINGS` 之类能力不用再折腾授权。

---

## 三、目录结构

```
P145-AdvancedSettings/
├── README.md                 本文件
├── .gitignore                忽略规则（私钥 / 产物 / 临时 / 历史资料）
├── AndroidManifest.xml       清单（targetSdk 25，见下方说明）
├── build.ps1                 一键构建（aapt2 + javac + d8 + apksigner，不用 gradle）
├── src/                      源码（唯一参与编译的代码目录）
│   └── com/p145/advancedsettings/
│       ├── App.java
│       ├── MainActivity.java         界面 + 菜单 + 折叠详情
│       ├── GuardService.java         前台守护服务
│       ├── BootReceiver.java         开机自启
│       ├── CmdReceiver.java          广播入口
│       ├── core/
│       │   ├── AdbClient.java        ADB 协议客户端
│       │   ├── Root.java             root shell 封装
│       │   ├── HookManager.java      部署 / 注入 / 巡检 / 状态
│       │   ├── Commands.java         命令分发（广播与命令文件共用）
│       │   ├── Targets.java          目标进程与脚本定义
│       │   └── Prefs.java            配置
│       └── ui/PillSwitch.java        自绘胶囊开关
├── res/                      布局、颜色、圆角卡片等资源
├── assets/                   注入用的 Frida 脚本（会部署到车机）
│   ├── hook_icc.js
│   └── hook_volume_all.js
├── docs/
│   ├── screenshots/          界面截图
│   └── P145车机改造记录.md   改造全过程技术记录（踩坑、失败方案、日志证据）
├── tools/
│   └── keep-awake.ps1        调试保活（防息屏 / 深睡巡检）
├── reference/                ⚠️ 历史资料（反编译产物/工具链，约 900 MB）
│   ├── README.md             各子目录说明
│   ├── tools/                jadx / apktool / uber-apk-signer
│   ├── icc/ volume/ voice/   三大改造方向的调研产物
│   ├── magisk/ avm/ launcher/ lingshi/ audio/
├── .dsh/skills/              项目需求技能（需求与约束的真相源）
├── keys/                     平台签名材料（⚠️ 私钥，不入库、勿外传）
├── build/                    构建中间产物（不入库，可随手删）
└── dist/advanced-settings.apk  发布副本（不入库）
```

> **`reference/` 不参与构建**：`build.ps1` 只读 `src/`、`res/`、`assets/`、`AndroidManifest.xml`，
> 打出来的 APK 里不会有任何历史资料（实测 28 个条目，零命中）。
> 该目录整体被 `.gitignore` 忽略（体积大 + 多为反编译产物），详见 `reference/README.md`。

> 仓库用本地 git（`main` 分支）。`keys/`、`build/`、`dist/`、`reference/`、`tmp/`、`logs/` 已被 `.gitignore` 排除；
> 需求与不可动的约束记在 `.dsh/skills/project-requirements/SKILL.md`，改动前先读。

> 仓库用本地 git（`main` 分支）。`keys/`、`build/`、`dist/`、`tmp/`、`logs/` 已被 `.gitignore` 排除；
> 需求与不可动的约束记在 `.dsh/skills/project-requirements/SKILL.md`，改动前先读。

---

## 四、构建

### 获取 frida-inject16（首次构建前）

`assets/frida-inject16` 是 **51 MB 的独立 ELF**，不随 git 分发（`.gitignore` 已排除）。
第一次构建前先准备它，三种方式任选：

```powershell
# 方式 1：从 Release 附件下载（推荐）
#   https://gitee.com/magiskalive/P145-AdvancedSettings/releases
#   下载 frida-inject16，放到 assets/ 下

# 方式 2：从已部署的车机拉一份
adb pull /data/local/p145adv/frida-inject16 assets/frida-inject16

# 方式 3：从旧路径复制（如果本机存过）
Copy-Item D:\path\to\frida-inject16 assets\ -Force
```

> ⚠️ **必须用 16.7.19**。Frida 17.x 在这台车机上会让 DuerOS（`com.baidu.che.codriver`）
> 在 `bds-engine` 线程 SIGSEGV —— 表现为语音助手一唤醒就消失（详见技术记录 5.8）。
>
> 缺失时 `build.ps1` 会给出警告但继续构建，打出的 APK 不内嵌 frida，老用户需手动部署。

### 依赖


| 组件 | 版本 / 路径 |
|---|---|
| JDK | 17 |
| Android SDK build-tools | `D:\ARM\Android\Sdk\build-tools\36.0.0` |
| Android platform | `D:\ARM\Android\Sdk\platforms\android-34\android.jar` |

`build.ps1` 里这两个路径是写死的，换机器要改开头几个变量。

### 构建

```powershell
cd D:\project\P145-AdvancedSettings
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
# 产物: build\advanced-settings.apk
```

流程：`aapt2 compile → aapt2 link（-A assets）→ javac → d8 → 追加 classes.dex → zipalign → apksigner（平台签名）`。

### 安装

```powershell
$adb = "D:\ARM\Android\Sdk\platform-tools\adb.exe"
& $adb connect 10.0.0.1:5555
& $adb -s 10.0.0.1:5555 install -r -g .\build\advanced-settings.apk
```

装完在车机**应用列表**里能找到「高级设置」。

---

## 五、使用

### 界面

左侧菜单四类：**概览 / 语音 / 媒体 / 关于**

- **概览**：ADB / Root / Frida 三张状态卡、功能摘要（点击跳转）、后台守护开关与巡检间隔、操作（立即注入 / 重启目标 / 日志）
- **语音 / 媒体**：一张功能卡，短标题 + 开关，点「展开详情」看技术细节（展开状态会记住）
- **关于**：版本信息、广播命令速查（可复制）、最近事件

功能开关关掉时会**自动重启对应目标进程**——因为 hook 一旦注入就常驻，只能靠重启进程卸载。

### 广播命令

```powershell
& $adb -s $d shell "am broadcast -a com.p145.adv.STATUS"     # 查状态
& $adb -s $d shell "am broadcast -a com.p145.adv.INJECT"     # 立即注入
& $adb -s $d shell "am broadcast -a com.p145.adv.START"      # 开守护
& $adb -s $d shell "am broadcast -a com.p145.adv.STOP"       # 停守护
& $adb -s $d shell "am broadcast -a com.p145.adv.ICC_OFF"    # 关语音屏蔽
& $adb -s $d shell "am broadcast -a com.p145.adv.VOL_ON"     # 开音量锁媒体
& $adb -s $d shell "am broadcast -a com.p145.adv.CMD --es cmd status"
```

不受后台限制的显式写法：

```powershell
& $adb -s $d shell "am broadcast -n com.p145.advancedsettings/.CmdReceiver -a com.p145.adv.CMD --es cmd inject"
```

### 命令文件通道（最稳，任何脚本都能用）

```powershell
& $adb -s $d shell "echo vol_off > /data/local/p145adv/cmd"
& $adb -s $d shell "cat /data/local/p145adv/cmd.log"     # 执行历史
```

支持的 cmd：`status` / `inject` / `start` / `stop` / `detach` / `icc_on` / `icc_off` / `vol_on` / `vol_off`

### 车机上的运行时文件

```
/data/local/p145adv/
├── frida-inject16      16.7.19 注入器（53 MB，首启从别处复制或手动放）
├── hook_icc.js         ICC 播报屏蔽
├── hook_volume_all.js  音量锁媒体（按进程名分支）
├── hits.log            hook 命中记录
├── status.json         最新状态（脚本/排障读这个）
├── cmd / cmd.log       命令文件与历史
└── logs/               每个目标的注入器原始输出
```

---

### 开机自启与外部唤醒

**App 自己会尝试自启**（`BootReceiver`）：

除了标准 `BOOT_COMPLETED`，还监听了这台车机可能用的厂商广播 ——
`com.geely.intent.action.SYSTEM_READY / WAKEUP`、`com.ecarx.intent.action.SYSTEM_READY / ACC_ON / IGN_ON / WAKEUP / STR_RESUME / POWER_ON`、
`com.lynkco.intent.action.SYSTEM_READY / WAKEUP / STR_RESUME`、`ecarx.intent.action.power.STRMODE`、
`MY_PACKAGE_REPLACED`、`QUICKBOOT_POWERON` 等。

实测：2026-11-07 20:26 那次车机重启，自启动成功（守护起来、4 个 hook 自动注入）；
但 **11-08 11:36 那次开机没起来**（App 进程 11:39 才由界面启动拉起），说明车机对第三方 App 的开机广播不总是可靠。

**所以推荐加一条外部兜底**（不依赖 App 自己）：

```powershell
am start-foreground-service -n com.p145.advancedsettings/.GuardService
```

**三种拉起方式的区别**（App 关于页里也写了）：

| 方式 | 是不是广播 | 正常状态 | 被强行停止(`stopped=true`) | 弹 UI |
|---|---|---|---|---|
| `am broadcast -a com.p145.adv.START` / `INJECT` | 是 | ✅ | ❌ 广播被丢弃 | 否 |
| `am start-foreground-service -n .../.GuardService` | 不是（直接启动服务） | ✅ | ✅ 还能清掉 stopped | 否 |
| `am start -n .../.MainActivity` | 不是（启动界面） | ✅ | ✅ | 会弹界面 |

这条命令**实测可以突破 `stopped=true`**（被强行停止过的状态）：

| 场景 | 结果 |
|---|---|
| `force-stop` 后 → `am broadcast -a com.p145.adv.START` | ❌ 广播被丢弃，进程不起 |
| `force-stop` 后 → `am start-foreground-service -n .../.GuardService` | ✅ 进程拉起、`stopped` 变 false、守护启动、4/4 注入，**不弹 UI** |

放在 **EVCC** 里（它的 Lua 支持 `shell.exec`）：

```lua
-- 放在 /sdcard/Download/EVCC/scripts/lua/adv_watchdog.lua
--@autostart true
--@name ADV-Watchdog
-- 幂等：服务已在跑时重复执行无副作用
shell.exec("am start-foreground-service -n com.p145.advancedsettings/.GuardService", 15000)
```

**已落地**：EVCC（v3.4.25）自动化模块里建了一条规则 `ADV-Boot` ——
触发器「开机启动」→ 动作「执行Shell/ADB命令」→ 上面那条 `am start-foreground-service`。
2026-11-08 13:25 实测：`force-stop`（stopped=true）后执行该规则，进程被拉起、`stopped` 变 false、4/4 hook 恢复。
想更稳可以再给它加一个「屏幕亮起」触发器，命令幂等，亮屏兜底一次开销可忽略。
这样即使 App 被系统清理、被强行停止，也会在一个周期内自动恢复。

> 反过来：如果你更喜欢"一条命令启动全部"，用 `am broadcast -a com.p145.adv.INJECT` 也可以——
> 它现在会先把守护拉起来（并把守护开关置开），再立刻同步注入所有已开启的功能。

### 性能监控（资源排行）

左侧菜单「性能」页，Windows 任务管理器风格的表格 —— 一屏同时看到四个维度：

| 汇总卡 | 口径 |
|---|---|
| 整机 CPU 使用率 | 直接读 `/proc/stat`：`(Δtotal - Δidle - Δiowait) / Δtotal`，与系统状态栏 / EVCC 同口径 |
| 内存 已用 / 总量 | `/proc/meminfo`：`MemTotal` 与 `MemTotal - MemAvailable` |
| 磁盘 已用 / 总量 | `df -k /data` 的第 2/3 列（分区总量 / 已用） |
| 网络 实时速率 | 两次采样 `/proc/net/dev`（整机，排除 lo）+ `/proc/net/xt_qtaguid/stats`（每 uid），差值 ÷ 1 秒 |

表格列：**应用/进程**（图标 + 应用名）· CPU · 内存 · 磁盘 · 网络。
点任意**表头**按该列排序，再点一次切升/降序（表头显示 `↓` / `↑`）。

数据来源：`assets/perf_collect.sh` 在设备端一条命令采完，App 只做解析 ——
两次 `/proc/*/stat` 采样（间隔 1s）算瞬时 CPU%，绕开 `dumpsys meminfo`（实测单次 7.5s 太慢）。

**口径说明**：

- 列表里的 CPU 是**占整机**百分比（8 核合计 100%），所以各进程加起来会**远小于**顶部整机值 ——
  差额是内核线程、中断、iowait 这些没归到用户进程的 CPU；
- 列表里的磁盘是**应用占用**（APK + `/data/data/<pkg>` 数据目录），系统进程没有包名显示 `—`；
- 网络是**实时速率**（上行/下行两行），1 秒窗口的瞬时值，不平滑；
- 网络按 uid 统计，同一 uid 下的多个进程会显示同一个值；
- 列表里的内存是 **PSS**（`/proc/<pid>/smaps` 求和，与 `dumpsys meminfo` 同口径），
  每 3 次刷新算一次、中间沿用缓存 —— 内存变化慢，这样 CPU 仍能保持 1 秒实时；
- 顶部「内存 已用 / 总量」走系统级 `MemTotal - MemAvailable`，与列表口径不同属正常；
- 应用列约占一半宽度，其余四列等分；字号按车机屏放大（名称 18sp / 数值 17sp / 表头 16sp），一屏约 8 行；
- 收集按钮是自动刷新档位开关：**自动 1 秒 → 2 秒 → 3 秒 → 关闭** 循环，默认 1 秒；
- 显示前 24 个进程（可滚动）。

### 调试时防息屏

车机**不吃** Android 的 `screen_off_timeout`（实测设成 `0` 照样会息屏），熄灭 / 深睡由**车辆电源策略**控制：

- **着车 / ACC ON**：普通息屏，`svc power stayon true` 就能顶住（实测 150 秒不睡）；
- **熄火停放**：进入 **GarageMode**（`GarageModeTimeWindow 600000 ms`，10 分钟窗口），窗口结束直接 **deep sleep**
  —— 实测停一晚，`mLastSleepTime` 到 `mLastWakeTime` 相隔 8 小时，logcat 整个断档。

三种做法，按需选：

```powershell
# ① 最轻：scrcpy 自带参数（等价于 svc power stayon true）
D:\ARM\Android\scrcpy-win64-v5.0.1\scrcpy.exe -s 10.0.0.1:5555 --stay-awake

# ② 手动设一次
adb -s 10.0.0.1:5555 shell "svc power stayon true"

# ③ 长期停放调试：stayon + root 内核 wake_lock（挡住 suspend）
tools\keep-awake.ps1 -WakeLock

# 收工还原
tools\keep-awake.ps1 -Restore
```

> `tools\keep-awake.ps1` 会每 60 秒巡检一次，发现已 Asleep 就 `keyevent WAKEUP`、stayon 掉了就重设，
> `-WakeLock` 额外在 `/sys/power/wake_lock` 持锁。**持锁会耗车机电瓶，长时间停放记得 -Restore。**

## 六、排障

```powershell
# 一眼看状态
& $adb -s $d shell "cat /data/local/p145adv/status.json"

# hook 有没有命中
& $adb -s $d shell "tail -5 /data/local/p145adv/hits.log"
# 正常应看到: <时间戳> CAR usage=media  /  KEY group=0  /  ICC DROP

# 注入器输出
& $adb -s $d shell "cat /data/local/p145adv/logs/icc.log"

# App 日志
& $adb -s $d logcat -d -s P145ADV

# 音量组当前值
& $adb -s $d shell 'for g in 0 1 2 3 4; do echo "g$g=$(settings get global android.car.VOLUME_GROUP/$g)"; done'
```

| 现象 | 处理 |
|---|---|
| 状态卡 ADB 未连接 | 确认 adbd 在跑：`netstat -lntp \| grep 5555` |
| Frida 运行时「缺失」 | 把 `frida-inject16`（16.7.19）放到 `/data/local/p145adv/` 并 `chmod 755` |
| 某个目标「未注入」 | 点「立即注入」；看 `logs/<key>.log` |
| 被强行停止过 | 打开一次 App 即可恢复（`stopped=true` 时广播也收不到） |
| 关开关后 hook 还在 | 正常，关开关会重启目标进程；没重启就是因为进程没被杀掉 |

---

## 七、已知限制 / 注意

1. **依赖 `ro.adb.secure=0`**。如果哪版固件打开 adb 密钥认证，需要给 `AdbClient` 补 RSA 认证（公钥写 `/data/misc/adb/adb_keys`）。
2. **targetSdk 25** 是故意的：Android 8+ 对隐式广播有后台限制，targetSdk 25 才能让 `am broadcast -a ...` 直接送到清单注册的接收器。
3. **Frida 版本敏感**：DuerOS 只能用 **16.7.19 + attach**；17.23.3 注入会在 `bds-engine` 线程 SIGSEGV（表现为「语音助手一唤醒就没了」）。
4. **不要对 App 用「强行停止」**：会被标记 `stopped=true`，广播与开机自启都失效，打开一次 App 才能恢复。
5. 关掉开关后 hook 仍会存活到目标进程重启为止，这不是 bug，是 Frida 的机制。
6. `keys/` 里是**平台签名私钥**，只在本机使用，别提交到公开仓库。

---

## 八、版本历史

| 版本 | 内容 |
|---|---|
| 1.0 | 首版：状态卡、两个功能开关、前台守护、广播 + 命令文件、深色 UI |
| 1.1 | 左侧分类菜单（概览 / 语音播报 / 音量控制 / 工具·广播 / 关于） |
| 1.2 | 菜单收敛为四类（概览 / 语音 / 媒体 / 关于），广播与日志移入关于页 |
| 1.3 | 精简页面：删掉说明卡与占位卡，媒体页标题写完整 |
| 1.4 | 功能卡改成「短标题 + 可展开详情」，展开状态按页记忆 |

> 1.5 / 1.6 两次改动没有单独记档，以 `AndroidManifest.xml` 的版本号为准（当前 1.6 / versionCode 7）。

---

## 九、相关文档

完整的技术记录（踩坑、失败方案、日志证据）在：

```
D:\ARM\Auto\P145车机改造记录.md        第 15 章
```

> 该文档只在本地维护（2026-11-08 起不再往车机 `/sdcard/Download/` 推副本）。

---

## 许可证

本项目采用 **GNU Affero General Public License v3.0**（AGPL-3.0），全文见 [LICENSE](LICENSE)。

简单说三条你必须遵守的：

1. **衍生必须开源** —— 你基于本项目的任何修改、二次分发，都必须继续使用 AGPL-3.0 并公开源码
   （包括把它做成网络服务的情况）；
2. **必须署名** —— 保留原作者的版权声明和项目地址，不能抹掉出处；
3. **商业使用需授权** —— AGPL 本身不禁止商业使用，但其传染性会让商用方也必须开源；
   如果你打算闭源商用，请先联系作者取得商业授权。

```
Copyright (C) 2026 magiskalive (https://gitee.com/magiskalive/P145-AdvancedSettings)

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU Affero General Public License as published
by the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU Affero General Public License for more details.

You should have received a copy of the GNU Affero General Public License
along with this program.  If not, see <https://www.gnu.org/licenses/>.
```
