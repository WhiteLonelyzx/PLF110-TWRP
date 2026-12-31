# PLF110 一加 Ace 5 竞速版 — 原版 TWRP 3.7.1 界面适配记录

> 目标：**原版 TWRP 3.7.1 界面**（不采用 YARP 的 LVGL/GUI2 界面），同时吸收 YARP、OrangeFox、PBRP、SHRP 等第三方 Recovery 的优点进行补全。
> 设备：OnePlus Ace 5 Racing Edition（PLF110），内部代号 `subaru`，TWRP 设备树代号 `op60f9l1`，天玑 9400e（MT6989T_e），A/B、无独立 recovery 分区（recovery 位于 vendor_boot 的 type-2 fragment，vendor_boot header v4 + 独立 init_boot）。

---

## 1. 基座选择与理由

| 方案 | 结论 | 说明 |
|---|---|---|
| 官方 TWRP `android-14.1` | 不可行 | 无 AIDL KeyMint 3 支持，无法在 ColorOS 16/17 上解密 /data；经典 3.7.1 界面虽在但无实际可用性 |
| TWRP-Test `twrp-16.0` 最新提交 | 不采用 | 2026-10-24 commit `dbcad759` 删除了经典 `gui/`，只保留 LVGL GUI2（即 YARP） |
| **TWRP-Test `twrp-16.0` @ `e3b5be4f`** | **采用** | 删除经典 UI 之前的最后提交：Android 16 基线、支持 KeyMint 3 / metadata 解密、仍完整保留经典 TWRP 3.7.1 的 `gui/` 与 `twrpminui`；manifest 固定为 `platform_manifest_twrp_aosp` 提交 `814b5531`（2026-10-23） |

说明：`e3b5be4f`（2026-10-28，`recovery: merge System fstab aliases before staging partitions`）的 `main()` 默认先启动 `gui2_start()`，仅在回退/用户切换时进入经典 GUI。我们在 `twrp.cpp` 中把 `gui2_start(&gui2_context_value)` 的返回值固定为已有的 `GUI2_EXIT_TO_LEGACY`，使每次启动直接走已验证的 legacy 路径（`run_early_startup` → `initializeLegacyGui` → `gui_start`），即原版 TWRP 3.7.1 界面，其余行为不变。GUI2 源码仍参与编译（不影响），但不会被启动。

## 2. 源码获取（网络受限环境）

- GitHub 直连 `github.com:443` 超时，`gh-proxy.com` 可用但大仓库 pack 传输不稳定/极慢；AOSP 源改走 **清华 TUNA 镜像** `https://mirrors.tuna.tsinghua.edu.cn/git/AOSP/`（USTC 在使用约 50GB 后返回 HTTP 429 限流）。
- `repo init --depth=1 --repo-url=https://gh-proxy.com/https://github.com/GerritCodeReview/git-repo --repo-rev=stable -u https://github.com/TWRP-Test/platform_manifest_twrp_aosp.git -b twrp-16.0`。
- 本地 manifest `.repo/local_manifests/01-classic-recovery.xml` 将 `bootable/recovery` 覆盖为 `e3b5be4f2fed69330fd7bfe2bd90878fff5c81fe`。
- 大仓库 `frameworks/base`、`external/icu` 的 TWRP 分叉经 gh-proxy 拉取长期卡死，采用**等价重建**：
  - 从清华 TUNA 克隆 AOSP `android-16.0.0_r1` 的 `platform/external/icu`、`platform/frameworks/base`；
  - 应用 TWRP 分叉相对上游的 3 个可见性补丁（原补丁存于 `01-调研资料/upstream_diffs/`）：
    - `external/icu` `6fefff4e12`（android_icu4c: `recovery_available`）；
    - `external/icu` `6b20f143b6`（libandroidicu: visibility 增加 `//bootable/recovery`）；
    - `frameworks/base` `6f7be9d065`（`android.se.omapi` aidl 增加 `recovery_available: true`）。
  - `prebuilts/sdk` 通过 TUNA 直接 `git clone --depth 1 --branch android-16.0.0_r1` 补齐。
- `mediatek-drm.ko`、Trustonic mcRegistry `tabin/tlbin` 通过 GitHub API blob 接口补齐；`android_device_oneplus_op60f9l1` 379 个文件已全部下载到 `04-设备树/device/oneplus/op60f9l1`。

### 为适配 12GB 内存所做的源码树裁剪

Soong 全量分析需要约 16GB 内存；本机 15.8GB，WSL 分配到 14GB RAM + 32GB swap（`.wslconfig`，swap 位于 E 盘项目目录），仍偏紧，因此：
- 将 `frameworks/base` 精简为恢复环境实际依赖的最小集合，原始完整树保留在 WSL `/root/fwb_full`：
  - `frameworks/base/omapi/aidl`（`android.se.omapi-V1-ndk`，供 `TW_INCLUDE_OMAPI`）；
  - `frameworks/base/core/java/android/hardware/biometrics/flags.aconfig` + 自建 `frameworks/base/Android.bp` 声明 `aconfig_declarations` 模块 `android.hardware.biometrics.flags-aconfig`（`system/security/keystore2` 的 `libaconfig_android_hardware_biometrics_rust` 依赖）。
- 移除（移至 WSL `/root/excluded_tree`）与 recovery 构建无关的项目：`packages/modules/*`（保留 `adb`、`common`）、`packages/providers`、`packages/services`、`packages/screensavers`、`external/cronet`、`external/sdv`、`external/grpc-grpc`；`test/` 与 `art/test` 曾移除，但因 kati 的 `art/Android.mk` 需要 `art/test/Android.run-test.mk`、soong 需要 `test/csuite` 的 `csuite_test` 模块，已恢复。
- **裁剪后通过 ninja 依赖闭包分析补齐的模块**（脚本 `verify`/`check_reachable_missing.py` 证明 `vendorbootimage` 依赖图可达；全部记录在 `02-工具链/scripts/fix_*.sh`）：
  - `external/lvgl`：虽然经典 UI 不启动 GUI2，但 TWRP 源码树仍把 `libgui2`/`liblvgl_twrp` 链入 recovery，已从 `/root/excluded_tree` 恢复；
  - `packages/modules/Gki/libkver`：`system/libvintf` 依赖；恢复 `Gki`；
  - `packages/modules/Connectivity/bpf`（headers/syscall_wrappers）：`libhealthloop`/`libsysutils` 依赖；
  - `packages/modules/DnsResolver/include/dnsproxyd_protocol`（`dnsproxyd_protocol_headers`）与 `Connectivity/staticlibs/netd/libnetdutils/include`（`libnetd_utils_headers`）：`libnetd_client` 依赖；
  - 在精简 `frameworks/base/Android.bp` 中补齐：`android.hardware.biometrics.flags-aconfig`、`HardwareBuffer_aidl`、`android.security.flags-aconfig` + `libandroid_security_flags_rust`（rust_aconfig_library）；
  - 在精简 `frameworks/base/core/java/Android.bp` 中补齐：`android.os.permissions_aidl`、`android.security.rkp_aidl`（aidl_interface）、`incremental_aidl` + `libincremental_aidl-cpp`（vold/logd 依赖）、`ILogcatManagerService_aidl`（**aidl_library**，`TARGET_USES_LOGD=true` 会构建 logd，若用 filegroup 不会生成头文件导致 `LogReaderList.cpp` 编译失败）；
  - 复制 `frameworks/base/keystore/aaid`（`libkeystore-attestation-application-id` 依赖 `android.security.aaid_aidl-cpp`）。
