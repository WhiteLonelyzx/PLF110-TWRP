# ColorOS 17 fastboot 锁死 与 “MTK 刷不了第三方 TWRP” 调研及对策

> 调研日期：2026-12-31。适用设备：一加 Ace 5 竞速版 PLF110（代号 op60f9l1 / subaru，天玑 9400e / MT6989T_e，A/B，vendor_boot v4，无独立 recovery 分区）。
> 关联文档：`02-适配记录.md`（构建/镜像/验证）、`E:\PLF110-TWRP适配\08-一键刷入工具\README-使用说明.md`（工具用法）。

---

## 0. 结论摘要（TL;DR）

1. **ColorOS 17 进不去经典 fastboot 是官方引导层的授权拦截，不是硬件坏了。**
   - 一加 13/13T（高通）的 `abl` 逆向及社区实测：ColorOS 16 内测版以 `ecdt` 类型 `Beta` 拦截（`NOT ALLOW fastboot when special version!` → 重启）；ColorOS 16 正式版写回 `Normal` 恢复；ColorOS 17 起改为 **`ocdt` 中 `osig` 项目号白名单 + `reserve` 分区 RSA 设备授权记录** 双重校验，未通过即 `fastboot_unlock_verify error and reboot`（重启码 0x3E），表现就是 Fastboot Mode 一闪而过并回到系统。
   - PLF110 是联发科平台（分区表里是 `preloader` + `lk`，没有高通 `abl`），无法直接套用 abl 的逆向结论；但社区与本机此前的实测现象一致：**ColorOS 17 只保留用户态 fastbootd**，经典 bootloader fastboot 不可用。本轮未对 PLF110 的 `lk.img` 做逆向（不改引导，避免引入额外风险）。
