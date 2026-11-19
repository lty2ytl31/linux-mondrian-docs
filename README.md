# Redmi K60 (Mondrian) Linux 移植

本仓库记录 Redmi K60 的 Linux 适配进度和上游 `make` 编译方法。内核源码与设备树维护在 [linux-mondrian 内核仓库](https://git.ltyliu.top/liu/linux-mondrian)，Debian 用户空间模块和系统配置维护在 [linux-mondrian-debian 仓库](https://git.ltyliu.top/liu/linux-mondrian-debian)。

## Wi-Fi（QCA6490）

Wi-Fi 使用主线 ath11k PCI 驱动。设备树启用 PCIe 0、SM8475 专用 QMP PHY 和 WCN6855 电源时序，PCIe MSI 由控制器提供。接线与电源来自本机原厂运行时设备树；同 SoC 的 PHY/MSI 方案参考 [diting-ubuntu](https://github.com/royka1/diting-ubuntu)。源码已包含 SM8475 PHY，无需再导入该 PHY 补丁。

本机识别为 WCN6855 hw2.1，使用保留的 modem_b 分区中 QCA6490 的 `amss20.bin`、`m3.bin` 和 `bd_m11agf.elf`。板级文件依据本机原厂 cnss2.ko 的平台、地区和 chip ID 选择；WLAN 地址从本机 persist 读取，在手机本地生成 ath11k 的 board-2.bin。原厂固件和设备地址不随源码分发。

用户通过 GNOME 连接后，5 GHz、80 MHz、双空间流工作，发送协商速率 866.7 Mbit/s；DHCP、DNS 和 HTTPS 访问成功，收发错误计数为 0。驱动模块和自动连接设置已持久保存，重启后自动连接和联网已通过。SSH 服务的主机密钥生成顺序已修复，可通过 Wi-Fi 登录普通账户。

Wi-Fi 天线供电 L7E 当前保持开启；后续电源管理适配时改为随消费者启停。监管数据库已改用上游签名版本，后续 initramfs 打包应同时加入该数据库及签名，消除内核早期文件读取错误。

## 设备

- 机型：Redmi K60，型号 `23013RK75C`，代号 `mondrian`
- SoC：Qualcomm SM8475
- 内存与存储：16 GiB RAM、512 GB UFS
- 内核基线：Linux stable v7.3.4
- 系统目标：Debian 13 ARM64 + GNOME

## 适配状态

状态更新：2026-11-19。

| 项目 | 当前状态 |
| --- | --- |
| 启动 | Linux 7.3.4 已从 UFS 持久启动，Debian 进入 GDM 登录界面 |
| 存储 | SM8475 UFS 控制器和 QMP PHY 工作；userdata 使用 Btrfs，`@root` 与 `@home` 子卷正常挂载，文件系统扩展至约 462 GiB |
| 显示 | 原生 DPU 与 DSI 驱动已接管屏幕，GNOME Wayland 使用 GPU 渲染；Settings 已恢复 GPU 渲染，Firefox 和 Settings 快速缩放窗口时仍有卡顿与撕裂 |
| 触摸 | Goodix GT9916S 通过主线 Berlin SPI 驱动工作；重启后可自动使用，用户确认点击位置和多指操作正常 |
| GPU | Adreno 730v3 以 `FD725` 工作；Mesa 25.0.7 的 OpenGL ES 无屏绘制通过，普通用户连续 24 轮绘制通过 |
| 屏幕键盘 | 250% 横屏时的底部按键截断已修复；重启后用户确认空格和 `?123` 能使用 |
| 刷新率 | 1440×3200 的 60 Hz、120 Hz 均已启用；GNOME“显示器”可切换，双向切换后画面和触摸正常 |
| CPU 信息 | 已修复 libgtop 的 ARM 核心名称识别；GNOME“关于”显示 Cortex-X2、Cortex-A710 × 3、Cortex-A510 × 4 |
| 按键与休眠 | 音量键、电源键及短按睡眠/唤醒正常 |
| 电池与有线充电 | 电池状态读取和基础充电已工作；原装 67 W 充电器可充电，USB PD PPS 自动认证已配置 |
| USB | OTG 已识别 U 盘，安装 NTFS 用户态驱动后大分区可正常访问；USB ACM 在 OTG 镜像下未被电脑识别，早期故障串口恢复仍待处理 |
| 调试与 SSH | USB ACM 曾用于登录系统和读取内核日志；SSH 已启用，可通过 Wi-Fi 登录普通账户 |
| Wi-Fi | QCA6490 / ath11k PCIe 已工作；2.4/5 GHz 扫描、5 GHz 双天线连接、DHCP、DNS 和 HTTPS 访问成功，重启后自动连接和联网已通过 |
| 其他外设 | 蓝牙、相机和蜂窝网络未适配；扬声器适配按用户要求暂停 |

内核适配源码和设备树已合并到内核仓库 `main`，合并提交为 `f2375f7`，设备适配提交为 `ae68cf2`。仓库只包含内核源码和设备树，不含构建产物或原厂固件。Debian 系统模块已单独放入公开的 `linux-mondrian-debian` 仓库。

GPU 使用 `sm8475-xiaomi-mondrian-gpu.dtsi` 和主线 `drm/msm`，当前启动参数为 `msm.separate_gpu_kms=0`，DPU 和 Adreno 绑定到同一个 DRM 设备。本机所用的 SQE、GMU 和签名固件从手机原 Android vendor 分区提取，分别存放在 `/usr/lib/firmware/qcom/a730_sqe.fw`、`/usr/lib/firmware/qcom/gmu_gen70000.bin` 和 `/usr/lib/firmware/qcom/mondrian/a730_zap.*`；项目不分发这些固件。

先前显示由固件保留的单块 framebuffer 输出，`simpledrm` 通过 CPU 复制画面并使用软件模拟的刷新事件。4 秒自动动画中，桌面收到 74 次动画回调，CPU 采样约 3.78 秒位于屏幕复制路径。尝试通过 `memory-region` 使用另一条复制路径后，相同动画为 36 次回调，设备树改动已撤销。

同 SoC 参考：[Redmi K50 至尊版 / Xiaomi 12T Pro 的主线移植](https://github.com/royka1/diting-ubuntu/blob/main/docs/BRINGUP_STATUS.md)已实测 GPU 和原生 DSI 显示；其显示设备树使用 GPIO 0 复位、GPIO 86 接 TE、GPIO 66 控制面板电源，与本机原厂接线一致。[Xiaomi Pad 6 Pro 主线移植](https://github.com/yzddmr6/xiaomipad-6pro-mainline)报告 Adreno 730 硬件加速和 120 Hz 原生显示可用。本机 K60 面板为 1440×3200、四通道 DSI 命令模式、DSC 1.2；60 Hz 模式采用 720×32 像素的压缩切片、每包两个切片，面板核心电源为 1.07 V。原厂数据中的这些参数与参考机不同，需要使用本机参数。

[LineageOS 的 K60 面板设备树](https://github.com/LineageOS/android_kernel_xiaomi_sm8450-devicetrees/blob/lineage-24.0/qcom/display/display/dsi-panel-m11a-42-02-0a-dsc-cmd.dtsi)中，60 Hz 初始化命令与本机原厂设备树中的 1534 字节命令数据逐字节一致；可用 [面板驱动生成器](https://github.com/msm8916-mainline/linux-mdss-dsi-panel-driver-generator)生成原生驱动初稿。K50 至尊版项目的 GPU 频率表与本机使用的 220–900 MHz 表一致；本项目 Linux 7.3.4 已包含 100 ms GMU 初始化等待及 DSI 单包多切片支持。

公开厂商显示代码将本机面板 ID 归入 NT37801 DSC 配置组，使用 Novatek 专用 DSC 速率控制表和首行 BPG offset 13。参考 [Diting 的 DSI 补丁](https://github.com/royka1/diting-ubuntu/blob/main/kernel/patches/0011-drm-msm-dsi-Let-panels-supply-DSC-rate-control-param.patch)，本地内核已调整 DSI 代码以保留面板提供的压缩参数。

原生显示适配已合并至内核仓库 `main`：`panel-xiaomi-m11a-42-02-0a.c` 实现 K60 面板，`sm8475-xiaomi-mondrian-native-display.dts` 启用 DPU、DSI 和 GPIO 86 TE。135 条面板初始化命令的内容、类型及延时已与手机原厂设备树核对；按照 DSC 公式计算的 6 个关键值与面板 `0x91` 命令一致。

60 Hz 原生显示镜像已写入 `boot_b` 并启动 Debian。内核日志显示 DPU 接管 framebuffer，`DSI-1` 已连接；GNOME 同时使用 DPU 和 Adreno 渲染节点。GPU 和显示控制器分别注册为两个 DRM 设备时，5 秒移动图案实测 58.48 次动画回调/秒，DPU 计数约 59 帧/秒。将二者合并到同一个 DRM 设备后，帧缓冲从跨设备导入的线性格式切换为直接分配的高通压缩格式；同一测试得到 57.50 次动画回调/秒，DPU 计数约 58 帧/秒。用户反馈快速滚动更流畅且碎块减少，移动图案没有看到碎块。

将本机固件加入 initramfs 后，SQE 和 GMU 固件均在启动约 2.56 秒时加载，早期固件读取错误消失。新镜像已写入 `boot_b`；用户反馈触摸和快速滚动正常，卡顿与局部碎块进一步减少。

GNOME 48.7 的屏幕键盘在横屏时默认只分配屏幕高度的三分之一；在 250% 缩放下，这一高度小于键盘内容的实际需要。手机已安装按内容最小高度调整键盘的本地修复，重启后用户确认最后一排完整显示，空格和 `?123` 可用。源码补丁位于项目工作区的 `tools/gnome-shell-patches/48.7/`，手机通过 `liu` 用户的 GNOME 会话加载修复。修复仅针对本机安装的 `gnome-shell` 版本加载；更换版本后使用新版本自带键盘布局。

120 Hz 使用本机原厂 `timing@2` 的面板命令，初始化中的 `2f 00`、`df 20` 对应 120 Hz，`2f 02`、`df 21` 对应 60 Hz。两档沿用 DSC 1.2、10 bpc、8 bpp 和 720×32 切片；水平前肩分别为 8、420，均保持约 1.2 Gbit/s 的每通道传输速率。面板驱动通过 DRM bridge 在模式选择后重新初始化面板，GNOME 沿用标准刷新率选项；默认优先 120 Hz，切换时屏幕会短暂黑一下。

2026-11-17 的双向切换测试中，60 Hz 同步周期约 16.54 ms，5 秒移动图案为 57.51–58.53 次动画回调/秒；120 Hz 同步周期约 8.28 ms，同一图案为 76.66–85.18 次动画回调/秒。四次切换后欠载计数保持 0，没有 DSI 或 vblank 超时报错。用户在 GNOME 设置中分别选用并保留两档，确认画面和触摸正常；120 Hz 滑动更流畅。当前镜像为项目工作区 `out/mondrian-refresh-switch/mondrian-debian-refresh-switch.img`，已写入 `boot_b`。

测试时 GNOME 窗口拖拽曾进入触摸无响应状态，日志出现 `this._dragActor.get_stage() is null`。通过 GNOME 会话发送 Esc 后，触摸恢复，已打开的窗口保留。上游已有[同类触摸拖拽问题报告](https://bugs.launchpad.net/bugs/2120600)。

2026-11-19 已按用户要求移除 GNOME Settings 的 Cairo 覆盖，恢复 GPU 渲染。当前 Firefox 与 Settings 快速缩放窗口仍出现卡顿和画面撕裂；其他桌面操作和 Vulkan 游戏运行正常。窗口缩放问题仍在内核显示缓冲区与 GNOME 提交路径上继续排查。

显示日志同时捕获到 `invalid damage clip -1 11 1269 620`：Mutter 提交的负坐标更新矩形被 DRM 拒绝，随后报告 `Page flip failed: drmModeAtomicCommit: 无效的参数`。DPU 驱动未消费局部更新矩形，候选修复移除其 `FB_DAMAGE_CLIPS` 属性声明，继续提交完整帧。候选镜像为 `out/mondrian-display-fix/mondrian-debian-display-fix.img`；用户逐项授权后已写入 boot_b 并启动。重启后 60 Hz / 120 Hz 自动动画分别为 59.56 / 97.23 帧/秒，最后恢复到 120 Hz；连续滚动“设置”六轮后，帧提交失败计数为 0、欠载计数为 0，重启后的原页面截图中圆环完整。

CPU 空白来自 libgtop 没有把 AArch64 的 implementer/part 转换成 GNOME 使用的核心名称。针对本机三类 ARM 核心的补丁已打包为 `libgtop-2.0-11_2.41.3-1+mondrian1_arm64.deb` 并安装；系统读取到 8 个核心，重新打开“关于”后截图已显示三类名称和数量。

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

构建手机 UFS 根文件系统所用内核时，UFS 主机、Qualcomm UFS 驱动、QMP UFS PHY、Btrfs 与 initramfs 支持需设为内建（`=y`）；触摸还需将 `CONFIG_SPI_QCOM_GENI` 和 `CONFIG_TOUCHSCREEN_GOODIX_BERLIN_SPI` 设为 `y`；GPU 需将 `CONFIG_DRM`、`CONFIG_DRM_MSM` 和 `CONFIG_QCOM_LLCC` 设为 `y`。当前显示配置将 `CONFIG_DRM_SIMPLEDRM` 和 `CONFIG_DRM_FBDEV_EMULATION` 设为 `y`，并关闭 `CONFIG_FB_SIMPLE`。可用 `make O=out menuconfig` 配置后，再运行上面的 `Image` 和 DTB 目标。内核源码仓库提供内核与原始设备树；本节说明最终 DTB 和 Android boot image 的设备侧打包要求。

主分支包含 K60 适配。原生显示还需启用 `CONFIG_DRM_MSM_DPU`、`CONFIG_DRM_MSM_DSI`、`CONFIG_DRM_MSM_DSI_7NM_PHY`、`CONFIG_DRM_PANEL_XIAOMI_M11A_42_02_0A`、`CONFIG_SM_DISPCC_8450` 和 `CONFIG_BACKLIGHT_CLASS_DEVICE`，并使用原生显示 DTB 目标：

```sh
make O=out -j"$(nproc)" Image qcom/sm8475-xiaomi-mondrian-native-display.dtb
```

## 打包为 Android boot image

本机已启动的 `boot_b` 镜像使用 Android boot header v2，`vendor_boot_b` 保持独立。v2 格式将 DTB 放在 boot image 中；本项目按该设备已运行的 v2 启动链打包。格式字段见 [AOSP boot image header 文档](https://source.android.com/docs/core/architecture/bootloader/boot-image-header)，打包工具为 [AOSP mkbootimg](https://android.googlesource.com/platform/system/tools/mkbootimg/+/refs/heads/main/mkbootimg.py)。

打包前准备这三个文件：

- `Image`：上一步编译的 ARM64 内核。
- `initramfs-unified-fw.cpio.gz`：gzip 压缩的 `newc` initramfs，包含静态 BusyBox、`/init`、`/etc/k60-root.uuid` 和从本机取得的 GPU 固件。本机 `/init` 按 GPT 分区名找到 `userdata`，核对 Btrfs UUID，挂载 `@root` 后切换到 Debian 的 `/sbin/init`。
- `mondrian-unified-fw.dtb`：为手机启动准备的最终原生显示 DTB。除板级 DTS 外，还需包含实际内存区间和保留区、`/chosen/bootargs`、initramfs 起止地址，以及当前 ABL 会应用的 B 槽 DTBO 符号。当前设备启动参数中的 `dtbo_idx` 为 34；直接把 Kbuild 生成的原始 DTB 作为最终 DTB 会漏掉这些启动配置。

以下变量使用本机已运行的 UFS 镜像构建目录；如果 `Image`、initramfs 或最终 DTB 放在其他目录，请对应修改路径：

```sh
OUT=out/linux-7.3.4-mondrian-native-display
KERNEL="$OUT/arch/arm64/boot/Image"
RAMDISK="$OUT/initramfs-unified-fw.cpio.gz"
DTB="$OUT/mondrian-unified-fw.dtb"
BOOTARGS='rdinit=/init panic=0 oops=panic console=ttyMSM0,115200n8 console=tty0 earlycon keep_bootcon loglevel=8 fbcon=font:TER16x32 clk_ignore_unused pd_ignore_unused msm.separate_gpu_kms=0'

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
  -o "$OUT/mondrian-debian-native-unified-fw-repacked-large-console.img"

file "$OUT/mondrian-debian-native-unified-fw-repacked-large-console.img"
```

`mkbootimg` 按 `base + offset` 写入加载地址：kernel 为 `0xa2e00000`、ramdisk 为 `0xa5e00000`、DTB 为 `0xa6200000`、tags 为 `0xa6600000`。设备树中的 `linux,initrd-start` 设为 `0xa5e00000`，`linux,initrd-end` 设为该地址加 initramfs 文件大小；该范围须与镜像中的 ramdisk 对应。示例命令会生成 Android boot image，不会写入手机分区。

本机已生成的镜像由 `file` 识别为 Android boot image，页大小为 4096 字节。该产物使用上面的 header、偏移和启动参数；Android boot image 仅承载启动所需文件，Debian rootfs 仍是 userdata 上的独立 Btrfs 文件系统。

## 内核源码

- [内核仓库 `main`](https://git.ltyliu.top/liu/linux-mondrian/src/branch/main)
- [Debian 系统模块仓库](https://git.ltyliu.top/liu/linux-mondrian-debian)
- [Mondrian 板级 DTS](https://git.ltyliu.top/liu/linux-mondrian/src/branch/main/arch/arm64/boot/dts/qcom/sm8475-xiaomi-mondrian.dts)
- [Qualcomm DTS Makefile 注册项](https://git.ltyliu.top/liu/linux-mondrian/src/branch/main/arch/arm64/boot/dts/qcom/Makefile)
