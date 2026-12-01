# Redmi K60 屏下指纹适配记录

更新：2026-12-01

## 当前状态

用户已明确要求暂停指纹和 TEE 工作。本页保存已有结果，不表示指纹功能已经可用，也不安排后续实机调试。

当前设备为 Redmi K60（mondrian，SM8475），运行 Debian 13 ARM64 + GNOME。指纹相关测试使用 Linux `7.3.4-k60-fp-binder-00023-g9a9e1fdbaf71-dirty` 和 BinderFS 测试镜像，配套 1,640 个模块已安装。Debian `graphical.target`、GDM 和 `/lib -> usr/lib` 正常，面板补光状态为 `0`。

## 已通过的实机适配

### QTEE 与 Goodix 传感器初始化

- 使用 Qualcomm 官方 `quic-teec` 和真实进程凭据，正常加载、初始化、读取并卸载 `gfmond`。
- 传感器识别为 Goodix P4U743，分辨率 224×192；普通 00023 内核连续两轮通过，BinderFS 内核回测通过。
- 大块共享内存分配由内核 `drivers/tee/qcomtee/shm.c` 的连续页改动提供。原厂固件只从本机 `modem_b` 只读挂载点现场重组，不随仓库分发。
- `/dev/tee0` 保持 `root:root 0600`，未保留任何伪造身份或放宽凭据检查的旧实验改动。

### M11A 面板补光与触指会话

- 60 Hz 和 120 Hz 的进入、重复开启、补光中调亮度、亮度归零、熄屏和刷新率切换均通过；测试后恢复原亮度与 120 Hz，无新增 DSI 错误。
- 用户目视确认屏幕下方指纹位置出现局部光斑。
- 原厂指纹圆区在原生 1440×3200 屏幕的 `(720, 2882)`，半径 124 px。触指会话由同一进程持有 GPIO40 中断和 GPIO41 复位，按下时补光、松手关闭，取消时正常卸载并清理。
- 真实按压期间 GPIO40 没有新增边沿；触指会话尚未发起传感器采集。

内核实现位于 [M11A 面板驱动](https://git.ltyliu.top/liu/linux-mondrian/src/branch/main/drivers/gpu/drm/panel/panel-xiaomi-m11a-42-02-0a.c)，用户态 ABI 位于 [fingerprint_hbm ABI](https://git.ltyliu.top/liu/linux-mondrian/src/branch/main/Documentation/ABI/testing/sysfs-driver-panel-xiaomi-m11a-42-02-0a)。

### BinderFS

- 内核启用 `CONFIG_ANDROID_BINDER_IPC=y` 和 `CONFIG_ANDROID_BINDERFS=y`，默认设备列表为空。
- 私有 mount/IPC 命名空间内可动态创建 `binder`、`hwbinder`，两者返回协议 8。
- 两个独立进程已在测试节点完成同步往返 `42 → 43`，测试结束后卸载私有实例。
- 原厂指纹服务和 Gatekeeper 分别打开 `/dev/binder`、`/dev/hwbinder` 并取得协议版本。

## 原厂服务与 Android 15 环境

- 指纹服务为 AIDL v4 `android.hardware.biometrics.fingerprint.IFingerprint/default`，Gatekeeper 为 QTI HIDL 1.0 `android.hardware.gatekeeper@1.0::IGatekeeper/default`。
- 原厂 Bionic `linker64 --list` 已解析两个服务及实现库的 35 个共享库，以及 `servicemanager`、`hwservicemanager` 的 24 个共享库。
- 本轮从手机保留的 `super` 分区只读提取了 60 个共享库及 `init`、两个管理器、指纹/Gatekeeper HAL、VINTF 和属性配置，未改写 Android 分区。
- AIDL/HIDL 测试客户端、Bionic 启动器和 SELinux 测试 shim 均已构建为 ARM64 可执行文件。
- 原厂 `init second_stage` 已在私有 PID/mount/IPC 命名空间内实际运行：属性 sockets 创建成功，挂载命名空间初始化完成，两个管理器均由 `init` 拉起。
- `servicemanager` 完成 `BINDER_VERSION` 和 `BINDER_SET_CONTEXT_MGR_EXT`；属性服务最终返回成功响应，查询客户端已打开 `/dev/binder` 并发出事务。

用户态源码、测试接口和复现脚本位于 [linux-mondrian-debian/fingerprint](https://git.ltyliu.top/liu/linux-mondrian-debian/src/branch/main/fingerprint)。

## 暂停时的调试位置

- 自定义 AIDL 注册最新结果为 `addService failed: -129`，内置名称 `manager` 的查询曾返回 absent。两个管理器的测试服务注册与查询尚未通过。
- `hal` 注册追踪模式未执行，原厂 `IFingerprint/default` 与 `IGatekeeper/default` 注册没有开始。
- QSEECom 兼容传输、`/dev/goodix_fp`、受保护采集、录入、验证、取消及 GNOME/fprintd 接入均未开始。
- Goodix 与 Gatekeeper 的依赖均调用 `libQSEEComAPI.so`，原厂路径访问 `/dev/qseecom`；当前主线 QTEE 入口为 `/dev/tee0`。
- 旧实验的 `1060` 返回值已退役，不作为当前结果。

本轮构建与启动脚本保留 strace、namespace 输出和诊断逻辑，属于调试版本，不作为产品化部署。

## 保留文件与发布范围

- 主机测试产物：`out/mondrian-fp-lhbm/service-manager-tests/`。
- 本机提取库：`out/mondrian-fp-lhbm/stock-service-libs/`。
- Android 15 参考源码和匹配构建工具：`out/mondrian-fp-lhbm/aosp/`，可通过 Debian 仓库的 `fingerprint/prepare-service-manager-aosp.sh` 按固定提交重建。
- 手机暂存根：`/home/liu/k60-stock-service/root`，以及本轮生成的调试备份。它们未安装为系统服务，私有测试进程已清理。
- 最近的已验证回退镜像为 `out/mondrian-fp-lhbm/mondrian-debian-fp-lhbm-retry.img`；usrmerge 修复验证镜像为 `out/mondrian-fp-lhbm/mondrian-debian-recover-usrmerge.img`。

仓库不包含原厂固件、提取库、启动镜像、设备序列号、账户凭据、MAC 地址、Xiaomi 认证密钥或完整 AOSP 参考树。本轮没有刷写 `boot`、没有执行 `qbootctl`，也没有修改其他硬件适配状态。
