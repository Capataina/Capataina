# 👋 Hi, I'm Cap

Founding engineer at **Algosoup** in London, working with clients on performance optimisation and tooling, AI and ML systems, data pipelines and web crawling, cloud infrastructure, and full-stack application development.

---

## 🧠 What I work on

- 🤖 **AI/ML:** training and inference performance, GPU kernel fusion, applied AI, and learning algorithms.
- 🕸️ **Data & Crawling:** web scraping, change-monitoring pipelines, proxy/TLS transport, and intelligence.
- ☁️ **Cloud & Apps:** production backends, event pipelines, and client apps on AWS, GCP, and Cloudflare.
- ⚡ **Performance:** runtime instrumentation, IL injection, cost attribution, and SQL query optimisation.
- 🎮 **Game AI:** autonomous work scheduling, combat lookahead, and companion agents for simulation games.

---

## 🚀 Recent Projects

| | 🔧 Project | 📄 What it does | 🔗 Links |
|---|---|---|---|
| **ML Systems** | [**Blaze**](https://capataina.dev/blaze/) | Contract-guarded, runtime-adaptive kernel-fusion planner that times candidate fusion plans on live training steps and keeps the fastest verified partition | [GitHub](https://github.com/Capataina/Blaze) |
| **Network & Crawling** | [**Sluice**](https://capataina.dev/sluice/) | Session-coherent BoringSSL TLS pool and congestion-controlled proxy multiplexer for `fetch()` and Crawlee v4, cutting TLS handshakes by 26.6× | [GitHub](https://github.com/Capataina/Sluice) · [npm](https://www.npmjs.com/package/@capataina/sluice) |
| **RimWorld AI Trilogy** | [**Let Us Handle This**](https://capataina.dev/let-us-handle-this/) | Replaces the Work tab with one live planner that schedules every colonist's work, needs, and drafted combat from the state of the map | |
| | **We've Got Your Back** | Combat AI that looks a few seconds ahead before each move and picks the action that keeps everyone alive, then the fewest down | |
| | **They Are Handling It** | Raider AI that remembers where past raids died and attacks the colony from a different direction on its next raid | |
| **Terraria** | **Performance Profiler** | Always-on per-mod CPU and memory profiler for tModLoader, injecting timing IL into every override a mod defines | [GitHub](https://github.com/Capataina/TerrariaPerformanceProfilerMod) |
| | **AICompanion** | Autonomous companion that follows you, fights beside you, takes orders, and grows through its own upgrade tree | [GitHub](https://github.com/Capataina/AICompanion) |

---

## 🌱 Open Source

🐘 [**procrastinate**](https://github.com/procrastinate-org/procrastinate/pull/1699): dropped `worker_id` FK, cutting startup prune 28,556× (`15.5s` → `0.54ms`).<br>
🕷️ [**crawlee**](https://github.com/apify/crawlee/pull/4570): raised & exposed `ImpitHttpClient` LRU cache cap (`10–12×` faster, `95–99%` fewer TLS handshakes).<br>
🔥 [**burn**](https://github.com/tracel-ai/burn/pull/4894): added the A-FINE image-quality metric with inlined CLIP ViT-B/32 and PyTorch parity *(merged)*.<br>
📊 [**burn**](https://github.com/tracel-ai/burn/pull/6754): added `PinballLoss` quantile regression loss with `f16`/`bf16` tail-safe math and `no_std`.<br>
⚡ [**tinygrad**](https://github.com/tinygrad/tinygrad/pull/16119): added the ONNX LSTM operator, bringing Silero VAD v5 support to tinygrad.

---

30,000+ Steam Workshop subscribers across RimWorld mods · Computer Science, University of York