- 禁用了 `packages/modules/AdServices/shared/tests/device-side/Android.bp`（重命名为 `.disabled`）：其中 `java_ravenwood_test` 依赖完整 frameworks/base 的 ravenwood runtime，在精简 fwb 下会让 soong 在 GenerateBuildActions 阶段 panic；与 recovery 无关。

## 3. 设备树适配与三方优点补全

设备树基于 `muli-521/android_device_oneplus_op60f9l1`（YARP），全部补丁脚本见 `04-设备树/patches/`，可重复、带锚点校验、幂等。

### 3.1 经典 UI / 平台适配补丁（`patch_classic_ui.py`、`patch_device.py`、`patch_haptics_classic.py`）

| 文件 | 修改 | 原因 |
|---|---|---|
| `twrp.cpp` | `gui2_start(&gui2_context_value)` → `GUI2_EXIT_TO_LEGACY` | **强制原版 TWRP 3.7.1 经典界面** |
| `partitionmanager.cpp` `UnmapSuperDevices()` 开头 | 循环 `umount2("/mnt/vendor","/mnt/odm","/mnt/vendor_dlkm","/mnt/odm_dlkm", MNT_DETACH)` | `mount_vendor.sh` 把真实分区挂到 `/mnt/...`（vendor 另有 overlayfs），若不先 detach，Format Data 时 super 内 dm 设备 EBUSY，报 “Unable to unmap dynamic partitions” |
| `partitionmanager.cpp` `DecryptData()` 前 | 轮询 `sys.op60f9l1.tee_ready == 1`（最多 60s），打印状态日志 | 等 `trustonic_start.sh` 按已装系统 patch level 重置动态 KeyMint VersionInfo props 并拉起 KeyMint/Gatekeeper/keystore2，避免不同 ColorOS 版本解密失败 |
| `data.cpp` | 时区 `CST-8`、`tw_military_time=true`、`tw_mtp_enabled=false` | 默认中国时区/24 小时制；MTP 默认关闭，按需在 Mount 页手动开启（沿用 YARP 验证过的稳定配置） |
| `data.cpp` | `tw_is_vendor_boot_header_v3` 对 header v3/v4 均为真 | 隐藏 "reflash TWRP" 入口（vendor_boot v4 运行时无法正确重打包，会丢失 platform fragment/DTB/AVB） |
| `twrp.cpp` | 启动时将已保存的 `tw_mtp_enabled` 重置为 0 | 防止旧 `.twrp_settings` 中的 `1` 覆盖默认值导致开机自动起 MTP |
| `twinstall.cpp` | `if (reflashtwrp && tw_is_vendor_boot_header_v3 == 0)` 才自动重刷 | 刷机后自动重刷 TWRP 在 vendor_boot v4 上不可用，跳过 |
| `twrpminui/events.cpp` | `vibrate(timeout_ms)` 开头增加：若 `/sys/class/leds/vibrator/brightness` 可写，则写 `100`、异步 `std::thread` + `usleep(timeout_ms)` 后清零（带原子序号防竞态），直接返回 0；并补充 `<atomic>/<thread>` | 该机 Oplus AIDL vibrator HAL 在 recovery 下无法驱动 regulator-vibrator LED 马达；经典 TWRP 的震动实现在 `twrpminui/events.cpp`（YARP 的新 `twrpminui/haptics.cpp` 并不存在于本提交），故等效移植到经典实现 |

### 3.2 第三方 Recovery 优点补全（原版基础之上）

参考 OrangeFox / PBRP / SHRP 的特性（完整分区备份、关键分区保护、中文用户体验、震动反馈、默认时区/24h 制等），在经典 TWRP 3.7.1 上补全：

1. **重要分区备份全覆盖（OrangeFox/PBRP 风格）** — `recovery.fstab` 共为 12 个关键分区新增 `backup=1`：
   - `modem`（`slotselect,backup=1,flashimg=1`）
   - `persist` → `/mnt/vendor/persist`
   - `protect1`、`protect2`、`nvdata`、`nvcfg`
   - `frp`（`/persistent`）、`proinfo`、`nvram`、`otp`、`boot_para`、`para`
   - 原有的 `boot/vendor_boot/init_boot/dtbo/vbmeta*/lk/tee/gz/logo/seccfg/super/cache` 等已默认支持备份，不改。
2. **震动 1:1 反馈**（经典 UI 下按钮/滑动条/操作震动均通过 `vibrate(timeout_ms)`，见上；默认值 `tw_button_vibrate=80`、`tw_keyboard_vibrate=40`、`tw_action_vibrate=160`，与 OEM LED 亮度节点直接联动）。
3. **中文默认体验**：默认时区 UTC+8、24 小时制、默认语言由 `TW_DEFAULT_LANGUAGE := zh_CN` + `TW_EXTRA_LANGUAGES` 提供；经典 theme 自带中文。
4. **OTG / exFAT / NTFS / F2FS/EXT4 修复工具、ADB/Sideload、/data 解密、MTP、Fastbootd、触控、显示**：沿用设备树已实现并验证的能力（`TW_INCLUDE_NTFS_3G`、`TW_ENABLE_ALL_PARTITION_TOOLS`、voldmanaged OTG 等）。
5. **经典 3.7.1 自带能力保留**：Terminal / File Manager / ADB Sideload / Fastbootd / 截图（`gui/action.cpp: GUIAction::screenshot`，中文语言包 `截图已保存到`）等均随经典 GUI 编译进镜像。

