# BenchLab AI — Real GPU Benchmarks & Open-Weight Cost Ledgers

> **Real cloud GPUs (NVIDIA L4 & A100). Honest monthly bills. Zero cherry-picked marketing slides.**
>
> 🎥 **YouTube Channel**: [@BenchLabAI](https://www.youtube.com/@BenchLabAI)

---

## Verified Benchmark Ledger (NVIDIA A100-SXM4-40GB · CUDA 13.0)

| Episode | Target | License | Key Real-Hardware Telemetry | Cost / Reality Verdict |
| :--- | :--- | :--- | :--- | :--- |
| **#01** | [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) (`UD-IQ4_XS`, 29.84 GB) | Apache-2.0 | **81.73 tok/s** decode (`pp512`), **84.18 tok/s** (`pp2048`), **19.96 GB Peak VRAM** (10.73 GB Engram shard auto-offloaded to RAM); CPU-split drops to **22.96 tok/s**, CPU-only **8.80 tok/s** | Self-hosted 8x batched **$1.05 / 1M out** vs Claude Haiku **$4.00** (74% cheaper) & GPT-4o-mini **$0.60** |
| **#02** | [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) (`arXiv:2612.29645`) | Apache-2.0 | **256,997 LOC** (453 Go + 405 Python files); Go 1.27 build **38.5s** -> **39.16 MB** single binary; **31/31 Go test packages passed** (52.89s); CLI startup **13.38 ms** | 3-plane OpenShell sandbox architecture; **$1.40–$3.27 / 100 tasks** vs Claude Computer Use **$18.00** (up to 92% cheaper) |
| **#03** | [hacksider/Deep-Live-Cam](https://github.com/hacksider/Deep-Live-Cam) (v2.2 ONNX) | AGPL-3.0 | Tested strictly on **100% synthetic AI portraits** (zero real human faces): A100 720p **14.45 FPS** (69.2 ms), 1080p **9.59 FPS** (104.2 ms), 1080p + GFPGAN-1024 **6.15 FPS** (162.5 ms, 4.0 GB VRAM), CPU **0.98 FPS** | Fails 30 FPS live threshold even on an A100; best for offline batch renders (**$0.44/hr** cloud L4 vs **$6.00/hr** streaming avatar APIs) |

---

## Methodology & Reproducibility

Every benchmark published by **BenchLab AI** follows three rules:
1. **Real Hardware Logs**: Measured end-to-end on dedicated NVIDIA L4 / A100 GPUs (cold start, warmup, steady-state throughput, peak `nvidia-smi` VRAM, and failure modes).
2. **Transparent Cost Math**: We always compare single-stream AND realistic batched self-hosting costs against commercial APIs — including the cases where renting a GPU is *more* expensive than an API.
3. **Ethical & Compliant Testing**: Zero private user data and zero real human likenesses in vision/swap stress tests.

---

### Suggest the Next Benchmark
Drop a trending Hugging Face model or GitHub AI repo in the [Issues tab](https://github.com/benchlab-ai/gpu-benchmarks/issues) or comment on [@BenchLabAI](https://www.youtube.com/@BenchLabAI) — top-voted repos go on our A100 bench next week.
