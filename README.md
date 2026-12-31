# PLF110-TWRP

> 一加 Ace 5 竞速版 **PLF110 / op60f9l1 / subaru**（天玑 9400e · MT6989T_e）的 **原版 TWRP 3.7.1 经典界面**（非 LVGL/GUI2）适配版。
> 支持 ColorOS 15 / 16 / 17 共 **14 个固件版本**，含独立验证器与 Windows 一键刷入工具。

- 当前版本：**v1.0.0（2026-12-31，首个公开版）**
- 真机实测：`PLF110_17.0.0.101(CN01)`（内核 6.1.157）+ 已解锁 BL + KernelSU——经典 UI、中文、触控、`/data` 密码解密、TEE/KeyMint、ADB root、内部存储挂载正常
- 下载：
  - GitHub Releases：<https://github.com/WhiteLonelyzx/PLF110-TWRP/releases/tag/v1.0.0>
  - 自建 Gitea Releases：<https://git.lonixbox.xyz/lonix/PLF110-TWRP/releases/tag/v1.0.0>
  - 自有服务器：<https://lonixbox.xyz/mods/root/plf110-twrp/>（只保留最新版；含镜像、一键工具、源码、发布说明）

> ⚠️ **刷前必读**：本机是 MTK 平台、`vendor_boot` v4 双 fragment、A/B 无独立 recovery 分区。刷 TWRP 前**必须先用原厂 `vbmeta_<槽位>` 备份关闭 AVB 校验**（`fastboot --disable-verity --disable-verification flash vbmeta_a <原厂 vbmeta_a 备份>`），再刷 `vendor_boot_<槽位>`；一键刷入工具 v1.0.0 **尚未自动处理 vbmeta 步骤**，请按 [04-使用与刷入指南-v1.0.0.md](04-使用与刷入指南-v1.0.0.md) 先手动执行一次。此结论来自同机 YARP README 要求与 2026-12-31 本机真机实测。

---

## 1. 这是什么

这是一加 Ace 5 竞速版（PLF110）的 **原版 TWRP 3.7.1 经典界面** Recovery，以 `vendor_boot` type-2 recovery fragment 形式打包进对应固件的原厂 `vendor_boot.img`（64 MiB）。与同机 YARP（TWRP-Test `twrp-16.0` + LVGL GUI2）不同，本项目把界面固定回经典 `gui/`，并吸收 OrangeFox / PBRP / SHRP 的实用特性做无侵入补全。

- **基座**：TWRP-Test `twrp-16.0` 分支（Android 16 基线，支持 AIDL KeyMint 3、metadata/FBE 解密），固定提交 `e3b5be4f`（删除经典 `gui/` 之前的最后提交），保留完整经典 TWRP 3.7.1 UI 与 `twrpminui`。
- **解密**：内置 Trustonic mcRegistry / early_tee 启动与 `sys.op60f9l1.tee_ready` 等待（最多 60s），等 KeyMint / keystore2 就绪后再解密；实测 17.0.0.101 等待约 2.25s 后输入锁屏密码成功解密 `/data`。
- **打包**：`pack_vendor_boot.py --mode cross` 保留目标固件原厂 platform fragment（内核模块 `lib/modules/*.ko` + module 列表 + `first_stage_ramdisk/fstab.mt6989`）、DTB、bootconfig，替换 recovery fragment，并用该原厂镜像的 salt / fingerprint 重算 AVB footer（Algorithm NONE，vbmeta 640B，总大小 64 MiB）。
- **独立验证**：自写 `verify_vendor_boot.py` 逐字段核对 header / fragment / cpio / 关键字符串 / fstab / AVB digest，14 个版本 **14/14 VERIFY_OK**；另有 qemu-user 启动到 UI 阶段验证。
- **一键刷入工具**：PowerShell 5.1 菜单工具，自动识别固件/内核/槽位 → 匹配镜像 → SHA256 校验 → fastbootd 刷入 → 一键回滚；随附 adb/fastboot、Google/OPPO/MTK USB 驱动、WinUSB 手动绑定说明、payload-dumper-go、DeepTesting APK；自检 27/27 通过。

## 2. 支持固件（14 个版本）

> 每个固件版本对应一份单独打包的镜像，**必须选与当前 ColorOS 版本完全匹配的镜像**（不确定用一键工具自动识别）。`15.0.2.206` 与 `15.0.2.306` 的原厂 `vendor_boot` 字节相同，镜像也相同。