2. **fastbootd 仍然可用且能刷 `vendor_boot`**：系统能正常开机且 BL 已解锁时，`adb reboot fastboot` 进入 fastbootd（`fastboot getvar is-userspace` 返回 `yes`），`fastboot flash vendor_boot_a <img>` 可正常写入。本项目的**一键刷入工具全部走 fastbootd**。
3. **红线**：不要在系统起不来时执行 `fastboot reboot fastboot`——2026-10-02 本机事故并不是熔断/ARB，而是系统完全损坏时仍尝试进入 fastbootd，导致每次重启都尝试进 fastbootd 而无法进入、反复重启；系统起不来时先恢复系统，不要改引导模式。另不建议降级/替换 `lk`、`preloader` 或刷旧整包（PLF110 为 MTK，无公开 DA；同机参考项目 YARP 也没有“熔断”说法或验证过引导降级路径）；不要回锁 BL。
4. **“MTK 天生刷不了第三方 TWRP” 是被旧经验放大的误解**，真正门槛是 10 项工程约束（见第 3 节）：vendor_boot v4 双 fragment、platform 内核模块与 OTA 强绑定、AVB footer 参数、Trustonic TEE + KeyMint 3 AIDL 解密、A/B、无公开 DA 导致救砖门槛高、社区旧设备树/旧 TWRP 基线无法解密 ColorOS 16/17 的 /data 等。本项目已逐项处理，14 个固件版本全部 `VERIFY_OK`，并通过 qemu-user 深度启动验证；剩余仅真机显示/触控/震动/解密耗时等待验收项。
5. **固件覆盖**：PLF110 官方已知共 20 个全量版本，本轮已收集并适配 **14 个**（ColorOS 15 全部 8 个、ColorOS 17 全部 2 个、ColorOS 16 的 4 个，其中 16.0.7.200 来自本机分区备份），剩余 6 个 ColorOS 16 中间版本暂无本地全量包，工具与脚本支持自助适配（见第 4 节与 `tools\README-自助适配新固件.md`）。
6. **一键刷入工具**已落地在 `E:\PLF110-TWRP适配\08-一键刷入工具\`：含 14 份 TWRP 镜像 + 14 份原厂回滚镜像 + adb/fastboot + Google/OPPO/MTK 驱动包 + 手动 WinUSB 绑定说明 + 自动识别/哈希校验/槽位限定/回滚/诊断，自检 27/27 通过。

---

## 1. ColorOS 17 fastboot 锁死：证据链

### 1.1 官方政策背景

- 2025-08：一加宣布 ColorOS 16 调整 Bootloader 解锁方式，需申请「深度测试」，无需答题。
- 2026-07-24：一加发布《深度测试调整公告 & QA》，把“升级至 ColorOS 17 及以上版本的机型”纳入深度测试申请范围，并加严条件（账号注册满 60 天、实名人脸认证、本机连续登录 7 天、同一实名 30 天内无申请记录、一年解锁不超过 4 台等）；2026-12-17 公告再次更新。
- 结论：官方引导层把“进入经典 fastboot / 解锁能力”从“出厂项目白名单”收窄为**逐设备的授权记录**（深度测试审核通过后写入），不再是刷个旧 abl 就能任意解锁的时代。

### 1.2 引导层逻辑（高通 abl 逆向，酷安 TwrpAoe）

来源：《ColorOS16到17：关于一加 Fastboot 的一些疑难解答》（一加 13，2026-12 访问）：

- **ColorOS 16 内测版**：OTA 写入 `ecdt` 记录（类型字段 `Beta`，已签名）；`abl` 验签成功且类型为 Beta → 打印 `NOT ALLOW fastboot when special version!` → 返回非 0 → 走 `fastboot_unlock_verify error and reboot` → 调用 `sub_3B0FC(0x3E)` 重启，阻止进入 Fastboot。
- **ColorOS 16 正式版**：`ecdt` 类型写回 `Normal`，跳过特殊版本拦截 → Fastboot 恢复（与当年用户实测一致）。
- **ColorOS 17 内测/正式版**：正式版不再是“Beta 类型”问题，而是：
  1. `abl` 读取 `ocdt` 里的 `osig`（已签名记录），补入板级序列号与平台信息，验签后取出**项目号**（例：国行一加 13 为 23821）；
  2. ColorOS 16 的 `abl` 用项目号查静态白名单（命中即 `ALLOW fastboot when in prj whitelist!`）；
  3. ColorOS 17 首个正式版中，同一项目号**不再命中白名单** → 进入 `not in export whitelist` 分支 → 继续做**设备授权检查**：从 **`reserve` 分区**读取授权记录，核对**序列号是否与本机一致**、检查权限/机型等记录格式，并做 **RSA 验签**；
  4. 验证通过返回 0；任一步失败 → `fastboot_unlock_verify error and reboot` → `sub_3B840(0x3E)` 重启，**阻止进入 Fastboot**。
- 因此 ColorOS 17 下：未获授权（没有有效 `reserve` 记录）→ 按组合键/`adb reboot bootloader` 都会“Fastboot Mode 一闪而过回系统”。

### 1.3 社区实测与修复经验（旁证）

- **一加 13T（PKX110，ColorOS 17.0.0.104，2026-11-02 实测）**：升级 ColorOS 17 后所有进 Bootloader 方式失效，屏幕 Fastboot Mode 一闪而过回系统；fastbootd 仍可进；`fastboot flashing lock` 在 fastbootd 报 `Unrecognized command`；结论是 **ColorOS 17 的 abl 关了 classic fastboot，只保留 fastbootd**。其恢复经典 fastboot 的实测方法是：**在 fastbootd 下把同机型对应版本的旧版 `abl.img` 刷入单槽（`fastboot flash abl_a abl.img`）**——注意这仅适用于**高通平台**、需 BL 已解锁，且该教程强调必须使用同机型/同区域的正确版本 abl；与 PLF110（MTK）无关，不能照搬。
- **DroidWin（2026-10-28）**：ColorOS 17 用户（一加 13 系列 PJZ110 等）无法通过 `adb reboot bootloader` 或按键进入 Fastboot；根因同样是 `abl`；解决方法是获取**同机型/同区域**的旧版 `abl.img`，通过 `adb reboot fastboot` 进入 **fastbootd** 后用 `fastboot flash abl_a/abl_b abl.img` 写入，重启后 `adb reboot bootloader` 恢复。前提也是 BL 已解锁（ColorOS 17 锁 BL 无法进 Fastboot，就无法解锁）。
- **对 PLF110 的映射**：PLF110 没有 `abl` 分区（原厂全分区列表为 `preloader_raw`、`lk_a/lk_b`、`boot/init_boot/vendor_boot/dtbo/vbmeta` 等），因此上述 `abl` 降级教程**不能照抄**；PLF110 的引导是 MTK `lk`，是否可用旧版 `lk.img` 恢复经典 fastboot **没有公开验证案例**（同机参考项目 YARP 也没有此做法或任何“熔断/ARB”说法）。**结论：PLF110 上不要尝试降级/替换 lk、preloader，统一使用 fastbootd 刷 vendor_boot。**

### 1.4 fastbootd 依然可用的依据

- 一加 13T 实测（B 站 opus 1265796208722444295）：ColorOS 17 “只保留 fastbootd”。
- DroidWin：先 `adb reboot fastboot` 进 fastbootd，再刷分区是修复步骤。
- 本项目此前移植包的线刷脚本（`D:\一加ACE5竞速版刷机资料\PLF110_ColorOS17_修复版_v1\线刷\刷机.ps1`）在 ColorOS 17 上正是使用 `adb reboot fastboot` + `fastboot flash ...`；该机日常即运行于 ColorOS 17。
- 本工具将用 `fastboot getvar is-userspace` 校验（`yes` 表示 fastbootd；`no` 表示经典 bootloader fastboot）。

### 1.5 风险管理（必须遵守）

| 禁止操作 | 原因 |
|---|---|
| 系统无法开机时执行 `fastboot reboot fastboot` | 2026-10-02 本机历史事故的真实原因：系统完全损坏时仍尝试进入 fastbootd，导致每次重启都尝试进 fastbootd 而无法进入、反复重启（**不是熔断/ARB**）；最终靠恢复/授权渠道修复 |
| 降级/替换 `lk`、`preloader`、刷旧整包 | 同机参考项目 YARP 与本项目均**没有“ARB/熔断”说法**，也未验证过引导降级路径；PLF110 为 MTK 平台，无公开 DA/底层工具，刷坏引导风险高且难自救。本项目只替换 `vendor_boot` |
| 刷 `vendor_boot` 之外的任何分区 | 本项目只替换 recovery fragment，不需要主动修改 `vbmeta/boot/init_boot/lk/preloader`；但若设备仍是原厂 vbmeta（未关闭 AVB 校验），需先按同机 YARP 经验执行 `fastboot --disable-verity --disable-verification flash vbmeta`，否则可能正常系统无法启动 |
| 刷入后 `fastboot flashing lock` 回锁 | 回锁校验全部分区并清空数据；解锁状态是 fastbootd 刷写前提 |
| 在 BL 仍锁定时尝试刷写 | ColorOS 17 下经典 fastboot 不可用 → 无法 `fastboot flashing unlock`；只能走官方深度测试/授权或售后 |

### 1.6 勘误（2026-12-31 用户纠错）

本文件早期版本曾写“PLF110 自 ColorOS 16.0.3.500 起触发 ARB eFuse，刷低版本会永久熔断硬砖”，**该说法错误，已全部删除**：

- 同机参考项目（YARP，PLF110）**没有熔断/ARB 的说法**；
- 2026-10-02 事故的真实原因：**系统完全损坏的情况下尝试进入 fastbootd，导致每次重启都尝试进入 fastbootd 而无法进入，从而反复重启**——是启动流程/引导参数层面的反复重启，**不是硬件熔断反应**；
- 保留下来的正确注意事项：系统起不来时不要执行 `fastboot reboot fastboot`；不要把降级引导当作恢复手段；刷机只替换 `vendor_boot`，并优先保证系统可正常开机。

**如果 BL 当前是锁定状态**：本工具会直接拦截并提示。ColorOS 17 下需先通过一加官方「深度测试」申请（APK 已打包在 `08-一键刷入工具\docs\DeepTesting-官方深度测试APK.apk`，条件见官方公告），审核通过后设备会获得授权记录，引导层才允许进入相关模式/解锁；或走官方售后。

---

## 2. 一键刷入工具如何落地上述对策

落点：`E:\PLF110-TWRP适配\08-一键刷入工具\`（详见 `README-使用说明.md`）。

1. **只走 fastbootd**：`adb reboot fastboot` → 轮询 `fastboot devices`（最多 90 秒）→ 打印 `is-userspace` 结果（yes=fastbootd；no=经典 fastboot 也兼容但会提示）。
2. **严格机型/版本/内核匹配**：读取 `ro.product.device`、`ro.build.display.id`（如 `PLF110_17.0.1.200(CN01)`）、`uname -r`、`ro.boot.slot_suffix`，精确匹配 `manifest.csv`；未精确匹配时仅在同内核**唯一**候选时要求二次确认，多个候选必须手动选择，无匹配直接停止并给出自助适配指引。
3. **安全拦截**：`ro.boot.flash.locked=1` 或 `verifiedbootstate=green`（且非明确解锁）→ 禁止刷入；机型代号不在 `OP60F9L1/op60f9l1/PLK110/PLF110/subaru` → 禁止刷入。
4. **只写当前槽**：`fastboot flash vendor_boot_<slot>`，不 `--slot=all`、不碰其它分区。
5. **哈希校验**：镜像大小必须 64 MiB 且 SHA256 与 `manifest.csv`/`.sha256` 一致，否则中止。
6. **刷前备份**：若 `su` 可用，尝试 `exec-out` dd 当前 `vendor_boot_<slot>` 到 `logs\backup_*.img`（校验 64 MiB）；无 root 时跳过，回滚依赖 `stock\` 原厂镜像。
7. **一键回滚**：按当前固件匹配 `stock\vendor_boot-<fw>.img` 刷回。
8. **驱动随包**：Google USB Driver r13（官方签名）+ OPPO USB Driver V4.0.1.6 + MTK USB All V1.0.8 + 社区备用 fastboot_driver_64.exe（不自动运行）+ 手动 WinUSB 绑定说明（针对 ColorOS 17 fastbootd 的 `0E8D:201C`）。
9. **日志**：交互会话自动 `Start-Transcript` 到 `logs\session_*.log`。

---

## 3. “MTK 刷不了第三方 TWRP” 逐条拆解

| # | 现实约束 | 为什么会被认为“刷不了” | 本项目对策 / 现状 |
|---|---|---|---|
| 1 | **无独立 recovery 分区**，recovery 在 `vendor_boot` 的 type-2 fragment（v4） | 高通时代 `recovery.img` 刷 recovery 分区的套路完全失效；把 recovery.img 刷进 vendor_boot 直接不开机 | 设备树用 `BOARD_MOVE_RECOVERY_RESOURCES_TO_VENDOR_BOOT` + `BOARD_INCLUDE_RECOVERY_RAMDISK_IN_VENDOR_BOOT` 构建 v4 vendor_boot；`pack_vendor_boot.py --mode cross` 只替换 type-2 fragment |
| 2 | **platform fragment 与 OTA 强绑定**（`lib/modules/*.ko` 需与内核 vermagic 一致、DTB 必须原厂 dt_table、first_stage fstab） | 通用 TWRP 包缺少本机模块/DTB，或混用不同版本模块 → 内核 panic/黑屏/触控失效 | cross 模式**保留每个固件原厂的 platform fragment（裁剪为模块+fstab）、DTB、bootconfig、cmdline、header 几何**；14 个固件逐版本打包 |
| 3 | **AVB 2.0**：原厂 vendor_boot 为 unsigned hash footer（NONE），含 salt/fingerprint/vbmeta | 重打包后 AVB footer 参数不对、大小不对（分区 64 MiB）→ 引导拒绝或分区溢出 | 用原厂 salt/fingerprint/分区大小执行 `avbtool add_hash_footer --algorithm NONE`；`verify_vendor_boot.py` 逐字段核对 salt/fingerprint/digest/original_image_size/vbmeta，14/14 通过 |
| 4 | **64 MiB 分区上限** | platform（42MB）+ recovery fragment（13MB）在裁剪不当时逻辑镜像 ~65.7MB → 超出，无法启动/刷入 | 裁剪 platform 到必需模块集（约 11.7MB 压缩），全部 14 份逻辑镜像 61.1–62.86MB < 64MB；打包器内置 64,000,000 B 上限保护 |
| 5 | **FBE/KeyMint 3 解密**：ColorOS 16/17 用 AIDL KeyMint + Trustonic TEE + metadata 加密 | 旧 TWRP（android-12.1/14.1 基线）无 KeyMint 3 AIDL 支持，进 TWRP 解不了 /data，被评价“刷了也没用” | 基座改为 TWRP-Test `twrp-16.0`（Android 16 基线，KeyMint 3/metadata 解密）；设备树内置 Trustonic HAL、mcRegistry、`trustonic_start.sh`、otacerts；`DecryptData()` 前轮询 `sys.op60f9l1.tee_ready=1` 等 KeyMint/Gatekeeper/keystore2 就绪 |
| 6 | **经典 UI 被上游删除**（2026-10-24 起只留 LVGL GUI2） | 想要原版 3.7.1 界面只能用旧基线，但旧基线又无法解密新系统 | 固定 `bootable/recovery` 至 `e3b5be4f`（删经典 UI 前最后提交），`twrp.cpp` 强制 `GUI2_EXIT_TO_LEGACY`，同时仍链接 GUI2 代码保证依赖完整；qemu-user 实测输出 `Starting TWRP 3.7.1_16-op60f9l1...`、`Starting the UI...` |
| 7 | **A/B 双槽** | 只刷 `vendor_boot_a` 而系统在 b 槽、或用了另一槽/另一版本镜像 → 不进 TWRP | 工具读取 `ro.boot.slot_suffix`，只刷 `vendor_boot_<slot>`；14 个固件镜像按内核/版本匹配；未匹配即停止 |
| 8 | **MTK 救砖门槛极高**（BROM/Preloader + SLA/DAA/DA 认证、无公开 DA） | 一旦刷坏无法像高通 9008 那样自助救砖 → 玩家口口相传“MTK 别刷 TWRP” | 只写 vendor_boot（不碰引导/分区表）；强制 BL 解锁检查与哈希校验；原厂回滚镜像随工具；文档明确禁止在系统起不来时 `fastboot reboot fastboot` |
| 9 | **个别机型驱动/设备节点差异**（如 LED 马达驱动、显示/touch） | 通用 TWRP 不驱动本机马达/触控，体验差 | 经典界面震动改走 `/sys/class/leds/vibrator/brightness`（`twrpminui/events.cpp`，默认 80/40/160）；沿用 YARP 已验证的触控/显示配置与 `mediatek-drm.ko`；MTP 默认关避免 USB 异常 |
| 10 | **fastboot 入口与驱动**：ColorOS 17 锁 classic fastboot；fastbootd 下枚举 `0E8D:201C` 且 Windows 无默认 WinUSB | 进不去 fastboot / `fastboot devices` 为空 → 以为“MTK 不能刷” | 统一走 fastbootd；工具附驱动三件套 + 手动绑定系统 WinUSB 说明 |

**结论**：不是“MTK 天生刷不了 TWRP”，而是新平台把“高通旧套路”全部堵死：必须有一套与 vendor_boot v4 / GKI / TEE / AVB / A/B 匹配的完整方案。本项目就是这套方案在 PLF110 上的实现，并已做到 14 个固件版本全适配、全部独立验证通过、在 qemu-user 下进入 TWRP 真实启动路径。剩余未验证项仅为真机屏幕/触控/震动强度/TEE 解密耗时等体验参数。

---

## 4. 固件包 / 内核包：收集范围与全适配结果

### 4.1 PLF110 官方全量版本清单（20 个）与本项目覆盖（14 个）

来源：本机资料 `D:\一加ACE5竞速版刷机资料\02-官方ROM索引\官方ROM全量包版本档案.md`（实抓 daxiaamu / 一加社区，2026-09-22）、`E:\PLF110-固件包\`（2026-09-25 收集）、`E:\PLF110-TWRP适配\07-原厂镜像\stock\`、本机手机分区备份（2026-10-01）、daxiaamu PLF110 页面（2026-12-31 复核，最新为 17.0.1.200 / F.39）。

| 系统 | 版本 | 内核 | 原厂 vendor_boot 来源 | TWRP 镜像 |
|---|---|---|---|---|
| ColorOS 15 | 15.0.2.104 | 6.1.115 | `07-原厂镜像/stock/vendor_boot-15.0.2.104.img` | ✅ |
| ColorOS 15 | 15.0.2.206 | 6.1.115 | `E:\PLF110-固件包\ColorOS15-15.0.2.206-A.20\img\vendor_boot.img` | ✅ |
| ColorOS 15 | 15.0.2.303 | 6.1.115 | `…ColorOS15-15.0.2.303-A.17…` | ✅ |
| ColorOS 15 | 15.0.2.305 | 6.1.115 | `…ColorOS15-15.0.2.305-A.18…` | ✅ |
| ColorOS 15 | 15.0.2.306 | 6.1.115 | `…ColorOS15-15.0.2.306-A.21…`（与 206 字节相同） | ✅ |
| ColorOS 15 | 15.0.2.410 | 6.1.115 | `…ColorOS15-15.0.2.410-A.23…` | ✅ |
| ColorOS 15 | 15.0.2.501 | 6.1.115 | `…ColorOS15-15.0.2.501-A.25…` | ✅ |
| ColorOS 15 | 15.0.2.600 | 6.1.115 | `…ColorOS15-15.0.2.600-A.26…` | ✅ |
| ColorOS 16 | 16.0.0.203 | 6.1.134 | `07-原厂镜像/stock/vendor_boot-16.0.0.203.img` | ✅ |
| ColorOS 16 | 16.0.7.200 | 6.1.134 | **本机手机分区备份** `手机分区备份-20261001-full\vendor_boot_b.img`（`bootbak` 记录 slot_b=16.0.7.200、内核 6.1.134-gdc14497d，probe 结果 vermagic 6.1.134 吻合） | ✅ |
| ColorOS 16 | 16.0.8.302 | 6.1.157 | `07-原厂镜像/stock/vendor_boot-16.0.8.302.img` | ✅ |
| ColorOS 16 | 16.0.10.501 | 6.1.157 | `E:\PLF110-固件包\ColorOS16-16.0.10.501-C.66\img\vendor_boot.img`（与手机备份 vendor_boot_a 哈希一致） | ✅ |
| ColorOS 17 | 17.0.0.101 | 6.1.157 | `07-原厂镜像/stock/vendor_boot-17.0.0.101.img` | ✅ |
| ColorOS 17 | 17.0.1.200 | 6.1.172 | `07-原厂镜像/stock/vendor_boot-17.0.1.200.img` | ✅ |
| ColorOS 16 | 16.0.1.300 | — | 未找到本地/公开直链全量包 | ❌ 待补 |
| ColorOS 16 | 16.0.2.401 | — | 同上 | ❌ 待补 |
| ColorOS 16 | 16.0.3.500 | — | 同上 | ❌ 待补 |
| ColorOS 16 | 16.0.5.701 | — | 同上 | ❌ 待补 |
| ColorOS 16 | 16.0.8.301 | — | 同上 | ❌ 待补 |
| ColorOS 16 | 16.0.9.402 | — | 同上（daxiaamu 有目录但仅网盘） | ❌ 待补 |

- 说明：`E:\PLF110-固件包\ColorOS17-17.0.0.101-F.37` 的 `img/`、`ko/` 目录为空；17.0.0.101 与 17.0.1.200 已由 `07-原厂镜像/stock/` 覆盖。
- `07-原厂镜像/stock/SHA256SUMS.txt` 记录了 14 个原厂 vendor_boot 的 SHA256。
- 新发现的 8 个版本（15.0.2.206/303/305/306/410/501/600、16.0.10.501）+ 备份中的 16.0.7.200，均已按第 5 节验证 14/14 `VERIFY_OK`。
- 15.0.2.206 与 15.0.2.306 的原厂 vendor_boot 字节完全一致，因此两者打包出的 TWRP 镜像 SHA256 相同（`9d710e31…`），属正常。
- 未覆盖的 6 个 ColorOS 16 中间版本：官方全量包早期公开直链来自 daxiaamu（存档记录 2026-09-22 抓取时 httpx 下载均返回 404/需登录网盘），网盘无法无人值守下载；已提供自助适配流程（工具 `tools\README-自助适配新固件.md`），拿到任一版本全量包或手机提取的 vendor_boot 后 1 分钟即可生成对应镜像。

### 4.2 内核包 / 内核源码

- 官方 GPL 内核源码：<https://github.com/OnePlusOSS/android_kernel_oneplus_mt6989>，分支 `oneplus/mt6989_v_15.0.2_ace5_race`（Android 15）与 `oneplus/mt6989_b_16.0.0_ace5_race`（Android 16）；MT6989（天玑 9400e）而非 MT6991（那是 Ace 5 至尊版的平台）。
- 官方 vendor 模块 + 设备树仓库：`OnePlusOSS/android_kernel_modules_and_devicetree_oneplus_mt6989`。
- 第三方内核（KernelSU-Next + SUSFS）：<https://github.com/WildKernels/OnePlus_KernelSU_SUSFS/releases>，资产 `AK3_OP-ACE-5-RACE_*`。
- 与 TWRP 关系：TWRP 镜像本身不重编内核，**但 vendor_boot platform fragment 中的内核模块必须与该版本内核 vermagic 一致**，因此我们按官方各版本 vendor_boot 内的模块/vermagic 逐一适配；第三方内核（KernelSU/SUSFS）通常由 AnyKernel3 修改原厂 boot/init_boot，不改变 vendor_boot platform 模块基线（同一内核小版本下兼容），但刷第三方内核后如出现 recovery 异常，请先回滚内核再判断 TWRP 问题。

### 4.3 14 份最终镜像一览（全部 `VERIFY_OK`）

| 固件 | 内核 | 逻辑镜像大小 (B) | 原厂 AVB salt | SHA256 |
|---|---|---|---|---|
| 15.0.2.104 | 6.1.115 | 61,145,088 | `284eec17dabb33862311b4d9927709c9` | `b0c8cc327ffdc2cdcc22fc6fbb9ab7dc0ee47a3450de22dcd27bdc537f3cefc1` |
| 15.0.2.206 | 6.1.115 | 61,173,760 | `c40add16576ca40fc8f22b55dc114333` | `9d710e31f14db592a6656835eee6f762bd9a67d4b49fd572a853ffd1e5e60044` |
| 15.0.2.303 | 6.1.115 | 61,173,760 | `7c365787b2ca47a6090e87d7e97f8799` | `341633e57dae7fd9f5e0e31b548a47b9c792db3e15e820fa4f5efb2852598b5c` |
| 15.0.2.305 | 6.1.115 | 61,173,760 | `3f4e5ac980c96362ea9e34624c6aef43` | `29ccf07aa41815f97f20e4066b44b7b0497ca78e5b7bb0baade071e584b0cfdc` |
| 15.0.2.306 | 6.1.115 | 61,173,760 | `c40add16576ca40fc8f22b55dc114333` | `9d710e31f14db592a6656835eee6f762bd9a67d4b49fd572a853ffd1e5e60044` |
| 15.0.2.410 | 6.1.115 | 61,534,208 | `211e48b9d9d27798ee699bc33b3f3dc4` | `c126eb1e57f8cbd1178bdcd7409b5c643ac11ba016dc6507b45a33254b5d5e43` |
| 15.0.2.501 | 6.1.115 | 61,550,592 | `1dfb8b0e343c04b032371176b04bc7a4` | `e89eee9db5bd4feee74451ab27939645e491157f8282f2bd35073f9f9dc693d6` |
| 15.0.2.600 | 6.1.115 | 61,562,880 | `964f4512e26c3aeb06e637ece53bcd70` | `821a96262fce7eea85edaa990051b373b0003d0807f93a96b1354f1970f0dd69` |
| 16.0.0.203 | 6.1.134 | 61,775,872 | `1efac9fa19a6fcbbb16d1faf5fddd42f` | `df362af5a636977080a2d87465481f943e370d533f9a9148c851505f189e9c7f` |
| 16.0.7.200 | 6.1.134 | 62,267,392 | `5d28c47a014d99e3ab33e161d4b1a0dc` | `59d0a9e2aa45e276e3b90ecc08d1c63343b64a304e905724664f5480783a1f4d` |
| 16.0.8.302 | 6.1.157 | 62,271,488 | `36166059c739cc01a04302349ca6d698` | `fed1ebe81c00a572516d2026732599502438b5d195363de75a42a7a46b37d525` |
| 16.0.10.501 | 6.1.157 | 62,308,352 | `be40a123829f58525ceb6d556741d853` | `609aba2a85135c7bcabfde479442208e62b94629e88b1837c60afaa78b7be291` |
| 17.0.0.101 | 6.1.157 | 62,767,104 | `d934237bc8df46c18007c8db885d0428` | `8d2ca42a046793eda2507daf6c0a61d0e8fac654c50e0a6aec85cd598d2add4a` |
| 17.0.1.200 | 6.1.172 | 62,861,312 | `9292263747c88a520d61c240d1d6c632` | `b4d2f0e6a658c25ff0a342c039e130fe66a03e435be406c3a7c42ebd7119f16e` |

> 以上 SHA256/salt 与 `05-构建产物\<镜像>.sha256`、`08-一键刷入工具\images\manifest.csv`、`06-测试与日志/verify_<fw>.log` 一一对应；所有镜像 AVB Algorithm 均为 `NONE`、总大小均为 67,108,864 B。

### 4.4 验证结论（14/14）

- `06-测试与日志/verify_all_14.log`：`VERIFY_SUMMARY pass=14 fail=0`。
- 每份日志均通过：header v4 逐字段一致、DTB/bootconfig 字节一致、platform 过滤后 281 项逐字节一致、recovery 经典 UI 资源/中文/字符串/12 个备份分区/trustonic 43 项、AVB salt/fingerprint/algorithm NONE/image size 64MiB/vbmeta 640B 与原厂一致、手工 digest == avbtool Digest、avbtool verify_image 通过。
- 新增 8 个固件与 16.0.7.200 的验证日志：`verify_15.0.2.206/303/305/306/410/501/600.log`、`verify_16.0.7.200.log`、`verify_16.0.10.501.log`。

---

## 5. 参考来源

### 网络资料（访问日期均为 2026-12-31）

- [酷安 TwrpAoe：ColorOS16到17：关于一加Fastboot的一些疑难解答](https://www.coolapk.com/feed/75360573?s=ZDZmMzcxNDcxOTE1OWI0ZzZiMTlmNmIxegi1674)
- [哔哩哔哩：一加 13T（ColorOS 17）找回 Bootloader Fastboot 并回锁 BL —— 完整实测教程（2026-11-02）](https://www.bilibili.com/opus/1265796208722444295)
- [DroidWin: Cannot Enter Fastboot Mode on ColorOS 17 [Fixed]（2026-10-28）](https://droidwin.com/cannot-enter-fastboot-mode-on-coloros-17-fixed/)
- [一加社区：一加深度测试调整公告 & QA（2026-12-17 更新）](https://bbs.oneplus.com/thread/2175833961601695750)
- [新浪科技：一加调整深度测试 Bootloader 解锁申请条件（2026-07-24）](https://finance.sina.com.cn/tech/digi/2026-07-24/doc-iniiwvki4889528.shtml)
- [腾讯新闻：一加手机 ColorOS 16 解锁策略调整（2025-10-28）](http://news.qq.com/rain/a/20251028A0416200)
- [DroidWin: How to Flash TWRP Recovery in the vendor boot partition](https://droidwin.com/how-to-flash-twrp-recovery-in-the-vendor-boot-partition/)
- [GitHub gist lopestom: Copying firmware files to the Device Tree - Mediatek](https://gist.github.com/lopestom/c4a2648958db5c3db03d32033a3583cd)
- [GitHub muli-521/android_device_oneplus_op60f9l1（YARP 设备树基线）](https://github.com/muli-521/android_device_oneplus_op60f9l1)
- [欧加真 ROM 下载站：一加 Ace 5 竞速版（PLF110）官方 ROM 列表](https://yun.daxiaamu.com/OnePlus_Roms/%E4%B8%80%E5%8A%A0OnePlus%20ACE%205%20%E7%AB%9E%E9%80%9F%E7%89%88/)
- [OnePlusOSS/android_kernel_oneplus_mt6989](https://github.com/OnePlusOSS/android_kernel_oneplus_mt6989)
- [WildKernels/OnePlus_KernelSU_SUSFS releases](https://github.com/WildKernels/OnePlus_KernelSU_SUSFS/releases)
- [Google USB Driver r13（2026-12-31 下载）](https://dl.google.com/android/repository/usb_driver_r13-windows.zip)

### 本机资料（只读引用）

- `D:\一加ACE5竞速版刷机资料\14-紧急救援\fastboot识别故障-诊断与解决.md`（`0E8D:201C`、WinUSB 绑定实测）
- `D:\一加ACE5竞速版刷机资料\14-紧急救援\救援手册-模块卡开机.md`
- `D:\一加ACE5竞速版刷机资料\02-官方ROM索引\官方ROM全量包版本档案.md`
- `D:\一加ACE5竞速版刷机资料\00-索引与总览\刷机知识全面归纳.md`
- `D:\一加ACE5竞速版刷机资料\08-自定义ROM\自定义ROM与GSI支持情况.md`
- `D:\一加ACE5竞速版刷机资料\09-工具与驱动\04-驱动\驱动获取说明.md`
- `D:\ColorOS 更新（内测招募·系统升级·移植包）\03-移植包解析（适配资料）\01-报告\【完整报告】刷机事故排查与ARB熔断分析.md`（仅参考事故经过；其中“ARB 熔断”结论已按用户纠错撤销：实际是系统损坏时反复尝试进入 fastbootd 导致反复重启，并非熔断）
- `D:\一加ACE5竞速版刷机资料\PLF110_ColorOS17_修复版_v1\线刷\刷机.ps1`
- `D:\一加ACE5竞速版资料备份\手机分区备份-20261001-full\vendor_boot_b.img`（16.0.7.200 原厂镜像来源）
