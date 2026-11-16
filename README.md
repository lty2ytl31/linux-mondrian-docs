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

当前 UFS 启动配置将 Qualcomm UFS、SM8475 QMP UFS PHY 和 Btrfs 编入内核。Android boot image 包含内核、initramfs 和设备树；Debian Btrfs rootfs 单独放在手机 `userdata` 分区，不嵌入 boot image。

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

构建手机 UFS 根文件系统所用内核时，UFS 主机、Qualcomm UFS 驱动、QMP UFS PHY、Btrfs 与 initramfs 支持需设为内建（`=y`）。可用 `make O=out menuconfig` 配置后，再运行上面的 `Image` 和 DTB 目标。内核源码仓库提供内核与原始设备树；本节说明最终 DTB 和 Android boot image 的设备侧打包要求。

## 打包为 Android boot image

本机已启动的 `boot_b` 镜像使用 Android boot header v2，`vendor_boot_b` 保持独立。v2 格式将 DTB 放在 boot image 中；本项目按该设备已运行的 v2 启动链打包。格式字段见 [AOSP boot image header 文档](https://source.android.com/docs/core/architecture/bootloader/boot-image-header)，打包工具为 [AOSP mkbootimg](https://android.googlesource.com/platform/system/tools/mkbootimg/+/refs/heads/main/mkbootimg.py)。

打包前准备这三个文件：

- `Image`：上一步编译的 ARM64 内核。
- `initramfs.cpio.gz`：gzip 压缩的 `newc` initramfs，包含静态 BusyBox、`/init` 和 `/etc/k60-root.uuid`。本机 `/init` 按 GPT 分区名找到 `userdata`，核对 Btrfs UUID，挂载 `@root` 后切换到 Debian 的 `/sbin/init`。
- `mondrian-minimal.dtb`：为手机启动准备的最终 DTB。除板级 DTS 外，还需包含实际内存区间和保留区、`/chosen/bootargs`、initramfs 起止地址，以及当前 ABL 会应用的 B 槽 DTBO 符号。当前设备启动参数中的 `dtbo_idx` 为 34；直接把 Kbuild 生成的原始 DTB 作为最终 DTB 会漏掉这些启动配置。

以下变量使用本机已运行的 UFS 镜像构建目录；如果 `Image`、initramfs 或最终 DTB 放在其他目录，请对应修改路径：

```sh
OUT=out/linux-7.3.4-mondrian-minimal
KERNEL="$OUT/arch/arm64/boot/Image"
RAMDISK="$OUT/initramfs.cpio.gz"
DTB="$OUT/mondrian-minimal.dtb"
BOOTARGS='rdinit=/init panic=0 oops=panic console=ttyMSM0,115200n8 console=tty0 earlycon keep_bootcon loglevel=8 fbcon=font:TER16x32 clk_ignore_unused pd_ignore_unused'

mkbootimg \
  --header_version 2 \
  --pagesize 4096 \
  --base 0xa2e00000 \
  --kernel_offset 0x00000000 \
  --ramdisk_offset 0x03000000 \
  --dtb_offset 0x03400000 \
  --tags_offset 0x03800000 \
  --kernel "$KERNEL" \
  --ramdisk "$RAMDISK" \
  --dtb "$DTB" \
  --cmdline "$BOOTARGS" \
  --os_version 17.0.0 \
  --os_patch_level 2026-11 \
  --board mondrian \
  -o "$OUT/mondrian-debian-ufs-large-console.img"

file "$OUT/mondrian-debian-ufs-large-console.img"
```

`mkbootimg` 按 `base + offset` 写入加载地址：kernel 为 `0xa2e00000`、ramdisk 为 `0xa5e00000`、DTB 为 `0xa6200000`、tags 为 `0xa6600000`。设备树中的 `linux,initrd-start` 设为 `0xa5e00000`，`linux,initrd-end` 设为该地址加 initramfs 文件大小；该范围须与镜像中的 ramdisk 对应。示例命令会生成 Android boot image，不会写入手机分区。

本机已生成的镜像由 `file` 识别为 Android boot image，页大小为 4096 字节。该产物使用上面的 header、偏移和启动参数；Android boot image 仅承载启动所需文件，Debian rootfs 仍是 userdata 上的独立 Btrfs 文件系统。

## 内核源码

- [内核仓库首页](https://git.ltyliu.top/liu/linux-mondrian)
- [Mondrian 板级 DTS](https://git.ltyliu.top/liu/linux-mondrian/src/branch/main/arch/arm64/boot/dts/qcom/sm8475-xiaomi-mondrian.dts)
- [Qualcomm DTS Makefile 注册项](https://git.ltyliu.top/liu/linux-mondrian/src/branch/main/arch/arm64/boot/dts/qcom/Makefile)
