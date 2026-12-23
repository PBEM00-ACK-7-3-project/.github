# OPPO R17 · PBEM00

我们在把搭载 Snapdragon 670 的 OPPO R17 移植到 **LineageOS 24.0（Android 17）** 和 **Android Common Kernel 7.3 LTS**。这里维护从板级驱动到 Android 硬件服务的代码。移植仍在进行，仓库里的内核文件不是可直接刷入的 ROM。

## 从哪里开始？

| 你要做的事 | 入口 | 分支 |
| --- | --- | --- |
| 把 R17 加到已有的 LineageOS 源码树 | [本地 manifest](https://github.com/PBEM00-ACK-7-3-project/manifest) | `main` |
| 修改产品配置、音频、蓝牙、指纹或背光服务 | [Android 设备树](https://github.com/PBEM00-ACK-7-3-project/android_device_oppo_PBEM00) | `lineage-24.0` |
| 追踪原厂依赖，或开发 Mesa、WebRTC、QRTR 等组件 | [Vendor](https://github.com/PBEM00-ACK-7-3-project/proprietary_vendor_oppo_PBEM00) | `lineage-24.0` |
| 调整驱动、内核配置或硬件描述 | [SDM670 内核源码](https://github.com/PBEM00-ACK-7-3-project/android-linux-7.3-kernel-sdm670) | `android18-7.3-lts` |
| 核对 Android 构建实际使用的镜像和 DTB | [内核预编译件](https://github.com/PBEM00-ACK-7-3-project/sdm670-kernel-prebuilts) | `lineage-24.0` |

## 两棵源码树如何配合

Android 侧的 `device/oppo/PBEM00` 决定产品装入哪些服务和配置，`vendor/oppo/PBEM00` 提供对应的源码组件与存量厂商文件。两者都由本地 manifest 同步。

内核在另一棵树里构建。Android 构建从 `device/oppo/PBEM00-kernel` 读取 `Image.gz` 和 `dtbs/soc.dtb`，依次拼成内核载荷。**只改内核源码，不会改变下一次 Android 构建使用的内核。** 更新预编译件时还要核对同批板级 DTBO 和模块。

## 参与开发

- 新写或替换的 HAL、库和服务请提交源码、构建规则和安装配置。提交前阅读 [源码交付规则](https://github.com/PBEM00-ACK-7-3-project/proprietary_vendor_oppo_PBEM00/blob/lineage-24.0/CONTRIBUTING.md)。
- 报告问题时，请写明机型、相关仓库的提交号、复现步骤和预期结果。涉及启动或驱动时，附上内核版本、模块批次及去除个人信息的日志片段。
- 请区分编译通过、设备启动和具体功能可用。例如，音频服务能启动并不能证明扬声器播放和麦克风录音都正常。
