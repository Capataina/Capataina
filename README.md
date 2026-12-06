# 👋 Hi, I'm Cap

Founding engineer at **Algosoup** in London, working with clients across performance optimisation and tooling, AI and machine learning systems, data pipelines and web crawling, cloud infrastructure, and full-stack application development.

Interactive labs, papers, and selected work live at **[capataina.dev](https://capataina.dev)**.

---

## What I work on

- **AI and ML systems:** training and inference performance, GPU kernel fusion, applied AI workflows, and from-scratch learning algorithms.
- **Data pipelines and web crawling:** large-scale web scraping, change-monitoring pipelines, proxy and TLS transport physics, and turning public and internal data into structured intelligence.
- **Cloud infrastructure and full-stack apps:** production backends, event-driven pipelines, and end-to-end client applications across AWS, Google Cloud, and Cloudflare.
- **Performance optimisation and tooling:** runtime instrumentation, IL injection, per-component cost attribution, and database query optimisation.
- **Game AI and simulation:** autonomous work-scheduling, combat-lookahead, and companion agents built as mods for simulation games.

---

## Recent Projects

| Area | Project | What it does |
|---|---|---|
| **ML Systems** | [**Blaze**](https://capataina.dev/blaze/) | Contract-guarded, runtime-adaptive kernel-fusion planner for dynamic tensor operations: times candidate fusion plans on live training steps and keeps the fastest verified partition ([repo](https://github.com/Capataina/Blaze)) |
| **Network & Crawling** | [**Sluice**](https://capataina.dev/sluice/) | Session-coherent BoringSSL TLS pool and congestion-controlled proxy multiplexer for `fetch()` and Crawlee v4, cutting TLS handshakes by 26.6x with L4–L7 browser coherence ([repo](https://github.com/Capataina/Sluice) · [npm](https://www.npmjs.com/package/@capataina/sluice)) |
| **RimWorld AI Trilogy** | [**Let Us Handle This**](https://capataina.dev/let-us-handle-this/) | Replaces the Work tab with one live planner that schedules every colonist's work, needs, and drafted combat from the state of the map |
| | **We've Got Your Back** | Combat AI that looks a few seconds ahead before each move and picks the action that keeps everyone alive, then the fewest down |
| | **They Are Handling It** | Raider AI that remembers where past raids died and attacks the colony from a different direction on its next raid |
| **Terraria** | [**Performance Profiler**](https://github.com/Capataina/TerrariaPerformanceProfilerMod) | Always-on per-mod CPU and memory profiler for tModLoader, injecting timing IL into every override a mod defines |
| | [**AICompanion**](https://github.com/Capataina/AICompanion) | Autonomous companion that follows you, fights beside you, takes orders, and grows through its own upgrade tree |

---

## Open Source

- [**procrastinate-org/procrastinate**](https://github.com/procrastinate-org/procrastinate): drops the `worker_id` foreign key to cut worker startup prune latency by 28,556x (`15,506 ms` to `0.54 ms`) and WAL volume from `2,286 MB` to `3.8 KB` on PostgreSQL ([PR #1699](https://github.com/procrastinate-org/procrastinate/pull/1699)).
- [**apify/crawlee**](https://github.com/apify/crawlee): raises and exposes the `ImpitHttpClient` LRU cache cap to eliminate TLS thrashing under multi-proxy rotation (`10.2x–12.1x` faster, `95%–99%` fewer TLS handshakes) ([PR #4570](https://github.com/apify/crawlee/pull/4570)).
- [**tracel-ai/burn**](https://github.com/tracel-ai/burn): added the A-FINE perceptual image-quality metric with an inlined CLIP ViT-B/32 backbone and PyTorch parity ([PR #4894](https://github.com/tracel-ai/burn/pull/4894), merged), and `PinballLoss` quantile regression loss with `f16`/`bf16` tail-safe accumulation and `no_std` support ([PR #6754](https://github.com/tracel-ai/burn/pull/6754)).
- [**tinygrad/tinygrad**](https://github.com/tinygrad/tinygrad): ONNX LSTM operator bringing Silero VAD v5 support to tinygrad ([PR #16119](https://github.com/tinygrad/tinygrad/pull/16119)).

---

[capataina.dev](https://capataina.dev) · 30,000+ Steam Workshop subscribers across RimWorld mods · Computer Science, University of York
