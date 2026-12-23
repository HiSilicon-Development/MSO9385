# MStar MSO9385（C2P / pineapple）

晨星 **MStar / MediaTek MSO9385**（芯片代号 `C2P` / `pineapple`）机顶盒芯片的开源 **64 位主线 Linux 6.18.y** 适配仓库，面向通用 Debian 13 ARM64 系统，支持免拆 U 盘一键刷机与 APT 在线升级。

- **首次完整刷机包**：[firmware Releases](https://github.com/HiSilicon-Development/firmware/releases/latest)
- **日常在线升级（APT 软件源）**：[repo](https://github.com/HiSilicon-Development/repo)（`linux-kernel-cm311-3` 及对应头文件包）
- **源码同步与编译**：[manifest](https://github.com/HiSilicon-Development/manifest) · [build](https://github.com/HiSilicon-Development/build)
- **配套硬件加速 FFmpeg**：[FFmpeg（9.1 分支）](https://github.com/HiSilicon-Development/FFmpeg/tree/9.1)

快速跳转：[原厂内核与主线适配总表](#原厂内核与主线适配总表) · [显示与 HDR 能力](#显示与-hdr-能力) · [音视频与零拷贝管线](#音视频与零拷贝管线) · [支持机型](#支持机型) · [已知硬件边界](#已知硬件边界)

---

## 芯片概览

MSO9385 是晨星面向 4K 超高清机顶盒推出的 64 位四核 Cortex-A53 芯片，内置 Mali-450 MP3 GPU、HDMI 2.0b（含独立 Video HDRIP 模块）、USB 3.0 / 2.0、FCIE5 高速 eMMC、VPU-R2 视频硬解、独立 H.264/HEVC 硬编、Audio R2 音频协处理器以及硬件加解密引擎。

原厂安卓方案运行在魔改的 Linux 4.9 内核与庞大的闭源 `utopia` / `mdrv-*` 内核模块上。本项目在保留原厂 `MBOOT` / `MPOOL` 的前提下，完全重写了主线 **Linux 6.18.y** 驱动栈，所有显示、音视频、存储、加解密与外设均通过标准 Linux DRM / V4L2 / ASoC / MMC / Crypto / NVMEM / RTC 接口工作，不依赖任何原厂闭源内核模块。

---

<a id="原厂内核与主线适配总表"></a>
## 一、原厂内核与主线 Linux 6.18.y 适配总表

### 1. 架构对比

| 对比维度 | 原厂内核（Android / Linux 4.9） | 本项目主线 Linux 6.18.y |
| --- | --- | --- |
| **内核与驱动形态** | 魔改 4.9 内核 + 闭源 `utopia` / `utpa2k` / `mdrv-*` 内核模块 | 纯开源主线 Linux 6.18.y 驱动，无闭源内核模块 |
| **用户态接口** | 私有 `MI_*` / `MApi_*` 闭源中间件 | 标准 DRM/KMS、V4L2 M2M、ALSA/ASoC、Crypto API、NVMEM、LIRC、CEC |
| **内存与 DMA 管理** | 静态 `MMAP_MI.h` 切分，驱动私自读写物理地址 | 标准设备树保留池 + 可复用 CMA + DMA-BUF 零拷贝共享 |
| **音视频工具链** | 仅绑定原厂定制播放器 | 配套开源 **FFmpeg 9.1**（`v4l2m2m` + `vf_mso9385dip` + `vf_mso9385ge`）与 **Kodi GBM** |

### 2. 全模块硬件适配总表

符号说明：`✅` 已完整适配 · `🟨` 部分支持或受芯片/授权限制 · `❌` 硬件不支持或暂未启用。

| 类别 | 硬件模块 / 功能 | 原厂内核方案 | Linux 6.18.y 主线驱动与适配现状 | 状态 |
| --- | --- | --- | --- | :---: |
| **核心与电源** | 四核 Cortex-A53 + 多核启动 | 私有 SMP + 闭源调频 | `mstar-spin-table` SMP + `mso9385-cpufreq`（ARMPLL 无毛刺 LPF 调频，按 PM eFuse AVS 分档） | ✅ |
| | 3D GPU（Mali-450 MP3） | 闭源 `mali.ko` | 主线开源 `lima` + `mso9385-gpu-pm`（G3DPLL 400 / 600 MHz `devfreq` + 温控降频） | ✅ |
| | 温控 / 测压 / 看门狗 | 私有 SAR / WDT | `mstar_mso9385_thermal`（SAR 测温 + VSense 测压）、`msc313e-wdt` 看门狗与硬件重启 | ✅ |
| | PM eFuse 校准 | 私有寄存器直读 | `mstar-mso9385-efuse` 只读 NVMEM（供 cpufreq AVS 读取，越界访问自动拒绝，不暴露 CA OTP） | ✅ |
| | 实时时钟（PM RTC0 / RTC1） | 私有 PM RTC | `rtc-msc313` 支持 MSO9385 双 RTC0 / RTC1 与闹钟中断 | ✅ |
| | 挂起深睡（PM51 STR） | 依赖 TrustZone `tz_pm51ctl` + 原厂唤醒跳板 | 主线无 TEE 环境，刻意不启用 STR 以防挂起死机 | ❌ |
| **存储与网络** | eMMC 控制器（FCIE5） | 闭源 `mstar_mci` | `mstar-fcie`：EMMC_PLL 时钟 + `skew4` 相位调校（DDR52 / 200 MHz HS200）+ 原生分散聚合 ADMA | ✅ |
| | 百兆以太网（EMAC v3） | 闭源 `mstar_emac` | `mstar_emac` + 片内 Albany EPHY，自动继承 MBoot 传入的出厂 MAC | ✅ |
| | USB 2.0 / 3.0 Host | 私有 USB 补丁 | 3 × EHCI（USB 2.0）+ 1 × xHCI（USB 3.0）主线驱动 | ✅ |
| **显示与 HDMI** | HDMI 2.0b + GOP / MVOP | `mdrv-xc` / `utopia` | `mso9385-gop` Atomic DRM/KMS：480i–4K60（含 23.976/29.97/59.94 分数刷新率）、CEC、10/12-bit 输出 | ✅ |
| | V0 硬件视频层直扫 | 私有 MVOP 直连 | 支持线性 `NV12`、瓦片 `16×32`（`NT32`）、`32×16`（`NT16`）与 10-bit EVD `P010`（`PT16`）硬件零拷贝直扫 | ✅ |
| | 硬件 HDR 与动态 TMO | `mdrv-xc` HDRIP | HDMI HDR10/HLG InfoFrame 透传、BT.2020 CSC、C2P Video HDRIP + B02 **12 点动态 TMO**、`GOP_CFD` 图形 SDR→HDR、DV 隧道 | ✅ |
| | CVBS 复合模拟输出 | `mdrv-ve` | 聚焦 HDMI 数字输出，未启用 CVBS | ❌ |
| **音频** | HDMI 音频与模拟输出 | 闭源 Audio R2 / Utopia | `mso9385-hdmi` ALSA：32–192 kHz 2–8 声道 LPCM、IEC-61937 与 HBR 768 kHz 透传 + 模拟 DAC0–3 LineOut | ✅ |
| | Audio R2 硬件音频解码 | 闭源 `audsp` | `mso9385-adec`（Compress Offload + SE-DSP Capture0）：支持 AAC / MP3 / MP2 / FLAC（AC-3/DTS 因 OTP 授权请走 IEC-61937 透传） | 🟨 |
| **视频硬解（VDEC）** | VPU-R2（HVD / EVD / MVD） | 闭源 `utopia` VDEC | `mso9385-vdec` V4L2 M2M（需 `fwVPU.bin`）：支持 **10 种编码** + 10-bit `P010`/`PT16` + 双路隔离 + **硬件 BDMA 无锁瓦片拷贝** | ✅ |
| **视频硬编（VENC）** | MFE（H.264）+ MHE（HEVC） | 闭源 `mfe` / `mhe` | `mso9385-mfe`（H.264 1080p，高速挡位时钟）与 `mso9385-mhe`（HEVC 1080p30），零固件，支持 CBR/VBR/CQ 与 DMA-BUF 零拷贝导入 | ✅ |
| **图像与后处理** | XC DIP 视频后处理 | 闭源 `dip` | `mso9385-dip` V4L2 M2M：缩放、裁剪、旋转翻转、硬件 3D MADi 去隔行、DNR、支持只读导入 `vdec_dma` 与宏块高度对齐直通编码器 | ✅ |
| | GE 2D 引擎 / NJPD / GPD | 闭源 `ge` / `njpd` / `gpd` | `mso9385-ge`（2D BitBLT/格式转换）、`mso9385-njpd`（JPEG 硬解）、`mso9385-gpd`（PNG 硬解），全部支持 `VB2_DMABUF` 零固件运行 | ✅ |
| **加解密与外设** | CRYPTO_DMA（AESDMA + Hash） | 闭源 `aesdma` | `mso9385-sha`（绑定未受 MIU 写保护的 DMA 池）：MD5 / SHA-1 / SHA-256 与 AES-128/192/256（ECB/CBC/CTR）、DES、3DES 硬件加速 | ✅ |
| | 硬件真随机数 / 红外 / GPIO | 私有驱动 | `mso9385-rng`（`/dev/hwrng`）、`mstar-ir`（硬件 NEC 解码 + `raw=1` 原始脉冲模式）、83 路 GPIO（芯片无通用 GPIO IRQ，HPD 用轮询） | ✅ |

---

<a id="显示与-hdr-能力"></a>
## 二、显示与 HDR 能力说明

`mso9385-gop` 提供标准 Atomic DRM/KMS 接口（`/dev/dri/card0`），同时覆盖普通 SDR 桌面、高规格 4K60 播放与 HDR 电视/SDR 显示器适配：

- **多层硬件合成**：1 路硬件视频层 `V0`（MVOP）+ 4 路图形 OSD 层 `GOP0..3`（支持硬件缩放）。
- **零解瓦片直扫**：`V0` 直接支持标准线性 `NV12`、MStar 8-bit 瓦片（`DRM_FORMAT_MOD_MSTAR_16X32` / `32X16`）以及 10-bit EVD 瓦片（`DRM_FORMAT_P010` + `32X16` MSB / `128×64` LSB），播放器经 DMA-BUF 送显无需 CPU 拆瓦片。
- **HDR 直通与硬件映射**：
  - **接 HDR 电视**：通过标准 DRM `HDR_OUTPUT_METADATA` 下发 HDMI HDR10 / HLG InfoFrame，支持 10/12-bit、BT.2020 色彩矩阵，图形层通过 `GOP_CFD` 完成 SDR→HDR 映射避免字幕和界面过曝。
  - **接 SDR 显示器**：通过 C2P Video HDRIP 硬件块与 B02 **12 点动态 TMO**（DRM 属性 `TMO_SOURCE_NITS` / `TMO_TARGET_NITS`，经 AutoDownload subclient 7 下发 512×15b LUT）实时完成 HDR→SDR 色调映射。
- **精确帧率与热插拔**：支持 480i 到 4K60 输出，包含 23.976 / 29.97 / 59.94 Hz 等 1000/1001 分数刷新率与 HDMI HPD / SCDC / CEC。

---

<a id="音视频与零拷贝管线"></a>
## 三、音视频编解码与零拷贝硬件管线

### 1. 视频硬解支持格式（`mso9385-vdec`）

需配合原厂固件 `/usr/lib/firmware/mstar/fwVPU.bin`，单个驱动完整支持 10 种常见视频编码：

| 解码内核 | 支持格式 | 输出像素格式 |
| --- | --- | --- |
| **EVD** | HEVC / H.265（8-bit / 10-bit 4K）、VP9（8-bit / 10-bit）、AVS2（8-bit / 10-bit） | 线性 `NV12` / `P010`（兼容通用播放器）；零拷贝瓦片 `NT16`（`NV12_32L16`）/ `PT16`（`P010_32L16`） |
| **HVD** | H.264 / AVC、AVS / AVS+、VP8、VC-1 | 线性 `NV12`；零拷贝瓦片 `NT32`（`NV12_16L32`） |
| **MVD** | MPEG-1、MPEG-2、MPEG-4 Part 2、H.263 | 线性 `NV12`；零拷贝瓦片 `NT32`（`NV12_16L32`） |

### 2. 零 CPU 像素搬运的转码与处理链路

MSO9385 驱动与配套 [FFmpeg 9.1](https://github.com/HiSilicon-Development/FFmpeg/tree/9.1) 打通了全硬件 DMA-BUF 零拷贝链路，全程不经过 CPU 解瓦片或 `swscale` 软件转换：

```text
VDEC（硬件 BDMA 瓦片拷贝，输出 NT32 / NT16 / PT16 DRM_PRIME）
  ├─> 直接送显 GOP V0（零解瓦片直出 4K 10-bit）
  └─> XC_DIP（vf_mso9385dip，瓦片转格式 / 缩放 / 硬件 3D MADi 去隔行）
        └─> MFE / MHE（h264_v4l2m2m / hevc_v4l2m2m 硬件编码）
```

配套 FFmpeg 9.1 专用滤镜与编解码器：
- **滤镜**：`vf_mso9385dip`（缩放、裁剪、翻转旋转、硬件 3D MADi 去隔行、DRM_PRIME 零拷贝）、`vf_mso9385ge`（GE 2D 引擎缩放/裁剪/旋转/像素格式转换）。
- **编解码器**：标准 V4L2 M2M 解码器（自动在 `drm_prime` 模式下协商 MStar 瓦片格式）、`h264_v4l2m2m`（MFE）、`hevc_v4l2m2m`（MHE）、`mjpeg_v4l2m2m`（NJPD）、`png_v4l2m2m`（GPD）。

---

<a id="支持机型"></a>
## 四、已适配机型

| 机型 | 代工版本与配置 | 刷机与升级方式 | 机型文档 |
| --- | --- | --- | --- |
| **中国移动 CM311-3** | YST 代工（2 GB + 8 GB eMMC + RTL8761BTV 蓝牙） | 免拆 U 盘一键刷机（`MstarUpgrade_ANP.bin`）/ APT 升级 | **[CM311-3 机型与刷机文档](devices/CM311-3.md)** |

---

<a id="已知硬件边界"></a>
## 五、已知硬件边界

- **无独立 3D LUT 硬件块**：C2P 硅片将对应寄存器区复用于分段 OETF，无独立 3D LUT，HDR 色调映射由 B02 12 点动态 TMO 硬件承担。
- **不支持 RealVideo（RV30/RV40）与 AV1**：`fwVPU.bin` 固件不含 RealVideo 解码微码，硬件亦不支持 AV1。
- **无通用 GPIO 中断控制器**：芯片未提供通用外设 GPIO IRQ，HDMI 热插拔检测按原厂方案采用周期轮询。
- **不支持主线 PM51 深睡**：原厂深睡强依赖 TrustZone 安全服务与原厂恢复跳板，主线无 TEE 环境下不提供 STR。

---

## 相关仓库

- **内核与底层**：[linux-6.18.y](https://github.com/HiSilicon-Development/linux-6.18.y) · [FFmpeg（9.1 分支）](https://github.com/HiSilicon-Development/FFmpeg/tree/9.1)
- **构建与发布**：[manifest](https://github.com/HiSilicon-Development/manifest) · [build](https://github.com/HiSilicon-Development/build) · [firmware](https://github.com/HiSilicon-Development/firmware) · [repo](https://github.com/HiSilicon-Development/repo)
- **其他 SoC 与媒体文档**：[Hi3798CV200](https://github.com/HiSilicon-Development/Hi3798Cv200) · [Hi3798MV310](https://github.com/HiSilicon-Development/Hi3798Mv310) · [GK6323V100C](https://github.com/HiSilicon-Development/GK6323V100C) · [HiVXE 2.0](https://github.com/HiSilicon-Development/HiVXE-2.0)

---

## 免责声明

本项目仅供个人技术研究、学习与开源交流使用。刷机与底层分区操作存在变砖风险，操作前请务必备份原厂 `boot0`/`boot1`/`MBOOT`/`MPOOL`/`tvconfig` 分区；使用本项目即代表您自行承担全部操作与法律责任。
