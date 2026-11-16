# Redmi K60 (Mondrian) Linux 移植

本仓库记录 Redmi K60 的 Linux 适配进度和上游 `make` 编译方法。内核源码与设备树单独维护在 [linux-mondrian 内核仓库](https://git.ltyliu.top/liu/linux-mondrian)。

## 设备

- 机型：Redmi K60，型号 `23013RK75C`，代号 `mondrian`
- SoC：Qualcomm SM8475
- 内存与存储：16 GiB RAM、512 GB UFS
- 内核基线：Linux stable v7.3.4
- 系统目标：Debian 13 ARM64 + GNOME

## 适配状态

状态更新：2026-11-16。

| 项目 | 当前状态 |
| --- | --- |
| 启动 | Linux 7.3.4 已从 UFS 持久启动，Debian 进入 GDM 登录界面 |
| 存储 | SM8475 UFS 控制器和 QMP PHY 工作；userdata 使用 Btrfs，`@root` 与 `@home` 子卷正常挂载，文件系统扩展至约 462 GiB |
| 显示 | 使用 bootloader 保留的 framebuffer 和 `simplefb`，可显示 GNOME 登录界面；原生 DRM/KMS 与 GPU 加速尚未适配 |
| 调试 | USB ACM 串口可用，可登录系统并读取内核日志 |
| SSH | Debian 中已安装并启用 SSH；USB 网络 gadget 尚未接通，当前不能通过 USB 网络 SSH 登录 |
| 触控与其他外设 | 触控、Wi-Fi、蓝牙、音频、相机、蜂窝网络和休眠尚未适配 |

UFS 设备树位于 `arch/arm64/boot/dts/qcom/sm8475-xiaomi-mondrian-ufs.dtsi`，PHY 使用 `0x1d80000` 地址和 `0x2000` 长度。板级入口为 `sm8475-xiaomi-mondrian.dts`，并由同目录 `Makefile` 注册，因此可以使用内核原生 Kbuild 目标编译。

当前 UFS 启动配置将 Qualcomm UFS、SM8475 QMP UFS PHY 和 Btrfs 编入内核。启动镜像、initramfs 与 Debian rootfs 不在内核源码仓库中。

## 编译内核与设备树

以下命令在 ARM64 交叉编译主机上运行，要求安装 `aarch64-linux-gnu-gcc` 和 Linux 内核构建依赖。

```sh
git clone https://git.ltyliu.top/liu/linux-mondrian.git
cd linux-mondrian

export ARCH=arm64
export CROSS_COMPILE=aarch64-linux-gnu-

make O=out defconfig
make O=out -j"$(nproc)" Image qcom/sm8475-xiaomi-mondrian.dtb
```

生成文件：

- 内核：`out/arch/arm64/boot/Image`
- Redmi K60 DTB：`out/arch/arm64/boot/dts/qcom/sm8475-xiaomi-mondrian.dtb`

构建手机 UFS 根文件系统所用内核时，UFS 主机、Qualcomm UFS 驱动、QMP UFS PHY、Btrfs 与 initramfs 支持需设为内建（`=y`）。可用 `make O=out menuconfig` 配置后，再运行上面的 `Image` 和 DTB 目标。上述命令生成内核与设备树；Android boot image 打包和 rootfs 制作不属于本仓库内容。

## 内核源码

- [内核仓库首页](https://git.ltyliu.top/liu/linux-mondrian)
- [Mondrian 板级 DTS](https://git.ltyliu.top/liu/linux-mondrian/src/branch/main/arch/arm64/boot/dts/qcom/sm8475-xiaomi-mondrian.dts)
- [Qualcomm DTS Makefile 注册项](https://git.ltyliu.top/liu/linux-mondrian/src/branch/main/arch/arm64/boot/dts/qcom/Makefile)
