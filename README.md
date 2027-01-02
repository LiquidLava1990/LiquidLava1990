### Bare-Metal Intel Gaudi 2 LLM & Vision Engine (Zero PyTorch, Zero vLLM, Zero SynapseAI)

Hi, I'm LiquidLava1990. I build bare-metal inference software, compilers, and kernels for an 8-card **Intel Gaudi 2** server and publish measured silicon numbers and open tooling.

Everything runs over user-space `libscal.so` queues, native 182-dword MME descriptors, LUT-free TPC-C kernels, `PreparedChain v2`, and direct `900 Gbps/card` RoCEv2 collectives. Model weights and weight overlays are not distributed.

### Current Bare-Metal Stack & Tools

| Repo | Version / Status | What It Does | Measured Silicon Result |
| :--- | :--- | :--- | :--- |
| **[banz-gaudi2-engine](https://github.com/LiquidLava1990/banz-gaudi2-engine)** | `v1.6.2` · Production | Full Common Core C++20 engine + Rust OpenAI/Anthropic server + sticky DP4 router + `742 MB` slim Docker *(formerly `banz-f1-engine`)* | **DeepSeek-V4.1-Flash-1214 TP4 (`ds53`):** `160.3` (`4K 1c`) / `232.7` (`4K 4c`) / `379.7` (`4K 8c`) / `486.6` (`4K 12c`) / `570.1` (`4K 16c`) / `90.4` (`40K 1c`) / `133.5` (`40K 2c`) tok/s, `23K` resumed tail `8,333 tok/s` (`2.02s` TTFT), warm `6.4K` follow-up `0.22s` TTFT under decode, Vision `4/4 PASS`, `262K` ctx. **Muse-Glimmer-1.5-30B DP4:** `853.3` (`4K 16c`) / `715.3` (`4K 8c`) / `525.0` (`14K 8c`) tok/s, Vision `5/5 PASS`, `262K` ctx. **Qwen4-35B-A3B:** `357.3 tok/s` spec (`524K` ctx). **GLM-5.3-Flash:** `237.8 tok/s` DFlash2 (`256K` ctx). |
| **[banz-gaudi2-core](https://github.com/LiquidLava1990/banz-gaudi2-core)** | `v2.2.2` · Production | Standalone Common Core, graph compiler, MME codegen, TPC-C kernels, RoCEv2 collectives & CPU tests *(formerly `banz-gaudi-compiler`)* | `1,005` switches (`985` registered + `20` announced, full check in engine repo), `0` model-name violations across `299` core files (`313` in engine repo), `16/16` bit-exact MME golden shapes, `2,248.7 GB/s` isolated Wave MME microbenchmark. |
| **[real-work-llm-bench](https://github.com/LiquidLava1990/real-work-llm-bench)** | Active | Un-gameable 24-job real-work coding benchmark (`0.5K` to `121K` tokens) | Sandbox-executed grading (`pytest`, C++ ASan/TSan, SQL) with SHA256-locked prompts for any OpenAI-compatible server. |
| **[gaudi2-cockpit](https://github.com/LiquidLava1990/gaudi2-cockpit)** | Active | Live 8-card Gaudi 2 terminal monitor | Temps, power, fans, storage, and per-card fabric flap counters with port-9 watch. |
| **[gaudi2-fabric-flap-fix](https://github.com/LiquidLava1990/gaudi2-fabric-flap-fix)** | Active | Port-9 fabric flap storm fix & guide | Fix, undo, and documentation for 8x HL-225 servers with uncabled scale-out ports. |
| **[clean-code-v12](https://github.com/LiquidLava1990/clean-code-v12)** | Active | Fast code quality linter CLI in Rust | 391 static checks across Python, JS/TS, Go, and Rust with SARIF, pre-commit, and GitHub Action support. |

### Earlier vLLM Recipes (Historical Reference)

| Repo | Model | Status | Earlier vLLM Result |
| :--- | :--- | :--- | :--- |
| [gaudi2-glm-5.3-flash](https://github.com/LiquidLava1990/gaudi2-glm-5.3-flash) | GLM-5.3-Flash, FP8 | Historical | 10.76 tok/s per agent at 16 concurrent, 524K ctx |
| [gaudi2-glm-5.2](https://github.com/LiquidLava1990/gaudi2-glm-5.2) | GLM-5.2, INT4 AutoRound | Superseded | 14.77 tok/s solo, 303 tok/s at 64 concurrent |
| [gaudi2-minimax-m3](https://github.com/LiquidLava1990/gaudi2-minimax-m3) | MiniMax-M3, FP8 | Reference | ~405 tok/s at 128 concurrent |
| [gaudi2-qwen3.6-27b](https://github.com/LiquidLava1990/gaudi2-qwen3.6-27b) | Qwen3.6-27B, FP8 | Reference | 1,265 tok/s at 64 concurrent |
| [gaudi2-glm-5.3-full](https://github.com/LiquidLava1990/gaudi2-glm-5.3-full) | GLM-5.3 Full | Abandoned | Lessons from TP8/TP4 vLLM attempts |
| [gaudi2-common](https://github.com/LiquidLava1990/gaudi2-common) | Shared vLLM toolkit | Reference | Base images, launchers, HPU kernels, and health checks |

### The Hardware

- **Accelerators:** 8x Intel Gaudi 2 (HL-225), `96 GiB` HBM2E/card (`2.45 TB/s` peak HBM2E/card), `24` TPC cores, `4` MME cores, `21 x 100 Gbps` internal RoCEv2 NICs/card
- **Host:** 2-socket Xeon, ~500 GB RAM
- **Stack:** Direct `libscal.so` + RoCEv2 bare-metal Common Core (zero PyTorch, zero vLLM, zero `synLaunch`); completely weight-agnostic (no model weights or abliteration patches distributed)
- **Licensing:** `banz-gaudi2-engine` and `banz-gaudi2-core` are dual-licensed under **AGPL-3.0-or-later** and a **Commercial License**. Earlier vLLM recipes remain Apache-2.0.

Issues and questions are welcome on any repository.
