# Changelog / 更新日志

## v1.0.0（2026-12-31）— 首个公开版

### 新增 / 核心内容

- **原版 TWRP 3.7.1 经典界面适配**：基于 TWRP-Test `twrp-16.0` @ `e3b5be4f`（Android 16 基线、KeyMint 3 AIDL、metadata/FBE 解密，仍保留经典 `gui/`）；在 `twrp.cpp` 强制 `GUI2_EXIT_TO_LEGACY` 走 legacy UI。
- **14 个固件版本全适配**（ColorOS 15 / 16 / 17）：
  - 15.0.2.104 / 206 / 303 / 305 / 306 / 410 / 501 / 600（内核 6.1.115）
  - 16.0.0.203 / 16.0.7.200（6.1.134）
  - 16.0.8.302 / 16.0.10.501 / 17.0.0.101（6.1.157）
  - 17.0.1.200（6.1.172）
  - `verify_all_14.log`：`VERIFY_SUMMARY pass=14 fail=0`。
- **cross 打包**：保留每个固件原厂 platform fragment（`lib/modules/*.ko` + module 清单 + `first_stage_ramdisk/fstab.mt6989`）、DTB、bootconfig，替换 type-2 recovery fragment；使用原厂 salt/fingerprint 重算 AVB footer（Algorithm NONE、vbmeta 640B、总大小 64 MiB）。
- **独立验证与模拟器验证**：`verify_vendor_boot.py` 逐字段核对；qemu-user chroot 启动 recovery 至 `Starting the UI...` / `Processing /etc/recovery.fstab`；17 个关键二进制依赖闭包 `DEPS_OK`。
- **TEE / 解密**：内置 Trustonic `early_tee` / `trustonic_start.sh`，解密前轮询 `sys.op60f9l1.tee_ready == 1`（最多 60s）；实测 17.0.0.101 等待约 2250ms 后 KeyMint/keystore2 running，锁屏密码解密 `/data` 成功。
- **12 个关键分区备份**：modem / persist / protect1 / protect2 / nvdata / nvcfg / frp / proinfo / nvram / otp / boot_para / para 加 `backup=1`。
- **经典 UI 震动反馈**：`twrpminui/events.cpp` `vibrate()` 直接驱动 `/sys/class/leds/vibrator/brightness`（100 → 异步延时 → 0）。
- **体验与防砖**：默认中文/UTC+8/24h；MTP 默认关闭并在启动强制清零；隐藏 v4 “重刷 TWRP”并在安装后跳过自动重刷；`UnmapSuperDevices()` 先 detach `/mnt` 修复 Format Data EBUSY。
- **Windows 一键刷入工具**：14 TWRP + 14 原厂回滚镜像、platform-tools、Google/OPPO/MTK 驱动、WinUSB 手动绑定说明、payload-dumper-go、DeepTesting APK；自动识别/哈希校验/槽位限定/回滚/诊断；`Self-Test.ps1` 27/27 PASS。
- **ColorOS 17 fastboot 调研与对策文档**：记录经典 fastboot 授权拦截机制、MTK 10 项门槛、正确事故原因（非 ARB/熔断）及“只走 fastbootd”方案。

### 真机验证（2026-12-31，PLF110_17.0.0.101 / KernelSU）

- 备份 `vendor_boot_a` + `vbmeta_a` / `vbmeta_system_a` / `vbmeta_vendor_a`（已拉回电脑并核对哈希）。
- 按同机 YARP README 要求先 `fastboot --disable-verity --disable-verification flash vbmeta_a <原厂备份>`；回读 flags = `00 00 00 03`；`fastboot reboot` 后原厂系统正常开机。
- fastbootd 下刷入 `PLF110_TWRP-3.7.1-classic_17.0.0.101_kernel6.1.157.img`（SHA256 `8d2ca42a...add4a` 校验通过）→ `OKAY`。
- 发现并记录：本机 fastbootd 的 `fastboot reboot recovery` 返回 `OKAY` 但不会真正重启；需在系统内 `adb reboot recovery` 或 fastbootd 界面手动重启进 recovery。
- TWRP 启动：`3.7.1_16-op60f9l1-e3b5be4f-dirty`、`zh_CN`、`Starting the UI...`、`tee_ready=1`、`User 0 Decrypted Successfully!`；无 `E:` 错误。
- 功能：ADB root、触控输入密码、1080x2392 显示、背光 2048/4095、`/data` f2fs 221G 挂载可读、`/metadata` `/cache` `/mnt/vendor/*` 挂载、MTP 默认关（`sys.usb.config=adb`）。

### 已知问题 / 限制

- **息屏按钮不熄屏**：点“息屏”/电源键只出现半透明时钟 + 滑动解锁遮罩，屏幕不熄灭、背光不变；原因是 `BoardConfig.mk` 的 `TW_NO_SCREEN_TIMEOUT := true` 与 `TW_NO_SCREEN_BLANK := true` 将 `blanktimer.cpp` 的 `blank()` / `resetTimerAndUnblank()` 编译为空，`toggleBlank()` 只执行 `ChangeOverlay("lock")`。**纯外观/体验问题，不影响实际功能**；v1.0.0 先不修，下版处理。
- **一键工具 v1.0.0 不自动处理 vbmeta**：需按指南先手动 `--disable-verity --disable-verification flash vbmeta_<槽位> <原厂 vbmeta 备份>`；也不会检测 flags 或恢复原厂 vbmeta。
- **一键工具 BL 检查受伪装属性影响**：`ro.boot.flash.locked` 被模块伪装为 1 时会误拦。
- **仅 17.0.0.101 真机验证**；其余 13 个版本仅镜像级/模拟器验证。
- **尚未逐项实测**：震动体感、备份/恢复完整流程、MTP 传输、OTG exFAT/NTFS、卡刷 OTA、Sideload、File Manager、Terminal、截图。

### 说明 / 勘误

- 早期调查中“刷低版本会 ARB 熔断/eFuse”的说法**已撤销**：同机 YARP 无熔断说法；2026-10-02 事故真实原因是系统完全损坏时反复尝试进入 fastbootd 失败导致重启循环，并非熔断。
- 早期“不需要刷 vbmeta/不破坏校验链”的表述已修正：必须在刷 TWRP 前用原厂 vbmeta 备份关闭 AVB 校验（实测）。

## 版本计划（未发布）

- v1.0.1 / v1.1.0：修复息屏逻辑或移除误导弹窗；一键工具集成 vbmeta 关闭/恢复/检测、可靠 BL 判断；根据真机反馈逐版本验证其余 13 个固件；补齐震动/备份/OTG/OTA 实测记录。
