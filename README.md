# Redmi K60 (Mondrian) Linux 移植

本仓库记录 Redmi K60 的 Linux 适配进度和上游 `make` 编译方法。内核源码与设备树维护在 [linux-mondrian 内核仓库](https://github.com/lty2ytl31/linux-mondrian)，当前 ArmadaOS Freedom 构建代码与补丁维护在 [linux-mondrian-armada 仓库](https://github.com/lty2ytl31/linux-mondrian-armada)，Debian 用户空间模块和系统配置维护在 [linux-mondrian-debian 仓库](https://github.com/lty2ytl31/linux-mondrian-debian)。

当前手机运行 ArmadaOS Freedom ARM64 + KDE / Game Mode。请优先阅读 [ArmadaOS Freedom 当前状态](ARMADA.md) 和 [最新交接文档](HANDOFF.md)；下文 Debian / GNOME 内容保留为历史适配记录和可复用构建资料。

## 目录

- [ArmadaOS Freedom 当前状态](ARMADA.md)
- [最新交接文档](HANDOFF.md)
- [设备](#设备)
- [Debian / GNOME 历史适配状态](#debian--gnome-历史适配状态)
- [Wi-Fi（QCA6490）](#wi-fiqca6490)
- [新增外设适配要点](#新增外设适配要点)
- [编译内核](#编译内核)
- [使用 Debian 用户空间仓库](#使用-debian-用户空间仓库)
- [构建 Debian 系统](#构建-debian-系统)
- [将 Debian 用户空间内置到 Debian 系统镜像中](#将-debian-用户空间内置到-debian-系统镜像中)
- [源码与仓库索引](#源码与仓库索引)
- [屏下指纹适配记录](FINGERPRINT.md)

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
- 当前系统：ArmadaOS Freedom ARM64 + KDE / Game Mode；历史系统：Debian 13 ARM64 + GNOME

## Debian / GNOME 历史适配状态

状态更新：2026-12-02。下表记录 Debian / GNOME 阶段结果；当前 ArmadaOS Freedom 状态以 [ARMADA.md](ARMADA.md) 为准。

| 项目 | 当前状态 |
| --- | --- |
| 启动 | Linux 7.3.4 已从 UFS 持久启动，Debian 进入 GDM 登录界面 |
| 存储 | SM8475 UFS 控制器和 QMP PHY 工作；userdata 使用 Btrfs，`@root` 与 `@home` 子卷正常挂载，文件系统扩展至约 462 GiB |
| 显示 | 原生 DPU 与 DSI 驱动已接管屏幕，支持 1440×3200 60/120 Hz 切换；GNOME Wayland 与 Settings 均使用 GPU 渲染；已修复 `FB_DAMAGE_CLIPS` 负坐标帧拒绝与 `vkmark` 300% 缩放 `wl_surface error 2` |
| 触摸 | Goodix GT9916S 通过主线 Berlin SPI 驱动工作；重启后自动启用，支持多指触控 |
| GPU | Adreno 730v3 以 `FD725` 工作；用户态升级至 `trixie-backports` Mesa `26.1.6-1~bpo13+1`（Vulkan 1.4.354），内核 `a7xx_pwrup_reglist_regs[]` 已补入 `TPL1_NC_MODE_CNTL`/`SP_NC_MODE_CNTL` 解决 4-ring 抢占后 `USPTP` `HBB` 回退导致计算着色器 `imageStore` 与非原生全屏分辨率花屏 |
| 屏幕键盘 | 250% 横屏时的底部按键截断已修复；重构高度逻辑后空格与符号键正常 |
| CPU 信息 | 已修复 `libgtop` 2.41.3 的 ARM 核心名称识别；GNOME“关于”显示 Cortex-X2、Cortex-A710 × 3、Cortex-A510 × 4 |
| 按键与休眠 | 音量键、独立 `k60-pon-s2` 禁用 PMK8350 S2 硬复位、短按电源键息屏/亮屏与遵循 GNOME 锁屏设置均已适配；保留 `s2idle` 配置 |
| Wi-Fi | QCA6490 / ath11k PCIe 已工作；2.4/5 GHz 扫描、5 GHz 双天线连接、DHCP、DNS 与 HTTPS 正常，重启后自动联网 |
| 蓝牙、蓝牙音频与手柄 | QCA6490 UART20 已工作，重启后配置本地固定管理地址；蓝牙耳机（PipeWire A2DP）连接与播放实测正常；内核内建 `UHID`/`HIDRAW`/`JOYDEV`/`UINPUT` 及主流蓝牙/USB 手柄驱动，BLE HOGP 手柄（SDL2/Steam）即连即用 |
| 扬声器、听筒与内置双麦 | 双 AW88261 功放（`0x34`/`0x35`）、GPIO52 听筒切换与 WCD9385 内置双模拟麦（底部 `AMIC1` / 顶部 `AMIC5`）均已适配；AudioReach 拓扑与 PipeWire `SplitPCM` UCM2 提供 `Stereo speakers`、`Earpiece` 及互斥单声道 `Mic`/`Mic2` |
| 摄像头（四摄） | 前置 OV16A1Q、后置主摄 OV64B40（3-trio C-PHY + DW9800V VCM 对比度自动对焦/点击对焦）、后置超广角 OV08D10 与后置微距 OV02B10（1-lane D-PHY，1600×1200 RAW10 @ 30 fps）均已适配；配合 `libcamera 0.7.1` Adreno `DebayerEGL` GPU 去马赛克、AWB 抑闪与 CDAF 补丁，GNOME「相机」与 PipeWire 支持四摄切换、点击对焦与零拷贝 GPU 四方向自动旋转 |
| 闪光灯与手电筒 | PM8350C Flash LED（`/sys/class/leds/white:flash`，500 mA 手电筒 / 1500 mA 闪光）已启用；GNOME 快捷面板提供「手电筒」开关 |
| 传感器、IIO 桥接与自动亮度 | SLPI（`remoteproc_slpi`）+ `hexagonrpcd` + `mondrian-sensor-proxy` + 内建内核 IIO 桥接驱动（`mondrian-slpi-iio`）已工作；支持 LSM6DSO 加速度计/陀螺仪、QMC6308 磁力计/倾斜补偿罗盘与 STK3BCX 60 Hz 11-bit OLED 自动亮度，按需流式喂给 `/dev/iio:device0..3` 且空闲自动休眠；GNOME 快捷面板提供「自动亮度」「自动旋转」「手电筒」开关 |
| 线性马达 | Qualcomm PM8350B HAP520 HV-Haptics 内建内核驱动（`mondrian-pm8350b-haptics`，171 Hz LRA）已工作，提供标准 Linux Input Force-Feedback（`pm8350b-haptics`，`EV_FF`）与带 10 s 保护上限的 timed sysfs 控制 |
| 浏览器硬件访问 | Chrome、Chromium 与 Firefox ESR 均已完成配置；Chrome/Chromium 实测通过 PipeWire 摄像头采集、内置麦克风、WebBluetooth 及全套 Generic Sensor / DeviceOrientation / DeviceMotion API；Firefox ESR 启用 PipeWire 摄像头与 GeoClue GNSS 定位 |
| GNSS / GPS | MPSS（`remoteproc_mpss`）+ `rmtfs_mem` + QMI LOC 守护进程已工作，自动注入 UTC 时间与 XTRA3 星历，向 GeoClue 与 `gpsd` 按需输出多星座 1 Hz NMEA |
| 电池与有线充电 | `qcom_battmgr` 已修正 Mondrian 属性编号与状态通知；不拔线重启即刻显示充电，小米 67 W UVDM 认证后 BQ2597x 2:1 电荷泵已工作（实测 55–57% 电量下电荷泵 32.96 W / 电池净输入 30.04 W）；支持第三方标准 USB-PD PPS 回退；无线充电暂未适配 |
| USB OTG | 不拔线冷重启支持带 PD 充电的扩展坞（`[host]`/`[sink]`）与 U 盘自动挂载；纯 OTG 反向供电 5.20 V，`[source]`/`[host]` 自动挂载 FAT/NTFS U 盘（直接读取 24.2 MB/s） |
| 调试与 SSH | USB ACM（`ttyGS0`）用于 initramfs 与早期启动救援；登录后自动切至 CDC NCM + `WINNCM` USB 以太网连接（`usb0` `192.168.42.2/24`）用于 USB SSH；Wi-Fi SSH 已启用并关闭 root 直登 |
| Steam / Proton | ARM64 客户端运行于官方 `~/.local/share/Steam`，宿主机直跑 `steamrtarm64/steam` 与 `steam-runtime-launcher-service`，`Proton 11.0 (ARM64)` 游戏启动与全屏分辨率切换实测通过 |
| 屏下指纹与 TEE | 用户要求暂停；QTEE 初始化、LHBM 补光与 BinderFS 已通过，Android 服务管理环境停在测试服务注册阶段，详见 [指纹适配记录](FINGERPRINT.md) |
| 尚未适配 | 蜂窝网络、无线充电与磁盘休眠（hibernation，已暂停） |

内核适配源码和设备树已合并至 [linux-mondrian 内核仓库](https://github.com/lty2ytl31/linux-mondrian) `main` 分支（初始合并提交 `f2375f7` 起持续更新），只包含内核源码和设备树，不含构建产物或原厂固件。Debian 用户空间模块、音频拓扑源码、UCM2、`libcamera`/`vkmark`/`gnome-shell`/`libgtop` 补丁、系统规则与启动辅助脚本维护在 [linux-mondrian-debian 仓库](https://github.com/lty2ytl31/linux-mondrian-debian)。

## 新增外设适配要点

### 蓝牙（QCA6490 UART20）与游戏手柄

- `sm8475-xiaomi-mondrian-wifi.dtsi` 启用 `uart20`（GPIO 76–79）和 `qcom,wcn6855-bt`，复用 WCN6855 PMU 供电序列，内核启用 `BT_LE=y` 与 `BT_HCIUART_QCA`。本机使用设备 `bluetooth_b` 分区固件（留在手机本地，不随源码分发）。因该固件未写入固定公共地址，`linux-mondrian-debian` 中的 `mondrian-bluetooth-address.service` 会在本机首次生成并持久化保存一个随机本地管理地址（`02:...`），在每次重启时配置给控制器。
- **BLE / USB 游戏手柄**：BlueZ 5.82 对 BLE HID（HOGP，UUID `0x1812`）强制要求 `/dev/uhid`。内核已内建 `CONFIG_UHID`、`CONFIG_HIDRAW`、`CONFIG_HID_BATTERY_STRENGTH`、`CONFIG_HID_PID`、`CONFIG_HID_UNIVERSAL_PIDFF`、`CONFIG_INPUT_JOYDEV`、`CONFIG_INPUT_UINPUT`、`CONFIG_INPUT_FF_MEMLESS`、`CONFIG_INPUT_JOYSTICK` 及主流手柄驱动（Microsoft / PlayStation / Nintendo / Sony / Steam / Logitech / Betop / Stadia / Apple / Xiaomi / XPAD），配合 `linux-mondrian-debian/system/udev/rules.d/60-mondrian-gamepad.rules` 为 `/dev/uinput` 和主流手柄 `/dev/hidraw*` 授予 `uaccess`，SDL2 与 Steam 可自动识别接入。

### 扬声器、听筒与内置双麦克风（AW88261 + WCD9385 + AudioReach）

- 放音路径：`0x34` 对应顶部、`0x35` 对应底部两颗 AW88261；TLMM `gpio52` 经 `simple-audio-mux` 控制 `Top Route MUX` 在 `Speaker`（低电平）与 `Earpiece`（高电平）间切换。`sound/soc/codecs/aw88261.c` 将 `aw88261_start()` 门控至 `dapm_active && stream_active`，听筒模式下完全关断底部 `0x35` 并保留 ALSA 音量。
- 录音路径：`sm8475-xiaomi-mondrian-audio.dtsi` 启用 WCD9385 编解码器（`gpio43` 复位，`micbias1..4 = 2750 mV`）、`&vamacro`、`&swr1`/`&swr2`、`&tx_swr_active`（`drive-strength = <4>`）及 `wcd-capture-dai-link`（`TX_CODEC_DMA_TX_3` → `MultiMedia2 Capture`）。两颗内置麦分别为底部主麦 `AMIC1`→`ADC1`→`SWR_MIC0`（`Mic` / Internal Microphone）和顶部副麦 `AMIC5`→`ADC4`→`SWR_MIC1`（`Mic2` / Top Microphone）。
- 拓扑与 UCM2：`linux-mondrian-debian/audio/` 提供 48 kHz 放音（4×32 bit Tertiary TDM，`0x0800101b` 同步参数与本机 ACDB 一致）及 `MultiMedia2` / `TX_CODEC_DMA_TX_3` 录音拓扑源码与 UCM2。扬声器 −3.0 dB（ALSA `348`）、听筒 0.0 dB（ALSA `360` + PipeWire `SplitPCM` 单声道混音）；双麦因 `q6apm-dai` 最少 2 声道及当前 SWR2 Master Port 1 共用，通过 `ConflictingDevice` 互斥切换并经 PipeWire `SplitPCM` 输出标准 48 kHz 单声道输入。

### 摄像头（OV16A1Q 前摄 + OV64B40 主摄 + OV08D10 超广角 + OV02B10 微距）

- 硬件与内核：`drivers/regulator/wl2866d-regulator.c` 驱动 I2C5 `0x28` 相机 PMIC；`drivers/media/i2c/ov16a1q.c` 驱动前摄 OV16A1Q（`cci0_i2c0 0x10`，`msm_csiphy4`）；`drivers/media/i2c/ov08d10.c` 补齐 Mondrian 芯片 ID `0x5647` 与 fwnode 方向属性驱动后置超广角（`cci0_i2c0 0x36`）；`drivers/media/i2c/ov64b40.c` 驱动后置 64 MP 主摄（`cci0_i2c1 0x10`，3-trio C-PHY 经 `msm_csiphy2` 输出 4624×3472 RAW10 @ 30 fps）及伴生 DW9800V VCM 马达（`0x0c`，通过 `V4L2_CID_FOCUS_ABSOLUTE` 控制）；`drivers/media/i2c/ov02b10.c` 驱动后置微距 OV02B10（`cci1_i2c0 0x3c`，1-lane D-PHY 经 `msm_csiphy0` 输出 1600×1200 RAW10 @ 30 fps，IOVDD 由 `pm8350c_l1` 供电，本机初始化序列固件留在本地）。`drivers/media/platform/qcom/camss/` 补齐 SM8450/SM8475 D-PHY 与 C-PHY 资源、复位释放顺序，并在 `camss-csiphy-3ph-1-0.c` 的 `csiphy_reset()` 后与 `csiphy_lanes_enable()` 前屏蔽 `COMMON_CTRL11..21` 错误中断掩码（消除 CSIPHY0 中断风暴）；`drivers/clk/qcom/camcc-sm8450.c` 启用共享时钟与 GDSC 保持位消除反复开关流卡死。
- 用户空间：`linux-mondrian-debian/camera/` 提供 `ov16a1q.yaml`、`ov64b40.yaml`、`ov02b10.yaml` 调优文件以及 `libcamera 0.7.1-1~bpo13+1+mondrian4` 补丁（Adreno 725 OpenGL ES 3.2 `DebayerEGL`、AWB 瞬态抑闪、四摄传感器辅助类与 8×8 梯度网格 SoftISP CDAF 自动对焦）；`mondrian-snapshot-af.c` 为 GNOME「相机」（`snapshot 48`）提供主摄点击对焦环及基于 GTK4 `GdkPaintable` 代理的零拷贝 GPU 四方向自动旋转（拍照与录像分别通过 `camerabin` 的 `image-filter` / `video-filter` 旋转）；`system/wireplumber/` 区分前摄、主摄、超广角与微距显示名称。

### SLPI 传感器、IIO 桥接、自动亮度与闪光灯

- 内核与固件：`sm8475-xiaomi-mondrian.dts` 启用 `remoteproc_slpi`（`qcom/mondrian/slpi.mdt`）、`slpi-iio-bridge`（`xiaomi,mondrian-slpi-iio`）与 `pm8350c_flash`（`led-sources = <1>`，手电筒上限 500 mA、闪光上限 1500 mA / 1280 ms）。内建驱动 `drivers/iio/common/mondrian-slpi-iio.c`（`CONFIG_IIO_MONDRIAN_SLPI_BRIDGE=y`）注册 4 个带 KFIFO 缓冲的标准 IIO 设备（`/dev/iio:device0..3`：`mondrian-accel`、`mondrian-gyro`、`mondrian-mag`、`mondrian-als`）及按需控制节点 `/dev/mondrian-slpi-iio`，空闲 2.5 秒自动关闭流实现零空闲功耗。SLPI 固件、FastRPC 库与本机传感器注册表留在手机本地，不随源码分发。
- 用户空间：`linux-mondrian-debian/sensors/` 提供直连 SLPI QMI SSC（QRTR 服务 `400`）的 `mondrian-sensor-proxy.py`，采样 LSM6DSO 加速度/陀螺仪、QMC6308 磁力计与 STK3BCX 环境光：提供标准 `net.hadess.SensorProxy`（含 `HasCompass=true` 倾斜补偿罗盘）与 `top.mondrian.AutoBrightness`，按需喂给 `/dev/mondrian-slpi-iio`（轴向与单位匹配 W3C / Chromium IIO 规范），驱动 60 Hz 11-bit OLED 对数曲线丝滑自动亮度；配套 `60-mondrian-sensors.rules`、`90-mondrian-flash.rules` 及带「自动亮度」「自动旋转」「手电筒」快捷开关的 GNOME Shell 48 扩展。

### 线性马达（PM8350B HAP520 HV-Haptics）

- 硬件与内核：Redmi K60 使用高通 PM8350B SPMI（`0-03`）上的 `HAP520` HV-Haptics 外设（`0xf000` CFG、`0xf100` PTN、`0xf200` HBOOST），LRA 谐振周期约 `5850 us`（~171 Hz），原厂 `vmax = 1250 mV`。`sm8475-xiaomi-mondrian.dts` 在 `&pm8350b` 下添加 `pm8350b_haptics: haptics@f000`，内建驱动 `drivers/input/misc/mondrian-pm8350b-haptics.c`（`CONFIG_INPUT_MONDRIAN_PM8350B_HAPTICS=y`）导出标准 Linux Input Force-Feedback 设备 `pm8350b-haptics`（`EV_FF`：`FF_RUMBLE`/`FF_CONSTANT`/`FF_PERIODIC`）以及带 10 s 保护看门狗的 sysfs 接口（`duration_ms`、`amplitude`、`vmax_mv`、`fault_status`）。
- 权限规则：`linux-mondrian-debian/system/udev/rules.d/60-mondrian-haptics.rules` 为当前桌面用户授予 `pm8350b-haptics` 事件节点 `uaccess` 权限。

### 浏览器硬件访问（Chrome / Chromium / Firefox ESR）

- `linux-mondrian-debian/browser/` 提供三套浏览器的系统级硬件配置：
  - **Chromium**（`/etc/chromium.d/mondrian-hardware`）与 **Google Chrome**（`/usr/local/bin/google-chrome-stable` 包装脚本 + 用户 `.desktop` 覆盖）：统一开启 `--enable-features=WebRtcPipeWireCamera,WebBluetooth,GenericSensorExtraClasses`，使浏览器绕开无法直接消费的原始 CAMSS V4L2 节点转而使用 PipeWire 三摄，并开启 WebBluetooth 及基于 `mondrian-slpi-iio` 的加速度计、陀螺仪、磁力计、环境光与姿态传感器 API。
  - **Firefox ESR**（`/etc/firefox-esr/mondrian-hardware.js`）：开启 `media.webrtc.camera.allow-pipewire = true`（调用 PipeWire 三摄）与 `geo.provider.use_geoclue = true`（替代已下线的 Mozilla 位置服务，接入本地 GeoClue / GNSS 守护进程）。
  - 已知上游限制：桌面 Linux 浏览器的 `navigator.vibrate()` 均为空实现，Chrome/Chromium Linux 端无内置 GeoClue 后端。

### GNSS / GPS 定位（MPSS QMI LOC）

- `sm8475-xiaomi-mondrian-memory.dtsi` 恢复空闲内存 `0xdf000000` 处 `0x280000` 字节 `rmtfs_mem`，`sm8475-xiaomi-mondrian.dts` 启用 `remoteproc_mpss`（`qcom/mondrian/modem.mdt`，本机 `modem_b` 固件留在手机本地）。
- `linux-mondrian-debian/gps/` 的 `mondrian-gnss-daemon.py` 直连内核 `AF_QIPCRTR` QMI DMS/LOC，冷启动自动切至 `online`、完成 Gen9 Master Client + HAL 注册并注入 UTC 时间与 XTRA3 星历，向 GeoClue（`/run/mondrian-gnss/nmea.sock`）和 `gpsd`（`127.0.0.1:2948`）按需提供多星座 1 Hz NMEA，空闲自动停机。

### Adreno 725/730 抢占寄存器恢复与 Mesa `26.1.6`

- **问题根因**：Linux 7.3.4 上游 `drivers/gpu/drm/msm/adreno/a6xx_catalog.c` 中 `a7xx_pwrup_reglist_regs[]` 遗漏了 `REG_A6XX_TPL1_NC_MODE_CNTL`（`0xb604`）与 `REG_A6XX_SP_NC_MODE_CNTL`（`0xae02`），且 Adreno 730/725（`0x07030001`/`0x07030002`）未使用 `.ifpc_reglist`。当应用向默认 `ring 2` / `ring 1` 提交作业触发 4-ring 抢占切换时，`USPTP`（`location: 3`）中的 `SP_NC_MODE_CNTL` 会从 `0x00000026`（`HBB=16`、`uavflagprd_inv=2`）回落到硬件复位值 `0x00000002`（`HBB=14`），导致所有宽度为 256 像素整数倍（`tiles % 4 == 0`）的计算着色器 `imageStore`（含 Proton `win32u.so` 全屏缩放着色器 `blit_comp_spv`）出现 64×16 砖块错位花屏。
- **修复验证**：`linux-mondrian` 将两寄存器移入 `a7xx_pwrup_reglist_regs[]` 并移除 `a750_ifpc_reglist_regs[]` 重复项后，抢占切换及游戏运行后 `SP_NC_MODE_CNTL` 稳定保持 `0x00000026`，全宽度 `imageStore` 错误数为 0；结合 Debian `trixie-backports` Mesa `26.1.6-1~bpo13+1`（Turnip Vulkan `1.4.354`），Proton 游戏全屏/窗口多分辨率切换全部清晰正常。

### USB NCM 网络通道与电源键短按熄屏

- **USB NCM / `WINNCM` USB SSH**：`linux-mondrian-debian/usb-network/` 在桌面启动并关闭早期 `g_serial` 后创建 configfs CDC NCM + Microsoft OS 1.0 `WINNCM` gadget，配合 udev/NetworkManager 托管规则与 `10-mondrian-usb-no-gateway.conf`（不下发默认路由与 DNS）在 `usb0` 启用 `192.168.42.2/24`（`method=shared`、`never-default=true`），可经 USB-C 线提供高速 SSH 与网络调试，同时不影响宿主机原有路由。
- **电源键短按息屏与锁屏**：`linux-mondrian-debian/power/mondrian-power-key.py` 在 logind `HandlePowerKey=ignore`、GNOME `power-button-action='nothing'` 且**不对输入设备调用 `EVIOCGRAB`** 的条件下监听 `pmic_pwrkey`，确保 Mutter / GNOME Shell 48 锁屏界面正常撤除黑遮罩并按 `lock-enabled` / `lock-delay` 切换显示电源状态。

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

---

## 编译内核

### 环境变量约定

下文所有命令均使用以下占位符变量，请按本机路径替换或直接导出到当前 Shell 会话：

| 变量 | 说明 | 示例值 |
| --- | --- | --- |
| `$WORKSPACE` | 本地工作根目录 | `/work/k60` |
| `$KERNEL_SRC` | 内核源码目录（`linux-mondrian`） | `$WORKSPACE/linux-mondrian` |
| `$KERNEL_OUT` | 内核独立构建输出目录（`make O=`） | `$WORKSPACE/out/kernel` |
| `$DEBIAN_REPO` | Debian 用户空间模块仓库（`linux-mondrian-debian`） | `$WORKSPACE/linux-mondrian-debian` |
| `$ARCH` | 目标架构（固定 `arm64`） | `arm64` |
| `$CROSS_COMPILE` | ARM64 交叉编译工具链前缀 | `aarch64-linux-gnu-` |
| `$DTB_TARGET` | Kbuild 设备树编译目标 | `qcom/sm8475-xiaomi-mondrian-native-display.dtb` |
| `$REF_DTB` | 从本机原厂备份提取的参考运行时 FDT | `$WORKSPACE/device-ref/stock.dtb` |
| `$DTBO_IMG` | 从本机原厂备份提取的活动槽位 `dtbo` 分区镜像 | `$WORKSPACE/device-ref/dtbo_b.img` |
| `$DTBO_INDEX` | 当前设备 ABL 使用的 DTBO 索引（来自内核命令行 `dtbo_idx`） | `34` |
| `$ROOTFS_UUID` | 手机 `userdata` 分区 Btrfs 文件系统 UUID | `00000000-0000-0000-0000-000000000000` |
| `$INITRAMFS_DIR` | initramfs 打包临时目录 | `$WORKSPACE/out/initramfs-root` |
| `$INITRAMFS_IMG` | 生成的 initramfs 镜像路径 | `$WORKSPACE/out/initramfs.cpio.gz` |
| `$FINAL_DTB` | 经 ABL symbol 注入后的最终 DTB 路径 | `$WORKSPACE/out/mondrian-final.dtb` |
| `$MOD_STAGING` | 内核模块暂存安装目录（或直接指向 rootfs 挂载点） | `$WORKSPACE/out/modules-staging` |
| `$BOOT_IMG` | 生成的 Android boot image v2 路径 | `$WORKSPACE/out/mondrian-boot.img` |
| `$BOOT_SLOT` | 目标设备当前活动槽位（`a` 或 `b`） | `b` |
| `$TARGET_USER` | 目标设备 Debian 普通管理员账户 | `debian` |
| `$TARGET_HOST` | 目标设备 IP 或主机名 | `192.168.1.50` |

> 提示：本文档在每个代码块前均标明适用环境：**`【宿主机】`** 表示 x86_64/arm64 构建主机；**`【目标机】`** 表示运行 Debian 的 Redmi K60。

---

### 1. 前置条件

#### 1.1 宿主机环境要求

- 操作系统：64 位 Linux（Debian 12/13、Ubuntu 24.04+ 或 Fedora 40+，均已验证）。
- 磁盘空间：内核源码与增量构建产物至少预留 15 GiB；若同时构建 Debian 根文件系统，建议预留 40 GiB 以上。
- 硬件前提：目标设备已解锁 Bootloader，且已提前备份活动槽位（如 `boot_b`、`dtbo_b`、`vendor_boot_b`）及原厂 FDT / 固件（本仓库不分发原厂固件）。

#### 1.2 安装宿主机依赖

**`【宿主机 - Debian / Ubuntu】`**

```sh
sudo apt-get update
sudo apt-get install -y \
  git build-essential bc bison flex libssl-dev libelf-dev libncurses-dev \
  gcc-aarch64-linux-gnu device-tree-compiler python3 cpio gzip xz-utils \
  android-sdk-libsparse-utils fastboot busybox-static ccache
```

**`【宿主机 - Fedora】`**

```sh
sudo dnf install -y \
  git make gcc gcc-aarch64-linux-gnu bc bison flex openssl-devel elfutils-libelf-devel \
  ncurses-devel dtc python3 cpio gzip xz android-tools busybox ccache
```

- `mkbootimg`：如发行版未自带，可从 [AOSP mkbootimg](https://android.googlesource.com/platform/system/tools/mkbootimg/+/refs/heads/main/mkbootimg.py) 获取单文件 Python 脚本并放入 `$PATH`。
- 若宿主机本身为 ARM64（如在手机本机编译），无需安装交叉编译器，将 `$CROSS_COMPILE` 留空即可。

---

### 2. 操作步骤

1. **获取源码与选择分支**：克隆 `linux-mondrian`（内核与设备树）与 `linux-mondrian-debian`（打包辅助脚本与系统配置），确认检出 `main` 分支（基于 Linux stable `v7.3.4`）。
2. **准备内核配置**：基于 `defconfig` 生成基础 `.config`，叠加 Redmi K60 必需配置片段（内置 UFS/Btrfs/触控/显示/GPU，模块化 Wi-Fi/蓝牙/音频/三摄/SLPI/GNSS/闪光灯/充电），必要时通过 `menuconfig` 微调。
3. **编译内核、设备树与模块**：使用独立的 `O=$KERNEL_OUT` 目录编译 `Image`、`$DTB_TARGET` 与 `modules`。
4. **安装模块**：将模块安装到暂存目录 `$MOD_STAGING`（或离线集成时直接安装到 `$ROOTFS_DIR`），确认生成 `/lib/modules/<KERNELRELEASE>/`。
5. **处理 DTB 与构建 initramfs**：
   - 使用 `prepare-mondrian-dtb.py` 为主线 DTB 注入高通 ABL 所需的 DTBO symbol，并用 `fdtoverlay` 离线验证合并无误。
   - 使用 `mondrian-debian-init`、静态 BusyBox、`/etc/k60-root.uuid` 与本机提取的 GPU 固件打包 `initramfs.cpio.gz`。
6. **打包 Android boot image v2**：用 `mkbootimg --header_version 2` 按 Mondrian 实机偏移封装 `Image` + `initramfs` + `FINAL_DTB`。
7. **部署并验证**：先将模块部署到目标机并执行 `depmod`，再通过 Fastboot 将 `$BOOT_IMG` 写入目标槽位 `boot_${BOOT_SLOT}`，冷启动后检查内核版本、外设状态及 GPT 槽位标志。

---

### 3. 命令示例

#### 3.1 初始化环境变量与克隆源码

**`【宿主机】`**

```sh
export WORKSPACE="${WORKSPACE:-$HOME/k60-port}"
export KERNEL_SRC="$WORKSPACE/linux-mondrian"
export KERNEL_OUT="$WORKSPACE/out/kernel"
export DEBIAN_REPO="$WORKSPACE/linux-mondrian-debian"
export ARCH=arm64
export CROSS_COMPILE=aarch64-linux-gnu-
export DTB_TARGET="qcom/sm8475-xiaomi-mondrian-native-display.dtb"

mkdir -p "$WORKSPACE/out"

git clone https://github.com/lty2ytl31/linux-mondrian.git "$KERNEL_SRC"
git clone https://github.com/lty2ytl31/linux-mondrian-debian.git "$DEBIAN_REPO"

# 确认分支与基线版本
git -C "$KERNEL_SRC" checkout main
git -C "$KERNEL_SRC" log -n 5 --oneline
"${CROSS_COMPILE}gcc" --version
```

> 可选 `ccache` 加速：若已安装 `ccache`，可在编译命令中传入 `CC="ccache ${CROSS_COMPILE}gcc"`。

#### 3.2 生成并定制内核配置（defconfig + 配置片段 + menuconfig）

**`【宿主机】`**

第一步，生成上游 ARM64 `defconfig`：

```sh
make -C "$KERNEL_SRC" O="$KERNEL_OUT" ARCH="$ARCH" CROSS_COMPILE="$CROSS_COMPILE" defconfig
```

第二步，编写并合并 Redmi K60 必需配置片段（UFS/Btrfs 启动必备项必须为 `=y`；外设驱动按 `=m` 编译便于增量更新）：

```sh
cat >"$WORKSPACE/out/mondrian.fragment" <<'EOF'
# 1. 启动、存储与 initramfs（必须内建）
CONFIG_BLK_DEV_INITRD=y
CONFIG_SCSI_UFSHCD=y
CONFIG_SCSI_UFSHCD_PLATFORM=y
CONFIG_SCSI_UFS_QCOM=y
CONFIG_PHY_QCOM_QMP_UFS=y
CONFIG_BTRFS_FS=y
CONFIG_BTRFS_FS_POSIX_ACL=y
CONFIG_NLS_CODEPAGE_437=y
CONFIG_NLS_ISO8859_1=y

# 2. 触控、原生显示（1440x3200 60/120 Hz）与 Adreno GPU
CONFIG_SPI_QCOM_GENI=y
CONFIG_TOUCHSCREEN_GOODIX_BERLIN_CORE=y
CONFIG_TOUCHSCREEN_GOODIX_BERLIN_SPI=y
CONFIG_DRM=y
CONFIG_DRM_MSM=y
CONFIG_DRM_MSM_DPU=y
CONFIG_DRM_MSM_DSI=y
CONFIG_DRM_MSM_DSI_7NM_PHY=y
CONFIG_DRM_PANEL_XIAOMI_M11A_42_02_0A=y
CONFIG_SM_DISPCC_8450=y
CONFIG_QCOM_LLCC=y
CONFIG_BACKLIGHT_CLASS_DEVICE=y
CONFIG_DRM_SIMPLEDRM=y
CONFIG_DRM_FBDEV_EMULATION=y
# CONFIG_FB_SIMPLE is not set

# 3. 早期 USB 串口救援、Configfs NCM USB 网络与字体
CONFIG_USB_GADGET=y
CONFIG_USB_G_SERIAL=y
CONFIG_USB_CONFIGFS=y
CONFIG_USB_CONFIGFS_NCM=y
CONFIG_USB_F_NCM=y
CONFIG_FONT_TER16x32=y
# 按需可选：CONFIG_NTSYNC=m（配合新版 Proton/Wine 使用 /dev/ntsync）

# 4. Wi-Fi 与蓝牙（QCA6490）
CONFIG_ATH11K=m
CONFIG_ATH11K_PCI=m
CONFIG_PCI_PWRCTRL_PWRSEQ=m
CONFIG_BT=m
CONFIG_BT_LE=y
CONFIG_BT_HCIUART=m
CONFIG_BT_HCIUART_QCA=y
CONFIG_SERIAL_QCOM_GENI=y

# 5. 音频（AW88261 双扬声器 + 听筒 + WCD9385 双麦）
CONFIG_SND_SOC_AW88261=m
CONFIG_SND_SOC_WCD938X=m
CONFIG_SND_SOC_SIMPLE_MUX=m
CONFIG_SND_SOC_SC8280XP=m
CONFIG_QCOM_Q6V5_PAS=m
CONFIG_QCOM_PD_MAPPER=m

# 6. 四摄（OV16A1Q / OV64B40 / OV08D10 / OV02B10 + WL2866D + CAMSS）
CONFIG_REGULATOR_WL2866D=m
CONFIG_VIDEO_OV16A1Q=m
CONFIG_VIDEO_OV64B40=m
CONFIG_VIDEO_OV08D10=m
CONFIG_VIDEO_OV02B10=m
CONFIG_VIDEO_QCOM_CAMSS=m
CONFIG_SM_CAMCC_8450=m
CONFIG_DMABUF_HEAPS_SYSTEM=m

# 7. SLPI 传感器、IIO 桥接、PM8350B 线性马达、GNSS 与 PM8350C 闪光灯
CONFIG_QCOM_RMTFS_MEM=m
CONFIG_QCOM_FASTRPC=m
CONFIG_IIO_BUFFER=y
CONFIG_IIO_KFIFO_BUF=y
CONFIG_IIO_MONDRIAN_SLPI_BRIDGE=y
CONFIG_INPUT_FF_MEMLESS=y
CONFIG_INPUT_MONDRIAN_PM8350B_HAPTICS=y
CONFIG_LEDS_QCOM_FLASH=m
CONFIG_LEDS_CLASS_FLASH=m

# 8. 电池、快充与 USB Type-C
CONFIG_BATTERY_QCOM_BATTMGR=m
CONFIG_TYPEC_UCSI=m
CONFIG_UCSI_PMIC_GLINK=m

# 9. 蓝牙 / USB 游戏手柄（BLE HOGP 依赖 UHID）
CONFIG_UHID=y
CONFIG_HIDRAW=y
CONFIG_HID_BATTERY_STRENGTH=y
CONFIG_HID_PID=y
CONFIG_HID_UNIVERSAL_PIDFF=y
CONFIG_INPUT_JOYDEV=y
CONFIG_INPUT_UINPUT=y
CONFIG_INPUT_JOYSTICK=y
CONFIG_LEDS_CLASS_MULTICOLOR=y
CONFIG_HID_MICROSOFT=y
CONFIG_HID_PLAYSTATION=y
CONFIG_PLAYSTATION_FF=y
CONFIG_HID_NINTENDO=y
CONFIG_NINTENDO_FF=y
CONFIG_HID_SONY=y
CONFIG_SONY_FF=y
CONFIG_HID_STEAM=y
CONFIG_STEAM_FF=y
CONFIG_HID_LOGITECH=y
CONFIG_HID_LOGITECH_DJ=y
CONFIG_HID_LOGITECH_HIDPP=y
CONFIG_LOGITECH_FF=y
CONFIG_HID_BETOP_FF=y
CONFIG_HID_GOOGLE_STADIA_FF=y
CONFIG_HID_APPLE=y
CONFIG_HID_XIAOMI=y
CONFIG_JOYSTICK_XPAD=y
CONFIG_JOYSTICK_XPAD_FF=y
CONFIG_JOYSTICK_XPAD_LEDS=y
CONFIG_HID_NVIDIA_SHIELD=m
CONFIG_NVIDIA_SHIELD_FF=y
EOF

# 使用内核自带脚本合并配置片段
ARCH="$ARCH" CROSS_COMPILE="$CROSS_COMPILE" \
  "$KERNEL_SRC/scripts/kconfig/merge_config.sh" -O "$KERNEL_OUT" \
  "$KERNEL_OUT/.config" "$WORKSPACE/out/mondrian.fragment"
```

第三步（可选），按需通过 `menuconfig` 交互微调：

```sh
make -C "$KERNEL_SRC" O="$KERNEL_OUT" ARCH="$ARCH" CROSS_COMPILE="$CROSS_COMPILE" menuconfig
```

#### 3.3 编译内核、设备树与模块

**`【宿主机】`**

```sh
make -C "$KERNEL_SRC" O="$KERNEL_OUT" \
  ARCH="$ARCH" CROSS_COMPILE="$CROSS_COMPILE" \
  -j"$(nproc)" Image modules "$DTB_TARGET"

# 记录本次构建精确版本号（用于模块路径匹配）
export KERNELRELEASE="$(make -s -C "$KERNEL_SRC" O="$KERNEL_OUT" ARCH="$ARCH" kernelrelease)"
echo "KERNELRELEASE=$KERNELRELEASE"
```

> 说明：若仅用于最小串口验证（不启用原生 DSI 显示），可将 `$DTB_TARGET` 改为 `qcom/sm8475-xiaomi-mondrian.dtb`；日常桌面使用 `qcom/sm8475-xiaomi-mondrian-native-display.dtb`。

#### 3.4 安装模块到暂存目录

**`【宿主机】`**

```sh
export MOD_STAGING="$WORKSPACE/out/modules-staging"
rm -rf "$MOD_STAGING"
mkdir -p "$MOD_STAGING"

make -C "$KERNEL_SRC" O="$KERNEL_OUT" \
  ARCH="$ARCH" CROSS_COMPILE="$CROSS_COMPILE" \
  INSTALL_MOD_PATH="$MOD_STAGING" \
  INSTALL_MOD_STRIP=1 \
  modules_install

# 移除指向宿主机源码树的 build 符号链接，避免拷贝到手机后失效
rm -f "$MOD_STAGING/lib/modules/$KERNELRELEASE/build" \
      "$MOD_STAGING/lib/modules/$KERNELRELEASE/source"
```

如需构建 `linux-mondrian-debian/power/` 中的独立电源键模块 `k60-pon-s2.ko`：

```sh
make -C "$KERNEL_SRC" O="$KERNEL_OUT" \
  ARCH="$ARCH" CROSS_COMPILE="$CROSS_COMPILE" \
  M="$DEBIAN_REPO/power" modules

install -D -m 0644 "$DEBIAN_REPO/power/k60-pon-s2.ko" \
  "$MOD_STAGING/lib/modules/$KERNELRELEASE/extra/k60-pon-s2.ko"
```

#### 3.5 处理 DTB（注入 ABL DTBO Symbol）

高通 ABL 在引导阶段会将活动槽位 `dtbo` 中的指定 overlay（本机 `dtbo_idx=34`）叠加到 boot image 内的 DTB 上；若直接打包 Kbuild 生成的原始 DTB，ABL 会因缺少目标符号导致引导失败或覆盖异常。

**`【宿主机】`**

```sh
export REF_DTB="$WORKSPACE/device-ref/stock.dtb"
export DTBO_IMG="$WORKSPACE/device-ref/dtbo_b.img"
export DTBO_INDEX=34
export FINAL_DTB="$WORKSPACE/out/mondrian-final.dtb"

python3 "$DEBIAN_REPO/boot/prepare-mondrian-dtb.py" \
  --base "$KERNEL_OUT/arch/arm64/boot/dts/$DTB_TARGET" \
  --reference "$REF_DTB" \
  --dtbo "$DTBO_IMG" \
  --dtbo-index "$DTBO_INDEX" \
  --output "$FINAL_DTB"
```

#### 构建 initramfs

`linux-mondrian-debian/boot/mondrian-debian-init` 负责等待 SM8475 UFS（`1d84000.ufshc`）的 `userdata` 分区，校验 `/etc/k60-root.uuid` 与 Btrfs 超级块，并挂载 `@root` 切换至 Debian `/sbin/init`。

**`【宿主机】`**

```sh
export INITRAMFS_DIR="$WORKSPACE/out/initramfs-root"
export INITRAMFS_IMG="$WORKSPACE/out/initramfs.cpio.gz"
export ROOTFS_UUID="<替换为你的 userdata Btrfs UUID>"
export LOCAL_FW_DIR="$WORKSPACE/device-ref/firmware"   # 本机提前提取的原厂 GPU/监管固件目录

rm -rf "$INITRAMFS_DIR"
mkdir -p "$INITRAMFS_DIR"/{bin,dev,etc,lib/firmware/qcom/mondrian,newroot,proc,run,sys}

# 1. 安装 init 与静态 ARM64 BusyBox
install -m 0755 "$DEBIAN_REPO/boot/mondrian-debian-init" "$INITRAMFS_DIR/init"
install -m 0755 "$WORKSPACE/device-ref/busybox-arm64-static" "$INITRAMFS_DIR/bin/busybox"

# 2. 写入目标根文件系统 Btrfs UUID
printf '%s\n' "$ROOTFS_UUID" >"$INITRAMFS_DIR/etc/k60-root.uuid"

# 3. 可选：内置 GPU 早期固件（消除早期加载延迟与报错，固件来自本机原厂分区）
if [ -f "$LOCAL_FW_DIR/a730_sqe.fw" ] && [ -f "$LOCAL_FW_DIR/gmu_gen70000.bin" ]; then
  install -m 0644 "$LOCAL_FW_DIR/a730_sqe.fw" "$INITRAMFS_DIR/lib/firmware/qcom/a730_sqe.fw"
  install -m 0644 "$LOCAL_FW_DIR/gmu_gen70000.bin" "$INITRAMFS_DIR/lib/firmware/qcom/gmu_gen70000.bin"
fi

# 4. 打包为 gzip 压缩的 newc cpio
(
  cd "$INITRAMFS_DIR"
  find . -print0 | LC_ALL=C sort -z \
    | cpio --null --create --format=newc --owner=0:0 \
    | gzip -9 >"$INITRAMFS_IMG"
)
```

#### 打包 Android boot image v2

**`【宿主机】`**

```sh
export BOOT_IMG="$WORKSPACE/out/mondrian-boot.img"
export BOOTARGS='rdinit=/init panic=0 oops=panic console=ttyMSM0,115200n8 console=tty0 earlycon keep_bootcon loglevel=8 fbcon=font:TER16x32 clk_ignore_unused pd_ignore_unused msm.separate_gpu_kms=0'

mkbootimg \
  --header_version 2 \
  --pagesize 4096 \
  --base 0xa2e00000 \
  --kernel_offset 0x00000000 \
  --ramdisk_offset 0x03000000 \
  --dtb_offset 0x03400000 \
  --tags_offset 0x03800000 \
  --kernel "$KERNEL_OUT/arch/arm64/boot/Image" \
  --ramdisk "$INITRAMFS_IMG" \
  --dtb "$FINAL_DTB" \
  --cmdline "$BOOTARGS" \
  --os_version 17.0.0 \
  --os_patch_level 2026-11 \
  --board mondrian \
  -o "$BOOT_IMG"
```

#### 3.8 部署模块与刷写启动镜像

1. **先同步内核模块到目标系统**（确保新内核启动后即可加载模块）：

**`【宿主机】`**

```sh
export TARGET_USER="debian"
export TARGET_HOST="192.168.1.50"

tar -C "$MOD_STAGING/lib/modules" -cf - "$KERNELRELEASE" \
  | ssh "${TARGET_USER}@${TARGET_HOST}" \
    "sudo tar -C /lib/modules -xf - && sudo depmod -a '$KERNELRELEASE'"
```

2. **将手机切入 Fastboot 模式并刷写活动槽位 `boot` 分区**：

> 警告：刷入 `boot` 分区（`boot_a` / `boot_b`）**只能通过 `fastboot` 执行**，禁止在运行中的 Linux 系统内直接通过 `dd` 或块设备路径写入；刷写前请确认 `fastboot getvar current-slot` 与目标 `$BOOT_SLOT` 一致，并已备份原槽位 `boot` 镜像。

**`【宿主机】`**

```sh
export BOOT_SLOT="b"

fastboot getvar current-slot
fastboot flash "boot_${BOOT_SLOT}" "$BOOT_IMG"
fastboot reboot
```

---

### 4. 产物说明

| 产物 | 路径 | 用途 |
| --- | --- | --- |
| ARM64 未压缩内核 | `$KERNEL_OUT/arch/arm64/boot/Image` | 写入 Android boot image 的内核映像 |
| 原始主线 DTB | `$KERNEL_OUT/arch/arm64/boot/dts/$DTB_TARGET` | Kbuild 生成的板级设备树 |
| ABL 兼容最终 DTB | `$FINAL_DTB` | 注入 DTBO symbol 后用于 `mkbootimg` |
| 内核模块目录 | `$MOD_STAGING/lib/modules/$KERNELRELEASE/` | 部署到目标机 `/lib/modules/$KERNELRELEASE/` |
| 启动 ramdisk | `$INITRAMFS_IMG` | 负责 UFS `userdata` 查找与 `@root` 切换 |
| Android boot image v2 | `$BOOT_IMG` | 通过 `fastboot flash boot_${BOOT_SLOT}` 写入 |

---

### 5. 验证方法

#### 5.1 刷写前宿主机校验

**`【宿主机】`**

```sh
# 1. 检查 boot image 格式与页大小（应为 Android bootimg, page size: 4096）
file "$BOOT_IMG"
ls -lh "$BOOT_IMG" "$FINAL_DTB" "$INITRAMFS_IMG"

# 2. 检查最终 DTB 包含关键节点（显示、摄像头、SLPI、闪光灯）
fdtget "$FINAL_DTB" /soc@0/remoteproc@2400000 status
fdtget "$FINAL_DTB" /k60-abl-overlay-sink status
```

#### 5.2 目标机冷启动后验证

**`【目标机】`**

```sh
# 1. 确认内核版本与模块目录一致
uname -r
ls -ld "/lib/modules/$(uname -r)"

# 2. 检查核心子系统与模块状态
lsmod | grep -E 'ath11k|aw88261|ov16a1q|ov64b40|ov08d10|qcom_battmgr|typec_ucsi|leds_qcom_flash'
cat /sys/class/remoteproc/remoteproc*/name /sys/class/remoteproc/remoteproc*/state
dmesg --level=err,crit,alert,emerg | tail -n 30

# 3. 只读检查 UFS A/B 槽位 GPT CRC 与当前槽位状态
sudo python3 "$DEBIAN_REPO/boot/inspect-k60-ab-gpt.py"
```

确认冷启动各功能正常后，方可在目标机标记当前槽位启动成功（避免 ABL 连续重试后回退另一槽位）：

**`【目标机】`**

```sh
# 仅在确认新镜像工作正常后执行（slot a 为 0，slot b 为 1）
sudo qbootctl -m 1
```

---

### 6. 故障排查

| 现象 | 常见原因 | 处理方法 |
| --- | --- | --- |
| 刷写后黑屏并很快重启进 Fastboot | 直接打包了未经 `prepare-mondrian-dtb.py` 处理的原始 DTB，或 `--dtbo-index` 与本机不符 | 检查原厂内核命令行 `dtbo_idx`；用 `prepare-mondrian-dtb.py` 重新生成 `$FINAL_DTB` 并检查无报错 |
| 卡在 `waiting for UFS userdata` 并进入救援 shell | UFS/Btrfs 被编为 `=m` 而非 `=y`，或 `/etc/k60-root.uuid` 与 `userdata` 实际 UUID 不一致 | 确认 `CONFIG_SCSI_UFS_QCOM=y`、`CONFIG_PHY_QCOM_QMP_UFS=y`、`CONFIG_BTRFS_FS=y`；在救援 shell 中用 `blkid` 核对 UUID |
| 能进系统但 Wi-Fi/音频/相机模块全部无法加载 | `/lib/modules/$(uname -r)` 缺失或版本后缀（如 `-dirty`）不匹配，或未执行 `depmod` | 在目标机核对 `uname -r` 与 `/lib/modules/` 目录名，重新同步模块并执行 `sudo depmod -a` |
| `dmesg` 报 `Direct firmware load for qcom/... failed` | 本机原厂固件未放入 `/lib/firmware/qcom/mondrian/`（或 initramfs 未包含早期 GPU 固件） | 按 [项目总览](#适配状态) 从本机原厂分区提取对应固件并放置到目标机本地目录 |
| 摄像头重复开关流卡死 | 使用了未含 `camcc-sm8450` 共享时钟/GDSC 修复的旧模块 | 确认 `camcc-sm8450.ko` 与当前内核源码同步重新编译并替换 |
| 连续多次重启后系统突然切回另一槽位 | 刷写新 `boot_b` 后未执行 `qbootctl -m 1`，B 槽 `successful=0` 重试计数耗尽 | 用 `inspect-k60-ab-gpt.py` 查看槽位标志，验证稳定后执行 `sudo qbootctl -m 1` |

---

## 使用 Debian 用户空间仓库

Redmi K60（Debian 13 ARM64）的用户空间软件来源分为两层：

1. **Debian 官方 / 镜像 APT 仓库**（`trixie`、`trixie-updates`、`trixie-backports`、`trixie-security`）：提供基础系统、GNOME 桌面、PipeWire、编译工具链与构建依赖。
2. **项目用户空间源码模块仓库**（`https://github.com/lty2ytl31/linux-mondrian-debian.git`）：提供面向 Redmi K60 的软件包补丁与 `.deb` 构建脚本（`libcamera`、`vkmark`、`libgtop`）、AudioReach 音频拓扑与 UCM2、相机对焦/GPU 旋转层、SLPI 传感器与自动亮度/手电筒服务、GNSS 桥接、电源/蓝牙配置和系统规则。

> 说明：本项目不托管在线预编译 `.deb` APT 源；所有 `+mondrian*` 定制软件包均通过 `linux-mondrian-debian` 中的补丁与脚本在本地构建，可直接安装，也可按本节 3.4 搭为本地/离线 APT 仓库统一分发。

### 环境变量与环境区分

| 变量 | 说明 | 示例值 |
| --- | --- | --- |
| `$DEBIAN_SUITE` | Debian 发行版代号 | `trixie` |
| `$DEBIAN_MIRROR` | Debian 主仓库镜像 URL | `https://mirrors.bfsu.edu.cn/debian`（或 `https://deb.debian.org/debian`） |
| `$DEBIAN_SECURITY_MIRROR` | Debian 安全更新仓库 URL | `https://mirrors.bfsu.edu.cn/debian-security`（或 `https://security.debian.org/debian-security`） |
| `$DEBIAN_COMPONENTS` | 启用的仓库组件 | `main contrib non-free non-free-firmware` |
| `$DEBIAN_KEYRING` | Debian 官方 APT 签名密钥环 | `/usr/share/keyrings/debian-archive-keyring.gpg` |
| `$DEBIAN_REPO` | `linux-mondrian-debian` 本地克隆目录 | `/work/k60/linux-mondrian-debian` |
| `$LOCAL_APT_DIR` | 本地/离线 `.deb` 仓库目录 | `/srv/mondrian-apt` |
| `$APT_CACHE_DIR` | 离线缓存包导出目录 | `/work/k60/apt-offline-cache` |

操作环境标记：
- **`【目标机】`**：在 Redmi K60 上运行的 Debian 13 ARM64 系统（原生 ARM64，直接执行 `apt`、原生编译用户空间包与服务安装）。
- **`【宿主机】`**：x86_64/arm64 构建机（用于镜像构建、跨架构容器编译、离线缓存下载或同步文件到目标机）。

---

### 1. 前置条件

- **目标机**：已启动 Debian 13（`trixie`）ARM64，具备网络连通性（Wi-Fi 或 USB 网络）与 `sudo` 权限，且已安装 `ca-certificates`、`debian-archive-keyring`、`git`。
- **宿主机**（如需主机侧容器构建或准备离线仓库）：已安装 `git`、`dpkg-dev`（提供 `dpkg-scanpackages`）；若需在 x86_64 上模拟 ARM64 编译 `libgtop` 等包，还需安装 `podman` 与 `qemu-user-static`。

---

### 2. 操作步骤

1. **配置 APT 软件源（deb822 或传统 `sources.list`）**：在目标机配置 `trixie`、`trixie-updates`、`trixie-backports` 与 `trixie-security`，绑定官方签名密钥 `$DEBIAN_KEYRING`。
2. **更新索引并安装基线软件与构建依赖**：刷新 APT 元数据，从 `trixie-backports` 安装新版 PipeWire / libcamera 运行基线；按需启用 `deb-src` 拉取源码与构建依赖。
3. **克隆并使用 `linux-mondrian-debian` 仓库**：根据模块说明编译定制 `.deb` 包（`libcamera`、`vkmark`、`libgtop`）以及用户空间服务/拓扑/规则。
4. **（可选）搭建本地 APT 仓库或离线包缓存**：将自建 `+mondrian*` `.deb` 或提前下载的依赖包索引为 `file://` 本地源，支持无网安装与多机复现。
5. **安装并校验软件包来源与版本**：使用 `apt-cache policy`、`dpkg-query` 检查安装来源、版本号与架构，并对自建 `+mondrian*` 包执行 `apt-mark hold` 防止常规升级意外回退。

---

### 3. 命令示例

#### 3.1 配置 Debian APT 仓库（deb822 推荐格式）

**`【目标机】`**

```sh
export DEBIAN_SUITE="trixie"
export DEBIAN_MIRROR="https://mirrors.bfsu.edu.cn/debian"
export DEBIAN_SECURITY_MIRROR="https://mirrors.bfsu.edu.cn/debian-security"
export DEBIAN_COMPONENTS="main contrib non-free non-free-firmware"
export DEBIAN_KEYRING="/usr/share/keyrings/debian-archive-keyring.gpg"

# 1. 检查签名密钥是否存在
ls -l "$DEBIAN_KEYRING"

# 2. 写入 deb822 格式源配置（如原有 /etc/apt/sources.list，建议备份后移出避免重复定义）
sudo tee /etc/apt/sources.list.d/debian.sources >/dev/null <<EOF
Types: deb deb-src
URIs: ${DEBIAN_MIRROR}/
Suites: ${DEBIAN_SUITE} ${DEBIAN_SUITE}-updates ${DEBIAN_SUITE}-backports
Components: ${DEBIAN_COMPONENTS}
Signed-By: ${DEBIAN_KEYRING}

Types: deb deb-src
URIs: ${DEBIAN_SECURITY_MIRROR}/
Suites: ${DEBIAN_SUITE}-security
Components: ${DEBIAN_COMPONENTS}
Signed-By: ${DEBIAN_KEYRING}
EOF

# 若无需拉取源码包（日常使用），可将上面两处 Types 改为 "Types: deb" 以加快 apt update
```

如工具环境仅支持传统单行格式，可使用等价的 `/etc/apt/sources.list`：

```text
deb [signed-by=/usr/share/keyrings/debian-archive-keyring.gpg] https://mirrors.bfsu.edu.cn/debian trixie main contrib non-free non-free-firmware
deb [signed-by=/usr/share/keyrings/debian-archive-keyring.gpg] https://mirrors.bfsu.edu.cn/debian trixie-updates main contrib non-free non-free-firmware
deb [signed-by=/usr/share/keyrings/debian-archive-keyring.gpg] https://mirrors.bfsu.edu.cn/debian trixie-backports main contrib non-free non-free-firmware
deb [signed-by=/usr/share/keyrings/debian-archive-keyring.gpg] https://mirrors.bfsu.edu.cn/debian-security trixie-security main contrib non-free non-free-firmware
```

#### 3.2 `apt update`、安装系统软件与构建依赖

**`【目标机】`**

```sh
# 1. 更新索引
sudo apt-get update

# 2. 安装 Qualcomm 服务与硬件辅助工具
#    注意：安装 hexagonrpcd / qbootctl 时务必加 --no-install-recommends，
#    避免拉入 droid-juicer 等面向其他机型的固件提取包。
sudo apt-get install -y --no-install-recommends \
  qrtr-tools rmtfs tqftpserv hexagonrpcd qbootctl \
  gpsd gpsd-clients geoclue-2.0 python3-dbus python3-gi

# 3. 从 trixie-backports 安装 PipeWire 1.6.9+ 与 libcamera 0.7.1 基线（相机 GPU SoftISP 所需）
sudo apt-get install -y -t "${DEBIAN_SUITE}-backports" \
  pipewire pipewire-audio pipewire-pulse wireplumber \
  libspa-0.2-libcamera gstreamer1.0-libcamera libcamera-tools libcamera-v4l2

# 4. 安装常见构建依赖（以 libcamera / vkmark / libgtop 为例）
sudo apt-get install -y --no-install-recommends \
  git build-essential devscripts dpkg-dev meson ninja-build pkgconf python3

# 若已启用 deb-src，可直接按 Debian 源码包自动拉齐全部构建依赖：
sudo apt-get build-dep -y -t "${DEBIAN_SUITE}-backports" libcamera
sudo apt-get build-dep -y vkmark
```

#### 3.3 使用 `linux-mondrian-debian` 仓库构建与安装定制用户空间模块

**`【目标机】`**（原生 ARM64 推荐；其中 `libgtop` 亦支持在 **`【宿主机】`** 通过 Podman ARM64 容器构建）

```sh
export DEBIAN_REPO="$HOME/linux-mondrian-debian"
git clone https://github.com/lty2ytl31/linux-mondrian-debian.git "$DEBIAN_REPO"
cd "$DEBIAN_REPO"
```

1. **构建并安装 `libcamera` 补丁包（AWB 抑闪 + OV16A1Q/OV64B40/OV02B10 + SoftISP CDAF 自动对焦）**（详见 `camera/libcamera/README.md`）：

```sh
mkdir -p "$HOME/build-libcamera" && cd "$HOME/build-libcamera"

# 下载 trixie-backports 基线源码与基础 .deb
apt-get source -d -t "${DEBIAN_SUITE}-backports" libcamera
apt-get download -t "${DEBIAN_SUITE}-backports" libcamera0.7 libcamera-ipa

mkdir -p src debs
tar -xf libcamera_*.orig.tar.* -C src --strip-components=1
cd src
for p in "$DEBIAN_REPO"/camera/libcamera/000*.patch; do
  patch -p1 <"$p"
done

sh "$DEBIAN_REPO/camera/libcamera/build-phone.sh"
python3 "$DEBIAN_REPO/camera/libcamera/repack.py" \
  --base-lib ../libcamera0.7_*_arm64.deb \
  --base-ipa ../libcamera-ipa_*_arm64.deb \
  --stage ./stage \
  --tuning "$DEBIAN_REPO/camera/ov16a1q.yaml" \
  --tuning "$DEBIAN_REPO/camera/ov64b40.yaml" \
  --tuning "$DEBIAN_REPO/camera/ov02b10.yaml" \
  --out-dir ../debs

sudo apt-get install -y ../debs/libcamera0.7_*+mondrian*_arm64.deb ../debs/libcamera-ipa_*+mondrian*_arm64.deb
```

2. **编译安装 GNOME 相机点击对焦与四方向零拷贝 GPU 旋转层 + WirePlumber 命名**：

```sh
gcc -O2 -Wall -Wextra -shared -fPIC \
  -o /tmp/libmondrian-snapshot-af.so \
  "$DEBIAN_REPO/camera/mondrian-snapshot-af.c" -ldl -lm
sudo install -D -m 0755 /tmp/libmondrian-snapshot-af.so \
  /usr/local/lib/mondrian/libmondrian-snapshot-af.so
rm -f /tmp/libmondrian-snapshot-af.so

sudo tee /usr/local/bin/snapshot >/dev/null <<'EOF'
#!/bin/sh
export LD_PRELOAD=/usr/local/lib/mondrian/libmondrian-snapshot-af.so
exec /usr/bin/snapshot "$@"
EOF
sudo chmod 0755 /usr/local/bin/snapshot

sudo install -D -m 0644 \
  "$DEBIAN_REPO/system/wireplumber/wireplumber.conf.d/92-mondrian-camera-names.conf" \
  /etc/wireplumber/wireplumber.conf.d/92-mondrian-camera-names.conf
```

3. **构建 `libgtop`（GNOME「关于」显示 ARM 核心名称）**：

- **`【目标机】`** 直接构建：

```sh
cd "$DEBIAN_REPO"
./libgtop/build-debs.sh
sudo apt-get install -y out/cpu-info/libgtop-2.0-11_*+mondrian*_arm64.deb
```

- **`【宿主机】`** 使用 Podman + QEMU ARM64 跨架构构建（产物同样落在 `out/cpu-info/`）：

```sh
cd "$DEBIAN_REPO"
podman build --platform linux/arm64 -t localhost/mondrian-libgtop-builder \
  -f libgtop/Containerfile libgtop
podman run --rm --platform linux/arm64 --security-opt label=disable \
  -v "$PWD:/work:rw" localhost/mondrian-libgtop-builder
```

4. **构建并安装 `vkmark` 缩放对齐补丁包**（详见 `vkmark/README.md`，需在目标机完整构建主程序与插件）：

```sh
mkdir -p "$HOME/build-vkmark" && cd "$HOME/build-vkmark"
apt-get source -d vkmark
apt-get download vkmark
mkdir -p src debs
tar -xf vkmark_*.orig.tar.* -C src --strip-components=1
cd src
patch -p1 <"$DEBIAN_REPO/vkmark/0001-wayland-align-buffer-to-output-scale.patch"
sh "$DEBIAN_REPO/vkmark/build-phone.sh"
python3 "$DEBIAN_REPO/vkmark/repack.py" \
  ../vkmark_*_arm64.deb \
  ./stage \
  ../debs/vkmark_2025.01-1+mondrian2_arm64.deb
sudo apt-get install -y ../debs/vkmark_*+mondrian*_arm64.deb
```

5. **安装音频拓扑/UCM2、传感器/自动亮度/手电筒、GNSS 与系统规则**：

各子模块均附带完整安装清单，详见仓库内对应说明：
- 音频：`audio/README.md`（编译 `XIAOMI-MONDRIAN-tplg.bin` 并安装 `audio/ucm2/`）
- 传感器、自动亮度与手电筒：`sensors/README.md`
- GNSS 定位：`gps/README.md`
- 电源（含 `mondrian-power-key` 短按息屏）、蓝牙地址与早期串口：`README.md`（`power/` 与 `system/` 章节）
- USB NCM 网络（`WINNCM` USB SSH）：`usb-network/README.md`
- 将 Mesa 图形栈（`26.1.6+`，Turnip Vulkan `1.4.354`）切换至 `trixie-backports`：可在已启用 `trixie-backports` 后通过 `sudo apt-get install -y -t "${DEBIAN_SUITE}-backports" mesa-vulkan-drivers libglx-mesa0 libegl-mesa0` 同步升级（需注销重登或重启使桌面进程重新加载新库）。

#### 3.4 本地 APT 仓库与离线包缓存使用方法

如需把自建的 `+mondrian*` `.deb` 包统一纳入 APT 管理，或在无外网环境下批量复现安装，可建立本地 `file://` APT 仓库。

1. **在宿主机或目标机生成本地仓库索引**：

**`【宿主机 / 目标机】`**

```sh
export LOCAL_APT_DIR="/srv/mondrian-apt"
sudo mkdir -p "$LOCAL_APT_DIR/pool"

# 汇集自建 .deb（示例：libcamera、libgtop、vkmark）
sudo cp ./*+mondrian*_arm64.deb "$LOCAL_APT_DIR/pool/"

# 生成 Packages.gz 索引（需要 dpkg-dev）
(
  cd "$LOCAL_APT_DIR"
  sudo sh -c 'dpkg-scanpackages --multiversion pool /dev/null | gzip -9c > Packages.gz'
)
```

2. **将本地仓库挂载到目标机 APT（deb822 格式）**：

**`【目标机】`**

```sh
sudo tee /etc/apt/sources.list.d/mondrian-local.sources >/dev/null <<EOF
Types: deb
URIs: file://${LOCAL_APT_DIR}
Suites: ./
Trusted: yes
EOF

sudo apt-get update
sudo apt-get install -y libcamera0.7 libcamera-ipa libgtop-2.0-11 vkmark
```

> 说明：`Trusted: yes` 仅适用于本机受控的 `file://` 本地目录；若通过 HTTP 在局域网共享，应使用 `gpg --armor --export` 导出签名公钥并通过 `Signed-By:` 校验 `InRelease`。

3. **导出与复用离线 APT 缓存**：

**`【目标机 - 有网阶段导出缓存】`**

```sh
export APT_CACHE_DIR="$HOME/apt-offline-cache"
mkdir -p "$APT_CACHE_DIR"

# 仅下载不安装（依赖包落在 /var/cache/apt/archives/）
sudo apt-get install -y --download-only --no-install-recommends \
  qrtr-tools rmtfs tqftpserv hexagonrpcd qbootctl gpsd gpsd-clients geoclue-2.0
cp /var/cache/apt/archives/*.deb "$APT_CACHE_DIR/"
```

**`【目标机 - 离线阶段安装】`**

```sh
# 方式 A：直接导入缓存目录并离线安装
sudo cp "$APT_CACHE_DIR"/*.deb /var/cache/apt/archives/
sudo apt-get install -y --no-download --no-install-recommends \
  qrtr-tools rmtfs tqftpserv hexagonrpcd qbootctl gpsd gpsd-clients geoclue-2.0

# 方式 B：将 $APT_CACHE_DIR 按上面的 dpkg-scanpackages 流程生成本地 file:// 仓库后安装
```

---

### 4. 产物说明

| 产物 | 生成位置 | 对应版本 / 目标路径 |
| --- | --- | --- |
| Debian APT 源配置 | `/etc/apt/sources.list.d/debian.sources` | 目标机系统级 APT 配置 |
| 本地 `.deb` 仓库索引 | `$LOCAL_APT_DIR/Packages.gz` | 供 `mondrian-local.sources` 检索 |
| `libcamera` 定制包 | `debs/libcamera0.7_*+mondrian*_arm64.deb`、`libcamera-ipa_*+mondrian*_arm64.deb` | `0.7.1-1~bpo13+1+mondrian4` |
| `libgtop` 定制包 | `out/cpu-info/libgtop-2.0-11_*+mondrian*_arm64.deb` | `2.41.3-1+mondrian1` |
| `vkmark` 定制包 | `debs/vkmark_*+mondrian*_arm64.deb` | `2025.01-1+mondrian2` |
| 相机对焦/旋转预加载库 | `/usr/local/lib/mondrian/libmondrian-snapshot-af.so` | 由 `/usr/local/bin/snapshot` 加载 |
| AudioReach 拓扑 | `audio/out/XIAOMI-MONDRIAN-tplg.bin` | `/lib/firmware/qcom/sm8450/XIAOMI-MONDRIAN-tplg.bin` |

---

### 5. 验证方法

**`【目标机】`**

```sh
# 1. 校验包版本与 APT 来源优先级（确认来自 trixie-backports 或本地仓库）
apt-cache policy pipewire libcamera0.7 libcamera-ipa libgtop-2.0-11 vkmark

# 2. 列出当前已安装的 +mondrian 定制软件包及架构
dpkg-query -W -f='${Package}\t${Version}\t${Architecture}\t${Status}\n' \
  libcamera0.7 libcamera-ipa libgtop-2.0-11 vkmark

# 3. 校验已安装包文件完整性（无输出表示全部校验通过）
dpkg --verify libcamera0.7 libcamera-ipa libgtop-2.0-11

# 4. 锁定自建定制包，防止 apt upgrade 覆盖回官方未修补版本
sudo apt-mark hold libcamera0.7 libcamera-ipa libgtop-2.0-11 vkmark
apt-mark showhold
```

---

### 6. 故障排查

| 现象 | 常见原因 | 处理方法 |
| --- | --- | --- |
| `apt update` 报 `NO_PUBKEY` 或 `The repository is not signed` | `Signed-By` 路径拼写错误或缺失 `debian-archive-keyring` | 确认 `/usr/share/keyrings/debian-archive-keyring.gpg` 存在；离线环境下先安装 `debian-archive-keyring` `.deb` |
| 安装 `hexagonrpcd` 时卡在 `postinst` 且 CPU 占满 | 未加 `--no-install-recommends`，APT 顺带拉入了 `droid-juicer` | 终止并卸载 `sudo apt-get purge -y droid-juicer qcom-phone-utils`，重新使用 `--no-install-recommends` 安装 `hexagonrpcd` 和 `qbootctl` |
| `apt-get source` 提示 `You must put some 'deb-src' URIs` | `debian.sources` 中 `Types:` 仅包含 `deb` | 改为 `Types: deb deb-src` 后重新执行 `sudo apt-get update` |
| `libcamera` 安装后报 IPA 签名校验失败 | 直接拷贝了未签名的 `ipa_soft_simple.so` 或与 `libcamera0.7` 版本不一致 | 务必通过 `build-phone.sh`（内置 `ipa-sign-install.sh` 与 `ipa_verify`）生成，并成对安装 `libcamera0.7` 与 `libcamera-ipa` |
| `apt upgrade` 后点击对焦或 CPU 名称失效 | 上游安全/backports 更新覆盖了 `+mondrian*` 包 | 执行 `apt-cache policy` 确认版本，重装本地 `+mondrian*` 包并用 `sudo apt-mark hold` 锁定 |
| 在宿主机（x86_64）误运行 `build-phone.sh` 报架构或库不兼容 | 未区分宿主机与目标机环境 | `libcamera/build-phone.sh` 和 `vkmark/build-phone.sh` 须在 ARM64 目标机（或 ARM64 容器/chroot）中运行 |

---

## 构建 Debian 系统

### 环境变量约定

| 变量 | 说明 | 示例值 |
| --- | --- | --- |
| `$WORKSPACE` | 本地工作根目录 | `/work/k60` |
| `$ROOTFS_DIR` | 解包/构建中的 ARM64 根文件系统目录 | `$WORKSPACE/out/debian-trixie-arm64/rootfs` |
| `$ROOTFS_TAR` | 保留权限与 xattr 的 rootfs 归档文件 | `$WORKSPACE/out/debian-trixie-arm64/rootfs.tar.zst` |
| `$RAW_IMG` | 临时原始 Btrfs 镜像文件 | `$WORKSPACE/out/debian-trixie-arm64/mondrian-btrfs.raw.img` |
| `$SPARSE_IMG` | Fastboot 可刷写的 Android sparse Btrfs 镜像 | `$WORKSPACE/out/debian-trixie-arm64/mondrian-debian-gnome-btrfs.img` |
| `$IMG_SIZE` | Btrfs 初始逻辑大小（首启自动扩至 `userdata` 全容量） | `16G` |
| `$DEBIAN_SUITE` | Debian 发行版代号 | `trixie` |
| `$DEBIAN_MIRROR` | Debian 主仓库镜像 URL | `https://mirrors.bfsu.edu.cn/debian` |
| `$DEBIAN_SECURITY_MIRROR` | Debian 安全更新仓库 URL | `https://mirrors.bfsu.edu.cn/debian-security` |
| `$TARGET_USER` | 预置的普通管理员账户名 | `debian` |
| `$ROOTFS_UUID` | 打包后生成的 Btrfs UUID（用于写入 initramfs `/etc/k60-root.uuid`） | 由 `blkid` 自动获取 |
| `$BOOT_IMG` | Android boot image v2 启动镜像（见 [编译与部署内核](#编译内核)） | `$WORKSPACE/out/mondrian-boot.img` |
| `$BOOT_SLOT` | 手机当前活动槽位 | `b` |

---

### 1. 前置条件

#### 1.1 宿主机依赖

**`【宿主机 - Debian / Ubuntu】`**

```sh
sudo apt-get update
sudo apt-get install -y \
  mmdebstrap debootstrap qemu-user-static binfmt-support \
  btrfs-progs util-linux tar zstd openssl \
  android-sdk-libsparse-utils fastboot
```

**`【宿主机 - Fedora】`**（通过容器运行 `mmdebstrap`，宿主机负责 Btrfs 打包与 Fastboot）：

```sh
sudo dnf install -y \
  podman qemu-user-static-aarch64 btrfs-progs util-linux tar zstd openssl \
  android-tools
```

#### 1.2 设备存储与分区前提

- 本方案为**单 Linux 系统**，将手机 `userdata` 分区格式化为 Btrfs（默认子卷 `@root`，独立 `/home` 子卷 `@home`），首次启动自动扩容至约 462 GiB。
- **保留分区**：不修改 GPT 分区表，完整保留 A/B 启动链、恢复分区、`super`、`persist` 与各类硬件固件分区（`modem_*`、`bluetooth_*`、`dsp_*`、`dtbo_*` 等）。
- **刷写前必做**：备份当前 `boot_b`、`dtbo_b`、`vendor_boot_b`、`persist` 及 UFS 六个 LUN 的 GPT；刷写 `userdata` 会清除原 Android 用户数据。

---

### 2. 操作步骤

1. **检查 ARM64 `binfmt_misc` 支持**：确认 x86_64 宿主机能够通过 `qemu-aarch64-static` 透明运行 ARM64 二进制（ARM64 宿主机可跳过）。
2. **引导基础 Debian 13 ARM64 rootfs**：使用 `mmdebstrap`（推荐，单步完成）或 `debootstrap`（两阶段）在 `$ROOTFS_DIR` 创建最小系统。
3. **在 chroot 中完成桌面与系统配置**：安装 `task-gnome-desktop`、`openssh-server`、`network-manager`、`btrfs-progs`、`sudo` 等软件包；移除 Debian 通用内核包（内核由独立 `boot` 镜像提供）；配置本地化、账户与 SSH 主机密钥自生成、USB 调试网络、默认 `graphical.target` 与清理 `machine-id`。
4. **归档根文件系统**：保留 `--numeric-owner --acls --xattrs` 打包为 `$ROOTFS_TAR`，便于重复生成镜像。
5. **制作 Btrfs 镜像并转换 Android sparse 格式**：
   - 创建 `$IMG_SIZE` 原始镜像并格式化为 Btrfs（卷标 `K60ROOT`）。
   - 创建 `@root` 与 `@home` 子卷，解包 rootfs 到 `@root` 并将 `/home` 内容移至 `@home`。
   - 读取 `$ROOTFS_UUID`，写入 `/etc/fstab` 与首启自动扩容服务 `k60-btrfs-grow.service`，并将 `@root` 设为默认子卷。
   - 用 `img2simg` 转为 4096 字节块对齐的 Android sparse 镜像 `$SPARSE_IMG`。
6. **配合内核、initramfs 与本地固件刷写启动**：
   - 将本步骤得到的 `$ROOTFS_UUID` 写入 initramfs `/etc/k60-root.uuid` 并重新打包 `$BOOT_IMG`（详见 [编译与部署内核](#构建-initramfs) 与 [将 Debian 用户空间内置到 Debian 系统/镜像中](#将-debian-用户空间内置到-debian-系统镜像中)）。
   - 通过 `fastboot flash userdata "$SPARSE_IMG"` 与 `fastboot flash "boot_${BOOT_SLOT}" "$BOOT_IMG"` 写入设备。
7. **首次冷启动与验证**：确认 GDM 登录界面、Btrfs `@root`/`@home` 挂载、容量扩容及 SSH 登录正常。

---

### 3. 命令示例

#### 3.1 初始化目录与检查 QEMU ARM64 `binfmt_misc`

**`【宿主机】`**

```sh
export WORKSPACE="${WORKSPACE:-$HOME/k60-port}"
export ROOTFS_DIR="$WORKSPACE/out/debian-trixie-arm64/rootfs"
export ROOTFS_TAR="$WORKSPACE/out/debian-trixie-arm64/rootfs.tar.zst"
export RAW_IMG="$WORKSPACE/out/debian-trixie-arm64/mondrian-btrfs.raw.img"
export SPARSE_IMG="$WORKSPACE/out/debian-trixie-arm64/mondrian-debian-gnome-btrfs.img"
export IMG_SIZE="16G"
export DEBIAN_SUITE="trixie"
export DEBIAN_MIRROR="https://mirrors.bfsu.edu.cn/debian"
export DEBIAN_SECURITY_MIRROR="https://mirrors.bfsu.edu.cn/debian-security"
export TARGET_USER="debian"

mkdir -p "$(dirname "$ROOTFS_DIR")"

# 检查 qemu-aarch64 已注册（若在 x86_64 宿主机运行）
ls -l /proc/sys/fs/binfmt_misc/qemu-aarch64*
```

#### 3.2 引导最小根文件系统（方式 A：`mmdebstrap` 推荐 / 方式 B：`debootstrap`）

**方式 A：`mmdebstrap`（单步完成，项目默认方案）** **`【宿主机】`**

```sh
sudo mmdebstrap \
  --mode=root \
  --architectures=arm64 \
  --variant=minbase \
  --components=main,contrib,non-free-firmware \
  --include=systemd-sysv,locales,ca-certificates,debian-archive-keyring \
  --aptopt='APT::Install-Recommends "true";' \
  --aptopt='APT::Install-Suggests "false";' \
  "$DEBIAN_SUITE" "$ROOTFS_DIR" "$DEBIAN_MIRROR"
```

> 若宿主机为 Fedora 等非 Debian 发行版，可先启动 `docker.io/library/debian:trixie-slim` 特权容器并在容器内安装 `mmdebstrap`、`qemu-user-static`、`zstd` 后执行上述命令。

**方式 B：`debootstrap`（两阶段通用方案）** **`【宿主机】`**

```sh
sudo debootstrap \
  --arch=arm64 \
  --foreign \
  --variant=minbase \
  --components=main,contrib,non-free-firmware \
  --include=systemd-sysv,locales,ca-certificates,debian-archive-keyring \
  "$DEBIAN_SUITE" "$ROOTFS_DIR" "$DEBIAN_MIRROR"

sudo cp "$(command -v qemu-aarch64-static)" "$ROOTFS_DIR/usr/bin/"
sudo chroot "$ROOTFS_DIR" /debootstrap/debootstrap --second-stage
```

#### 3.3 挂载虚拟文件系统并在 chroot 中安装桌面与基础服务

**`【宿主机】`**

```sh
sudo mount -t proc proc "$ROOTFS_DIR/proc"
sudo mount --rbind /sys "$ROOTFS_DIR/sys"
sudo mount --make-rslave "$ROOTFS_DIR/sys"
sudo mount --rbind /dev "$ROOTFS_DIR/dev"
sudo mount --make-rslave "$ROOTFS_DIR/dev"
sudo mount --bind /run "$ROOTFS_DIR/run"
```

**`【宿主机 → chroot】`**

```sh
# 1. 写入 deb822 软件源配置
sudo tee "$ROOTFS_DIR/etc/apt/sources.list.d/debian.sources" >/dev/null <<EOF
Types: deb
URIs: ${DEBIAN_MIRROR}/
Suites: ${DEBIAN_SUITE} ${DEBIAN_SUITE}-updates ${DEBIAN_SUITE}-backports
Components: main contrib non-free non-free-firmware
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg

Types: deb
URIs: ${DEBIAN_SECURITY_MIRROR}/
Suites: ${DEBIAN_SUITE}-security
Components: main contrib non-free non-free-firmware
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg
EOF
sudo rm -f "$ROOTFS_DIR/etc/apt/sources.list"

# 2. 安装 GNOME 桌面与核心系统软件
sudo chroot "$ROOTFS_DIR" apt-get update
sudo DEBIAN_FRONTEND=noninteractive chroot "$ROOTFS_DIR" apt-get install -y \
  task-gnome-desktop gnome-initial-setup openssh-server network-manager \
  sudo btrfs-progs locales usbutils iproute2 less vim-tiny

# 3. 卸载 Debian 通用内核包（避免与自编主线内核冲突）
sudo chroot "$ROOTFS_DIR" sh -c \
  'pkgs=$(dpkg-query -W -f="${binary:Package}\n" | grep -E "^linux-image-(arm64|[0-9])" || true); [ -n "$pkgs" ] && apt-get purge -y $pkgs || true'

# 4. 创建普通管理员账户并设置加密密码（交互输入，避免明文留在历史中）
printf '输入目标系统 %s / root 密码: ' "$TARGET_USER" >&2
IFS= read -r -s K60_PW; printf '\n' >&2
PW_HASH=$(printf '%s\n' "$K60_PW" | openssl passwd -6 -stdin)
unset K60_PW

sudo chroot "$ROOTFS_DIR" useradd --create-home --shell /bin/bash --groups sudo,video "$TARGET_USER"
printf 'root:%s\n%s:%s\n' "$PW_HASH" "$TARGET_USER" "$PW_HASH" \
  | sudo chroot "$ROOTFS_DIR" chpasswd --encrypted
unset PW_HASH

# 5. 主机名、区域设置与 SSH（关闭 root 直登、首次启动自动生成主机密钥）
echo "redmi-k60" | sudo tee "$ROOTFS_DIR/etc/hostname" >/dev/null
printf 'en_US.UTF-8 UTF-8\nzh_CN.UTF-8 UTF-8\n' | sudo tee "$ROOTFS_DIR/etc/locale.gen" >/dev/null
sudo chroot "$ROOTFS_DIR" locale-gen
echo 'LANG=zh_CN.UTF-8' | sudo tee "$ROOTFS_DIR/etc/default/locale" >/dev/null

sudo mkdir -p "$ROOTFS_DIR/etc/ssh/sshd_config.d" "$ROOTFS_DIR/etc/systemd/system/ssh.service.d"
sudo tee "$ROOTFS_DIR/etc/ssh/sshd_config.d/10-k60.conf" >/dev/null <<'EOF'
PermitRootLogin no
PasswordAuthentication yes
PubkeyAuthentication yes
EOF
sudo tee "$ROOTFS_DIR/etc/systemd/system/ssh.service.d/10-host-keys.conf" >/dev/null <<'EOF'
[Service]
ExecStartPre=
ExecStartPre=/usr/bin/ssh-keygen -A
ExecStartPre=/usr/sbin/sshd -t
EOF
sudo rm -f "$ROOTFS_DIR"/etc/ssh/ssh_host_*

# 6. 预置 USB NCM 网络连接（与 usb-network/10-mondrian-usb-no-gateway.conf 配合使用）与启用服务
sudo mkdir -p "$ROOTFS_DIR/etc/NetworkManager/system-connections"
sudo tee "$ROOTFS_DIR/etc/NetworkManager/system-connections/k60-usb.nmconnection" >/dev/null <<'EOF'
[connection]
id=k60-usb
type=ethernet
interface-name=usb0
autoconnect=true

[ethernet]

[ipv4]
method=shared
address1=192.168.42.2/24
never-default=true

[ipv6]
method=disabled
EOF
sudo chmod 0600 "$ROOTFS_DIR/etc/NetworkManager/system-connections/k60-usb.nmconnection"

sudo ln -sfn /lib/systemd/system/graphical.target "$ROOTFS_DIR/etc/systemd/system/default.target"
sudo chroot "$ROOTFS_DIR" systemctl enable \
  gdm3.service NetworkManager.service ssh.service serial-getty@ttyGS0.service

# 7. 清理临时文件与 machine-id（首启由 systemd 生成唯一 ID）
sudo truncate -s 0 "$ROOTFS_DIR/etc/machine-id"
sudo rm -f "$ROOTFS_DIR/var/lib/dbus/machine-id" "$ROOTFS_DIR/var/lib/systemd/random-seed"
sudo ln -s /etc/machine-id "$ROOTFS_DIR/var/lib/dbus/machine-id"
sudo rm -rf "$ROOTFS_DIR/var/cache/apt/archives"/*.deb "$ROOTFS_DIR/tmp"/* "$ROOTFS_DIR/var/tmp"/*
```

> 如需在打包镜像前把内核模块、`linux-mondrian-debian` 服务和本机固件一并内置到 `$ROOTFS_DIR`，请此时转至 [将 Debian 用户空间内置到 Debian 系统/镜像中](#将-debian-用户空间内置到-debian-系统镜像中)，完成后再继续 3.4 节归档与打包。

#### 3.4 卸载虚拟文件系统并归档 rootfs

**`【宿主机】`**

```sh
sudo umount "$ROOTFS_DIR/run"
sudo umount -R "$ROOTFS_DIR/dev"
sudo umount -R "$ROOTFS_DIR/sys"
sudo umount "$ROOTFS_DIR/proc"

sudo tar --numeric-owner --acls --xattrs --xattrs-include='*' --sparse \
  --sort=name -cf - -C "$ROOTFS_DIR" . \
  | zstd -T0 -15 -o "$ROOTFS_TAR"
```

#### 3.5 制作 Btrfs `@root`/`@home` 镜像并转换为 Android sparse 格式

**`【宿主机】`**

```sh
export BTRFS_MNT="$(mktemp -d /tmp/k60-btrfs-mnt.XXXXXX)"

truncate -s "$IMG_SIZE" "$RAW_IMG"
mkfs.btrfs --force --label K60ROOT "$RAW_IMG"
sudo mount -o loop,noatime "$RAW_IMG" "$BTRFS_MNT"

# 1. 创建 @root 和 @home 子卷并解包 rootfs
sudo btrfs subvolume create "$BTRFS_MNT/@root"
sudo btrfs subvolume create "$BTRFS_MNT/@home"

sudo tar --extract --file="$ROOTFS_TAR" --use-compress-program=zstd \
  --directory="$BTRFS_MNT/@root" \
  --numeric-owner --same-owner --same-permissions --acls --xattrs --xattrs-include='*'

# 2. 将 /home 迁移至独立 @home 子卷
sudo cp -a --reflink=auto "$BTRFS_MNT/@root/home/." "$BTRFS_MNT/@home/"
sudo find "$BTRFS_MNT/@root/home" -mindepth 1 -maxdepth 1 -exec rm -rf -- {} +
sudo chmod 0755 "$BTRFS_MNT/@root/home"

# 3. 写入 /etc/fstab 与首启自动扩容服务 k60-btrfs-grow.service
export ROOTFS_UUID="$(blkid -p -s UUID -o value "$RAW_IMG")"
echo "ROOTFS_UUID=$ROOTFS_UUID"

sudo tee "$BTRFS_MNT/@root/etc/fstab" >/dev/null <<EOF
UUID=${ROOTFS_UUID} /home btrfs noatime,compress=zstd:3,subvol=@home 0 2
EOF

sudo tee "$BTRFS_MNT/@root/etc/systemd/system/k60-btrfs-grow.service" >/dev/null <<'EOF'
[Unit]
Description=Expand K60 Btrfs userdata filesystem
After=local-fs.target
ConditionPathIsMountPoint=/

[Service]
Type=oneshot
ExecStart=/usr/bin/btrfs filesystem resize max /

[Install]
WantedBy=multi-user.target
EOF

sudo mkdir -p "$BTRFS_MNT/@root/etc/systemd/system/multi-user.target.wants"
sudo ln -sfn /etc/systemd/system/k60-btrfs-grow.service \
  "$BTRFS_MNT/@root/etc/systemd/system/multi-user.target.wants/k60-btrfs-grow.service"

# 4. 将 @root 设为 Btrfs 默认子卷
ROOT_SUBVOL_ID=$(sudo btrfs subvolume show "$BTRFS_MNT/@root" \
  | awk -F: '/Subvolume ID/ { gsub(/^[[:space:]]+/, "", $2); print $2; exit }')
sudo btrfs subvolume set-default "$ROOT_SUBVOL_ID" "$BTRFS_MNT"

sync
sudo umount "$BTRFS_MNT"
rmdir "$BTRFS_MNT"

# 5. 转换为 4096 字节块对齐的 Android sparse 镜像
img2simg "$RAW_IMG" "$SPARSE_IMG" 4096
rm -f "$RAW_IMG"
```

#### 3.6 引导加载程序、内核/initramfs 关联与写入手机

Redmi K60 使用高通 ABL（Android Bootloader）作为引导加载程序，不替换 bootloader，而是直接通过标准 Android boot image v2 启动主线 Linux：

1. 将 3.5 节打印的 `$ROOTFS_UUID` 写入 initramfs 的 `/etc/k60-root.uuid`，按 [编译与部署内核](#构建-initramfs) 重新生成 `$INITRAMFS_IMG` 与 `$BOOT_IMG`。
2. 手机进入 Fastboot 后刷写 `userdata` 与活动槽位 `boot`：

> 警告：`fastboot flash userdata` 会覆盖 `userdata` 分区全部原数据，请确认已做好备份。

**`【宿主机】`**

```sh
export BOOT_SLOT="b"

fastboot getvar unlocked
fastboot getvar current-slot
fastboot flash userdata "$SPARSE_IMG"
fastboot flash "boot_${BOOT_SLOT}" "$BOOT_IMG"
fastboot reboot
```

---

### 4. 产物说明

构建完成后典型目录结构如下：

```text
$WORKSPACE/out/debian-trixie-arm64/
├── rootfs/                                 # 解包态 Debian 13 ARM64 根文件系统
│   ├── etc/
│   │   ├── apt/sources.list.d/debian.sources
│   │   ├── fstab                           # 打包镜像时写入 @home UUID 挂载项
│   │   ├── hostname                        # redmi-k60
│   │   ├── ssh/sshd_config.d/10-k60.conf
│   │   └── systemd/system/k60-btrfs-grow.service
│   ├── lib/modules/<KERNELRELEASE>/        # 内置或部署后的主线内核模块
│   └── lib/firmware/qcom/mondrian/         # 本机原厂固件（仅本地放置，不入仓库）
├── rootfs.tar.zst                          # 保留 ACL/xattr 的根文件系统压缩归档
└── mondrian-debian-gnome-btrfs.img         # Fastboot 可刷写 Android sparse Btrfs 镜像
```

---

### 5. 验证方法

#### 5.1 刷写前宿主机检查

**`【宿主机】`**

```sh
# 确认镜像格式为 Android sparse image
file "$SPARSE_IMG"
ls -lh "$SPARSE_IMG" "$ROOTFS_TAR"

# 确认 initramfs 中的 UUID 与镜像一致
zcat "$INITRAMFS_IMG" | cpio -i --to-stdout etc/k60-root.uuid 2>/dev/null
echo "Expected: $ROOTFS_UUID"
```

#### 5.2 首次冷启动后目标机验证

通过 USB 串口（`ttyGS0`）或 SSH 登录目标机：

**`【目标机】`**

```sh
# 1. 验证 Btrfs 挂载与子卷结构
findmnt -t btrfs -o TARGET,SOURCE,FSTYPE,OPTIONS
sudo btrfs subvolume list /

# 2. 验证首启扩容服务已成功将容量扩展至 userdata 实际大小（约 462 GiB）
systemctl status k60-btrfs-grow.service --no-pager
df -h / /home

# 3. 验证核心服务（GDM、网络、SSH）与系统版本
cat /etc/debian_version
uname -a
systemctl is-active gdm3 NetworkManager ssh
```

---

### 6. 故障排查

| 现象 | 常见原因 | 处理方法 |
| --- | --- | --- |
| `mmdebstrap` 或 `chroot` 报 `Exec format error` | x86_64 宿主机未注册 `qemu-aarch64` `binfmt_misc` | 安装 `qemu-user-static` 与 `binfmt-support`，执行 `sudo systemctl restart systemd-binfmt` 后确认 `/proc/sys/fs/binfmt_misc/qemu-aarch64*` 存在 |
| 刷机后卡在 initramfs 救援 shell 报 UUID 不匹配 | 重建了 Btrfs 镜像（生成了新 UUID）但未同步更新 initramfs `/etc/k60-root.uuid` | 在救援 shell 执行 `blkid` 查看实际 UUID，或重新打包带最新 `$ROOTFS_UUID` 的 `$INITRAMFS_IMG` 与 `$BOOT_IMG` |
| 启动后根目录容量仍只有 16 GiB | `k60-btrfs-grow.service` 未启用或执行失败 | 查看 `journalctl -u k60-btrfs-grow.service`，手动执行 `sudo btrfs filesystem resize max /` |
| 首次启动 SSH 连接被拒绝 | `/etc/ssh/ssh_host_*` 已清空但缺少 `10-host-keys.conf` 自动生成脚本 | 通过串口登录后执行 `sudo ssh-keygen -A && sudo systemctl restart ssh` |
| `fastboot flash userdata` 报镜像过大或格式无效 | 直接刷写了 raw 镜像而非 sparse 镜像 | 确认使用 `img2simg "$RAW_IMG" "$SPARSE_IMG" 4096` 转换后再刷写 |
| 进入 GDM 后无法登录或黑屏 | 未内置本机 GPU 固件或 `default.target` 未指向 `graphical.target` | 检查 `/lib/firmware/qcom/a730_sqe.fw`、`/lib/firmware/qcom/gmu_gen70000.bin` 与 `journalctl -u gdm3 -b` |

---

## 将 Debian 用户空间内置到 Debian 系统镜像中

### 编译内核与集成用户空间的先后关系与产物对应

在一次性构建可开箱启动的整机镜像时，**内核编译、rootfs 集成、Btrfs 打包、initramfs 与 `boot.img` 打包之间存在严格的依赖顺序**：

```text
[1. 编译内核与模块] ──► Image, $FINAL_DTB, $KERNELRELEASE 模块树
         │
         ▼（modules_install 写入 $ROOTFS_DIR/lib/modules/$KERNELRELEASE）
[2. 基础 Debian rootfs] ──► [3. chroot 离线集成用户空间、服务、配置、本地 .deb 与固件]
                                     │
                                     ▼（tar.zst 归档并解包到 Btrfs @root/@home）
                            [4. 生成 Btrfs 镜像与 /etc/fstab] ──► 确定唯一 $ROOTFS_UUID
                                     │                              └─► $SPARSE_IMG (userdata)
                                     ▼（将 $ROOTFS_UUID 写入 /etc/k60-root.uuid）
                            [5. 打包 initramfs + mkbootimg] ──► $BOOT_IMG (boot_${BOOT_SLOT})
```

#### 核心产物强耦合关系表

| 上游产物 | 依赖它的下游对象 | 必须严格一致的字段 |
| --- | --- | --- |
| 内核 `Image` | `$ROOTFS_DIR/lib/modules/$KERNELRELEASE/` | `KERNELRELEASE` 版本串（含 `-dirty` 后缀） |
| Btrfs 镜像 `$SPARSE_IMG` | `$ROOTFS_DIR/etc/fstab` 与 `$INITRAMFS_IMG` (`/etc/k60-root.uuid`) | `blkid` 读出的 Btrfs `UUID`（`$ROOTFS_UUID`） |
| `linux-mondrian-debian` 本地 `.deb` 与配置 | `$ROOTFS_DIR` 内已装包与 `/etc/`、`/usr/local/` | ARM64 架构与 `trixie` / `trixie-backports` 依赖版本 |
| 本机提取原厂固件 | `$ROOTFS_DIR/lib/firmware/` 与 `$INITRAMFS_IMG/lib/firmware/` | 固件路径（如 `qcom/a730_sqe.fw`、`qcom/mondrian/modem.mdt`、`slpi.mdt`） |

> 关键原则：**先编内核、再向 rootfs 集成模块与用户空间、再生成 Btrfs 镜像取得 `$ROOTFS_UUID`，最后才生成带该 UUID 的 initramfs 与 `$BOOT_IMG`**。如果事后重新运行了 `mkfs.btrfs`，必须把新生成的 `$ROOTFS_UUID` 同步更新到 initramfs 并重打 `$BOOT_IMG`。

---

### 1. 前置条件

1. 已按 [编译与部署内核](#编译内核) 完成内核编译，获得 `$KERNEL_OUT/arch/arm64/boot/Image`、`$FINAL_DTB`、`$KERNELRELEASE` 与已编译的内核模块（含 `$DEBIAN_REPO/power/k60-pon-s2.ko`）。
2. 已按 [构建 Debian 系统](#构建-debian-系统) 准备好基础 ARM64 根文件系统目录 `$ROOTFS_DIR`（若从已有 `$ROOTFS_TAR` 恢复，可先解包至 `$ROOTFS_DIR`）。
3. 已克隆 `linux-mondrian-debian` 至 `$DEBIAN_REPO`；如需预置自建 `.deb` 包（`libcamera`、`vkmark`、`libgtop`）和音频拓扑（`audio/out/XIAOMI-MONDRIAN-tplg.bin`），已按 [使用 Debian 用户空间仓库](#使用-debian-用户空间仓库) 备妥并放在 `$LOCAL_DEBS_DIR`。
4. 宿主机已启用 ARM64 `qemu-aarch64` `binfmt_misc`（用于 chroot 执行 ARM64 `apt`、`depmod`、`systemctl` 等命令）。

环境变量约定（沿用前文）：

| 变量 | 说明 | 示例值 |
| --- | --- | --- |
| `$ROOTFS_DIR` | 待集成的目标 ARM64 根文件系统根目录 | `$WORKSPACE/out/debian-trixie-arm64/rootfs` |
| `$KERNEL_SRC` / `$KERNEL_OUT` | 内核源码与构建输出目录 | `$WORKSPACE/linux-mondrian` / `$WORKSPACE/out/kernel` |
| `$KERNELRELEASE` | 内核构建精确版本串 | 由 `make kernelrelease` 读取 |
| `$DEBIAN_REPO` | `linux-mondrian-debian` 仓库路径 | `$WORKSPACE/linux-mondrian-debian` |
| `$LOCAL_DEBS_DIR` | 预置自建 `+mondrian*` `.deb` 目录（可选） | `$WORKSPACE/out/mondrian-debs` |
| `$LOCAL_FW_DIR` | 本机原厂提取固件目录（不入仓库，可选） | `$WORKSPACE/device-ref/firmware` |
| `$TARGET_USER` | 目标系统普通管理员账户 | `debian` |

---

### 2. 操作步骤

1. **准备 rootfs 目录并挂载 chroot 运行环境**：挂载 `/proc`、`/sys`、`/dev`、`/run` 与 DNS 解析文件（`/etc/resolv.conf`），确保退出时能完整卸载。
2. **安装内核模块并重建模块依赖**：在宿主机执行 `INSTALL_MOD_PATH=$ROOTFS_DIR make modules_install`，安装 `k60-pon-s2.ko`，再在 chroot 内运行 `depmod -a "$KERNELRELEASE"`。
3. **集成 `linux-mondrian-debian` 用户空间组件**：
   - 安装 `system/`（`modules-load.d`、`modprobe.d`、`udev`、`wireplumber`）、`power/`（`logind`/`sleep`、短按息屏守护进程、蓝牙地址服务、早期串口切换）、`usb-network/`（CDC NCM + `WINNCM` USB SSH）、`audio/`（UCM2 与已编译拓扑）、`camera/`（调优 YAML 与编译后的 `libmondrian-snapshot-af.so` 包装器）、`sensors/`（SLPI 传感代理、闪光灯 udev 规则与 GNOME Shell 扩展）、`gps/`（QMI LOC 桥接与 GeoClue 配置）。
   - 在 chroot 内从 Debian APT 与 `$LOCAL_DEBS_DIR` 安装运行依赖（`--no-install-recommends`）及自建 `+mondrian*` `.deb` 包，并执行 `apt-mark hold`。
4. **配置用户、网络、服务与本机固件**：确认用户属于 `sudo,video` 组、配置 NetworkManager / SSH、启用系统服务并掩蔽冲突的 `iio-sensor-proxy.service`；按需拷入本机提取的原厂固件。
5. **清理并卸载 chroot，打包 Btrfs sparse 镜像**：写入 `/etc/fstab`（`@home`）与 `k60-btrfs-grow.service`，记录最新 `$ROOTFS_UUID`，转换为 `$SPARSE_IMG`。
6. **同步 `$ROOTFS_UUID` 更新 initramfs 并打包 `$BOOT_IMG`**：将 `$ROOTFS_UUID` 写入 initramfs `/etc/k60-root.uuid`，重新打包 `$INITRAMFS_IMG` 与 `$BOOT_IMG`。
7. **写入设备并冷启动验证**。

---

### 3. 命令示例

#### 3.1 挂载 rootfs 并准备 chroot 环境

**`【宿主机】`**

```sh
export WORKSPACE="${WORKSPACE:-$HOME/k60-port}"
export KERNEL_SRC="$WORKSPACE/linux-mondrian"
export KERNEL_OUT="$WORKSPACE/out/kernel"
export DEBIAN_REPO="$WORKSPACE/linux-mondrian-debian"
export ROOTFS_DIR="$WORKSPACE/out/debian-trixie-arm64/rootfs"
export LOCAL_DEBS_DIR="$WORKSPACE/out/mondrian-debs"
export LOCAL_FW_DIR="$WORKSPACE/device-ref/firmware"
export ARCH=arm64
export CROSS_COMPILE=aarch64-linux-gnu-
export TARGET_USER="debian"
export KERNELRELEASE="$(make -s -C "$KERNEL_SRC" O="$KERNEL_OUT" ARCH="$ARCH" kernelrelease)"

# 挂载虚拟文件系统
sudo mount -t proc proc "$ROOTFS_DIR/proc"
sudo mount --rbind /sys "$ROOTFS_DIR/sys"
sudo mount --make-rslave "$ROOTFS_DIR/sys"
sudo mount --rbind /dev "$ROOTFS_DIR/dev"
sudo mount --make-rslave "$ROOTFS_DIR/dev"
sudo mount --bind /run "$ROOTFS_DIR/run"

# 临时提供宿主机 DNS 解析（卸载前恢复）
sudo cp -L /etc/resolv.conf "$ROOTFS_DIR/etc/resolv.conf"
```

#### 3.2 内置主线内核模块与独立电源键模块

**`【宿主机】`**

```sh
sudo make -C "$KERNEL_SRC" O="$KERNEL_OUT" \
  ARCH="$ARCH" CROSS_COMPILE="$CROSS_COMPILE" \
  INSTALL_MOD_PATH="$ROOTFS_DIR" \
  INSTALL_MOD_STRIP=1 \
  modules_install

sudo rm -f "$ROOTFS_DIR/lib/modules/$KERNELRELEASE/build" \
           "$ROOTFS_DIR/lib/modules/$KERNELRELEASE/source"

if [ -f "$DEBIAN_REPO/power/k60-pon-s2.ko" ]; then
  sudo install -D -m 0644 "$DEBIAN_REPO/power/k60-pon-s2.ko" \
    "$ROOTFS_DIR/lib/modules/$KERNELRELEASE/extra/k60-pon-s2.ko"
fi

# 在 chroot 中生成与目标架构一致的 modules.dep
sudo chroot "$ROOTFS_DIR" depmod -a "$KERNELRELEASE"
```

#### 3.3 集成 `linux-mondrian-debian` 系统配置、服务与用户空间模块

**`【宿主机】`**（直接向 `$ROOTFS_DIR` 安装文件）

```sh
# 1. 系统模块加载顺序、udev 规则（dma_heap/手柄/IIO 传感器/PM8350B 马达）与 WirePlumber 相机命名
sudo install -D -m 0644 "$DEBIAN_REPO"/system/modules-load.d/*.conf \
  -t "$ROOTFS_DIR/etc/modules-load.d/"
sudo install -D -m 0644 "$DEBIAN_REPO/system/modprobe.d/mondrian-audio.conf" \
  "$ROOTFS_DIR/etc/modprobe.d/mondrian-audio.conf"
sudo install -D -m 0644 "$DEBIAN_REPO"/system/udev/rules.d/*.rules \
  -t "$ROOTFS_DIR/etc/udev/rules.d/"
sudo install -D -m 0644 \
  "$DEBIAN_REPO/system/wireplumber/wireplumber.conf.d/92-mondrian-camera-names.conf" \
  "$ROOTFS_DIR/etc/wireplumber/wireplumber.conf.d/92-mondrian-camera-names.conf"

# 2. 电源、休眠、短按息屏、早期串口、USB NCM 网络与蓝牙固定本地地址服务
sudo install -D -m 0644 "$DEBIAN_REPO/power/60-mondrian-power.conf" \
  "$ROOTFS_DIR/etc/systemd/logind.conf.d/60-mondrian-power.conf"
sudo install -D -m 0644 "$DEBIAN_REPO/power/60-mondrian-sleep.conf" \
  "$ROOTFS_DIR/etc/systemd/sleep.conf.d/60-mondrian-sleep.conf"
sudo install -D -m 0755 "$DEBIAN_REPO/power/mondrian-power-key.py" \
  "$ROOTFS_DIR/usr/local/libexec/mondrian-power-key.py"
sudo install -D -m 0644 "$DEBIAN_REPO/power/mondrian-power-key.service" \
  "$ROOTFS_DIR/etc/systemd/system/mondrian-power-key.service"
sudo install -D -m 0755 "$DEBIAN_REPO/power/mondrian-serial-early-only.py" \
  "$ROOTFS_DIR/usr/local/libexec/mondrian-serial-early-only.py"
sudo install -D -m 0644 "$DEBIAN_REPO/power/mondrian-serial-early-only.service" \
  "$ROOTFS_DIR/etc/systemd/system/mondrian-serial-early-only.service"
sudo install -D -m 0755 "$DEBIAN_REPO/power/mondrian-bluetooth-address.py" \
  "$ROOTFS_DIR/usr/local/libexec/mondrian-bluetooth-address.py"
sudo install -D -m 0644 "$DEBIAN_REPO/power/mondrian-bluetooth-address.service" \
  "$ROOTFS_DIR/etc/systemd/system/mondrian-bluetooth-address.service"
sudo install -D -m 0755 "$DEBIAN_REPO/usb-network/mondrian-usb-network.py" \
  "$ROOTFS_DIR/usr/local/libexec/mondrian-usb-network.py"
sudo install -D -m 0644 "$DEBIAN_REPO/usb-network/mondrian-usb-network.service" \
  "$ROOTFS_DIR/etc/systemd/system/mondrian-usb-network.service"
sudo install -D -m 0644 "$DEBIAN_REPO/usb-network/90-mondrian-usb-nm.rules" \
  "$ROOTFS_DIR/etc/udev/rules.d/90-mondrian-usb-nm.rules"
sudo install -D -m 0644 "$DEBIAN_REPO/usb-network/10-mondrian-usb.conf" \
  "$ROOTFS_DIR/etc/NetworkManager/conf.d/10-mondrian-usb.conf"
sudo install -D -m 0644 "$DEBIAN_REPO/usb-network/10-mondrian-usb-no-gateway.conf" \
  "$ROOTFS_DIR/etc/NetworkManager/dnsmasq-shared.d/10-mondrian-usb-no-gateway.conf"

# 3. 音频拓扑（需已编译）与 ALSA UCM2
if [ -f "$DEBIAN_REPO/audio/out/XIAOMI-MONDRIAN-tplg.bin" ]; then
  sudo install -D -m 0644 "$DEBIAN_REPO/audio/out/XIAOMI-MONDRIAN-tplg.bin" \
    "$ROOTFS_DIR/lib/firmware/qcom/sm8450/XIAOMI-MONDRIAN-tplg.bin"
fi
sudo install -D -m 0644 "$DEBIAN_REPO/audio/ucm2/conf.d/sm8450/XIAOMI-MONDRIAN.conf" \
  "$ROOTFS_DIR/usr/share/alsa/ucm2/conf.d/sm8450/XIAOMI-MONDRIAN.conf"
sudo install -D -m 0644 "$DEBIAN_REPO/audio/ucm2/Qualcomm/sm8450/Mondrian/XIAOMI-MONDRIAN.conf" \
  "$ROOTFS_DIR/usr/share/alsa/ucm2/Qualcomm/sm8450/Mondrian/XIAOMI-MONDRIAN.conf"
sudo install -D -m 0644 "$DEBIAN_REPO/audio/ucm2/Qualcomm/sm8450/Mondrian/HiFi.conf" \
  "$ROOTFS_DIR/usr/share/alsa/ucm2/Qualcomm/sm8450/Mondrian/HiFi.conf"

# 4. 相机调优配置与交叉编译 GNOME 相机对焦/零拷贝 GPU 旋转层
sudo install -D -m 0644 "$DEBIAN_REPO/camera/ov16a1q.yaml" \
  "$ROOTFS_DIR/usr/share/libcamera/ipa/simple/ov16a1q.yaml"
sudo install -D -m 0644 "$DEBIAN_REPO/camera/ov64b40.yaml" \
  "$ROOTFS_DIR/usr/share/libcamera/ipa/simple/ov64b40.yaml"
sudo install -D -m 0644 "$DEBIAN_REPO/camera/ov02b10.yaml" \
  "$ROOTFS_DIR/usr/share/libcamera/ipa/simple/ov02b10.yaml"

"${CROSS_COMPILE}gcc" -O2 -Wall -Wextra -shared -fPIC \
  -o "$WORKSPACE/out/libmondrian-snapshot-af.so" \
  "$DEBIAN_REPO/camera/mondrian-snapshot-af.c" -ldl -lm
sudo install -D -m 0755 "$WORKSPACE/out/libmondrian-snapshot-af.so" \
  "$ROOTFS_DIR/usr/local/lib/mondrian/libmondrian-snapshot-af.so"
sudo tee "$ROOTFS_DIR/usr/local/bin/snapshot" >/dev/null <<'EOF'
#!/bin/sh
export LD_PRELOAD=/usr/local/lib/mondrian/libmondrian-snapshot-af.so
exec /usr/bin/snapshot "$@"
EOF
sudo chmod 0755 "$ROOTFS_DIR/usr/local/bin/snapshot"

# 5. SLPI 传感器代理、IIO 桥接、60 Hz 自动亮度、PM8350C 闪光灯 udev 规则与 GNOME Shell 扩展
sudo install -D -m 0755 "$DEBIAN_REPO/sensors/mondrian-sensor-proxy.py" \
  "$ROOTFS_DIR/usr/local/bin/mondrian-sensor-proxy.py"
sudo install -D -m 0644 "$DEBIAN_REPO/sensors/mondrian-sensor-proxy.service" \
  "$ROOTFS_DIR/etc/systemd/system/mondrian-sensor-proxy.service"
sudo install -D -m 0644 "$DEBIAN_REPO/sensors/top.mondrian.AutoBrightness.conf" \
  "$ROOTFS_DIR/etc/dbus-1/system.d/top.mondrian.AutoBrightness.conf"
sudo install -D -m 0644 "$DEBIAN_REPO/sensors/90-mondrian-flash.rules" \
  "$ROOTFS_DIR/etc/udev/rules.d/90-mondrian-flash.rules"
sudo install -d \
  "$ROOTFS_DIR/usr/share/gnome-shell/extensions/mondrian-auto-brightness@ltyliu.top"
sudo install -m 0644 \
  "$DEBIAN_REPO"/sensors/gnome-extension/mondrian-auto-brightness@ltyliu.top/* \
  "$ROOTFS_DIR/usr/share/gnome-shell/extensions/mondrian-auto-brightness@ltyliu.top/"

# 6. GNSS QMI LOC 桥接与 GeoClue 配置
sudo install -D -m 0755 "$DEBIAN_REPO/gps/mondrian-gnss-daemon.py" \
  "$ROOTFS_DIR/usr/local/libexec/mondrian-gnss/mondrian-gnss-daemon.py"
sudo install -D -m 0644 "$DEBIAN_REPO/gps/mondrian-gnss.service" \
  "$ROOTFS_DIR/etc/systemd/system/mondrian-gnss.service"
sudo install -D -m 0644 "$DEBIAN_REPO/gps/50-mondrian-gnss.conf" \
  "$ROOTFS_DIR/etc/geoclue/conf.d/50-mondrian-gnss.conf"
sudo install -D -m 0644 "$DEBIAN_REPO/gps/mondrian-gps.conf" \
  "$ROOTFS_DIR/etc/modules-load.d/mondrian-gps.conf"

# 7. 浏览器硬件访问配置（Chromium / Google Chrome / Firefox ESR）
sudo install -D -m 0644 "$DEBIAN_REPO/browser/chromium-mondrian-hardware" \
  "$ROOTFS_DIR/etc/chromium.d/mondrian-hardware"
sudo install -D -m 0644 "$DEBIAN_REPO/browser/firefox-mondrian-hardware.js" \
  "$ROOTFS_DIR/etc/firefox-esr/mondrian-hardware.js"
sudo install -D -m 0755 "$DEBIAN_REPO/browser/google-chrome-stable" \
  "$ROOTFS_DIR/usr/local/bin/google-chrome-stable"
sudo ln -sf google-chrome-stable "$ROOTFS_DIR/usr/local/bin/google-chrome"
```

#### 3.4 在 chroot 中安装运行包、本地定制 `.deb` 与配置服务

**`【宿主机 → chroot】`**

```sh
# 1. 安装硬件用户空间依赖（切记 --no-install-recommends 避免拉入 droid-juicer）
sudo chroot "$ROOTFS_DIR" apt-get update
sudo DEBIAN_FRONTEND=noninteractive chroot "$ROOTFS_DIR" apt-get install -y --no-install-recommends \
  qrtr-tools rmtfs tqftpserv hexagonrpcd qbootctl \
  gpsd gpsd-clients geoclue-2.0 python3-dbus python3-gi

# 2. 从 trixie-backports 安装 PipeWire 与 libcamera 基线
sudo DEBIAN_FRONTEND=noninteractive chroot "$ROOTFS_DIR" apt-get install -y -t trixie-backports \
  pipewire pipewire-audio pipewire-pulse wireplumber \
  libspa-0.2-libcamera gstreamer1.0-libcamera libcamera-tools libcamera-v4l2

# 3. 安装预置自建 +mondrian* .deb 包（如有）并锁定版本
if [ -d "$LOCAL_DEBS_DIR" ] && ls "$LOCAL_DEBS_DIR"/*+mondrian*_arm64.deb >/dev/null 2>&1; then
  sudo mkdir -p "$ROOTFS_DIR/tmp/mondrian-debs"
  sudo cp "$LOCAL_DEBS_DIR"/*+mondrian*_arm64.deb "$ROOTFS_DIR/tmp/mondrian-debs/"
  sudo DEBIAN_FRONTEND=noninteractive chroot "$ROOTFS_DIR" sh -c \
    'apt-get install -y /tmp/mondrian-debs/*.deb'
  sudo chroot "$ROOTFS_DIR" apt-mark hold libcamera0.7 libcamera-ipa libgtop-2.0-11 vkmark 2>/dev/null || true
  sudo rm -rf "$ROOTFS_DIR/tmp/mondrian-debs"
fi

# 4. 确保普通用户拥有 video 组权限（访问 dma_heap 与 /sys/class/leds/white:flash）
sudo chroot "$ROOTFS_DIR" usermod -aG sudo,video "$TARGET_USER"

# 5. 配置 hexagonrpcd 使用本机 SLPI 目录
sudo mkdir -p "$ROOTFS_DIR/etc/systemd/system/hexagonrpcd.service.d"
sudo tee "$ROOTFS_DIR/etc/systemd/system/hexagonrpcd.service.d/10-mondrian.conf" >/dev/null <<'EOF'
[Service]
ExecStart=
ExecStart=/usr/bin/hexagonrpcd -f /dev/fastrpc-sdsp -d sdsp -s -R /var/lib/mondrian-sensors/
EOF

# 6. 掩蔽冲突的 iio-sensor-proxy 并启用 Mondrian 服务
sudo chroot "$ROOTFS_DIR" systemctl mask iio-sensor-proxy.service
sudo chroot "$ROOTFS_DIR" systemctl enable \
  mondrian-power-key.service \
  mondrian-serial-early-only.service \
  mondrian-usb-network.service \
  mondrian-bluetooth-address.service \
  mondrian-sensor-proxy.service \
  mondrian-gnss.service \
  hexagonrpcd.service
```

#### 3.5 放置本机原厂固件（仅本地，不入仓库）

如已从手机原 Android 分区提取本机固件至 `$LOCAL_FW_DIR`，可在打包前同步到 `$ROOTFS_DIR`：

**`【宿主机】`**

```sh
# GPU、Wi-Fi、蓝牙、音频、相机模式、Modem、SLPI 等本机原厂固件目录示意
# /lib/firmware/qcom/{a730_sqe.fw,gmu_gen70000.bin}
# /lib/firmware/qcom/mondrian/{a730_zap.*,adsp.*,modem.*,slpi.*,ov64b40-4624x3472.bin,ov02b10-1600x1200.bin,...}
# /lib/firmware/ath11k/WCN6855/hw2.1/{amss.bin,m3.bin,board-2.bin}
# /var/lib/mondrian-sensors/{dsp/sdsp,sensors/config,sensors/registry,socinfo}
if [ -d "$LOCAL_FW_DIR/lib/firmware" ]; then
  sudo cp -a "$LOCAL_FW_DIR/lib/firmware/." "$ROOTFS_DIR/lib/firmware/"
fi
if [ -d "$LOCAL_FW_DIR/var/lib/mondrian-sensors" ]; then
  sudo mkdir -p "$ROOTFS_DIR/var/lib/mondrian-sensors"
  sudo cp -a "$LOCAL_FW_DIR/var/lib/mondrian-sensors/." "$ROOTFS_DIR/var/lib/mondrian-sensors/"
fi
```

#### 3.6 清理 chroot、生成镜像并同步更新 initramfs / `boot.img`

**`【宿主机】`**

```sh
# 1. 清理 APT 缓存与临时文件，保持 machine-id 为空
sudo rm -rf "$ROOTFS_DIR/var/cache/apt/archives"/*.deb "$ROOTFS_DIR/tmp"/* "$ROOTFS_DIR/var/tmp"/*
sudo truncate -s 0 "$ROOTFS_DIR/etc/machine-id"

# 2. 卸载 chroot 挂载点（必须按逆序）
sudo umount "$ROOTFS_DIR/run"
sudo umount -R "$ROOTFS_DIR/dev"
sudo umount -R "$ROOTFS_DIR/sys"
sudo umount "$ROOTFS_DIR/proc"

# 3. 归档并制作 Btrfs sparse 镜像（执行后获取最终 $ROOTFS_UUID）
#    具体命令见上文「构建 Debian 系统」中“卸载虚拟文件系统并归档 rootfs”与“制作 Btrfs 镜像”两节
```

完成 Btrfs 镜像制作并取得最终 `$ROOTFS_UUID` 后，**立即同步更新 initramfs 并重打 `$BOOT_IMG`**（见 [编译与部署内核](#构建-initramfs) 与 [3.7 节](#打包-android-boot-image-v2)），最后通过 Fastboot 成对刷写：

```sh
fastboot flash userdata "$SPARSE_IMG"
fastboot flash "boot_${BOOT_SLOT}" "$BOOT_IMG"
fastboot reboot
```

---

### 4. 产物说明

| 集成产物 | 路径 | 说明 |
| --- | --- | --- |
| 集成后的完整根文件系统镜像 | `$SPARSE_IMG` | 已含主线内核模块、用户空间配置/服务、定制 `.deb` 与 `@root`/`@home` 布局 |
| 匹配的启动镜像 | `$BOOT_IMG` | 内置与 `$SPARSE_IMG` 匹配的 `$ROOTFS_UUID`、`$KERNELRELEASE` 内核及 `$FINAL_DTB` |
| 模块依赖索引 | `$ROOTFS_DIR/lib/modules/$KERNELRELEASE/modules.dep` | 由 ARM64 chroot 内 `depmod -a` 生成 |

---

### 5. 验证方法

#### 5.1 打包前宿主机静态检查

**`【宿主机】`**

```sh
# 1. 确认内核模块与依赖表存在
test -f "$ROOTFS_DIR/lib/modules/$KERNELRELEASE/modules.dep"

# 2. 确认关键服务链接与冲突服务掩蔽到位
ls -l "$ROOTFS_DIR/etc/systemd/system/iio-sensor-proxy.service"   # 应指向 /dev/null
ls -l "$ROOTFS_DIR/etc/systemd/system/graphical.target.wants/mondrian-sensor-proxy.service"
ls -l "$ROOTFS_DIR/etc/systemd/system/multi-user.target.wants/mondrian-gnss.service"

# 3. 确认没有任何残留挂载点
mount | grep "$ROOTFS_DIR" || echo "OK: no stale mounts"
```

#### 5.2 冷启动后目标机端到端验证

**`【目标机】`**

```sh
# 1. 内核、存储与扩容状态
uname -r
findmnt -t btrfs -o TARGET,SOURCE,OPTIONS
df -h / /home

# 2. 关键服务状态
systemctl is-active gdm3 NetworkManager ssh hexagonrpcd mondrian-sensor-proxy mondrian-gnss

# 3. 硬件接口抽检（远程处理器、三摄、闪光灯、IIO 传感器、线性马达、音频与双麦）
grep -H . /sys/class/remoteproc/remoteproc*/{name,state}
grep -H . /sys/bus/iio/devices/iio:device*/name
ls -l /dev/media0 /dev/iio:device* /dev/uhid /sys/class/leds/white:flash/brightness /dev/dma_heap/system
arecord -l && aplay -l
wpctl status | head -n 45

# 4. 桌面会话下启用自动亮度/手电筒快捷开关扩展
gnome-extensions enable mondrian-auto-brightness@ltyliu.top
gnome-extensions info mondrian-auto-brightness@ltyliu.top | grep -E '状态|State'
```

---

### 6. 故障排查

| 常见失败点 | 根因 | 排查与修复 |
| --- | --- | --- |
| 刷写后进不了 Debian，停在 initramfs 救援 shell | 先打包了 `$BOOT_IMG` 再重新执行了 `mkfs.btrfs`，导致 `/etc/k60-root.uuid` 与 `$SPARSE_IMG` 的 UUID 不一致 | 严格遵守“先定 Btrfs UUID，再打 initramfs 与 `$BOOT_IMG`”的顺序，用 `zcat "$INITRAMFS_IMG" \| cpio -i --to-stdout etc/k60-root.uuid` 核对 |
| 开机后 `modprobe` 找不到模块或报 `Invalid module format` | 内核源码在编译模块后又被改动并重编 `Image`，导致 `KERNELRELEASE` 或 vermagic 漂移 | 在同一份 `$KERNEL_OUT` 下同步编译 `Image` 与 `modules`，再重新 `modules_install` 与 `depmod -a` |
| 重启后加速度计失效，`mondrian-sensor-proxy` 未启动 | 1）未执行 `systemctl mask iio-sensor-proxy.service` 引发 `net.hadess.SensorProxy` BusName 抢占；2）将服务挂到 `multi-user.target` 与 `hexagonrpcd.service` 形成 systemd 启动环 | 确认 `iio-sensor-proxy.service` 已 mask，且 `mondrian-sensor-proxy.service` 使用仓库中的 `WantedBy=graphical.target` |
| 普通用户无法打开手电筒或相机报 DMA heap 权限拒绝 | 未安装 `90-mondrian-flash.rules` / `60-dma-heap.rules`，或用户未加入 `video` 组 | 检查 `id` 是否含 `video`，重新安装 udev 规则并执行 `sudo udevadm control --reload-rules && sudo udevadm trigger` |
| `tar` 归档或 `umount` 失败（`target is busy`） | chroot 中残留后台进程或 `/dev`、`/sys` 未递归卸载 | 执行 `fuser -vm "$ROOTFS_DIR"` 结束残留进程，再按 `/run` → `/dev`（`-R`）→ `/sys`（`-R`）→ `/proc` 顺序卸载 |
| 系统启动后 `/etc/resolv.conf` 失效导致无法联网解析域名 | chroot 阶段拷贝的宿主机静态 `resolv.conf` 覆盖了 NetworkManager 管理的符号链接 | 在目标机确认 `/etc/resolv.conf` 由 NetworkManager 或 `systemd-resolved` 正常接管并重启 `NetworkManager` |

---

## 源码与仓库索引

- [内核仓库 `main`](https://github.com/lty2ytl31/linux-mondrian/tree/main)
- [Debian 系统模块仓库](https://github.com/lty2ytl31/linux-mondrian-debian)
- [指纹适配记录与用户态工具](FINGERPRINT.md)
- [Mondrian 板级 DTS](https://github.com/lty2ytl31/linux-mondrian/blob/main/arch/arm64/boot/dts/qcom/sm8475-xiaomi-mondrian.dts)
- [Qualcomm DTS Makefile 注册项](https://github.com/lty2ytl31/linux-mondrian/blob/main/arch/arm64/boot/dts/qcom/Makefile)
