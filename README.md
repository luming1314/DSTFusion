# DSTFusion

**Decoupled Spatiotemporal Modeling for Infrared-Visible Video Fusion**

> **Note:** The source code for this work will be publicly released upon paper acceptance.

---

## 🔍 About This Work

We propose a decoupled spatiotemporal framework for 
Infrared-Visible Video Fusion (IVVF), addressing the mutual 
interference between spatial fusion and temporal modeling, 
cross-dataset variations, and computational efficiency.

The proposed framework consists of three key components:

- **DSFN (Decoupled Spatiotemporal Fusion Network):** 
  Separates spatial fusion from temporal modeling to reduce 
  their mutual interference, preserving spatial details 
  while improving temporal consistency.

- **ZI-SMoEA (Zero-Initialized Soft Mixture-of-Experts Adapter):** 
  Learns dataset-specific routing weights to adapt to new 
  datasets without fine-tuning the entire network.

- **MM-LUTNet (Multi-Mode Lookup Table Network):** 
  Distills the spatiotemporal fusion knowledge of DSFN 
  into learnable lookup tables and supports multiple 
  inference modes to balance fusion quality and efficiency.

Extensive experiments on VTMOT, M3SVD, and HDO demonstrate 
the advantages of our framework in spatial detail preservation, 
temporal consistency, multiple object tracking, and 
computational efficiency.

---

## ✅ Our Track Record in Open-Sourcing

We are committed to promoting reproducible research in 
multimodal image and video fusion. Our previous published 
works and their source codes are publicly available:

- **AU-Net (IEEE TIP, 2025)** – "AU-Net: Adaptive Unified Network for Joint Multi-modal Image Registration and Fusion"

  📄 [Paper](https://doi.org/10.1109/TIP.2025.3586507) | 💻 [Code](https://github.com/luming1314/AU-Net)

- **CDFM (OLEN, 2026)** – "A Training-free Co-optimized Conditional Diffusion Model for Multi-source Image Fusion"

  📄 [Paper](https://doi.org/10.1016/j.optlaseng.2026.109897) | 💻 [Code](https://github.com/luming1314/cdfm)

- **LDRepFM (IEEE TIM, 2023)** – "LDRepFM: A Real-Time End-to-End Visible and Infrared Image Fusion Model Based on Layer Decomposition and Re-Parameterization"

  📄 [Paper and Code](https://github.com/luming1314/LDRepFM)

---

## 📬 Contact

For inquiries, please contact minglu@stu.jiangnan.edu.cn 
(WeChat: luming-2077) or visit our 
[Homepage](https://luming1314.github.io/).

---