> 说明：OrangeFox 的锁屏密码、Fox Addons、Magisk 存活补丁，PBRP 的卡片式 Dashboard、AdBlock 等属于其整套 UI 框架的功能，无法在“原版 TWRP 3.7.1 界面”约束下直接移植；本项目选择在保证原版界面与稳定性的前提下做无侵入补全。

## 4. 构建

- WSL 发行版 `PLF110-TWRP` 位于 `02-工具链/wsl/PLF110-TWRP/ext4.vhdx`；编译依赖已装齐（`/usr/local/bin/python -> /usr/bin/python3`）。
- `source build/envsetup.sh && lunch twrp_op60f9l1-bp2a-eng`，环境变量 `ALLOW_MISSING_DEPENDENCIES=true BUILD_BROKEN_MISSING_REQUIRED_MODULES=true BUILD_BROKEN_DUP_RULES=true`，目标 `m -j8 vendorbootimage`。
- 产物：`/root/twrp/out/target/product/op60f9l1/vendor_boot.img`（AOSP 侧 vendor_boot v4，含经典 UI 的 recovery fragment）。
- 打包脚本 `tools/pack_vendor_boot.py --mode cross --stock <原厂 vendor_boot> --recovery <AOSP vendor_boot.img> --out <输出>`：保留目标系统原厂 platform fragment（裁剪为内核模块 + first_stage fstab）、DTB 与 AVB 参数，塞入我们的 recovery fragment，并用原厂 salt/fingerprint/分区大小重算 AVB footer（algorithm NONE），适配 64MiB vendor_boot 与各内核版本。
- 原厂镜像现存于 `07-原厂镜像/stock/`：**14 个固件版本** `vendor_boot-{15.0.2.104,15.0.2.206,15.0.2.303,15.0.2.305,15.0.2.306,15.0.2.410,15.0.2.501,15.0.2.600,16.0.0.203,16.0.7.200,16.0.8.302,16.0.10.501,17.0.0.101,17.0.1.200}.img` + `vendor_boot.img`（=16.0.8.302 同源）+ `vbmeta.img` + `SHA256SUMS.txt`。其中 15.0.2.206/303/305/306/410/501/600 与 16.0.10.501 来自 `E:\PLF110-固件包\`；16.0.7.200 来自本机手机分区备份 `vendor_boot_b.img`（slot_b 备份，内核 6.1.134-gdc14497d）。

## 5. 验证计划

1. `tools/vboot_v4.py info` 逐字段核对 header（v4、page size、kernel addr、tags/ramdisk 地址、cmdline、ramdisk table 类型/大小/偏移）。
2. 解包输出镜像的 type-2 recovery fragment：`file`/`readelf` 检查 `sbin/recovery` 等 ELF 为 aarch64；`strings` 确认 `3.7.1` 版本串、`TW_DEVICE_VERSION`、vit 补丁标记（如 `PLF110 classic`/`tee_ready`/`plf110_vib_seq`）存在；确认 `gui/` 经典资源（theme）存在而非 GUI2/LVGL。
3. 逐项核对 ramdisk 关键 prop / fstab / init rc / trustonic_start.sh / 权限与属主。
4. AVB：`avbtool info_image` / `verify_image`，对比原厂 salt/fingerprint/original_image_size，确认 footer 布局、总大小 64MiB、vbmeta 区保留。
5. 独立性交叉验证：自写解析器复核 vendor_boot 头部与 fragment 解压、cpio 列表；与原厂镜像做差分（platform fragment 仅应去掉非模块内容、DTB 应一致）。
6. 尽可能进行 QEMU 用户态（qemu-aarch64-static）或等价方式运行 ramdisk 内简单动态链接程序，验证 bionic/解释器/依赖闭包；完整 TWRP 启动仍需真机验证（无对应 MT6989 仿真平台）。

---

## 6. 实际构建结果（2026-12-31 凌晨）

- 迭代记录：`06-测试与日志/build_classic16.log` ~ `build_classic20.log`。
  - build15 失败于 `libandroid_security_flags_rust` → 补 `rust_aconfig_library`；
  - build16 失败于 `android.security.aaid_aidl-cpp` → 复制 `keystore/aaid`；
  - build17 失败于 `libkver` → 恢复 `packages/modules/Gki`；
  - build18 失败于 `libincremental_aidl-cpp` → 补 `incremental_aidl` / `libincremental_aidl-cpp`；
  - build19 失败于 `logd` 找不到 `android/os/logcat/ILogcatManagerService.h` → 将 `ILogcatManagerService_aidl` 从 `filegroup` 改为 `aidl_library`；
  - **build20 成功**：`BUILD_EXIT=0`，`#### build completed successfully (18:25 (mm:ss)) ####`，产物 `out/target/product/op60f9l1/vendor_boot.img`（60M）。
  - 在 build18/19 之间通过 ninja graph + 占位规则可达性分析一次性找出了 `bpf_headers`、`dnsproxyd_protocol_headers`、`libnetd_utils_headers`、`ILogcatManagerService_aidl`、`liblvgl_twrp` 等所有仍被 `vendorbootimage` 依赖的缺失模块（脚本 `02-工具链/scripts/check_reachable_missing.py`）。
- 源码版本证据（完整清单见 `06-测试与日志/final_evidence.txt`）：
  - `bootable/recovery` HEAD = `e3b5be4f2fed69330fd7bfe2bd90878fff5c81fe`（`recovery: merge System fstab aliases before staging partitions`），工作区 5 个文件被补丁修改（`data.cpp`、`partitionmanager.cpp`、`twrp.cpp`、`twrpinstall/twinstall.cpp`、`twrpminui/events.cpp`），差异归档 `06-测试与日志/recovery_patches.diff`；
  - manifest HEAD = `814b5531`（`manifest: Track our LVGL repos (#4)`），`01-classic-recovery.xml` 固定 `bootable/recovery` 至 `e3b5be4f`。
  - 设备树 E 盘 `04-设备树/device/oneplus/op60f9l1` 与 WSL `/root/twrp/device/oneplus/op60f9l1` 最终完全一致（除 `__pycache__`）。

## 7. 打包与交叉验证结果

### 7.1 最终镜像（`05-构建产物/`）

