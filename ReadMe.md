# Hi, I'm Yuhang Lu 👋

**AI Systems · Edge AI · Hardware–Software Co-design**

I'm an undergraduate in Electronic Science and Technology at Beijing University of Posts and Telecommunications (BUPT), Class of 2029.

I'm interested in making AI systems faster and more efficient, from accelerator kernels and inference runtimes to resource-constrained devices. My current focus is efficient inference for physical AI and understanding the interaction between algorithms, systems, and hardware.

## Selected Engineering Work

### [PhyAI](https://github.com/mingti-org/phyai) — Physical AI inference

Open-source contributor working on low-latency Vision-Language-Action (VLA) inference.

| Merged contribution | Result |
| :--- | :--- |
| [#72 — LingBot V2 integration](https://github.com/mingti-org/phyai/pull/72) | Shared operator dispatch, fused MoE execution, and precision-preserving runtime integration |
| [#93 — Wavefront scheduling](https://github.com/mingti-org/phyai/pull/93) | **7.405%** mean reduction in window-level p50 latency on NVIDIA Thor |
| [#110 — Action KV optimization & fused RoPE](https://github.com/mingti-org/phyai/pull/110) | **13.69–14.24%** p50 latency reduction on NVIDIA Thor |
| [#111 — State KV workspace reuse](https://github.com/mingti-org/phyai/pull/111) | **3.47–3.74%** p50 latency reduction on NVIDIA Thor |

The latency figures are from separate, model-specific benchmarks documented in the linked PRs; they are not additive. All three performance PRs report byte-for-byte output parity in their correctness tests.

### Huawei — AI Infrastructure Intern

Worked on Ascend accelerator operator development and performance optimization, including convolution, depthwise convolution, and softmax kernels. Gained hands-on experience with Ascend C, CANN, and accelerator memory and execution models.

### [STM32 TinyML](https://github.com/YuHangofficial/stm32f103-tinyml) — Microcontroller inference

Deployed an integer neural network to an ARM Cortex-M3 (STM32F103C8T6) for handwritten digit recognition.

**94.17% accuracy · 2.03 ms inference at 8 MHz · 5,664-byte firmware**

## Current Focus

- **AI infrastructure:** High-performance kernels, memory hierarchy, inference runtimes, and performance engineering.
- **Physical AI:** VLA model acceleration, heterogeneous hardware, and deployment on NVIDIA Jetson Orin and Thor.
- **Hardware–software co-design:** Embedded systems, edge computing, and connecting software abstractions to physical hardware.

## Technical Toolkit

**Languages:** C/C++, Python, Shell  
**AI systems:** CUDA, Triton, Ascend C, CANN, PyTorch  
**Platforms:** Linux, NVIDIA Jetson, Ascend, STM32 / ARM Cortex-M

## Beyond Engineering

I'm curious about mathematics, physics, philosophy, and the broader relationship between technology and society.

I'm open to technical discussions and open-source collaboration.

**Contact:** [neronvang@gmail.com](mailto:neronvang@gmail.com)
