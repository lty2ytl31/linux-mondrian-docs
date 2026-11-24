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

状态更新：2026-11-24。

| 项目 | 当前状态 |
| --- | --- |
| 启动 | Linux 7.3.4 已从 UFS 持久启动，Debian 进入 GDM 登录界面 |
| 存储 | SM8475 UFS 控制器和 QMP PHY 工作；userdata 使用 Btrfs，`@root` 与 `@home` 子卷正常挂载，文件系统扩展至约 462 GiB |
| 显示 | 原生 DPU 与 DSI 驱动已接管屏幕，支持 1440×3200 60/120 Hz 切换；GNOME Wayland 与 Settings 均使用 GPU 渲染；已修复 `FB_DAMAGE_CLIPS` 负坐标帧拒绝与 `vkmark` 300% 缩放 `wl_surface error 2` |
| 触摸 | Goodix GT9916S 通过主线 Berlin SPI 驱动工作；重启后自动启用，支持多指触控 |
| GPU | Adreno 730v3 以 `FD725` 工作；Mesa OpenGL ES 与 Vulkan 渲染及游戏均正常 |
| 屏幕键盘 | 250% 横屏时的底部按键截断已修复；重构高度逻辑后空格与符号键正常 |
| CPU 信息 | 已修复 `libgtop` 2.41.3 的 ARM 核心名称识别；GNOME“关于”显示 Cortex-X2、Cortex-A710 × 3、Cortex-A510 × 4 |
| 按键与休眠 | 音量键、电源键及短按 s2idle 挂起/唤醒正常；独立电源键模块禁用 PMK8350 S2 硬复位 |
| Wi-Fi | QCA6490 / ath11k PCIe 已工作；2.4/5 GHz 扫描、5 GHz 双天线连接、DHCP、DNS 与 HTTPS 正常，重启后自动联网 |
| 蓝牙 | QCA6490 UART20 已工作；扫描、配对、连接及重启后通过本地服务配置固定本地管理地址正常 |
| 扬声器与听筒 | 双 AW88261 功放（顶部 `0x34` / 底部 `0x35`）与 TLMM GPIO52 模拟开关正常；UCM2 提供 `Stereo speakers` 与 `SplitPCM` 单声道 `Earpiece`，支持桌面热切换与独立音量 |
| 摄像头（三摄） | 前置 OV16A1Q、后置主摄 OV64B40（3-trio C-PHY + DW9800V VCM 对比度自动对焦/点击对焦）、后置超广角 OV08D10 均已适配；配合 `libcamera 0.7.1` Adreno `DebayerEGL` GPU 去马赛克、AWB 抑闪与 CDAF 补丁，GNOME「相机」支持三摄切换、点击对焦与零拷贝 GPU 四方向自动旋转 |
| 闪光灯与手电筒 | PM8350C Flash LED（`/sys/class/leds/white:flash`，500 mA 手电筒 / 1500 mA 闪光）已启用；GNOME 快捷面板提供「手电筒」开关 |
| 传感器与自动亮度 | SLPI（`remoteproc_slpi`）+ `hexagonrpcd` + `mondrian-sensor-proxy` 已工作；LSM6DSO 加速度计支持四方向屏幕自动旋转，STK3BCX 环境光传感器驱动 60 Hz 11-bit OLED 丝滑自动亮度并在 GNOME 快捷面板提供「自动亮度」开关 |
| GNSS / GPS | MPSS（`remoteproc_mpss`）+ `rmtfs_mem` + QMI LOC 守护进程已工作，自动注入 UTC 时间与 XTRA3 星历，向 GeoClue 与 `gpsd` 按需输出多星座 1 Hz NMEA |
| 电池与有线充电 | `qcom_battmgr` 已修正 Mondrian 属性编号与状态通知；不拔线重启即刻显示充电，小米 67 W UVDM 认证后 BQ2597x 2:1 电荷泵已工作（实测 55–57% 电量下电荷泵 32.96 W / 电池净输入 30.04 W）；支持第三方标准 USB-PD PPS 回退；无线充电暂未适配 |
| USB OTG | 不拔线冷重启支持带 PD 充电的扩展坞（`[host]`/`[sink]`）与 U 盘自动挂载；纯 OTG 反向供电 5.20 V，`[source]`/`[host]` 自动挂载 FAT/NTFS U 盘（直接读取 24.2 MB/s） |
| 调试与 SSH | USB ACM 可用于 initramfs 与早期启动救援，登录后自动让位给 OTG；Wi-Fi SSH 已启用并关闭 root 直登 |
| 尚未适配 | 蜂窝网络、无线充电、蓝牙音频与磁盘休眠（hibernation） |

