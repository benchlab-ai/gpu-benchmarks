# BenchLab AI — Real GPU Benchmarks & Open-Weight Cost Ledgers

Real cloud GPUs (NVIDIA L4 & A100). Honest monthly bills. Zero cherry-picked marketing slides.

- **YouTube (EN)**: [@BenchLabAI](https://www.youtube.com/@BenchLabAI)
- **Deploy Kits (Global / EN)**: [BenchLab AI Store on Gumroad](https://hunqiyang.gumroad.com/) (`$9–$29` reproducible notebooks, CUDA fixes & cost calculators)
- **Bilibili (ZH)**: [算力实测局](https://space.bilibili.com/609015424)
- **Xiaohongshu / WeChat Channels (ZH)**: 小红书搜 `算力实测局AI`（号 `8698940693`） · 微信视频号搜 `算力实测局`
- **Raw Telemetry CSV**: [`benchmarks/metrics.csv`](./benchmarks/metrics.csv)

## 中文读者 / 算力实测局（国内全期部署脚本 & 实测总账本）

欢迎从 **B站 / 微信视频号 / 小红书** 过来的开发者！本仓库免费开源每期实测的原始 JSON/CSV 跑分数据；如果你需要**一键复现脚本、CUDA 12 依赖补丁、24G/40G 显存参数对照表与全期持续更新合集**，可通过以下官方渠道直接获取：

- **小红书主页「服务」栏（推荐 · 拍下自动发货）**：打开小红书搜 **`算力实测局AI`**（小红书号：`8698940693`），进入主页点击「服务」即可获取《开源 AI 真机部署避坑脚本合集（¥19.9 · 全期百度网盘永久自动更新）》，同时可查看置顶《全期 GPU 真机实测总账本》。
- **爱发电赞助入口**：[afdian.com/a/benchlabai](https://afdian.com/a/benchlabai)（支持频道继续租用云端 A100/L4 真机硬核排雷）。
- **视频合集同步更新**：[B站 · 算力实测局](https://space.bilibili.com/609015424) ｜ 微信视频号搜 **`算力实测局`**（合集「开源AI真机排雷」）。

## Verified Benchmark Ledger (NVIDIA A100-SXM4-40GB & L4-24GB · CUDA 12.8/13.0)

| Episode | Target | License | Key Real-Hardware Telemetry | Cost / Reality Verdict | Links & Raw Data |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **#01** | `Qwen/Qwen4-35B-A3B` (`UD-IQ4_XS`, `29.84 GB`) | Apache-2.0 | `81.73 tok/s` decode (`pp512`), `84.18 tok/s` (`pp2048`), `19.96 GB` Peak VRAM (`10.73 GB` Engram shard auto-offloaded to CPU RAM); 24GB-class split `-ngl 28` drops to `22.96 tok/s`; CPU-only `8.80 tok/s` | 8x batched `$1.05 / 1M out` vs Claude 3.5 Haiku `$4.00` (~74% cheaper) & GPT-4o-mini `$0.60`; single-stream `$4.72` | [YT 16:9](https://youtu.be/XxKvzrYdm-4) · [Short](https://youtube.com/shorts/NHgNsqZRd-M) · [B站](https://www.bilibili.com/video/BV1yNSLzZE9K/) · [Kit ($19)](https://hunqiyang.gumroad.com/l/qwen4-35b-deploy-kit) · [JSON](./benchmarks/ep01_qwen4-35b-a3b_benchmark_results.json) |
| **#02** | `NVIDIA/NOCA` ([arXiv:2612.29645](https://arxiv.org/abs/2612.29645)) | Apache-2.0 | `256,997 LOC` (`453` Go + `405` Python files); Go 1.27 build `38.5s` → `39.16 MB` single binary; `31/31` Go test packages passed (`52.89s`); CLI startup `13.38 ms` | 3-plane OpenShell sandbox architecture; `$1.40–$3.27 / 100 tasks` vs Claude Computer Use `$18.00` (up to 92% cheaper) | [YT 16:9](https://youtu.be/3Bi9wgNO_uo) · [Short](https://youtube.com/shorts/Sf5IjhpioAw) · [B站](https://www.bilibili.com/video/BV1cYS5zDEVq/) · [Kit ($29)](https://hunqiyang.gumroad.com/l/nvidia-noca-sandbox-kit) · [JSON](./benchmarks/ep02_nvidia-noca_benchmark_results.json) |
| **#03** | `hacksider/Deep-Live-Cam` (`v2.2 ONNX`) | AGPL-3.0 | Tested strictly on 100% synthetic AI portraits (zero real human faces): A100 720p `14.45 FPS` (`69.22 ms`), 1080p `9.59 FPS` (`104.24 ms`), 1080p + GFPGAN-1024 `6.15 FPS` (`162.5 ms`, `4.0 GB VRAM`), CPU `0.98 FPS` | Fails 30 FPS live threshold even on an A100; best for offline batch renders (`$0.44/hr` cloud L4 vs `$6.00/hr` streaming avatar APIs) | [YT 16:9](https://youtu.be/82j5IPVnIc0) · [Short](https://youtube.com/shorts/Z1o099NYErw) · [B站](https://www.bilibili.com/video/BV1RyS5zGEbK/) · [Kit ($9)](https://hunqiyang.gumroad.com/l/deep-live-cam-cuda12-kit) · [JSON](./benchmarks/ep03_deep-live-cam_benchmark_results.json) |
| **#04** | `deepseek-ai/DeepSeek-V4.1-Flash-1214` (`384-Expert MoE + Engram`) | MIT | Unsloth `UD-Q4_K_XL` (4-bit) = `472.03 GB` (`194.56 GB` Engram shard); `UD-IQ2_XXS` = `279.85 GB`; 1-bit `UD-IQ1_S` = `216.99 GB`; L4 CUDA 6-active-expert DSpark path `1,740.98 tok/s` prefill / `37.4 tok/s` decode (`5.94 GB` peak VRAM); V4.1 DSML encoder `14,063.3 msg/s` (legacy V4 regex `0` hits) | API & 128GB+ workstation agent king (`$0.28 / 1M` official API vs `$3.15 / 1M` self-hosted `2x H200` — API is 91.1% cheaper); single-GPU local privacy favors `Qwen4-35B-A3B` (`$1.05 / 1M`) | [YT 16:9](https://youtu.be/cmLjjDhSC8E) · [Short](https://youtube.com/shorts/RYtn2twpAOA) · [B站](https://www.bilibili.com/video/BV1QqS7zyEFd/) · [Kit ($19)](https://hunqiyang.gumroad.com/l/deepseek-v4-1-flash-kit) · [JSON](./benchmarks/ep04_deepseek-v4-1-flash_benchmark_results.json) |
| **#05** | `nvidia/Nemotron-Labs-Cascade-3-30B-A3B` (`Q4_0`, `17.02 GB` Mamba-MoE) | OpenMDW-1.1 | `llama.cpp` CUDA L4 (`-ngl 99`): **`93.40 tok/s` decode (`pp512: 3,144.0 tok/s`)**, **`93.28 tok/s` (`pp2048: 3,068.65 tok/s`)**, **`17.4 GB` Peak VRAM** (zero CPU offload!); split `-ngl 28` drops to `23.94 tok/s`; `fastapi_refactor` `0.97s` / `bug_fix_async` `0.79s` (with `--reasoning-budget 0`) | Single-24GB GPU MoE champ: 8x batched **`$0.29 / 1M out`** on `$0.44/hr` L4 (beats Qwen4 A100 `$1.05` & GPT-4o-mini `$0.60`, single-stream `$1.31`); review `OpenMDW-1.1` for strict SaaS legal | [YT 16:9](https://youtu.be/62jWSxAKHkU) · [Short](https://youtube.com/shorts/Dy-UhRrps_8) · [B站](https://www.bilibili.com/video/BV1wC2Vz5Ena/) · [Kit ($19)](https://hunqiyang.gumroad.com/l/nemotron-cascade-3-kit) · [JSON](./benchmarks/ep05_nemotron-cascade-3_benchmark_results.json) |
| **#10** | `FermionResearch/Neutrino-2` (26.4B → **4.80 GB** server weights) | Fermion Community 1.1 ($1M cap) | **Tesla T4 (15GB)**: `891 tok/s` prefill, **`49.4 tok/s` decode** (`35.5` `--no-spec`, **+39% draft boost**); **32K compact `12.08 GB` (`42.63 tok/s`) · 131K compact `12.67 GB` (`39.84 tok/s`)**; 3/4 live tasks pass (4th over-refused `"secret"`) | Solo T4 **`$1.97/1M`** (`~$0.44` est. 8x batched vs Nemotron-3 L4 `$0.29` & GPT-4o-mini `$0.60`); NO GGUF/Ollama/vLLM; GPQA-Diamond `-6.8 pts` | [YT 16:9](https://youtu.be/q-mzdwfrdzs) · [Short](https://youtube.com/shorts/7fZDqKBKRTs) · [B站](https://www.bilibili.com/video/BV1s42Ez8E2Z/) · [Kit ($19)](https://hunqiyang.gumroad.com/l/neutrino-2-audit-kit) · [JSON](./benchmarks/ep10_neutrino-2_benchmark_results.json) |
| **#07** | `zai-org/GLM-5.4` (754B Loop Transformer · **1.51 TB BF16 / 757 GB FP8**) | GLM-5.4 Custom (MaaS >$1B review) | **NVIDIA L4 (22.5GB)** single-block CUDA microbench (full 757GB needs ~10x 80GB): `loop_cycles=2x` `4.694 ms` (`2.00x` vs `2.348 ms`), `212.0 GB/s` HBM copy (`1.82GB` shard); **MLA KV `56.9x` smaller** (`670.0 GB → 11.8 GB` @ 128K); **`chat_template.jinja` silent `effort=max` + `clear_thinking=false` = `2.80x` (`+180.2%`) input bloat** | Live OpenRouter `$1.40 in / $0.26 cached / $4.40 out` (`17.6x` pricier than GLM-5.3-Flash `$0.25`, `44x` vs DeepSeek-V4.1-Flash `$0.10`); `$14.4K/mo` 8xH100 break-even = `3,273M out/mo`; DGX Spark 1.5-bit hVQ = `7.1 tok/s` (`3.3` @ 512K) | [YT 16:9](https://youtu.be/mPMlMN6Px-E) · [Short](https://youtube.com/shorts/tY8epCsYkOA) · [B站](https://www.bilibili.com/video/BV1Vd2nzEET1/) · [Kit ($19)](https://hunqiyang.gumroad.com/l/glm-5-4-audit-kit) · [JSON](./benchmarks/ep07_glm-5-4_benchmark_results.json) |

## Methodology & Reproducibility

Every benchmark published by BenchLab AI follows three rules:
1. **Real Hardware Logs**: Measured end-to-end on dedicated NVIDIA L4 / A100 GPUs (cold start, warmup, steady-state throughput, peak `nvidia-smi` VRAM, and failure modes).
2. **Transparent Cost Math**: We always compare single-stream AND realistic batched self-hosting costs against commercial APIs — including the cases where renting a GPU is more expensive than an API.
3. **Ethical & Compliant Testing**: Zero private user data and zero real human likenesses in vision/swap stress tests.

## Suggest the Next Benchmark

Drop a trending Hugging Face model or GitHub AI repo in the [Issues](https://github.com/benchlab-ai/gpu-benchmarks/issues) tab or comment on [@BenchLabAI](https://www.youtube.com/@BenchLabAI) — top-voted repos go on our A100/L4 bench next week.
