# AI_RAW_NR

独立完成 AI RAW 降噪模型的研究与实现，提出 **Wide** 和 **Narrow** 两种模型配置：Wide 模型为 **1.0367 M 参数**，处理一张 **256×256 Bayer 图像约需 0.2925 G 运算**；Narrow 模型为 **773 K 参数**，约需 **0.1373 G 运算**。图像处理流程包含黑电平校正、自动白平衡、自动曝光、去马赛克和模型降噪。

Wide 模型训练权重（ONNX）：[下载 `wide_SIDD-CC_1x256x256.onnx`](models/wide_SIDD-CC_1x256x256.onnx)（4.21 MB）。该模型对应下方 SIDD-CC 结果中的 **Ours (Wide)**（50.28 dB PSNR / 0.993 SSIM）。

### SIDD-CC 评测结果

| 方法 | 训练/评测类型 | PSNR ↑ (dB) | SSIM ↑ |
|---|---|---:|---:|
| NAFNet | 有监督 | 51.63 | 0.995 |
| Ours (Wide) | 自监督 | **50.28** | **0.993** |
| YOND | 盲降噪 | 50.15 | 0.991 |
| Ours (Narrow) | 自监督 | **49.86** | **0.993** |
| B2U | 自监督 | 49.41 | 0.988 |
| BM3D | 非学习方法 | 46.99 | 0.967 |

本模型（Wide 配置）结果高于论文列出的盲降噪与自监督基线；有监督 NAFNet 分数更高，因此本结果不代表 SIDD-CC 所有方法中的最高分。公平比较以评测划分、输入处理和指标计算口径一致为前提。

数据来源：Mohammadi et al., [*Why Low-Light Cameras Go Color Blind: Removing Color Bias in Raw Denoising*](https://arxiv.org/abs/2607.11090), arXiv:2607.11090v1, Table 3(b)（SIDD-CC RAW 验证集）。Ours（Wide）结果为自监督评测。

### SIDD 评测结果

| 方法 | 设置 | PSNR ↑ (dB) | SSIM ↑ |
|---|---|---:|---:|
| Prompt-SID | raw-RGB, 2025.02 | 51.55 | 0.992 |
| **Ours (Wide)** | **U-Net, 2026.12** | **51.46** | **0.991** |
| Neighbor2Neighbor | RRGs, 2021.01 | 51.39 | 0.991 |
| Blind2Unblind | U-Net, 2022.03 | 51.36 | 0.992 |
| B2U | raw-RGB, 2025.02 | 51.36 | 0.992 |
| Baseline, N2N | U-Net, 2021.01 | 51.21 | 0.991 |
| Baseline, N2N | U-Net, 2022.03 | 51.21 | 0.991 |
| Baseline, N2C | U-Net, 2021.01 | 51.19 | 0.991 |
| Baseline, N2C | U-Net, 2022.03 | 51.19 | 0.991 |
| Baseline, N2C | raw-RGB, 2025.02 | 51.19 | 0.991 |

在 SIDD RAW-RGB 验证集上，Ours (Wide) 取得 **51.46 dB PSNR / 0.991 SSIM**，按当前榜单排序为 **第二名**：仅次于 Prompt-SID（51.55 dB），高于 Neighbor2Neighbor（51.39 dB）以及 Blind2Unblind / B2U（51.36 dB）。SIDD 与 SIDD-CC 的 ground truth 不同，两个榜单的分数不可直接横向比较。

数据来源：[SOTA2 · Image Denoising on SIDD (raw-RGB, val)](https://www.sota2.com/research/sota/image-denoising-on-sidd-raw-rgb-val)。表中 SSIM 由榜单百分比换算为小数；同名 Baseline 为榜单中的不同提交条目；Ours (Wide) 为自监督模型评测结果。榜单会持续更新，排名以链接页面当前状态为准。

> 拍摄照度约为 **1–0.1 lux**。以下均为左右对比图：左侧为处理前，右侧为模型降噪后；为便于观察细节，保留原始全分辨率。

## 效果对比

### 自动采集图像

#### cam0_still_000007_in

![cam0 still 000007：左为处理前，右为降噪后](images/cam0_still_000007_in_orig-dn.jpg)

#### IMG_0012

![IMG 0012：左为处理前，右为降噪后](images/IMG_0012_orig-dn.jpg)

#### IMG_0018

![IMG 0018：左为处理前，右为降噪后](images/IMG_0018_orig-dn.jpg)

#### IMG_0019

![IMG 0019：左为处理前，右为降噪后](images/IMG_0019_orig-dn.jpg)

### 实拍图像

#### grren55_long_f0

![grren55 long f0：左为处理前，右为降噪后](images/grren55_long_f0_orig-dn.jpg)

#### low_low_long_f0

![low low long f0：左为处理前，右为降噪后](images/low_low_long_f0_orig-dn.jpg)
