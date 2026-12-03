# 3.5D 封装热仿真与机器学习文献

全库去重后共 118 篇，已收录 62 份 PDF。可从[封装热管理专题文献表](THERMAL-PAPERS.md)查找热预测与布局、GPU–HBM 冷却、物理验证、运行时管理和数值求解文献。下表保留首批 28 篇的检索入口。

[可加能量与变分热模型](THERMAL-PAPERS.md#可加能量与变分热模型) · [逐篇作者、来源与转载许可](SOURCES.md) · [下载完整仓库](https://github.com/www0209/3d-packaging-thermal-ml-papers/archive/refs/heads/main.zip)

## 封装热分析

| 简称 | 论文题名 | 发表记录 | 正文 |
| --- | --- | --- | --- |
| COOL | COOL: A Cooling-Aware Point Transformer Framework for Thermal Prediction in Advanced 3D/3.5D IC Packaging | [DAC 2026](https://doi.org/10.1145/3770743.3804229) | [arXiv 预印本 PDF](papers/COOL.pdf) |
| DeepOHeat | DeepOHeat: Operator Learning-based Ultra-fast Thermal Simulation in 3D-IC Design | [DAC 2023](https://alvin-zyl.github.io/deepoheat/) | [arXiv 预印本 PDF](papers/DeepOHeat.pdf) |
| DeepOHeat-v2 | DeepOHeat-v2: Self-Improving Operator Learning for Fast and Trustworthy Thermal Optimization in 3D-IC Design | [2026 预印本](https://arxiv.org/abs/2608.16080) | [arXiv 预印本 PDF](papers/DeepOHeat-v2.pdf) |
| GL-MTM | GL-MTM: A Fast Global-Local Modal Transfer-Matrix Method for Thermal Analysis of Chiplet-Based Systems | [ICCAD 2026](https://doi.org/10.1145/3831252.3833987) | [会议版 PDF](papers/GL-MTM.pdf) |

## 几何、边界与求解

| 简称 | 论文题名 | 发表记录 | 正文 |
| --- | --- | --- | --- |
| GAIA | GAIA: Geometry-Adaptive Operator Learning for Forward and Inverse Problems | [NeurIPS 2026](https://openreview.net/forum?id=pPxfTs1tZU) | [arXiv 预印本 PDF](papers/GAIA.pdf) |
| SNI | Operator Learning with Domain Decomposition for Geometry Generalization in PDE Solving | [ICLR 2026](https://proceedings.iclr.cc/paper_files/paper/2026/hash/710445227fa8c1b6a9ceada902dd4741-Abstract-Conference.html) | [ICLR 会议版 PDF](papers/SNI.pdf) |
| GeoTransolver | GeoTransolver: Learning Physics on Irregular Domains Using Multi-scale Geometry Aware Physics Attention Transformer | [NeurIPS 2026](https://openreview.net/forum?id=SDYGxHUdHE) | [arXiv 预印本 PDF](papers/GeoTransolver.pdf) |
| Transolver-3 | Transolver-3: Scaling Up Transformer Solvers to Industrial-Scale Geometries | [ICML 2026](https://proceedings.mlr.press/v306/zhou26ay.html) | [PMLR 会议版 PDF](papers/Transolver-3.pdf) |
| MSPT | MSPT: Efficient Large-Scale Physical Modeling via Parallelized Multi-Scale Attention | [CVPR 2026](https://openaccess.thecvf.com/content/CVPR2026/html/Curvo_MSPT_Efficient_Large-Scale_Physical_Modeling_via_Parallelized_Multi-Scale_Attention_CVPR_2026_paper.html) | [arXiv 版本 PDF](papers/MSPT.pdf) |
| SO3brep | SO(3)-Equivariant Learning on CAD Boundary Representations | [NeurIPS 2026](https://openreview.net/forum?id=tf8Fu4Bubx) | [arXiv 预印本 PDF](papers/SO3brep.pdf) |
| Learned Boundary Extensions | Imposing Boundary Conditions on Neural Operators via Learned Function Extensions | [ICML 2026](https://proceedings.mlr.press/v306/mousavi26a.html) | [PMLR 会议版 PDF](papers/Learned-Boundary-Extensions.pdf) |
| RAPNet | RAPNet: Accelerating Algebraic Multigrid with Learned Sparse Corrections | [ICML 2026](https://proceedings.mlr.press/v306/fink26a.html) | [PMLR 会议版 PDF](papers/RAPNet.pdf) |
| MiSe-GNN | Error-Driven Graph Augmentation for Mesh-Based PDE Surrogates | [ICML 2026](https://proceedings.mlr.press/v306/nguyen26a.html) | [PMLR 会议版 PDF](papers/MiSe-GNN.pdf) |
| DiSOL | Discrete Solution Operator Learning for Geometry-Dependent PDEs | [2026 预印本](https://arxiv.org/abs/2601.09143) | [原文 PDF](https://arxiv.org/pdf/2601.09143) |
| GPO | From Basis to Basis: Gaussian Particle Representation for Interpretable PDE Operators | [ICML 2026](https://proceedings.mlr.press/v306/li26aq.html) | [PMLR 会议版 PDF](papers/GPO.pdf) |

## 训练、生成与热反演

| 简称 | 论文题名 | 发表记录 | 正文 |
| --- | --- | --- | --- |
| Compute-optimal multi-fidelity | Compute-optimal data scaling for neural surrogates via multi-fidelity training | [NeurIPS 2026](https://openreview.net/forum?id=boIBg7GaQo) | [原文 PDF](https://arxiv.org/pdf/2610.17221) |
| OGAS | Learning Where to Simulate: Generative Active Sampling for Online PDE Surrogate Training | [NeurIPS 2026](https://openreview.net/forum?id=Ys4YrFCtvl) | [原文 PDF](https://arxiv.org/pdf/2606.09949) |
| GMP | Geometry Meets Physics: Data-Efficient Pre-Training for Unstructured Neural PDE Solvers | [NeurIPS 2026](https://openreview.net/forum?id=jidnQA2TIz) | [原文 PDF](https://arxiv.org/pdf/2610.03363) |
| Tadpole | Tadpole: Autoencoders as Foundation Models for 3D PDEs with Online Learning | [NeurIPS 2026](https://openreview.net/forum?id=sfkDy7Tri4) | [原文 PDF](https://arxiv.org/pdf/2605.15284) |
| REEF-GP | Geometry-Aware Post-Hoc Uncertainty Quantification in Operator Learning | [NeurIPS 2026](https://openreview.net/forum?id=MCqeT1uJm2) | [arXiv 预印本 PDF](papers/REEF-GP.pdf) |
| Wavelet Flow Matching | Wavelet Flow Matching for Multi-Scale Physics Emulation | [NeurIPS 2026](https://openreview.net/forum?id=fU3MXzvqwZ) | [arXiv 预印本 PDF](papers/Wavelet-Flow-Matching.pdf) |
| Diffusion Last Layer | Generative Neural Operators through Diffusion Last Layer | [ICML 2026](https://proceedings.mlr.press/v306/park26aa.html) | [PMLR 会议版 PDF](papers/Diffusion-Last-Layer.pdf) |
| NeFTY | Neural Field Thermal Tomography: A Differentiable Physics Framework for Non-Destructive Evaluation | [NeurIPS 2026](https://openreview.net/forum?id=qWyXszanTu) | [原文 PDF](https://arxiv.org/pdf/2603.11045) |

## 材料中提到的基础架构

| 简称 | 论文题名 | 发表记录 | 正文 |
| --- | --- | --- | --- |
| Transolver | Transolver: A Fast Transformer Solver for PDEs on General Geometries | [ICML 2024](https://proceedings.mlr.press/v235/wu24r.html) | [PMLR 会议版 PDF](papers/Transolver.pdf) |
| FNO | Fourier Neural Operator for Parametric Partial Differential Equations | [ICLR 2021](https://iclr.cc/virtual/2021/poster/3281) | [原文 PDF](https://arxiv.org/pdf/2010.08895) |
| 3D U-Net | 3D U-Net: Learning Dense Volumetric Segmentation from Sparse Annotation | [MICCAI 2016](https://doi.org/10.1007/978-3-319-46723-8_49) | [原文 PDF](https://arxiv.org/pdf/1606.06650) |
| Mamba | Mamba: Linear-Time Sequence Modeling with Selective State Spaces | [COLM 2024](https://openreview.net/forum?id=tEYskw1VY2) | [arXiv 预印本 PDF](papers/Mamba.pdf) |
| Transformer | Attention Is All You Need | [NIPS 2017](https://proceedings.neurips.cc/paper/2017/hash/3f5ee243547dee91fbd053c1c4a845aa-Abstract.html) | [原文 PDF](https://arxiv.org/pdf/1706.03762) |

## 数值方法资料

材料还提到了 [MOOSE 有限体积热传导文档](https://mooseframework.inl.gov/syntax/Physics/HeatConduction/FiniteVolume/index.html)。“非匹配网格的守恒界面处理”只留下了描述，缺少原链接、题名和作者，暂无法确定具体出处。
