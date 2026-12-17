# Redmi K60 ArmadaOS Freedom 适配状态（2026-12-06）

代码仓库：[linux-mondrian-armada](https://github.com/lty2ytl31/linux-mondrian-armada)。内核与 DTS：[linux-mondrian](https://github.com/lty2ytl31/linux-mondrian)。

## 已确定方案

- 当前按用户最新要求改为沿用已验证的旧 `boot` 内核，只替换 Btrfs 根文件系统：新 rootfs 使用旧 UUID 和 `@root`，直接展开已验收的 ArmadaOS 用户空间。
- 清空 `userdata`，使用宿主机生成的 32 GiB Btrfs 镜像整体重建；首启只扩展 Btrfs，不修改 GPT。
- `boot_b` 继续使用 Redmi K60 Android boot image v2，只通过逐项授权的 `fastboot` 刷写。
- 第一阶段：启动、Game Mode、KDE、显示/GPU、触摸、网络、蓝牙、音频、快充、传感器和电源键；四摄与 GNSS 放到第二阶段。
- 禁止 ArmadaOS 自动 OTA、重写 boot、切槽和分区扩容服务。

## 固定输入

- ArmadaOS Freedom：`06d4485ca6470c15eedc0becd9bb14fb3a7e7062`
- Freedom Control 子模块：`afef3e53166db9375427d27ba402ddf3151a80da`
- 上游镜像：`ghcr.io/armadaos-freedom/armadaos-freedom:testing`
  - 版本 `20261201.06d4485`
  - 清单 `sha256:0088fa37caba4b83268034bd1a57af57d3ffc29e1a24bd17558a3d3d9f541da9`
- K60 内核同步树：`out/linux-mondrian-fingerprint-sync`，本轮起始提交 `ff5b2162a51632ed3bf480595cdf4afdfa0792ab`；本次已推送 u_serial v3 两项修复与四摄方向，Gitea `main` 为 `5655859f9e810ff46ae9c356befd72319b26731f`。

## 已完成

- 克隆 ArmadaOS Freedom 和 Freedom Control 子模块。
- 安装 Podman、Buildah、Skopeo、QEMU、OSTree、Btrfs、pahole、Just 与 Android sparse 工具；ARM64 容器运行测试通过。
- 构建 `localhost/armada/edl-tools:k60`，含 `bootc`、OSTree、Btrfs 与镜像部署工具，并导入 rootful Podman。
- 备份手机私有资料到 `device-backup/k60-private.tar.gz`（87 MiB，2,145 个文件）：完整固件、SLPI 注册表、蓝牙地址、硬件服务与本地脚本。
- 编写 K60 设备配置、Game Mode 横屏配置、SM8475 CPU/GPU 性能档位、SLPI/蓝牙/快充/首启扩容服务。
- 内核配置已补齐 `ntsync`、`sched_ext`、BTF、EROFS、SquashFS-Zstd、OverlayFS、nftables、BinderFS、zram、SELinux 和压缩固件加载。
- 内核 `7.3.4-k60-armada-gff5b2162a516`、`Image`、1,680 个模块和 DTB 已编译并打包完成（39.7 MiB，含 `k60-pon-s2`、`als-bridge` 与 ABL 注入 DTB）。
- 内核配置已核对保留 Qualcomm/MSM、四摄、触摸、Wi-Fi、蓝牙、音频、SLPI IIO 与 HV-Haptics。
- 编写内核打包、派生镜像、initramfs、OSTree 离线部署、Android boot v2 打包和验证脚本。

## 2026-12-05 直接启动与第一阶段适配

- 直接启动版 `deploy/direct-v1/userdata-armada-direct.img` 已完整刷入 `userdata`：17/17 sparse 段全部成功。实际根文件系统为 `@root`，沿用 UUID `e6cdcbf4-db91-46ca-bdf7-74ec5b262de7`，已扩展至 462 GiB。
- 当前 `boot_b` 为 `deploy/waydroid-psi-v1/mondrian-armada-waydroid-psi.img`：沿用四摄版本的 initramfs、DTB、启动参数、nftables/NAT、FEX GuestOS、u_serial 释放修复和四摄方向配置，新增 `CONFIG_PSI=y` 且默认启用，供 Android `lmkd` 使用。内核发布名保持 `7.3.4-k60-full-00023-g9a9e1fdbaf71-dirty`，配套模块已安装。正常启动 init 仍负责屏蔽 USB NCM 抢占并直接启动 ArmadaOS systemd。
- ArmadaOS Freedom `20261201.06d4485` 已进入 Game Mode，Steam ARM64、Gamescope 与 XWayland 正常。修正 `device-env` 对原厂型号 `Mondrian based on Qualcomm Technologies, Inc SM8475` 的匹配后，Game Mode 使用 `right` 方向及合成旋转。
- KDE Plasma/Wayland 已实际切换到桌面并返回 Game Mode。KDE 使用 `1440×3200@120 Hz`、横屏旋转和 1.5 倍缩放；双向切换通过 `session-control` 回退完成。
- GPU 实测：Mesa `26.3.0`、FD725、OpenGL 4.6、OpenGL ES 3.2、Turnip Adreno 725、Vulkan 1.4.363，硬件加速开启。
- Wi-Fi 已自动连接并可通过 SSH 密钥登录；原生 `g_serial` 的 `ttyGS0` 登录已启用。USB NCM 当前关闭，因为旧内核的内建 `g_serial` 独占唯一 UDC；组合 gadget 实验未部署到启动路径。
- 蓝牙控制器已开启并可配对；Goodix 触摸、`pmic_pwrkey`、双扬声器、听筒与麦克风均已实测。小米 67W 原装充电器 PD/PPS 与 BQ2597x 电荷泵已实测，含断开重连；电源键短按/长按和真实 s2idle 唤醒均已通过。详细结果见后续分节。
- `armada-controller-type.service` 已修复为 active。初版旧内核未启用 tracefs、nftables 和 SquashFS-Zstd，曾屏蔽对应服务；UU 内核已恢复 nftables/NAT 与 FEX GuestOS，Steam 更新桥防护也已补齐 `nft_reject` 后恢复 active。`steamos-manager` 和 zram 保持屏蔽，桌面切换使用已验证的回退路径。
- 传感器冷启动已通过：`hexagonrpcd` 的无效 systemd 设备依赖已移除，`mondrian-slpi-restart` 每次开机在 `ExecStartPre` 重建一次 SLPI 会话，沿用旧 Debian 已验证的原始注册表映射。加速度计、环境光、陀螺仪和磁力计均自动发现，实测平放输出约 `(-0.64, +1.01, +9.39) m/s²`、`face-up`，SensorProxy 与内核 IIO 桥均上线。自动旋转已开启。
- 本地 `hexagonrpc` 包已加入 SM8475 `registry/../<name>` 写路径规范化补丁并完成 ARM64 构建，3 项上游测试通过；当前启动路径使用已验证的原始只读映射，不启用该实验性可写映射。
- 旧内核未启用的 zram 实例已屏蔽，启动等待任务已清空，`systemctl is-system-running` 为 `running`，失败服务为零。
- `build/build-direct-rootfs.py` 已加入串口登录、SSH、日志目录、账户 home 权限及旧内核兼容服务配置；`build/mondrian-normal-init` 为当前正常启动 init。构建脚本、设备配置和补丁已整理到公开仓库 `https://github.com/lty2ytl31/linux-mondrian-armada`。

## 2026-12-05 Decky UU 加速器修复

- 故障为内核网络预检失败：nftables 未启用，且插件随包模块面向 Armada 7.2.6。改为在 K60 当前源码树原生构建网络功能，不使用旧版本随包模块。
- `deploy/uu-kernel-v1/modules.tar.zst` 含 1,647 个配套树内模块，已安装并执行 `depmod`；`60-mondrian-netfilter.conf` 开机加载 NAT/NFT/cgroup 组件。`nft-reject.tar` 另行补齐防护所需的 reject IPv4/IPv6 模块。
- 插件真实规则预检结果：`xt_cgroup=True`、`xt_nat=True`；FEX 的 `/run/armada/guestos/rootfs` 已成功挂载 SquashFS-Zstd 镜像。
- UU Decky 插件 v0.4 已安装官方核心 `v14.14.4`。`uu-accelerator.service` 与 FEX 核心运行中，插件状态 `running=true`、`core_running=true`、`acceleration_status=ready`，绑定二维码可用，自启动已开启。
- 绑定后的“路由器系统网络组件初始化失败”定位为策略路由未启用。第二版内核已启用 `IP_ADVANCED_ROUTER`、`IP_MULTIPLE_TABLES` 和 `IPV6_MULTIPLE_TABLES`；冷启动后 `ip -4 rule`/`ip -6 rule` 均正常返回，Wi-Fi、GPU、传感器、FEX 与防护服务全部在线。用户已在手机 App 成功开启加速，插件状态为 `accelerating`，`tun163` 已建立，cgroup 标记、DNS DNAT 和隧道规则均已有实际报文计数。
- 同时清理了其他机型的无效模块加载项和 K60 电源键诊断项，补建 `als-bridge`；`systemd-modules-load`、FEX GuestOS、Steam 更新桥防护和 ALS 桥均为 active。

## 2026-12-05 扬声器与麦克风修复

- 故障表现为 `/proc/asound/cards` 无声卡、PipeWire 只有 Dummy Output。定位为 ADSP 的 `q6prm`、`q6prm-clocks` 和 `q6apm-lpass-dais` 未在本次启动加载，导致 LPI pinctrl、VA Macro、SoundWire 与机器驱动连续 deferred。
- 已将这三个模块加入 `usr/lib/modules-load.d/mondrian-audio.conf`。冷启动后 `XIAOMI-MONDRIAN` 声卡自动注册，ALSA `MultiMedia1 Playback` 和 `MultiMedia2 Capture` 均存在，PipeWire 恢复 `Stereo speakers` 与 `Mic` 输入。
- 覆盖 Fedora `dist-alsa.conf` 中额外加载未编译 `snd-seq` 的可选命令，`systemd-modules-load` 恢复 active，系统为 `running` 且无失败服务。录音仍待用户通过现有应用确认。
- 音量持久化实测：默认双扬声器从 100% 调至 37%，重启后 PipeWire 仍报告 37%。
- 使用 PipeWire 原生播放分别测试左声道 440 Hz、右声道 550 Hz，各 6 秒，用户确认左右扬声器正常。听筒切换后播放 660 Hz 共 12 秒，音量 60%，期间音频流为 RUNNING、单声道且未静音，顶部开关开启、底部扬声器关闭、`Top Route MUX=Earpiece`、`Top Profile Set=Receiver`，用户确认听筒正常。测试结束已切回双扬声器 37%。

## 2026-12-05 开机速度与竖屏 Logo

- 恢复原生 `armada-splash-early.service`，日志确认 `1440×3200` DRM modeset 与 SDDM 接管握手正常。`/etc/armada/splash.conf` 使用 `ARMADA_SPLASH_ROTATION=0`，Logo 按面板原生竖屏显示；Game Mode 的 `right` 横屏配置保持不变。
- `mondrian-sensor-proxy` 改为 `Type=simple` 并移除 multi-user 等待，传感器在后台完成 SSC/D-Bus 初始化，不再阻塞图形目标约 20 秒。
- UU 服务从等待 `network-online.target` 改为等待 `NetworkManager.service`，消除 Wi-Fi 联网等待对桌面关键链的影响；已同步修改插件内的 `service.py`，后续刷新单元不会恢复旧依赖。
- 最终实测：内核 3.349 秒，用户空间 9.295 秒，总计 12.644 秒；`graphical.target` 在用户空间 7.298 秒达到。相比此前 34.181 秒总耗时减少 21.537 秒。当前无失败服务或模块加载错误。

## 2026-12-05 UU 停止后的 DNS 修复与启动恢复

- 故障实测：UU 停止后，宿主机和 FEX 内的新域名 UDP DNS 均超时，而 TCP DNS 正常。真实残留为 NAT `OUTPUT` 中把非 `0x164` 标记的 UDP 53 DNAT 到 `172.19.163.1:53`、`POSTROUTING -o tun163 -j RETURN`，以及 `0x164/main`、`179`、`0x163/163` 三条策略路由。旧守护进程只结束进程，没有清理这些规则。
- `src/uu-accelerator-v0.4/supervisor.py` 已在核心启动前和核心回收后精确删除上述 UU 规则，并在现有 `core.log` 记录清理前后的 NAT、接口、策略路由和路由表；不处理其他插件的规则。更新通过 Decky 本机 ZIP 安装入口部署，保留 `homebrew/data` 内的官方核心、绑定和设置。测试工具新增 `tests/decky_install_local.py` 与 `tests/decky_backend.py`。
- 真实 `accelerating` 状态下停止核心后，清理后 NAT 中上述两条规则均为零、三条策略路由全部消失。服务完全停止后，新域名 UDP 查询正常返回 NXDOMAIN，`www.debian.org` 返回三条 A 记录，普通 HTTPS 为 200。已重新启动 UU 并恢复自启动，最终状态为 `active`、`enabled`、`ready`，HTTPS 为 200。
- Decky 热重装插件时另出现内置 Python `3.14.8` 与系统 `_random` `3.14.10` 的进程导入错误，重启后所有插件正常加载；当前更新插件后使用整机重启加载。
- 第二次重启曾直接进入 Fastboot，`current-slot=b`，`fastboot continue` 报告无法加载分区镜像。经用户逐项授权，仅使用 `fastboot flash boot_b deploy/uu-kernel-v2/mondrian-armada-uu-kernel.img` 重写现有已验证镜像并 `fastboot reboot`，未修改 `userdata`；随后正常进入相同内核，系统 `running`，Decky/UU 后端与数据保留。

## 2026-12-05 67W 快充实测

- 起始电量 18%，普通 USB 约 5.1 V / 0.4 A。接入小米 67W 原装充电器后，日志记录电量计认证与有线充电器认证成功，`pd_verified=1`、`fastchg_mode=1`、`apdo_max=67`、`power_max=67`，USB 类型进入 PD/PPS，BQ2597x 电荷泵工作。
- 采样期间电量从 18% 升至 23%。电荷泵峰值约 37.64 W，电池净输入峰值约 35.00 W；采样原始数据在 `tests/results/k60-charge-20261205.csv`。
- 拔出后状态变为 `Discharging`，USB 电压/电流归零且 `pd_verified=0`。重新插入后先进入 PD，再完成有线认证并恢复 PPS 与电荷泵；断开和重连响应均通过。

## 2026-12-05 应用、电源键与 suspend 诊断

- Armada Store 安装的 Flatseal `2.4.1` 已在 KDE/Wayland 实际启动，用户确认窗口正常可操作；Armada Emulation 安装的 ScummVM `2026.4.0` 也已实际启动，用户确认启动器正常可操作。测试后均已关闭。
- Game Mode 电源键两次短按分别记录熄屏和点亮，长按约 1 秒记录 `longpowerpress` 并打开 Steam 电源菜单，用户确认两项正常。
- KDE 稳定会话中使用 KWin `kscreen-doctor --dpms off` 熄灭后，短按电源键可正常恢复，自动息屏无需关闭。桌面切换日志另显示 Game Mode 的 `armada-powerbuttond` 在 Gamescope 退出过程中短暂存活并拒绝恢复请求；该服务在 KDE 稳定会话中已停止。
- Steam“睡眠”后屏幕可恢复，Wi-Fi、蓝牙、音频和 UU 均恢复，但内核实际未进入休眠：可冻结工作队列中的 `__dwc3_set_mode` 阻塞，`systemd-suspend.service` 以 `Device or resource busy` 失败。读取 `/proc/<kworker>/stack` 后定位到 `dwc3_gadget_exit → usb_del_gadget → gs_unbind → acm_free_instance → gserial_free_port`，即内建 `g_serial` 释放时等待用户关闭 TTY。
- 已应用上游 u_serial v3 两项补丁，移除 `close_wait` 握手，改用 TTY 端口引用计数并在释放线路时挂起旧 TTY。原始补丁保存在 `src/kernel-patches/`。修复镜像 `deploy/suspend-fix-v1/mondrian-armada-uu-kernel.img` 已获授权通过 Fastboot 写入 `boot_b`，冷启动后 `gs_install`、`gs_cleanup`、`gs_destruct_port` 符号均存在。
- 新内核插拔 USB 后不再出现 D 状态的 `__dwc3_set_mode`，UDC 恢复 `configured`，充电正常。直接执行真实系统 suspend 后，日志记录 18:45:15 进入 `s2idle`、18:49:20 正常返回，`systemd-suspend.service` 成功完成，系统恢复 `running` 且无失败服务。用户确认画面恢复；Wi-Fi 重连、蓝牙开启、UU active、音频节点正常，HTTPS 为 200。修复前的调用栈保存在 `tests/results/dwc3-stack-before-fix.txt`。

## 2026-12-05 第一阶段最终冷启动回归

- 当前修复镜像再次冷启动成功，启动耗时为内核 3.261 秒、用户空间 9.205 秒，共 12.466 秒；`graphical.target` 在用户空间 5.864 秒达到。系统 `running`，失败服务为零，D 状态任务为零。
- Game Mode/Steam/Gamescope 正常；Vulkan 识别 Turnip Adreno 725、Mesa 驱动和 API 1.4.363。Wi-Fi 自动连接且 HTTPS 为 200，蓝牙开启，双扬声器与麦克风节点在线，触摸和 `pmic_pwrkey` 均存在，传感器与充电认证服务 active。
- Freedom Control、Armada Store、Armada Emulation、Decky Clash 和 UU 五个插件全部加载。UU 为 `active + enabled`，冷启动后自动恢复 `accelerating`；Clash 保持停止。Flatseal 2.4.1 与 ScummVM 2026.4.0 均保留安装。
- 小米 67W 充电器在冷启动后重新完成认证，`pd_verified=1`、`fastchg_mode=1`、`apdo_max=67`、`power_max=67`。第一阶段清单完成，第二阶段四摄 libcamera/CDAF 与 GNSS 开始适配。

## 2026-12-05 第二阶段：四摄与 GNSS 进展

- Fedora 原生 `libcamera 0.7.2` 已识别 OV64B40 主摄、OV08D10 超广角、OV02B10 微距和 OV16A1Q 前摄。四个传感器均有实际帧输出；主摄 RAW10 约 30.08 fps，其余三路也已完成多次采集。
- 已将 Debian 0.7.1 的传感器 helper、AWB 稳定、CDAF 和区域对焦补丁移植到 Fedora 0.7.2 并原生编译。针对 0.7.2 CPU Debayer 架构变化，新增 `SwStatsCpu::processFocus()` 并接入 `DebayerCpu::process()`；主摄 1080p RGB 约 30 fps，CDAF 粗扫/细扫后 `AfState=2`。区域 `(0.30, 0.40)` 的触发序号 42 已重新扫描并锁定。定制源码在 `src/libcamera-0.7.2/`。
- 已安装 PipeWire libcamera 插件与 Plasma Camera，WirePlumber 配置 `build/overlay/etc/wireplumber/wireplumber.conf.d/92-mondrian-camera.conf` 隐藏 17 个重复 CAMSS 原始入口，只保留四个 libcamera 设备并设置中文名称。Plasma Camera 内主摄 CDAF 也已完成锁定。
- Mesa 六个定制 RPM 已恢复为 `26.3.0-1.fc44.armada`，DebayerEGL 使用 FD725 / Mesa 26.3.0，GPU 去马赛克约 4.16 ms/帧；不再保留 DNF 依赖安装引入的 Fedora Mesa 26.2.8。四摄已通过 PipeWire/Plasma Camera 出图，前摄方向 90°、后三路 270°，用户确认方向正确。
- MPSS 已进入 running，QMI LOC 注册、UTC 注入和 49/49 片 XTRA3 星历注入均成功。75 秒采样包含持续 GGA/GNS/GSA/GSV/RMC/VTG，实际 3D 定位使用 12 颗卫星，覆盖 GPS、北斗、GLONASS、Galileo、QZSS；客户端断开后接收机自动停止。具体坐标不写入项目资料。
- 已部署并启用 `rmtfs`、`tqftpserv`、`mondrian-gnss`，GeoClue 使用 `/run/mondrian-gnss/nmea.sock`；gpsd 读取 `tcp://127.0.0.1:2948`，`gpspipe` 已收到正常 NMEA，GeoClue `where-am-i` 已获得实际位置。GNSS 日志已改为只记录定位状态与误差，不逐秒记录具体坐标。

## 2026-12-06 主摄连续对焦与 ROI 修复

- 用户此前反馈主摄在 Plasma Camera 中始终模糊。已核对 OV64B40 驱动、初始化固件、曝光/增益寄存器和 DW9800V 寄存器：驱动与此前正常版本一致，开流时 `0x0100=1`，曝光和增益写入正确，VCM 初始化序列与原厂模组表一致，`0x03/0x04` 位置读回跟随 `focus_absolute`。
- 保存各镜头位置的实际 `1920×1080-XRGB8888` 帧并分区域计算梯度后，确认镜头和 VCM 正常：显示器所在区域在位置 `560` 附近的梯度为 `515.88`，而 `890` 附近只有 `73.60`。旧 IPA 的九档粗扫评分却仅在 `39.74–40.98` 间波动并错误选择 `890`。
- 定位到 `SwStatsCpu::computeFocusGrid()` 复用了常规输出统计窗口。EGL 将 `4624×3472` RAW 缩放为 `1920×1080` 时，该窗口只有 `1920×1080`，导致 AF 网格采样 RAW 左上角，中心 ROI 与实际取景区域不对应。现新增独立 `focusSize_`，对焦网格始终覆盖完整 RAW 输入；AE/AWB 统计窗口保持不变。
- 修复后同场景粗扫出现明确峰值：`470=29.82`、`560=31.01`、`660=27.35`，最终中心对焦锁定 `516`。左下角显示器区域 `(0.16,0.82)` 的扫描在 `560` 得分 `49.40`，周围位置约 `4.75–6.92`，最终抛物线插值锁定 `571`；再次中心扫描锁定 `514`。完整日志保存在 `tests/results/k60-af-fullraw-20261206.txt`。
- IPA 同时支持无对焦控件应用的连续重扫：聚焦后定期检查当前 ROI 对比度，场景清晰度显著下降并连续成立后重新粗/细扫。定焦传感器配置时清除旧 AF 状态文件，避免超广角/前摄显示主摄遗留结果。
- 已重建并安装签名 IPA 与 `libcamera.so.0.7.2`，Plasma Camera 主摄近远切换连续完成序号 0–9 的扫描和合焦，用户实测确认“对焦正常”。应用日志保存在 `tests/results/k60-plasma-camera-af-20261206.txt`。
- 当前完整实现已重新导出到 `src/libcamera-0.7.2-patches/0004-libcamera-add-softisp-cdaf-and-tap-focus.patch`，并对修改后的源码树执行反向应用检查通过。五组 libcamera 补丁已在干净 `191e202` 树上依次应用，并与实机测试源码树逐文件比较一致；PipeWire 1.6.12 方向补丁与 Freedom hexagonrpc 补丁也已通过干净树应用检查。代码已提交到 `linux-mondrian-armada` 公开仓库。

## 2026-12-06 Game Mode 无声诊断与重启恢复

- 故障启动中声卡、双扬声器节点和功放开关均存在，但首个 PCM 会话曾停在 `RUNNING hw_ptr=0 appl_ptr=3552`。内核在声卡注册前记录 `qcom-apm ... CMD timeout for [1001021] opcode`，即 `APM_CMD_GET_SPF_STATE` 在 ADSP 音频域就绪前超时。
- 重开用户音频会话后 PCM 可以推进，但 Game Mode 与原生 `pw-play` 仍无声；输出总线录音有正常波形。ALSA 绕过 PipeWire 直放时，两种周期 `480/3840` 与 `6240/24960` 都能实际发声，两颗 AW88261 均为播放态 `04=3240`。禁用 PipeWire mmap 后 PCM 访问模式变为 `RW_INTERLEAVED`，但当时仍未恢复声音。
- 诊断过程中整机卡死，用户长按电源键强制重启。新启动仍记录一次 APM 状态查询超时，但 Game Mode 随后由用户确认声音恢复；保留用户当前音量，不再重启 ADSP 或音频服务。
- `mondrian-audio-recovery.service` 的原检查发生在 APM 超时之前，未执行恢复动作，现已从手机禁用并移除，不作为本次恢复措施。手机保留当前 WirePlumber `api.alsa.disable-mmap=true` 配置，不在可用会话中继续变更。

## 2026-12-06 Waydroid ARM64 GAPPS

- 已使用 Waydroid 1.6.3 初始化官方 `arm64_only` GAPPS 镜像：LineageOS 20 / Android 13 system `20260927`，MAINLINE vendor `20261022`。OTA 根地址固定为 `https://ota.waydro.id/system` 与 `https://ota.waydro.id/vendor`，镜像和 Android 数据只保留在手机本地。
- 原内核缺少 `CONFIG_PSI`，导致 `lmkd` 在启动完成前连续退出并终止 LXC。已启用 `CONFIG_PSI=y`、关闭 `CONFIG_PSI_DEFAULT_DISABLED`，重编内核和配套模块；用户授权后仅通过 Fastboot 刷入 `boot_b`。冷启动后 `/proc/pressure/memory` 正常，系统为 `running`，GPU、声卡、Wi-Fi 和蓝牙在线。
- `waydroid-container.service` 已设为 enabled，Android 首次启动完成，`sys.boot_completed=1`、`init.svc.lmkd=running`，容器地址为 `192.168.240.112/24`。网关、互联网与 DNS 实测通过，NAT 和转发现有规则正常计数。
- Android 渲染使用 `minigbm_gbm_mesa`、Mesa EGL 和 Freedreno Vulkan，完整界面已实际截图确认。Google Play 服务 `23.10.15`、Play 商店 `35.0.15` 和 GSF 均已安装，Play 商店已打开中文登录页面，Google 账户由用户自行登录。
- 当前在 Plasma Wayland 使用；可从应用菜单启动 Waydroid，或先执行 `waydroid session start`，再执行 `waydroid show-full-ui`。测试截图保存在 `tests/results/waydroid-gapps-first-boot.png` 与 `waydroid-play-store.png`，不提交账户或 Android 数据。

## 私有数据约束

`device-backup/`、`build/device/`、原厂固件、蓝牙地址、传感器注册表、SSH 私钥和构建产物均只保存在本机，已加入 `.gitignore`，不进入公开仓库或推送内容。