| 固件版本 | 内核 | 文件名（`PLF110_TWRP-3.7.1-classic_<版本>_kernel<内核>.img`） | 逻辑镜像大小 | 说明 |
|---|---|---|---|---|
| 15.0.2.104 | 6.1.115 | `…_15.0.2.104_kernel6.1.115.img` | 61,145,088 B | 原厂 platform fragment 裁剪后 + 我们的 recovery fragment |
| 15.0.2.206 | 6.1.115 | `…_15.0.2.206_kernel6.1.115.img` | 61,173,760 B | 本轮新增（`E:\PLF110-固件包`） |
| 15.0.2.303 | 6.1.115 | `…_15.0.2.303_kernel6.1.115.img` | 61,173,760 B | 本轮新增 |
| 15.0.2.305 | 6.1.115 | `…_15.0.2.305_kernel6.1.115.img` | 61,173,760 B | 本轮新增 |
| 15.0.2.306 | 6.1.115 | `…_15.0.2.306_kernel6.1.115.img` | 61,173,760 B | 本轮新增（原厂 vendor_boot 与 15.0.2.206 字节相同，产出镜像 SHA256 相同） |
| 15.0.2.410 | 6.1.115 | `…_15.0.2.410_kernel6.1.115.img` | 61,534,208 B | 本轮新增 |
| 15.0.2.501 | 6.1.115 | `…_15.0.2.501_kernel6.1.115.img` | 61,550,592 B | 本轮新增 |
| 15.0.2.600 | 6.1.115 | `…_15.0.2.600_kernel6.1.115.img` | 61,562,880 B | 本轮新增 |
| 16.0.0.203 | 6.1.134 | `…_16.0.0.203_kernel6.1.134.img` | 61,775,872 B | 已有 |
| 16.0.7.200 | 6.1.134 | `…_16.0.7.200_kernel6.1.134.img` | 62,267,392 B | 本轮新增（原厂镜像来自本机手机备份 vendor_boot_b，16.0.7.200 slot_b） |
| 16.0.8.302 | 6.1.157 | `…_16.0.8.302_kernel6.1.157.img` | 62,271,488 B | 已有（与 `stock/vendor_boot.img` 同源） |
| 16.0.10.501 | 6.1.157 | `…_16.0.10.501_kernel6.1.157.img` | 62,308,352 B | 本轮新增（`E:\PLF110-固件包`，与手机备份 vendor_boot_a 哈希一致） |
| 17.0.0.101 | 6.1.157 | `…_17.0.0.101_kernel6.1.157.img` | 62,767,104 B | 当前主力版本 |
| 17.0.1.200 | 6.1.172 | `…_17.0.1.200_kernel6.1.172.img` | 62,861,312 B | 最大逻辑镜像，仍 < 64 MiB 分区上限；daxiaamu 当前最新版 |

- 每份镜像同目录附 `.sha256`、`.pack.log`、`.vboot_info.txt`；AOSP 侧原始产物归档为 `aosp_vendor_boot_op60f9l1.img`（sha256 `dff69b412aac24d598aa472df503adc563d86af022467d5f293d8807662a008b`）。所有 final 镜像均为 64 MiB（67,108,864 B）。
- 打包命令：`pack_vendor_boot.py --mode cross --stock <stock> --recovery <AOSP vendor_boot.img> --out <out>`；已先用 `--selftest` 验证工具对原厂镜像自重建逻辑一致（rebuilt logical 53219328B == original_image_size，prefix 相同，AVB 校验通过）。
- AVB footer：**Algorithm NONE、Image size 64MiB、VBMeta size 640B 均与各自对应原厂镜像一致**；`original_image_size` 随新逻辑镜像大小更新，vbmeta_offset == original_image_size，位于 `end_offset`。**每个固件版本使用其原厂镜像自己的 salt 与 fingerprint**（例如 15.0.2.104 salt `284eec17dabb33862311b4d9927709c9`、16.0.10.501 salt `be40a123829f58525ceb6d556741d853`、17.0.0.101 salt `d934237bc8df46c18007c8db885d0428`、17.0.1.200 salt `9292263747c88a520d61c240d1d6c632`；完整表见 `03-ColorOS17-fastboot与MTK-TWRP调研及对策.md` 第 4.3 节与各 `verify_<fw>.log`）。
- 14 个版本的固件版本→内核 vermagic 均来自各原厂 platform fragment 内 `.ko`（脚本 `02-工具链/scripts/probe_stock_kver.py`）；其中 ColorOS 15 全为 6.1.115（不同 build 后缀 g66236409/gfc7a0062/g380140db/gf36c6e33/g443dd528/gae6c35f4），16.0.0.203=&16.0.7.200=6.1.134，16.0.8.302=&16.0.10.501=&17.0.0.101=6.1.157，17.0.1.200=6.1.172。

### 7.2 `verify_vendor_boot.py` 独立验证（14/14 全部 `VERIFY_OK`）

日志：`06-测试与日志/verify_<固件版本>.log` 共 14 份（15.0.2.104/206/303/305/306/410/501/600、16.0.0.203/7.200/8.302/10.501、17.0.0.101/1.200）+ 汇总 `verify_all_14.log`（`VERIFY_SUMMARY pass=14 fail=0`）。每份均通过：
- header v4 的 page_size/kernel_addr/ramdisk_addr/tags_addr/dtb_addr/header_size/name/cmdline 与原厂逐字段一致；DTB、bootconfig 字节与原厂完全一致；输出总大小 == 原厂 == 64 MiB；
- ramdisk table 2 项：`type=1 PLATFORM`、`type=2 RECOVERY name=recovery`；entry_num=2、entry_size=108、table/bootconfig 页对齐偏移自洽；
- PLATFORM fragment：独立实现的过滤逻辑（仅 `lib/modules/*.ko` + `modules.{alias,dep,load,load.recovery,softdep}` + `first_stage_ramdisk/fstab.mt6989`）与原厂过滤结果集合完全相等，且 281 项每项内容逐字节一致；
- RECOVERY fragment：lz4-legacy 解压后 raw cpio 107,853,824 B / 987 项；`system/bin/recovery` 为 little-endian AArch64 ELF64 3.6M（另含 `system/bin/twrp` TWRP CLI 3.7.1_16 等）；
- 二进制内字符串：`3.7.1`、`op60f9l1`、`op60f9l1: wait tee_ready`、`zh_CN` 存在；
- `system/etc/recovery.fstab` 存在且 68 行非注释行均为 5 字段；12 个新增 `backup=1` 分区全部检出；`trustonic_start.sh`、`init.recovery.mt6989.rc`、`init.recovery.trustonic.rc` 存在；TEE/mcRegistry 相关条目 43 个；经典主题 `twres/` 条目 89 个（含 `ui.xml`、`zh_CN.xml`、`wqy-microhei.ttf`、`DroidSansMono.ttf`、`RobotoCondensed-Regular.ttf`）；`system/etc/security/otacerts.zip` 存在（ColorOS OTA 公钥）；
- AVB：footer magic AVBf；`sha256(salt || image[:original_image_size])` 手工摘要与 avbtool `Digest` 完全一致；该公式对原厂镜像同样复现；vbmeta header `AVB0`、required_lib=1、algorithm=0；复制为临时目录下的 `vendor_boot.img` 后 `avbtool verify_image` 通过（注意：descriptor 内嵌镜像名为 `vendor_boot.img`，需要同名文件）。