| 固件版本 | ColorOS | 内核 | 逻辑镜像大小 (B) | TWRP 镜像文件名 | SHA256（前 12 位） |
|---|---|---|---|---|---|
| 15.0.2.104 | 15 | 6.1.115 | 61,145,088 | `PLF110_TWRP-3.7.1-classic_15.0.2.104_kernel6.1.115.img` | `b0c8cc327ffd` |
| 15.0.2.206 | 15 | 6.1.115 | 61,173,760 | `PLF110_TWRP-3.7.1-classic_15.0.2.206_kernel6.1.115.img` | `9d710e31f14d` |
| 15.0.2.303 | 15 | 6.1.115 | 61,173,760 | `PLF110_TWRP-3.7.1-classic_15.0.2.303_kernel6.1.115.img` | `341633e57dae` |
| 15.0.2.305 | 15 | 6.1.115 | 61,173,760 | `PLF110_TWRP-3.7.1-classic_15.0.2.305_kernel6.1.115.img` | `29ccf07aa418` |
| 15.0.2.306 | 15 | 6.1.115 | 61,173,760 | `PLF110_TWRP-3.7.1-classic_15.0.2.306_kernel6.1.115.img` | `9d710e31f14d`（同 206） |
| 15.0.2.410 | 15 | 6.1.115 | 61,534,208 | `PLF110_TWRP-3.7.1-classic_15.0.2.410_kernel6.1.115.img` | `c126eb1e57f8` |
| 15.0.2.501 | 15 | 6.1.115 | 61,550,592 | `PLF110_TWRP-3.7.1-classic_15.0.2.501_kernel6.1.115.img` | `e89eee9db5bd` |
| 15.0.2.600 | 15 | 6.1.115 | 61,562,880 | `PLF110_TWRP-3.7.1-classic_15.0.2.600_kernel6.1.115.img` | `821a96262fce` |
| 16.0.0.203 | 16 | 6.1.134 | 61,775,872 | `PLF110_TWRP-3.7.1-classic_16.0.0.203_kernel6.1.134.img` | `df362af5a636` |
| 16.0.7.200 | 16 | 6.1.134 | 62,267,392 | `PLF110_TWRP-3.7.1-classic_16.0.7.200_kernel6.1.134.img` | `59d0a9e2aa45` |
| 16.0.8.302 | 16 | 6.1.157 | 62,271,488 | `PLF110_TWRP-3.7.1-classic_16.0.8.302_kernel6.1.157.img` | `fed1ebe81c00` |
| 16.0.10.501 | 16 | 6.1.157 | 62,308,352 | `PLF110_TWRP-3.7.1-classic_16.0.10.501_kernel6.1.157.img` | `609aba2a8513` |
| 17.0.0.101 | 17 | 6.1.157 | 62,767,104 | `PLF110_TWRP-3.7.1-classic_17.0.0.101_kernel6.1.157.img` | `8d2ca42a0467` |
| 17.0.1.200 | 17 | 6.1.172 | 62,861,312 | `PLF110_TWRP-3.7.1-classic_17.0.1.200_kernel6.1.172.img` | `b4d2f0e6a658` |

- 所有镜像大小均为 **64 MiB（67,108,864 B）**；完整 SHA256 见镜像包内 `manifest.csv`、`*.img.sha256` 与 Release 附件 `05-checksums-v1.0.0.txt`。
- ColorOS 16 的 6 个中间版本（16.0.1.300 / 16.0.2.401 / 16.0.3.500 / 16.0.5.701 / 16.0.8.301 / 16.0.9.402）暂无公开全量包，未收录；可按指南第 7 节自助适配（1 分钟出镜像）。

## 3. 本版特性（v1.0.0）

