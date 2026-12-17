# Redmi K60 Linux / ArmadaOS Freedom 交接文档

整理日期：2026-12-06。工作区：`/home/liu/git/K60`。设备为 Redmi K60（`23013RK75C`，代号 `mondrian`），Qualcomm SM8475，16 GiB RAM / 512 GB UFS，内核基于 Linux stable v7.3.4。

接手时先读 [README.md](README.md)。当前手机已从 Debian 13 + GNOME 切换到 **ArmadaOS Freedom ARM64**，使用 KDE 桌面与 Game Mode。userdata 已清空并重建为直接 Btrfs `@root`，不使用 OSTree 启动路径。完整适配记录见 [ARMADA.md](ARMADA.md)。

## 当前可用状态

- 冷启动进入系统约 12.466 秒；Game Mode、Steam、Gamescope、KDE、Adreno 725、Wi-Fi、蓝牙、音频、触摸、传感器、电源键、真实 `s2idle`、小米 67 W 快充、UU 加速器、Clash 和 Decky 均已通过第一阶段回归。
- Flatseal `2.4.1` 和 ScummVM `2026.4.0` 已安装并由用户确认可用。
- 四摄 OV64B40 / OV08D10 / OV02B10 / OV16A1Q 均可出图，方向正确；主摄 VCM、中心对焦、区域对焦及无对焦控件应用的连续重扫均已工作，用户在 Plasma Camera 中确认近远切换对焦正常。
- GNSS 已完成 MPSS、QMI LOC、UTC、49/49 片 XTRA3 星历注入、12 颗卫星 3D 定位、gpsd 转发和 GeoClue 定位。日志只记录状态和误差，不记录坐标。
- Mesa 必须保持 ArmadaOS 定制 `26.3.0-1.fc44.armada`，不要用 Fedora `26.2.8` 替换。DebayerEGL 当前使用 FD725 / Mesa 26.3.0，约 4.16 ms/帧。
- `steamos-manager`、zram 和 `armada-steam-pinyin.service` 保持屏蔽；FEX GuestOS 与 nftables 防护已恢复。
- 2026-12-06 Waydroid 1.6.3 已安装官方 ARM64-only GAPPS 镜像，Android 13、Google Play 服务、GSF 和 Play 商店均正常；完整 Android 界面、GPU 渲染、网络及 Play 商店中文登录页已实测。当前停留在 Play 商店登录页，Google 账户由用户自行登录。
- 2026-12-06 Game Mode 无声时，ALSA 直放正常而 PipeWire 无声，启动日志有 `APM_CMD_GET_SPF_STATE` 超时。整机卡死后由用户强制重启，用户已确认 Game Mode 声音恢复；当前不重启音频服务。检查过早的 `mondrian-audio-recovery.service` 已禁用并移除，保留当前 WirePlumber 禁用 mmap 配置。

## 当前启动与连接

- 当前 `boot_b` 镜像：`out/mondrian-armada/deploy/waydroid-psi-v1/mondrian-armada-waydroid-psi.img`。
- 当前内核发布名：`7.3.4-k60-full-00023-g9a9e1fdbaf71-dirty`。镜像包含四摄方向 DTB、u_serial 修复、initramfs、nftables/NAT 和 FEX GuestOS 支持，并默认启用 PSI 供 Waydroid 使用。Gitea 内核 `main` 已推送至 `5655859f9e810ff46ae9c356befd72319b26731f`，两个目标文件与实机测试工作树逐字节一致。
- USB NCM 因内建 `g_serial` 占用唯一 UDC 而屏蔽；救援和串口登录使用原生 `ttyGS0`，常规 SSH 使用 Wi-Fi。
- SSH 私钥只保存在本机，不得复制到公开仓库。公开文档不记录设备地址和账户密码。
- CAMSS 独占取流。命令行测试 `cam` 前关闭 Plasma Camera；遇到 `/dev/media0` busy 时停止 WirePlumber，测试后重新启动。桌面使用期间保持相机单实例。

## 本轮关键修复

### 1. 主摄 AF 使用完整 RAW 对焦网格

旧 `SwStatsCpu::computeFocusGrid()` 复用了输出统计窗口。EGL 将 `4624×3472` RAW 缩放为 `1920×1080` 时，AF 网格实际只覆盖 RAW 左上角，导致粗扫评分仅在 `39.74–40.98` 间波动并错误选择镜头位置 `890`。

