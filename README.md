# MStar MSO9385 (C2P / pineapple)

晨星 **MStar / MediaTek MSO9385**（芯片代号 `C2P` / `pineapple`）机顶盒 SoC 的 **AArch64 主线 Linux 6.18.y** 开源适配项目，与海思 HiSTB / 国科微共用统一 6.18.y 内核树，支持通用 Debian 13 ARM64 系统与免拆 U 盘一键刷机。

- **完整线刷包**：[Releases](https://github.com/HiSilicon-Development/firmware/releases/latest)
- **在线升级（APT 软件源）**：[repo](https://github.com/HiSilicon-Development/repo)（`linux-kernel-cm311-3` 与对应头文件包）
- **源码同步与编译**：[manifest](https://github.com/HiSilicon-Development/manifest) · [build](https://github.com/HiSilicon-Development/build)

---

## SoC 硬件概览

MSO9385 是晨星面向 4K 超高清智能机顶盒的 64 位 ARMv8-A SoC。本项目在不依赖原厂闭源内核模块的前提下，完成了全套主线驱动适配：

| 模块 | 硬件规格与 Linux 6.18.y 主线实现 |
| --- | --- |
| **CPU 与中断** | 四核 Arm Cortex-A53（NEON + Crypto），GICv2 + 4 × `mst-intc`，`mstar-spin-table` SMP；ARMPLL 无毛刺 LPF 调频（按 AVS 分档最高 1.2–1.5 GHz） |
| **GPU** | Arm Mali-450 MP3（3 × PP + 双 L2），主线 `lima` + G3DPLL 400 / 600 MHz `devfreq` |
| **内存与总线** | 最高 2 GiB DDR3/DDR4（CPU 起始 `0x20000000`，MIU0 DMA 偏移 `-0x20000000` + Write Pipe Flush）；16-bit 步进 RIU 总线 + XIU32 外设总线 |
| **显示与 HDMI 2.0b** | `mso9385-gop` Atomic DRM/KMS：`V0` 硬件 YUV 视频层（`SC_BK02` BT.601/709/2020 CSC）+ 4 层 `GOP0..3` OSD/缩放 + `GOP_CFD` 硬件 SDR→HDR10/HLG、480i–4K60（含 1000/1001 分数刷新率）、CEC |
| **音频** | 双 ALSA 声卡：`mso9385-hdmi`（HDMI LPCM / IEC-61937 直通 + 模拟 DAC0–3 LineOut）与 `mso9385-adec`（Audio R2 Compress Offload 硬解 + SE-DSP Capture0） |
| **多媒体 V4L2（7 节点）** | `VDEC`（VPU-R2，10 种编码 + 10-bit `P010` + 双路隔离）、`MFE`（H.264 硬编，零固件）、`MHE`（HEVC 硬编，零固件）、`NJPD`（JPEG 硬解）、`GPD`（PNG 硬解）、`XC_DIP`（缩放/裁剪/去隔行/CSC）、`GE`（2D BitBLT）；配套 FFmpeg 9.1 `vf_mso9385dip` |
| **存储、网络与外设** | FCIE5 8-bit eMMC、10/100M EMAC v3 + 片内 Albany EPHY、3 × USB 2.0 EHCI + 1 × USB 3.0 xHCI、83 路 GPIO、SAR 温控/测压、NEC 红外、PM 看门狗、硬件 SHA-256 与 HWRNG |

---

## 支持机型

| 机型 | 代工 / 版本 | 刷机方式 | 机型文档 |
| --- | --- | --- | --- |
| **中国移动 CM311-3** | YST（2 GB + 8 GB） | 免拆 U 盘自动刷机（`MstarUpgrade_ANP.bin`） | **[CM311-3 机型与刷机文档](devices/CM311-3.md)** |

---

## 相关仓库

- [linux-6.18.y](https://github.com/HiSilicon-Development/linux-6.18.y)：统一 6.18.y 主线内核源码树
- [manifest](https://github.com/HiSilicon-Development/manifest) · [build](https://github.com/HiSilicon-Development/build)：源码同步与 `./build.sh --target kernel --boards cm311-3` 内核编译脚本
- 同组织其他平台：[Hi3798Cv200](https://github.com/HiSilicon-Development/Hi3798Cv200) · [GK6323V100C](https://github.com/HiSilicon-Development/GK6323V100C) · [HiVXE-2.0](https://github.com/HiSilicon-Development/HiVXE-2.0)

---

## 免责声明

本项目仅供个人技术研究、学习与交流使用。刷机与底层存储操作存在变砖风险，操作前请务必备份原厂 `boot0`/`boot1`/`MBOOT`/`MPOOL`/`tvconfig` 分区；使用本项目即代表您自行承担全部操作与法律责任。