- **原版 TWRP 3.7.1 经典界面**：`twrp.cpp` 固定 `gui2_start(...) = GUI2_EXIT_TO_LEGACY`，强制走 legacy `gui_start()`；默认中文（zh_CN）、UTC+8、24 小时制。
- **12 个关键分区可备份（OrangeFox/PBRP 风格）**：`modem`、`persist`、`protect1`、`protect2`、`nvdata`、`nvcfg`、`frp`、`proinfo`、`nvram`、`otp`、`boot_para`、`para` 均加 `backup=1`；原有 boot/vendor_boot/init_boot/dtbo/vbmeta*/lk/tee/gz/logo/seccfg/super/cache 等不受影响。
- **震动反馈**：该机 Oplus AIDL vibrator HAL 在 recovery 下不驱动 regulator-vibrator LED 马达；将 `twrpminui/events.cpp` 的 `vibrate()` 改为写 `/sys/class/leds/vibrator/brightness`（100 → 异步延时 → 0，原子序号防竞态），默认值 80/40/160。
- **Format Data 修复**：`UnmapSuperDevices()` 先 detach `/mnt/vendor`、`/mnt/odm`、`/mnt/vendor_dlkm`、`/mnt/odm_dlkm`，解决 super 内 dm 设备 EBUSY 导致 `Unable to unmap dynamic partitions`。
- **v4 防砖**：隐藏“重刷 TWRP”入口并在刷机后跳过自动重刷（vendor_boot v4 运行时无法正确重打包）。
- **MTP 默认关闭**：`tw_mtp_enabled=false`，开机强制重置为 0；需要传文件时在 Mount 页手动开启。
- **保留经典能力**：ADB / Sideload / Terminal / File Manager / Fastbootd / 截图 / OTG / exFAT / NTFS / F2FS / EXT4 修复工具、卡刷官方 OTA（内置 `otacerts.zip`、`update_engine_sideload`、`mtk_plpath_utils`）。
- **一键刷入工具**：14 份 TWRP 镜像 + 14 份原厂回滚镜像 + `platform-tools` + USB 驱动 + 自助适配说明 + `payload-dumper-go` + `DeepTesting` APK；自动识别/强制哈希校验/槽位限定/回滚/诊断；`Self-Test.ps1` 27/27 PASS。
- **ColorOS 17 不再依赖经典 fastboot**：统一 `adb reboot fastboot` 进入 fastbootd 刷写；关于「ColorOS 17 经典 fastboot 被锁」与「MTK 刷不了第三方 TWRP」的完整调研与证据见 [03-技术文档/ColorOS17-fastboot与MTK-TWRP调研及对策.md](03-技术文档/ColorOS17-fastboot与MTK-TWRP调研及对策.md)。

## 4. 快速开始（摘要）

> 完整命令、原理、FAQ、回滚、OTA 注意事项见 [04-使用与刷入指南-v1.0.0.md](04-使用与刷入指南-v1.0.0.md) 与发布说明。

1. 确认机型 `PLF110`、已解锁 BL、系统能正常开机、已开 USB 调试。
2. **备份**当前 `vendor_boot_<槽位>` 与 `vbmeta_<槽位>`（root dd 或从 OTA 提取；非常重要）。
3. 进入 fastbootd：`adb reboot fastboot`，确认 `fastboot getvar is-userspace` = `yes`、`current-slot` 为 `a` 或 `b`。
4. **先关闭 vbmeta 校验**：`fastboot --disable-verity --disable-verification flash vbmeta_a <原厂 vbmeta_a 备份>`（b 槽改 `_b`；实测回读 flags = `00 00 00 03`）。
5. **刷入匹配镜像**：`fastboot flash vendor_boot_a PLF110_TWRP-3.7.1-classic_<你的固件>_kernel<内核>.img`。
6. `fastboot reboot` 回系统，再 `adb reboot recovery`（或关机按 电源+音量下）进入 TWRP；等几秒再输入锁屏密码解密 `/data`。
   - 实测本机 MTK fastbootd 下 `fastboot reboot recovery` 返回 `OKAY` 但**不会重启**，不要依赖。
7. 使用一键工具：解压运行 `一键刷入TWRP.bat`；**工具 v1.0.0 不会自动执行第 4 步**，请先按指南手动关好 vbmeta 再运行工具刷入/回滚。

## 5. 下载与校验

| 附件 / 文件 | 大小 (B) | SHA256 |
|---|---|---|
| `01-REQUIRED-PLF110-TWRP-3.7.1-classic-v1.0.0-images.zip`（14 份 TWRP 镜像 + manifest + .sha256 + 刷前必读） | 720,157,779 | `0e775856bf71cb173d3b2e5dc0b46169b8caa6911d48d9eab9f8dbfc0fb73c2f` |
| `01-REQUIRED-PLF110-TWRP-oneclick-tool-v1.0.0.zip`（完整一键刷入工具：镜像+原厂回滚+驱动+platform-tools） | 1,472,921,487 | `13bd0588a21f25695273aba59e184c3d42c061890a19b8b5437237ab343212cd` |
| `03-source-and-license-v1.0.0.zip`（设备树+补丁+脚本+证据+许可，GPL 随附） | 18,445,452 | `b1665afcc67c1058af84a5ac97a29c050784babeb996e51c1bb03fedac818067` |
| `00-README-release-notes-v1.0.0.txt` / `02-post-coolap-copyable-v1.0.0.txt` / `02-release-record-v1.0.0.txt` / `04-flash-and-usage-guide-v1.0.0.md` / `05-checksums-v1.0.0.txt` | 见 `05-checksums-v1.0.0.txt` | — |