### 7.3 静态/源码级与模拟器（qemu-user）交叉验证

- `grep gui2_start bootable/recovery`：仅剩 `gui2/gui2.cpp` 定义与 `gui2/gui2.h` 声明；`twrp.cpp:744` 固定 `gui2_result = GUI2_EXIT_TO_LEGACY`，`main()` 必走 legacy 分支（`run_early_startup` → `initializeLegacyGui` → `gui_start`）。源码逐行 diff 见 `06-测试与日志/recovery_patches.diff`（5 文件 +72/-7）。
- 与参考仓库逐行比对（`01-调研资料/参考仓库/yarp.../patch_*.py`）：
  - `patch_data.py` / `patch_twrp.py` 的 data.cpp 时区、24h、MTP 默认关、v4 隐藏 reflash、twinstall 跳过自动重刷、twrp.cpp 启动禁用 MTP 共 6 处逻辑与我们的 `patches/patch_device.py` 等价（仅把变量/注释中的 YARP 标记换成 PLF110）；
  - `patch_twrp.py` 的 `/mnt` detach 原锚点在 libsnapshot 注释后，我们适配为 `UnmapSuperDevices()` 函数入口（更早、更彻底，且当前提交中无该锚点）；
  - `patch_haptics.py` 在 YARP 新树中改 `twrpminui/haptics.cpp`，本提交经典树无该文件，故同等逻辑移植到 `twrpminui/events.cpp` 的 `vibrate()`，并确认 `DataManager::Vibrate()` 直接调用 `vibrate()`、三个默认震动值 80/40/160 非零；
  - `patch_gui.py`（GUI2 界面文案/中文时间格式）与 `patch_terminal_font.py`（LVGL 终端字体）只作用于 GUI2/LVGL，经典 UI 不适用；经典 UI 自带中文语言包与 `wqy-microhei.ttf`。
- **QEMU 用户态实测**（`apt install qemu-user`，`/usr/bin/qemu-aarch64` 10.2.1；日志 `06-测试与日志/qemu_smoke.log`、`qemu_recovery_deep.log`）：
  - 用 `verify_vendor_boot.py --extract` 从最终 17.0.0.101 镜像解出完整 ramdisk（含 227 个符号链接、`/etc -> /system/etc` 等）；
  - `chroot <extract> qemu-aarch64 /system/bin/toybox echo QEMU_TOYBOX_OK` 输出 `QEMU_TOYBOX_OK`，`/system/bin/sh -c` 输出 `CHROOT_SH_OK`；bionic linker、libc 等真实 aarch64 运行时工作正常；
  - `readelf -d` 检查 17 个关键二进制（recovery/keystore2/mcDriverDaemon/KeyMint HAL/Gatekeeper HAL/update_engine_sideload/mtk_plpath_utils/fastbootd/adbd/init/toybox/sh/mke2fs/fsck.f2fs/magiskboot/vibrator_touchd/twrp）的 `DT_NEEDED` 全部在 ramdisk 内找到（17/17 `DEPS_OK`）；`linker64 --list` 无缺库错误（仅有 chroot 未挂 /proc 时的 readlink 警告，挂载 /proc 后消失）；
  - **在 chroot+qemu 中直接运行 `system/bin/recovery`**：成功启动并写出 `/tmp/recovery.log`，头部为 `Starting TWRP 3.7.1_16-op60f9l1-e3b5be4f-dirty on ...`，打印 `I:LANG: zh_CN`、`TW_INCLUDE_FASTBOOTD := true`、`TW_INCLUDE_CRYPTO := true`、`AB_OTA_UPDATER := true`，进入到 `Starting the UI...` → `=> Linking mtab` → `=> Processing /etc/recovery.fstab`；随后停在 `GetSuperPartition()` 的 `BootControlClient::WaitForService()`（chroot 内无 binder/无 boot HAL 服务，属预期，证明已进入真实启动路径）。最终 UI 渲染仍需真机验证。
- 限制说明：没有 MT6989/天玑 9400e 的完整系统模拟器（Android Emulator 不支持该 SoC、无对应 kernel/dtb 与分区镜像），qemu-user 只能验证 AArch64 动态链接、启动早期逻辑与工具链；屏幕/触控/马达/TEE/分区挂载等必须在真机验证。

## 8. 刷机方案、风险与真机测试清单

1. **前提**：手机已解锁 Bootloader；刷机前用 `dd` / TWRP 备份当前 `vendor_boot_<槽位>` **和 `vbmeta_<槽位>`**（并保留对应原厂固件包）；**选择与当前系统版本/内核匹配的镜像**（`uname -r` 与 ColorOS 版本对应上表）。
2. **刷入（推荐直接用 `08-一键刷入工具`；手动步骤走 fastbootd）**：
   - **ColorOS 17 起官方引导层已锁死经典 bootloader fastboot**（详见 `03-ColorOS17-fastboot与MTK-TWRP调研及对策.md`），必须用系统内 `adb reboot fastboot` 进入 **fastbootd**（`fastboot getvar is-userspace` 应返回 `yes`），不要再依赖经典 fastboot。v4 vendor_boot 也不支持 `fastboot boot` 临时启动，只能写入分区。
   - **刷前必须先关闭 vbmeta 校验（2026-12-31 真机实测必需）**：同机 YARP README 明确要求每次刷 vendor_boot 前先 `--disable-verity --disable-verification flash vbmeta`；实测在 fastbootd 用**原厂 vbmeta_<槽位> 备份**执行 `fastboot --disable-verity --disable-verification flash vbmeta_a <vbmeta_a 备份>`（回读 flags 字节变为 `00 00 00 03`），系统与 TWRP 均正常。`08-一键刷入工具` v1.0.0 尚未自动执行此步骤，使用前请先手动完成一次。
   - 一键工具：双击 `08-一键刷入工具\一键刷入TWRP.bat` → 菜单 `[1]`，自动识别固件/内核/槽位 → 校验 SHA256 → `adb reboot fastboot` → `fastboot flash vendor_boot_<当前槽位> <匹配镜像>` → 重启。工具会拦截锁 BL / 错机型 / 哈希不符 / 未收录版本。
   - 手动：`platform-tools\adb.exe reboot fastboot` → `fastboot getvar is-userspace` → **先** `fastboot --disable-verity --disable-verification flash vbmeta_a <原厂 vbmeta_a 备份>` → **再** `fastboot flash vendor_boot_a <镜像>`（b 槽改 `vbmeta_b`/`vendor_boot_b`；先 `fastboot getvar current-slot` 确认；**不要** `--slot=all`，保留另一槽原厂作保险）。
   - 该镜像 AVB footer 为 NONE（与原厂一致，使用对应原厂 salt/fingerprint），但内容已改，因此原厂 vbmeta 摘要不再匹配；除“关闭 vbmeta 校验”和 `vendor_boot` 外，不要刷 `lk`、`preloader`、`boot`、`init_boot`、`super` 等其它分区（也不要使用第三方 patched vbmeta）。
