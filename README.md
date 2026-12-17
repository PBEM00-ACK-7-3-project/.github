本项目面向 OPPO R17（PBEM00，Snapdragon 670 / SDM670 + PM660/PM660A），将设备的用户态与内核迁移到公开的 LineageOS 24.0（Android 17）与 Android Common Kernel `android18-7.3-lts`（Linux 7.3.1）。

## 最终目标

- 在 PBEM00 上完成 LineageOS 24.0（Android 17）移植：设备配置、系统集成、HAL 与内核以同一套公开仓库维护，可从公开源码与预编译件完成 ROM 构建。
- 内核以 `android18-7.3-lts` 为基座：SDM670 平台设备树与板级驱动在树内维护，驱动、设备树与 `gki_defconfig` 保持上游化结构；内核模块与内核由同批源码、配置和工具链构建交付。
- 用户态 HAL 按 LineageOS 24.0 / Android 17 所在代的公开接口实现，VINTF、SELinux 标签与安装路径随源码模块维护；以公开 LineageOS 24.0 为目标形态。
- 新增或重写的实现一律以源码提交交付，不通过预编译二进制替代源码；构建输入、许可与安装路径可审查。

## 仓库总览

| 仓库 | 分支 | 内容 |
|---|---|---|
| [manifest](https://github.com/PBEM00-ACK-7-3-project/manifest) | `main` | LineageOS 24.0 本地 manifest，固定设备树、vendor 与内核预编译件的检出路径 |
| [android_device_oppo_PBEM00](https://github.com/PBEM00-ACK-7-3-project/android_device_oppo_PBEM00) | `lineage-24.0` | 设备树、板级配置与 HAL 源码 |
| [proprietary_vendor_oppo_PBEM00](https://github.com/PBEM00-ACK-7-3-project/proprietary_vendor_oppo_PBEM00) | `lineage-24.0` | 原厂提取件与 `opensource/` 下的源码构建组件 |
| [android-linux-7.3-kernel-sdm670](https://github.com/PBEM00-ACK-7-3-project/android-linux-7.3-kernel-sdm670) | `android18-7.3-lts` | 7.3 内核源码；`android18-7.3-lts-pure` 为不含 PBEM00 改动的上游基线分支 |
| [sdm670-kernel-prebuilts](https://github.com/PBEM00-ACK-7-3-project/sdm670-kernel-prebuilts) | `lineage-24.0` | 预编译内核 `Image.gz` 与设备树 `dtbs/soc.dtb` |

## 系统构成

- **内核**：设备树位于 `android-linux-7.3-kernel-sdm670` 的 `arch/arm64/boot/dts/qcom/pbem00/`，构建出 `sdm670-oppo-pbem00-soc.dtb`（启动用 SoC 基础设备树）与 `sdm670-oppo-pbem00-overlay.dtbo`（板级叠加层）；配置入口为 `arch/arm64/configs/gki_defconfig`。ROM 构建使用 `sdm670-kernel-prebuilts` 提供的 `Image.gz` 与 `dtbs/soc.dtb`。
- **设备树与 HAL**：`android_device_oppo_PBEM00` 包含 AIDL 音频 HAL（tinyalsa）、音频厂商参数适配、蓝牙内核 HCI HAL、指纹 HAL、sysfs 背光服务、IMS shim、init 脚本、SELinux 策略、资源叠加层与 OTA 脚本等。
- **Vendor**：`proprietary_vendor_oppo_PBEM00` 的 `proprietary/` 保存从原厂 `PBEM00-user 10 QKQ1.190918.001 1638515255 release-keys` 固件提取的存量闭源文件；`opensource/` 提供源码构建组件，包括 Mesa 图形栈、WebRTC 音频预处理、QSEE、QRTR、rmtfs 与 pd-mapper。
- **清单**：`manifest` 仓的 `pbem00.xml` 将上述三个运行期仓库映射到 LineageOS 源码树的固定路径，`sdm670-kernel-prebuilts` 固定检出为 `device/oppo/PBEM00-kernel`。

## 快速开始

在 LineageOS 24.0 源码树根目录执行：

```sh
repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs
git clone https://github.com/PBEM00-ACK-7-3-project/manifest .repo/local_manifests
repo sync -c --force-sync --no-clone-bundle --no-tags -j$(nproc)

source build/envsetup.sh
lunch lineage_PBEM00-userdebug
m bacon
