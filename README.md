# Akash Kumar

**Systems & AI Infrastructure** · B.Tech Computer Engineering, VIT Pune  
[Email](mailto:akash20065ray@gmail.com) · [GitHub](https://github.com/akash20065ray-sys) · [Live Demo: Crimson Orbit](https://akash20065ray-sys.github.io/Crimson_Orbit/) · [Live Demo: VALENCE](https://akash20065ray-sys.github.io/VALENCE_2.0/)

---

I build low-level and AI systems projects from scratch to understand how memory, concurrency, hardware interfaces, and inference runtimes work under the hood. Most of my work spans **Python/PyTorch**, **Rust**, **x86 assembly**, and **TypeScript**.

---

## Selected Projects

| Project | Stack | Description | Links |
| :--- | :--- | :--- | :--- |
| **[nano-vllm](https://github.com/akash20065ray-sys/nano-vllm)** | Python, PyTorch, FastAPI | Educational LLM serving runtime implementing paged KV-cache memory management (`SmolLM-135M-Instruct`), copy-on-write prefix sharing, rolling SHA-256 prefix caching, continuous batching, and GPU-to-CPU block swapping. | [Repo](https://github.com/akash20065ray-sys/nano-vllm) · [Benchmarks](https://github.com/akash20065ray-sys/nano-vllm/tree/main/benchmark) |
| **[VALENCE](https://github.com/akash20065ray-sys/VALENCE_2.0)** | Rust | Thread-per-core in-memory key-value engine implementing RESP2/RESP3, Robin Hood hashing, Murmur3 + Jump Consistent Hash sharding, AVX2 CRLF scanning, a 4-tier timing wheel, WAL, and binary snapshots. | [Repo](https://github.com/akash20065ray-sys/VALENCE_2.0) · [Demo](https://akash20065ray-sys.github.io/VALENCE_2.0/) |
| **[Crimson Orbit](https://github.com/akash20065ray-sys/Crimson_Orbit)** | x86 Assembly, JavaScript, Python | Bare-metal 16-bit real-mode x86 audio synthesis platform (bootable MBR + kernel) paired with a browser-based studio and Web Audio synthesis frontend. Includes architecture docs and a technical paper. | [Repo](https://github.com/akash20065ray-sys/Crimson_Orbit) · [Demo](https://akash20065ray-sys.github.io/Crimson_Orbit/) |
| **[Argus-ML](https://github.com/akash20065ray-sys/Argus-ML)** | Python, FastAPI | ML observability and drift detection platform with streaming drift checks, reverse DAG root-cause analysis, and heap-based alert prioritization backed by automated backend tests. | [Repo](https://github.com/akash20065ray-sys/Argus-ML) |
| **[LogicVerse](https://github.com/akash20065ray-sys/Logic_verse)** | TypeScript, Next.js 15, Tailwind | Visual IDE for discrete mathematics and automata theory featuring topological DAG canvases and interactive state machine simulations. | [Repo](https://github.com/akash20065ray-sys/Logic_verse) |
| **[ORCA](https://github.com/akash20065ray-sys/ORCA)** | Python, FastAPI, PostGIS, Leaflet | Multi-agent marine intelligence system (SIH problem statement `SIH26176`) coordinating 8 specialized agents over live ocean/weather feeds for risk assessment and routing. | [Repo](https://github.com/akash20065ray-sys/ORCA) |

---

## Technical Focus

| Area | Tools & Concepts Used in My Projects |
| :--- | :--- |
| **Languages** | Python, Rust, 16-bit x86 Assembly, TypeScript, JavaScript |
| **AI & Inference** | PyTorch, Hugging Face Transformers, KV-Cache Paging, Continuous Batching, Drift Detection |
| **Systems & Storage** | Virtual Memory Paging, RESP2/RESP3, Lock-Free Primitives (`crossbeam`), Robin Hood Hashing, WAL, Timing Wheels, PIT 8253 / PPI 61h |
| **Web & Infra** | FastAPI, Next.js, Tailwind CSS, Web Audio API, PostGIS, Docker |

---

## Implementation Notes

* **nano-vllm:** Includes 7 unit test modules and a 4-baseline benchmark harness comparing static contiguous allocation against paged KV-cache, prefix caching, continuous batching, and tiered swapping (measured memory fragmentation in the repo's benchmark JSON drops from `73.02%` to `3.42%` across the same token workload).
* **Crimson Orbit:** `14.7 KB` bare-metal x86 kernel with custom boot, speaker, keyboard, and instrument assembly modules; the repo's recorded benchmark suite reports `0.89 µs` mean bridge dispatch latency (1,000 iterations), `11.8 ms` audio latency, and `12.4 MB` memory footprint.
* **VALENCE:** Dual-licensed (`MIT OR Apache-2.0`) Rust crate with modular `memory`, `protocol`, `sharding`, `storage`, `tiering`, `timer`, `wal`, and `snapshot` subsystems plus Criterion microbenchmarks in `benches/suite.rs`.

---

## Contact

* **Email:** [akash20065ray@gmail.com](mailto:akash20065ray@gmail.com)
* **Institution:** Vishwakarma Institute of Technology (VIT), Pune, India