3. **首次进入**：系统重启后执行 `adb reboot recovery`（或关机按 电源+音量下）进入 TWRP；**不要依赖 fastbootd 下的 `fastboot reboot recovery`**——本机实测该命令返回 `OKAY` 但手机不重启。启动到 TWRP 经典 3.7.1 界面后，先看 `/tmp/recovery.log`（或 Advanced → Log）确认 `op60f9l1: wait tee_ready=1 ... keymint=running keystore2=running`；等待数秒再输入锁屏密码解密 /data（ColorOS 16/17 FBE 元数据解密依赖 Trustonic TEE，已内置动态 KeyMint VersionInfo 修正）。若提示凭据错误，检查内核与系统版本是否匹配，以及日志中 `trustonic_start:`/`early_tee:` 记录。
4. **Format Data**：本镜像已修复 `/mnt/vendor` 等挂载导致 `Unable to unmap dynamic partitions` 的 EBUSY 问题；但格式化会清空内部存储，请先备份。
5. **MTP 默认关闭**：需要传文件时在 Mount 页手动开启（或重启后按需开启）；开机自动起 MTP 已禁用，避免 USB 死亡。
6. **OTA**：内置 `otacerts.zip`（ColorOS OTA 公钥）与 `update_engine_sideload`、`mtk_plpath_utils`，支持卡刷官方 OTA 包（A/B payload）；vendor_boot v4 下“重刷 TWRP”和安装后自动重刷已隐藏/跳过。
7. **备份**：Backup 页可勾选新增的 `modem/persist/protect1/protect2/nvdata/nvcfg/frp/proinfo/nvram/otp/boot_para/para` 等校准与 NV 分区（OrangeFox/PBRP 风格）。
8. **回滚**：一键工具菜单 `[2]` 自动按当前固件匹配 `08-一键刷入工具\stock\vendor_boot-<版本>.img` 刷回；手动方式：fastbootd 下先 `fastboot flash vendor_boot_<当前槽位> stock\vendor_boot-<当前固件>.img`，若要彻底回原厂/准备 OTA，再 `fastboot flash vbmeta_<当前槽位> <原厂 vbmeta 备份>`（`07-原厂镜像/stock/` 与工具 `stock\` 均备好 14 个版本原厂镜像）。
9. **已知未在真机验证项**：截至 2026-12-31 晚，仅 `17.0.0.101` 完成真机验证（经典 UI、中文、触控、/data 密码解密、TEE/KeyMint、ADB root、存储挂载正常，详见第 12 节）；其余 13 个版本仅完成镜像交叉验证，尚未逐版本真机验证。震动体感、备份/恢复全流程、MTP 传输、OTG、卡刷 OTA 尚未逐项实测；Vulkan/显示面板驱动、TEE 解密耗时、其它固件的显示/触控差异需后续逐版本确认。

---
## 9. ColorOS 17 fastboot 锁死 与 MTK 传言：本轮调研结论（摘要）

完整证据链、引文与来源 URL 见 `03-ColorOS17-fastboot与MTK-TWRP调研及对策.md`。

- **ColorOS 17 进不去 fastboot 的根因**：一加在引导层做了授权拦截。高通 `abl` 逆向显示 ColorOS 16 内测版因 `ecdt` 的 `Beta` 类型被拦（`NOT ALLOW fastboot when special version!` → 重启），16 正式版写回 `Normal` 恢复；ColorOS 17 改为 `ocdt` 的 `osig` 项目号白名单 + **`reserve` 分区 RSA 设备授权记录**（绑定序列号/机型/权限）校验，不通过即 `fastboot_unlock_verify error and reboot`（0x3E），现象即 Fastboot Mode 一闪而过回系统。PLF110 为 MTK 平台（`preloader`+`lk`，无 `abl`），不能照搬高通 `abl` 降级法；社区实测与项目此前线刷实践均表明：**ColorOS 17 只剩 fastbootd 可用**。
- **对策**：统一 `adb reboot fastboot` → fastbootd（`is-userspace: yes`）→ `fastboot flash vendor_boot_<slot>`。严禁在系统起不来时 `fastboot reboot fastboot`（2026-10-02 事故真实原因：系统完全损坏时仍尝试进 fastbootd，导致每次重启都尝试进入 fastbootd 而无法进入、反复重启，**不是 ARB 熔断**）；不建议降级/替换 `lk`/`preloader`（MTK 无公开 DA、同机 YARP 也没有熔断说法或引导降级验证）；严禁回锁 BL。
- **“MTK 刷不了第三方 TWRP”**：非天生不可，而是 10 项工程门槛（vendor_boot v4 双 fragment、platform 模块/DTB 与 OTA 绑定、AVB 参数、64MiB 上限、Trustonic TEE + KeyMint 3 AIDL 解密、经典 UI 基线、A/B 槽位、无公开 DA 导致救砖门槛高、马达/显示差异、fastboot 入口与 `0E8D:201C` 驱动）需同时解决。本项目在 14 个固件版本上已全部解决并通过验证，剩余仅真机显示/触控/震动/TEE 耗时验收。

## 10. 一键刷入工具（`08-一键刷入工具/`）

- 入口：`一键刷入TWRP.bat` → `Flash-TWRP.ps1`（PowerShell 5.1）；自检：`Self-Test.ps1`（结果 `SELF_TEST_SUMMARY pass=27 fail=0`，日志 `06-测试与日志/flash_tool_selftest.log`）。
- 功能：自动识别固件/内核/槽位；精确匹配 → 同内核唯一候选二次确认 → 多候选手动选择 → 无匹配停止并指引自助适配；强制 64MiB + SHA256 校验；BL 锁定/错机型拦截；刷前尝试 `su` dd 在线备份；只写 `vendor_boot_<当前槽>`；一键回滚；USB 驱动安装（Google USB Driver r13 官方签名、OPPO USB Driver V4.0.1.6、MTK USB All V1.0.8、社区 fastboot_driver_64.exe 备用）；设备诊断（adb/fastboot/PNP）；会话日志 `logs\session_*.log`。
- 驱动重点：ColorOS 17 的 fastbootd 枚举为 `VID_0E8D&PID_201C`（联发科 fastboot，`Prot_03`），Windows 无默认 WinUSB 映射 → `fastboot devices` 为空；工具附 `drivers\驱动安装与WinUSB手动绑定说明.md`，用系统自带 **WinUsb Device** 手动绑定（无需第三方签名驱动）。
- 附带：`platform-tools`（adb 1.0.41 / fastboot 37.0.1）、`tools\payload-dumper-go.exe`（从 OTA 提取原厂分区）、`docs\DeepTesting-官方深度测试APK.apk`、`tools\README-自助适配新固件.md`、`README-使用说明.md`。
- 自检覆盖：14 份 TWRP 镜像 + 14 份原厂回滚镜像 SHA256/大小/清单一致；adb/fastboot 可执行；驱动与附带文件齐全；3 个 ps1 语法解析 0 错误；内置模拟测试 9 项（精确匹配、唯一内核回退、多候选不自动选、未收录内核、锁 BL 拦截、错机型拦截、篡改镜像拒刷、回滚干跑、端到端干跑）全部 PASS；无设备时 `-Action Flash` 正常提示不卡死。

## 11. 本轮新增/更新文件清单（2026-12-31）

- 新增原厂镜像：`07-原厂镜像/stock/vendor_boot-{15.0.2.206,15.0.2.303,15.0.2.305,15.0.2.306,15.0.2.410,15.0.2.501,15.0.2.600,16.0.7.200,16.0.10.501}.img` + `SHA256SUMS.txt`。
- 新增打包产物（`05-构建产物/`）：上述 9 个版本对应的 `PLF110_TWRP-3.7.1-classic_<fw>_kernel<kver>.img` 及 `.sha256`、`.pack.log`、`.vboot_info.txt`，累计 **14 份**。
- 脚本更新：`02-工具链/scripts/pack_all.sh`、`verify_all.sh`（扩至 14 版本）；新增 `probe_stock_kver.py`（从原厂 `.ko` vermagic 读内核版本）。
- 验证日志：`06-测试与日志/verify_all_14.log`、`verify_<fw>.log` 共 14 份、`flash_tool_selftest.log`。
- 调研文档：`00-计划与说明/03-ColorOS17-fastboot与MTK-TWRP调研及对策.md`。
- 一键工具：`08-一键刷入工具/` 全套（14 TWRP 镜像 + 14 原厂镜像 + platform-tools + 驱动 + 说明 + 自检）。

---

## 12. 真机验证与发布记录（2026-12-31 晚）

### 12.1 刷前备份（已拉回电脑）

设备序列号 `3B659U01KK800000`，刷前系统 `PLF110_17.0.0.101(CN01)`，内核 `6.1.157-android14-11-o-ga05da223fb30`，当前槽位 `a`。备份目录：`06-测试与日志/backup_20261231_183148/`：

| 文件 | 大小 (B) | SHA256 |
|---|---|---|
| `vendor_boot_a_backup.img` | 67,108,864 | `89797f08b3648ff017be67197727d2fc316168da551355b9e12ff2bb462e4f8e`（= 原厂 `stock/vendor_boot-17.0.0.101.img`） |
| `vbmeta_a_backup.img` | 8,388,608 | `716b40348bd3ecc50d7982f2f54f902c61860f4a2ae1257fdca27fd7e2dac10d`（原厂 flags=0） |
| `vbmeta_system_a_backup.img` | 8,388,608 | `4fc88650ec953ce478e885c856ef26a93b110effd75c19ce7307159e1ed44064` |
| `vbmeta_vendor_a_backup.img` | 8,388,608 | `2520d648d9762acc597d2a9a96da942e92669e6813578de376721da98f4bb8da` |

### 12.2 刷入过程与真机验证结果

1. 原 `vbmeta_a`：`alg bytes[28..31]=00 00 00 01`，`flags bytes[120..123]=00 00 00 00`。
2. fastbootd 内按同机 YARP README 要求先关闭 AVB：`fastboot --disable-verity --disable-verification flash vbmeta_a vbmeta_a_backup.img` → `Rewriting vbmeta struct at offset: 0`、`Sending/ Writing OKAY`、exit=0。
3. `fastboot reboot` 回系统：24 秒后 adb 上线，`ro.build.display.id=PLF110_17.0.0.101(CN01)`；root 回读 `vbmeta_a` flags = `00 00 00 03`（verity + verification 均禁用）。证明先关 vbmeta 后原厂系统仍可正常启动。
4. 再次 `adb reboot fastboot` 进入 fastbootd：`is-userspace: yes`、`current-slot: a`、`unlocked: yes`。
5. 校验本地镜像 SHA256 = `8d2ca42a046793eda2507daf6c0a61d0e8fac654c50e0a6aec85cd598d2add4a`（与 `manifest.csv` 一致、64 MiB）后执行 `fastboot flash vendor_boot_a PLF110_TWRP-3.7.1-classic_17.0.0.101_kernel6.1.157.img` → `Sending 'vendor_boot_a' (65536 KB) OKAY` / `Writing OKAY` / exit=0。
6. **fastbootd 重启特性**：`fastboot reboot recovery` 返回 `Rebooting into recovery OKAY` 但手机实际不重启（adb 仍以 `recovery` 状态在线、fastbootd 界面停留）；通过 fastbootd 界面手动选择重启到 recovery 后进入 TWRP。之后从系统进入请用 `adb reboot recovery` 或电源+音量下。
7. **TWRP 启动日志**（已拉取 `device_twrp_recovery.log`、`device_twrp_recovery_after_screenoff.log`、`device_twrp_early_tee.log`）：
   - `Starting TWRP 3.7.1_16-op60f9l1-e3b5be4f-dirty`；`I:LANG: zh_CN`；`Starting the UI...`；`=> Processing /etc/recovery.fstab`；
   - `early_tee: persist mounted, mcRegistry=ok / mobicore stable=3, svc=running`；
   - `I:op60f9l1: wait tee_ready=1 waited=2250ms keymint=running keystore2=running`；
   - `User 0 Decrypted Successfully!`、`I:All found users are decrypted.`、`New storage path after decryption: /data/media/0`；
   - 全日志 `^E:` 错误行数为 0。
8. **功能验证（adb/日志）**：
   - `ro.twrp.version=3.7.1_16-op60f9l1`；`ro.build.product`/`ro.product.device=op60f9l1`；`ro.bootmode=recovery`；`ro.hardware=mt6989`；`ro.boot.slot_suffix=_a`；
   - adb shell 为 `uid=0(root)`（context `u:r:su:s0`）；`adbd` 正常；KeyMint/Gatekeeper（trustonic）、`keystore2` 进程运行；
   - 触控：`touchpanel` 对应 `event2` 存在，用户已通过触屏输入密码完成解密；显示：`/sys/class/drm/card0-DSI-1/modes = 1080x2392`；背光节点当前 2048（max 4095）；
   - `/data`：解密后 `/dev/block/dm-24` f2fs rw 挂载，总 221G / 已用 172G / 可用 49G，`/data/media/0` 可访问；`/metadata`、`/cache`、`/mnt/vendor/persist`、`/mnt/vendor`、`/mnt/odm`、`/mnt/vendor_dlkm`、`/mnt/odm_dlkm` 均已挂载；
   - MTP 默认关闭：`sys.usb.config=adb`，无 mtp 进程（`tw_mtp_enabled=false` 生效）；
   - `recovery.fstab` 已包含 12 个新增 `backup=1` 分区条目（modem/persist/protect1/protect2/nvdata/nvcfg/frp/proinfo/nvram/otp/boot_para/para）；实际逐个备份/恢复尚未测试；
   - 已向 `/sys/class/leds/vibrator/brightness` 写入 `100→0` 触发一次震动（节点可写，体感待用户确认）。
9. **尚未逐项实测**：备份/恢复整流程、MTP 开关与传输、OTG exFAT/NTFS、卡刷官方 OTA、Sideload、File Manager、Terminal、截图、其余 13 个固件版本真机启动。

### 12.3 已知问题：点“息屏”不熄屏，只出现时钟 + 滑动解锁层（v1.0.0 暂不修）

- **现象**：在 TWRP 内点击“息屏”（或按电源键触发 `togglebacklight`）后，屏幕不熄灭也不降背光；顶部保留/透出小号时间（如 18:42），底部出现“滑动滑块解锁”；滑动解锁后才能继续操作。
- **源码定位（已确认）**：
  1. `device/oneplus/op60f9l1/BoardConfig.mk` 第 132-149 行附近同时写了 `TW_NO_SCREEN_TIMEOUT := true`（注释为“Debug-friendly defaults for the first boot”）与 `TW_NO_SCREEN_BLANK := true`。
  2. `bootable/recovery/gui/blanktimer.cpp` 中 `checkForTimeout()`、`resetTimerAndUnblank()`、`blank()` 的实现全部包在 `#ifndef TW_NO_SCREEN_TIMEOUT` 内，因此被编译为空函数；`setTime(0)` 也不启用自动超时。
  3. 但 `GUIAction::togglebacklight()`（`gui/action.cpp:1882`）→ `blankTimer.toggleBlank()` 未被保护：`state` 永远是 `kOn`，`blank()` 为空后才执行 `PageManager::ChangeOverlay("lock")`。
  4. `lock` 页面定义在 `gui/theme/common/portrait.xml`（约 4455 行）：`<background color="%semi_transparent%"/>`、`unlock_icon`、`<slider>` 文案“滑动滑块解锁”；滑块动作是空参数的 `overlay` → `ChangeOverlay("")` → `SetOverlay(NULL)`，直接移除遮罩。因此无需真正唤醒即可解锁，`blankTimer` 状态也从未离开 `kOn`。
  5. 综上：**不是显示/触控/面板驱动故障**，也不会调用 `gr_fb_blank(true)` 或写亮度 0；只是 `TW_NO_SCREEN_TIMEOUT` 关掉了熄屏逻辑，而 `toggleBlank()` 仍会弹出半透明锁屏遮罩（顶部时钟来自其下主页标题栏透出）。
