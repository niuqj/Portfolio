# AI_RAW_NR

独立完成 AI RAW 降噪模型的研究与实现，提出 **Wide**、**Narrow** 和 **Mini** 三种模型配置：Wide 模型为 **1.0367 M 参数**，处理一张 **256×256 Bayer 图像约需 0.2925 G 运算**；Narrow 模型为 **773 K 参数**，约需 **0.1373 G 运算**；Mini 模型为 **47 K 参数**，处理一张 **256×256 Bayer 图像约需 0.047 G 运算**，处理一张 **3920×2160（8M）图像约需 6.5 G MACs**，W8A16 量化后平均损失约 **0.17 dB**，肉眼几乎不可见。图像处理流程包含黑电平校正、自动白平衡、自动曝光、去马赛克和模型降噪。

Wide 模型训练权重（ONNX）：[下载 `wide_SIDD-CC_1x256x256.onnx`](models/wide_SIDD-CC_1x256x256.onnx)（4.21 MB）。该模型对应下方 SIDD-CC 结果中的 **Ours (Wide)**（50.28 dB PSNR / 0.993 SSIM）。

### SIDD-CC 评测结果

| 方法 | 训练/评测类型 | PSNR ↑ (dB) | SSIM ↑ |
|---|---|---:|---:|
| NAFNet | 有监督 | 51.63 | 0.995 |
| Ours (Wide) | 自监督 | **50.28** | **0.993** |
| YOND | 盲降噪 | 50.15 | 0.991 |
| Ours (Narrow) | 自监督 | **49.86** | **0.993** |
| B2U | 自监督 | 49.41 | 0.988 |
| Ours (Mini) | 自监督 | **48.44** | **0.989** |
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

> 拍摄照度约为 **1–0.01 lux**。以下六张对比图均为 **Mini 模型** 的降噪结果；左右对比：左侧为处理前，右侧为模型降噪后；为便于观察细节，保留原始全分辨率。

## 效果对比

#### Image 1

![Image 1：左为处理前，右为降噪后](images/image1.jpg)

#### Image 2

![Image 2：左为处理前，右为降噪后](images/image2.jpg)

#### Image 3

![Image 3：左为处理前，右为降噪后](images/image3.jpg)

#### Image 4

![Image 4：左为处理前，右为降噪后](images/image4.jpg)

#### Image 5

![Image 5：左为处理前，右为降噪后](images/image5.jpg)

#### Image 6

![Image 6：左为处理前，右为降噪后](images/image6.jpg)
