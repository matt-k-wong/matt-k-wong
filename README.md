### Matt Wong

Building **local AI systems on Apple Silicon (MLX)**, **coding-agent tooling**, **C++/Rust geometry & DSP**, and **production aviation SaaS**.

#### Production Software
- **[Hobbs-Tach](https://app.hobbs-tach.com)** *(private, 780+ commits)* — Live production aviation operations application with automated end-to-end, offline, and security test suites.
- **[Attentiv](https://demo.attentiv.me)** *(private, 130+ commits)* — Live patient-care journey companion with automated privacy-boundary and integration test gates.

#### Selected Open-Source Work

**Local AI & Agent Tooling**
- **[`mlx-flash`](https://github.com/matt-k-wong/mlx-flash)** — Flash weight streaming for Apple Silicon MLX to run 30B–70B+ models on 16–32 GB Macs via predictive SSD prefetching and hybrid disk KV caching.
- **[`turboquant-mlx-full`](https://github.com/matt-k-wong/turboquant-mlx-full)** — Full weight + KV-cache TurboQuant implementation for MLX on Apple Silicon.
- **[`autoresearch_mlx_mkw`](https://github.com/matt-k-wong/autoresearch_mlx_mkw)** — Native MLX port of `autoresearch` with a Gated DeltaNet + attention hybrid and pure-MLX Muon optimizer.
- **[`mkw-DAG-architect`](https://github.com/matt-k-wong/mkw-DAG-architect)** — Dependency-aware XML DAG prompt orchestration skill for coding agents.
- **[`agent_governor`](https://github.com/matt-k-wong/agent_governor)** — Plan, action, and diff auditing CLI/skill for coding-agent workflows.
- **[`local-llm-eval-harness`](https://github.com/matt-k-wong/local-llm-eval-harness)** — Zero-dependency OpenAI-compatible LLM eval harness with contamination-free frozen holdout suites, SHA-256 provenance, and paired MLX/Ollama runs.
- **[`qwen-image-2.1-lora-pilot`](https://github.com/matt-k-wong/qwen-image-2.1-lora-pilot)** — Fine-tuning a custom subject LoRA for Qwen Image 2.1 on a single NVIDIA A40 (~$0.46), with reproducible configs, CUDA speed/VRAM instrumentation, and 600-step telemetry.
- **[`cad-verifiable-eval`](https://github.com/matt-k-wong/cad-verifiable-eval)** — Closed-loop verifiable parametric CAD benchmark (`build123d` / OpenCASCADE B-rep) with 5 mechanical parts and 97 analytical geometry gates.

**Systems, Geometry, DSP & Hardware**
- **[`open-metrology-core`](https://github.com/matt-k-wong/open-metrology-core)** — Zero-dependency C++17 BVH mesh distance, SE(3) ICP & pose-graph optimization, TSDF/Surface Nets fusion, and subpixel laser triangulation.
- **[`smf-replay-benchmark`](https://github.com/matt-k-wong/smf-replay-benchmark)** — Quasi-static EM physics notes, zero-dependency synthetic 5-tone metal-detector replay benchmark, and measured buried-object evaluations.
- **[`la-marzocco-gs3-gicar-toolkit`](https://github.com/matt-k-wong/la-marzocco-gs3-gicar-toolkit)** — PCB reverse-engineering reference, connector mapping, and non-destructive SSR interposer design for the La Marzocco GS3.
- **[`aetheris_game_engine`](https://github.com/matt-k-wong/aetheris_game_engine)** — Clean-room Rust 2.5D/3D engine with CPU software rasterizer and WGPU architecture.
- **[`privacy-gate-ci`](https://github.com/matt-k-wong/privacy-gate-ci)** — Zero-dependency fail-closed static PII/PHI and secret CI gate with Luhn/SSN validation, redacted diagnostics, and SARIF 2.1.0 output.

---

Live apps: [app.hobbs-tach.com](https://app.hobbs-tach.com) · [demo.attentiv.me](https://demo.attentiv.me)