内核适配源码和设备树已合并至 [linux-mondrian 内核仓库](https://git.ltyliu.top/liu/linux-mondrian) `main` 分支（初始合并提交 `f2375f7` 起持续更新），只包含内核源码和设备树，不含构建产物或原厂固件。Debian 用户空间模块、音频拓扑源码、UCM2、`libcamera`/`vkmark`/`gnome-shell`/`libgtop` 补丁、系统规则与启动辅助脚本维护在 [linux-mondrian-debian 仓库](https://git.ltyliu.top/liu/linux-mondrian-debian)。

## 新增外设适配要点

### 蓝牙（QCA6490 UART20）

`sm8475-xiaomi-mondrian-wifi.dtsi` 启用 `uart20`（GPIO 76–79）和 `qcom,wcn6855-bt`，复用 WCN6855 PMU 供电序列，内核启用 `BT_LE=y` 与 `BT_HCIUART_QCA`。本机使用设备 `bluetooth_b` 分区固件（留在手机本地，不随源码分发）。因该固件未写入固定公共地址，`linux-mondrian-debian` 中的 `mondrian-bluetooth-address.service` 会在本机首次生成并持久化保存一个随机本地管理地址（`02:...`），在每次重启时配置给控制器。

### 扬声器与听筒（AW88261 + AudioReach）

- 硬件路径：`0x34` 对应顶部、`0x35` 对应底部两颗 AW88261；TLMM `gpio52` 经 `simple-audio-mux` 控制 `Top Route MUX` 在 `Speaker`（低电平）与 `Earpiece`（高电平）间切换。
- 驱动修复：`sound/soc/codecs/aw88261.c` 将 `aw88261_start()` 门控至 `dapm_active && stream_active`，在听筒模式下完全关断底部 `0x35`，并在 `Music` / `Receiver` 档案切换时保留 ALSA 音量配置。
- 拓扑与 UCM2：`linux-mondrian-debian/audio/` 提供 48 kHz、4×32 bit Tertiary TDM（`0x0800101b` 同步参数与本机 ACDB 一致）拓扑源码及 UCM2；扬声器模式使用 −3.0 dB 硬件增益（ALSA `348`），听筒模式使用原厂 `Receiver` 档案 0.0 dB（ALSA `360`）并通过 PipeWire 原生 `SplitPCM` 将双声道混为单声道送入顶部功放。

### 摄像头（OV16A1Q 前摄 + OV64B40 主摄 + OV08D10 超广角）

- 硬件与内核：`drivers/regulator/wl2866d-regulator.c` 驱动 I2C5 `0x28` 相机 PMIC；`drivers/media/i2c/ov16a1q.c` 驱动前摄 OV16A1Q（`cci0_i2c0 0x10`，`msm_csiphy4`）；`drivers/media/i2c/ov08d10.c` 补齐 Mondrian 芯片 ID `0x5647` 与 fwnode 方向属性驱动后置超广角（`cci0_i2c0 0x36`）；`drivers/media/i2c/ov64b40.c` 驱动后置 64 MP 主摄（`cci0_i2c1 0x10`，3-trio C-PHY 经 `msm_csiphy2` 输出 4624×3472 RAW10 @ 30 fps）及伴生 DW9800V VCM 马达（`0x0c`，通过 `V4L2_CID_FOCUS_ABSOLUTE` 控制）。`drivers/media/platform/qcom/camss/` 补齐 SM8450/SM8475 D-PHY 与 C-PHY 资源、复位释放顺序与中断屏蔽；`drivers/clk/qcom/camcc-sm8450.c` 启用共享时钟与 GDSC 保持位消除反复开关流卡死。
- 用户空间：`linux-mondrian-debian/camera/` 提供 `ov16a1q.yaml`、`ov64b40.yaml` 调优文件以及 `libcamera 0.7.1-1~bpo13+1+mondrian3` 补丁（Adreno 725 OpenGL ES 3.2 `DebayerEGL`、AWB 瞬态抑闪、传感器辅助类与 8×8 梯度网格 SoftISP CDAF 自动对焦）；`mondrian-snapshot-af.c` 为 GNOME「相机」（`snapshot 48`）提供主摄点击对焦环及基于 GTK4 `GdkPaintable` 代理的零拷贝 GPU 四方向自动旋转（拍照与录像分别通过 `camerabin` 的 `image-filter` / `video-filter` 旋转）；`system/wireplumber/` 区分主摄与超广角显示名称。

### SLPI 传感器、自动亮度与闪光灯

- 内核与固件：`sm8475-xiaomi-mondrian.dts` 启用 `remoteproc_slpi`（`qcom/mondrian/slpi.mdt`）和 `pm8350c_flash`（`led-sources = <1>`，手电筒上限 500 mA、闪光上限 1500 mA / 1280 ms）。SLPI 固件、FastRPC 库与本机传感器注册表留在手机本地，不随源码分发。
- 用户空间：`linux-mondrian-debian/sensors/` 提供直连 SLPI QMI SSC（QRTR 服务 `400`）的 `mondrian-sensor-proxy.py`（实现标准 `net.hadess.SensorProxy` 与 `top.mondrian.AutoBrightness`，驱动 LSM6DSO 四方向屏幕自动旋转及 STK3BCX 60 Hz 11-bit OLED 对数曲线丝滑自动亮度）、`/sys/class/leds/white:flash` udev 权限规则，以及带「自动亮度」「手电筒」快捷开关的 GNOME Shell 48 扩展。

### GNSS / GPS 定位（MPSS QMI LOC）

- `sm8475-xiaomi-mondrian-memory.dtsi` 恢复空闲内存 `0xdf000000` 处 `0x280000` 字节 `rmtfs_mem`，`sm8475-xiaomi-mondrian.dts` 启用 `remoteproc_mpss`（`qcom/mondrian/modem.mdt`，本机 `modem_b` 固件留在手机本地）。
- `linux-mondrian-debian/gps/` 的 `mondrian-gnss-daemon.py` 直连内核 `AF_QIPCRTR` QMI DMS/LOC，冷启动自动切至 `online`、完成 Gen9 Master Client + HAL 注册并注入 UTC 时间与 XTRA3 星历，向 GeoClue（`/run/mondrian-gnss/nmea.sock`）和 `gpsd`（`127.0.0.1:2948`）按需提供多星座 1 Hz NMEA，空闲自动停机。

### 电池、67 W 快充与 USB OTG

- `drivers/power/supply/qcom_battmgr.c` 修正供电关联名 `"qcom-battmgr-bat"` 并在 ADSP `charger_pd` 就绪及 USB/无线通知时触发 `power_supply_changed()`，消除重启后需重新拔插才显示充电的问题；同时修正 Mondrian 的 `apdo_max`（45）与 `power_max`（46）编号，导出 `bq2597x_*`、`connector_temp`、`thermal_level`、`constant_current`，并静默过滤 ADSP 周期性 `0x50` 消息。
- `drivers/usb/typec/ucsi/ucsi.c` 对齐 `ucsi_register_port()` 与 `ucsi_partner_change()` 角色判定，使开机已插 PD 扩展坞/OTG 设备时保持 USB 主机角色。
- 在手机端配合本地守护进程完成电量计与小米 UVDM 认证后，BQ2597x 2:1 电荷泵可在 55–57% 电量实测输出 8.912 V / 3.698 A（32.96 W）、电池净输入 4.280 V / 7.019 A（30.04 W）；非小米适配器自动回退标准 USB-PD PPS，OTG 主机外设在线时自动避让 `data_role`。因厂商认证种子不随公开仓库分发，相关认证脚本与种子仅保存在本地。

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

主分支包含 K60 全部已验证适配。除上述基础配置外，按功能启用的相关内核配置项如下：

- **显示**：`CONFIG_DRM_MSM_DPU=y`、`CONFIG_DRM_MSM_DSI=y`、`CONFIG_DRM_MSM_DSI_7NM_PHY=y`、`CONFIG_DRM_PANEL_XIAOMI_M11A_42_02_0A=y`、`CONFIG_SM_DISPCC_8450=y`、`CONFIG_BACKLIGHT_CLASS_DEVICE=y`
- **Wi-Fi 与蓝牙**：`CONFIG_ATH11K=m`、`CONFIG_ATH11K_PCI=m`、`CONFIG_PCI_PWRCTRL_PWRSEQ=m`、`CONFIG_BT=m`、`CONFIG_BT_LE=y`、`CONFIG_BT_HCIUART=m`、`CONFIG_BT_HCIUART_QCA=y`、`CONFIG_SERIAL_QCOM_GENI=y`
- **音频（扬声器 + 听筒）**：`CONFIG_SND_SOC_AW88261=m`、`CONFIG_SND_SOC_SIMPLE_MUX=m`、`CONFIG_SND_SOC_SC8280XP=m`、`CONFIG_QCOM_Q6V5_PAS=m`、`CONFIG_QCOM_PD_MAPPER=m`
- **摄像头（三摄）**：`CONFIG_REGULATOR_WL2866D=m`、`CONFIG_VIDEO_OV16A1Q=m`、`CONFIG_VIDEO_OV64B40=m`、`CONFIG_VIDEO_OV08D10=m`、`CONFIG_QCOM_CAMSS=m`、`CONFIG_SM_CAMCC_8450=m`、`CONFIG_DMABUF_HEAPS_SYSTEM=m`
- **SLPI 传感器、GNSS 与闪光灯**：`CONFIG_QCOM_RMTFS_MEM=m`、`CONFIG_QCOM_FASTRPC=m`、`CONFIG_LEDS_QCOM_FLASH=m`、`CONFIG_LEDS_CLASS_FLASH=m`
- **电池、快充与 USB Type-C**：`CONFIG_BATTERY_QCOM_BATTMGR=m`、`CONFIG_TYPEC_UCSI=m`、`CONFIG_UCSI_PMIC_GLINK=m`

使用原生显示 DTB 目标编译内核与模块（`scripts/config` 或 `menuconfig` 启用上述配置后执行）：

```sh
make O=out -j"$(nproc)" Image modules qcom/sm8475-xiaomi-mondrian-native-display.dtb
```

## 打包为 Android boot image

本机已启动的 `boot_b` 镜像使用 Android boot header v2，`vendor_boot_b` 保持独立。v2 格式将 DTB 放在 boot image 中；本项目按该设备已运行的 v2 启动链打包。格式字段见 [AOSP boot image header 文档](https://source.android.com/docs/core/architecture/bootloader/boot-image-header)，打包工具为 [AOSP mkbootimg](https://android.googlesource.com/platform/system/tools/mkbootimg/+/refs/heads/main/mkbootimg.py)。

打包前准备这三个文件：

- `Image`：上一步编译的 ARM64 内核。
- `initramfs-unified-fw.cpio.gz`：gzip 压缩的 `newc` initramfs，包含静态 BusyBox、`/init`（见 `linux-mondrian-debian/boot/mondrian-debian-init`）、`/etc/k60-root.uuid` 和从本机取得的 GPU 固件。本机 `/init` 按 GPT 分区名找到 `userdata`，核对 Btrfs UUID，挂载 `@root` 后切换到 Debian 的 `/sbin/init`。
- `mondrian-unified-fw.dtb`：为手机启动准备的最终原生显示 DTB（可使用 `linux-mondrian-debian/boot/prepare-mondrian-dtb.py` 注入 DTBO 符号表）。除板级 DTS 外，还需包含实际内存区间和保留区、`/chosen/bootargs`、initramfs 起止地址，以及当前 ABL 会应用的 B 槽 DTBO 符号。当前设备启动参数中的 `dtbo_idx` 为 34；直接把 Kbuild 生成的原始 DTB 作为最终 DTB 会漏掉这些启动配置。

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