- **GitHub Release**：<https://github.com/WhiteLonelyzx/PLF110-TWRP/releases/tag/v1.0.0>
- **Gitea Mirror**：<https://git.lonixbox.xyz/lonix/PLF110-TWRP/releases/tag/v1.0.0>（Gitea 附件大小受限，大文件请走 GitHub 或自有服务器）
- **自有服务器下载区**：<https://lonixbox.xyz/mods/root/plf110-twrp/>（`v1.0.0/01-必装文件（刷这个）/` 内含一键工具 zip 与单独镜像包）

## 6. 已知问题与未确认项（v1.0.0）

1. **点“息屏”不真正熄屏，只显示顶部时钟 + 底部滑动解锁遮罩**（本版按需求先不修）。
   - 原因：`BoardConfig.mk` 中 `TW_NO_SCREEN_TIMEOUT := true` + `TW_NO_SCREEN_BLANK := true` 把 `blanktimer.cpp` 的 `blank()` / `resetTimerAndUnblank()` 编译为空；`toggleBlank()` 只剩 `ChangeOverlay("lock")`，显示半透明 `lock` 页（时钟透出 + 滑块解锁，滑块动作只是清遮罩）。
   - 影响：**纯外观/体验问题，不影响备份、恢复、刷写、/data 解密、ADB、挂载等实际功能**；屏幕会继续常亮略耗电。滑动滑块即可恢复。
   - 计划：下个版本二选一修复——移除 `TW_NO_SCREEN_TIMEOUT`（并评估 `TW_NO_SCREEN_BLANK`/亮度 0）恢复真正熄屏，或在经典主题中隐藏/禁用 `togglebacklight` 绑定。
2. **一键工具 v1.0.0 未自动处理 vbmeta**：不会自动执行 `--disable-verity --disable-verification flash vbmeta_<槽位>`，也不会检测其状态；请按指南先手动执行一次。下版集成关闭/恢复/检测。
3. **一键工具 BL 状态检查会被伪装属性影响**：若安装了把 `ro.boot.flash.locked` 伪装成 `1` 的模块，工具会误判为 BL 锁定并拦截；请临时关闭该伪装、手动按指南刷入，或等下版改为读取更可靠的解锁标志。
4. **真机验证范围**：仅 `17.0.0.101` 完成真机验证（经典 UI、中文、触控、`/data` 密码解密、TEE/KeyMint、ADB root、存储挂载正常）；其余 13 个版本完成镜像级交叉验证（14/14 VERIFY_OK）与 qemu-user 启动验证，尚未逐版本真机验证。
5. **待逐项实测**：震动体感（节点写入 100→0 已执行）、备份/恢复整流程、MTP 开关与传输、OTG exFAT/NTFS、卡刷官方 OTA、Sideload、File Manager、Terminal、截图。
6. **MTK 救砖门槛高**：无公开 DA；**不要**降级/替换 `lk`、`preloader`，不要回锁 BL；**系统无法开机时不要执行 `fastboot reboot fastboot`**（2026-10-02 历史事故真实原因：系统完全损坏仍反复尝试进 fastbootd 失败导致重启循环，**不是 ARB/熔断**；本项目与同机 YARP 均无熔断说法）。

## 7. 源码、许可与构建

- 许可：本项目修改与文档为 **GPL-3.0**；TWRP 为 GPL-3.0；AOSP 组件 Apache-2.0 等；设备树基准来自 `muli-521/android_device_oneplus_op60f9l1`（YARP）；第三方与预编译组件归属见 [NOTICE.txt](NOTICE.txt)。
- 源码包：`03-source-and-license-v1.0.0.zip`（解压见 `README-SOURCE.md`），包含设备树（含 `prebuilt`、`recovery/root`、`tools`）、设备树补丁、`recovery_patches.diff`（`bootable/recovery` 5 文件修改）、打包/验证脚本、证据日志与技术文档。
- 完整 TWRP/AOSP 源码树约 60GB 不随仓库分发；固定上游版本（manifest `814b5531`、recovery `e3b5be4f`）与重建步骤见 [04-源码与许可/源码与构建说明.md](04-源码与许可/源码与构建说明.md) 及 [03-技术文档/PLF110-TWRP-适配记录.md](03-技术文档/PLF110-TWRP-适配记录.md)。

## 8. 致谢

- TeamWin（TWRP）与 TWRP-Test `twrp-16.0` 上游。
- `muli-521/android_device_oneplus_op60f9l1`（YARP 设备树与刷入/解密经验）。
- OrangeFox / PBRP / SHRP（关键分区备份、震动反馈、中文体验等特性参考）。
- AOSP / LineageOS / Trustonic / MediaTek 等开源与预编译组件作者。

---

*本仓库为发布文档与源码/许可归档；大体积二进制在 Releases 与自有服务器下载区。*