现由独立 `focusSize_` 保存完整 RAW 尺寸，AF 网格覆盖整个传感器输入；AE/AWB 统计窗口不变。修复后中心对焦锁定 `516/514`，显示器 ROI `(0.16,0.82)` 锁定 `571`，Plasma Camera 连续完成序号 0–9 的扫描和合焦。

- 完整补丁：`out/mondrian-armada/src/libcamera-0.7.2-patches/0004-libcamera-add-softisp-cdaf-and-tap-focus.patch`
- 测试日志：`out/mondrian-armada/tests/results/k60-af-fullraw-20261206.txt`、`k60-plasma-camera-af-20261206.txt`
- 停流后的 `mondrian-af-active=0` 是正常状态，不是故障线索。

### 2. 四摄方向由 DTS 和 PipeWire 传递

- `sm8475-xiaomi-mondrian-camera.dtsi`：前摄 `rotation = <90>`，后三路 `rotation = <270>`。
- 自编译 PipeWire 1.6.12 libcamera 插件读取 `properties::Rotation`，设置 `CameraConfiguration::orientation`，由现有 SPA `VideoTransform` 元数据传给应用。
- WirePlumber 隐藏重复 CAMSS RAW 节点，只保留四个 libcamera 设备并设置中文名称。

### 3. u_serial 释放阻塞与 suspend

采用上游 Varun Singh 的 v3 两项补丁，序列化线路建立/销毁，移除 `close_wait` 握手，改用 TTY 端口引用计数，并在线路复用前挂起旧 TTY。USB 插拔后不再出现 D 状态 `__dwc3_set_mode`，真实 `s2idle` 进入和恢复正常。

原始补丁与上游链接：`out/mondrian-armada/src/kernel-patches/`。

## 接手待办

1. 冷启动后做最终四摄切换、拍照和主摄近远/ROI 连续对焦回归；保持相机单实例，并核对 Mesa 仍为 `26.3.0-1.fc44.armada`。
2. 将回归结果追加到 `out/mondrian-armada/STATUS.md`。冷启动或刷写由用户明确发起；不要自行重启手机。
3. 后续硬件按用户指令推进。蜂窝数据/通话、屏下指纹、TEE、无线充电和磁盘休眠不属于当前已完成范围；指纹与 TEE 此前已由用户要求暂停。

## 仓库与代码位置

| 内容 | 本地位置 | GitHub |
| --- | --- | --- |
| 内核与 DTS | `sources/linux-7.3.4`；推送工作树 `out/linux-mondrian-fingerprint-sync` | `https://github.com/lty2ytl31/linux-mondrian` |
| ArmadaOS Freedom K60 构建、配置和用户态补丁 | `linux-mondrian-armada`；原始构建工作区 `out/mondrian-armada` | `https://github.com/lty2ytl31/linux-mondrian-armada` |
| Debian/GNOME 用户态适配 | `linux-mondrian-debian` | `https://github.com/lty2ytl31/linux-mondrian-debian` |
| 适配文档 | `linux-mondrian-docs` | `https://github.com/lty2ytl31/linux-mondrian-docs` |

- Gitea 内核 `main` 是独立同步历史。不要直接推送本地完整 stable 分支；在同步工作树只应用目标改动。宿主机迁移残留了大量符号链接 typechange，禁止在内核工作树使用 `git add -A`。
- ArmadaOS Freedom 新仓为公开仓库。只提交自有构建代码、配置、补丁和脱敏测试记录；第三方文件保留原许可。
- 禁止入库：原厂固件、`device-backup/`、`build/device/`、蓝牙/WLAN 地址、传感器注册表、SSH 密钥和授权文件、账户密码、ADB/Fastboot 序列号、具体 GNSS 坐标，以及含 Xiaomi HMAC 密钥的 `mondrian-wired-auth.py` / `mondrian-fuel-gauge-auth.py`。

## 构建与操作限制

- 允许资料调查和主机端构建。
- 刷入 `boot_a` / `boot_b` **只能使用 Fastboot，且每次逐项授权**；禁止在运行中的 Linux 内通过 `dd` 或块设备直写 boot。
- 擦除、重分区、写分区、重启、刷写及其他对外发布按用户授权执行。
- 当前直接 Btrfs `@root` 只复用 OSTree checkout 展开用户空间，不走 OSTree/bootc 启动链路；禁止重新启用自动 OTA、切槽、boot 重写和分区扩容服务。
- 启动 Logo 使用面板原生竖屏，Game Mode 使用横屏；UU 服务只等待 NetworkManager，不依赖 USB 网络。