- **影响评估**：**不影响任何实际功能**（备份、恢复、刷写、/data 解密、ADB、挂载、文件管理均不依赖该遮罩；操作进行中弹出遮罩时后台操作仍在继续，滑动即可继续操作）。唯一影响是外观/体验：误以为“锁屏/息屏”，屏幕继续常亮耗电；长时间不操作时因 `TW_NO_SCREEN_TIMEOUT=true` 本来也不会自动熄屏。
- **后续修复方向（本版按用户要求先不修）**：二选一或组合——(a) 移除 `TW_NO_SCREEN_TIMEOUT := true` 并评估是否同时移除 `TW_NO_SCREEN_BLANK := true`，让 `blank()` 恢复写亮度 0 / `gr_fb_blank(true)`；(b) 若不需要息屏按钮，可在经典主题 `ui.xml` 中移除/屏蔽触发 `togglebacklight` 的绑定，避免只弹遮罩。修复后需真机回归熄屏/唤醒/滑动解锁/操作中遮罩行为。

### 12.4 对旧说法的修正

- 第 8 节原写“该镜像不破坏 vbmeta 校验链、不要刷 vbmeta”不准确，**以 12.2 为准**：自定义 `vendor_boot` 内容已变，实测必须在 fastbootd 用原厂 `vbmeta_<槽位>` 备份执行 `--disable-verity --disable-verification flash vbmeta_<槽位>` 关闭 AVB 校验后再刷 TWRP；`03` 文档 1.5 节的 YARP 前置要求是对的。
- `08-一键刷入工具` v1.0.0 的代码/流程仍未内置 vbmeta 关闭与恢复步骤（也未检测 flags）；发布说明已用醒目提示要求用户先手动执行，下一版工具应补齐（同时修正 `ro.boot.flash.locked` 被伪装模块影响时的 BL 检查逻辑）。
- “刷低版本会 ARB 熔断/eFuse”仍为已撤销的错误说法（见第 191 行）；2026-10-02 事故真实原因是系统完全损坏时反复尝试进 fastbootd 失败导致重启循环，与本项目 vbmeta 操作无关。

---

*本文件已更新至最终构建、全固件适配、调研、一键工具验证与 2026-12-31 晚真机刷入验证状态。*
