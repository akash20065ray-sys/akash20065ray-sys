<div align="center">

# Akash Kumar

### Computer Engineering Student | AI Systems & Backend Engineering

I build intelligent systems, AI infrastructure, backend services, and low-level software from scratch to understand how modern computing works under the hood. My work focuses on LLM serving runtimes, Rust storage engines, ML observability, and bare-metal systems programming at **VIT Pune**.

<p>
  <a href="https://github.com/akash20065ray-sys"><img src="https://img.shields.io/badge/GitHub-akash20065ray--sys-161b22?style=flat-square&logo=github&logoColor=e6edf3" alt="GitHub profile" /></a>
  <a href="mailto:akash20065ray@gmail.com"><img src="https://img.shields.io/badge/Email-akash20065ray%40gmail.com-161b22?style=flat-square&logo=gmail&logoColor=3fb950" alt="Email Akash Kumar" /></a>
</p>

</div>

---

## Tech Stack

<div align="center">

**Programming Languages**

<p>
  <img src="https://skillicons.dev/icons?i=py,rust,ts,js,html,css&theme=dark" alt="Python, Rust, TypeScript, JavaScript, HTML, CSS" />
</p>
<sub>Python · Rust · TypeScript · JavaScript · 16-bit x86 Assembly · HTML · CSS</sub>

<br/><br/>

**AI / Machine Learning**

<p>
  <img src="https://skillicons.dev/icons?i=pytorch,sklearn&theme=dark" alt="PyTorch and scikit-learn" />
  &nbsp;
  <img src="https://cdn.simpleicons.org/huggingface/e6edf3" width="44" height="44" alt="Hugging Face" />
  &nbsp;
  <img src="https://cdn.simpleicons.org/numpy/e6edf3" width="44" height="44" alt="NumPy" />
  &nbsp;
  <img src="https://cdn.simpleicons.org/pandas/e6edf3" width="44" height="44" alt="Pandas" />
  &nbsp;
  <img src="https://cdn.simpleicons.org/scipy/e6edf3" width="44" height="44" alt="SciPy" />
</p>
<sub>PyTorch · scikit-learn · Hugging Face Transformers · NumPy · Pandas · SciPy</sub>

<br/><br/>

**Backend & Infrastructure**

<p>
  <img src="https://skillicons.dev/icons?i=fastapi,nextjs,tailwind,postgres,supabase,docker&theme=dark" alt="FastAPI, Next.js, Tailwind CSS, PostgreSQL, Supabase, Docker" />
</p>
<sub>FastAPI · Next.js · Tailwind CSS · PostgreSQL / PostGIS · Supabase · Docker</sub>

<br/><br/>

**Development Tools**

<p>
  <img src="https://skillicons.dev/icons?i=git,github,linux&theme=dark" alt="Git, GitHub, Linux" />
</p>
<sub>Git · GitHub · Linux</sub>

</div>

---

## Currently Exploring

- LLM inference optimization and KV-cache scheduling trade-offs
- AI agents and grounded multi-agent architectures
- GPU computing and memory-bandwidth bottlenecks
- Distributed systems and shard-per-core storage designs
- Low-level systems programming in Rust and x86 assembly

---

## Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/akash20065ray-sys/nano-vllm">nano-vllm</a></h3>
      <p>Lightweight LLM inference engine exploring efficient GPU memory management and request batching.</p>
      <p><sub><b>Stack:</b> Python · PyTorch · Transformers · FastAPI</sub></p>
      <ul>
        <li>16-token paged KV-cache with per-sequence virtual page tables</li>
        <li>Copy-on-write prefix sharing with rolling SHA-256 hash cache</li>
        <li>Iteration-level continuous batching and CPU block swapping</li>
        <li>Live 2D block visualizer UI and 4-baseline benchmark harness</li>
      </ul>
      <p><a href="https://github.com/akash20065ray-sys/nano-vllm">Repository</a> · <a href="https://github.com/akash20065ray-sys/nano-vllm/tree/main/benchmark">Benchmarks</a></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/akash20065ray-sys/VALENCE_2.0">VALENCE</a></h3>
      <p>Redis-compatible in-memory key-value engine written from scratch in Rust.</p>
      <p><sub><b>Stack:</b> Rust · RESP2/RESP3 · crossbeam · Criterion</sub></p>
      <ul>
        <li>Thread-per-core sharding via Murmur3-32 and Jump Consistent Hash</li>
        <li>Robin Hood hash map and 64-bit bitmapped slot allocator</li>
        <li>AVX2 SIMD CRLF delimiter scanner with scalar fallback</li>
        <li>4-tier timing wheel, WAL, and binary snapshot subsystems</li>
      </ul>
      <p><a href="https://github.com/akash20065ray-sys/VALENCE_2.0">Repository</a> · <a href="https://akash20065ray-sys.github.io/VALENCE_2.0/">Live Demo</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/akash20065ray-sys/Crimson_Orbit">Crimson Orbit</a></h3>
      <p>Bootable 16-bit x86 audio synthesis platform paired with an interactive browser studio.</p>
      <p><sub><b>Stack:</b> 16-bit x86 Assembly · JavaScript · Python · Web Audio</sub></p>
      <ul>
        <li>Custom MBR bootloader and real-mode x86 audio kernel</li>
        <li>Speaker, keyboard, and multi-instrument assembly modules</li>
        <li>Browser studio frontend hosted via GitHub Pages</li>
        <li>Benchmark scripts, architecture docs, and technical paper PDF</li>
      </ul>
      <p><a href="https://github.com/akash20065ray-sys/Crimson_Orbit">Repository</a> · <a href="https://akash20065ray-sys.github.io/Crimson_Orbit/">Live Demo</a></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/akash20065ray-sys/Argus-ML">Argus-ML</a></h3>
      <p>ML observability backend for real-time drift detection and root-cause triage.</p>
      <p><sub><b>Stack:</b> Python · FastAPI · NumPy · SciPy · scikit-learn</sub></p>
      <ul>
        <li>Streaming ingestion buffer and sliding-window metric tracking</li>
        <li>KS and PSI statistical drift checks against baseline distributions</li>
        <li>Reverse DAG traversal for root-cause feature isolation</li>
        <li>Max-heap alert prioritization with automated backend tests</li>
      </ul>
      <p><a href="https://github.com/akash20065ray-sys/Argus-ML">Repository</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/akash20065ray-sys/Logic_verse">LogicVerse</a></h3>
      <p>Visual IDE for building and simulating discrete mathematics and automata models.</p>
      <p><sub><b>Stack:</b> TypeScript · Next.js 15 · Tailwind CSS · Zustand</sub></p>
      <ul>
        <li>Node-based topological DAG canvas using React Flow</li>
        <li>Interactive DFA/NFA, PDA stack, and Turing machine simulations</li>
        <li>Set theory Venn visualizations and cardinality utilities</li>
        <li>Context-aware study assistant and Vitest setup</li>
      </ul>
      <p><a href="https://github.com/akash20065ray-sys/Logic_verse">Repository</a></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/akash20065ray-sys/ORCA">ORCA</a></h3>
      <p>Multi-agent marine intelligence system built for Smart India Hackathon (<code>SIH26176</code>).</p>
      <p><sub><b>Stack:</b> Python · FastAPI · PostGIS · Supabase · Leaflet</sub></p>
      <ul>
        <li>Planning agent routing queries across 8 specialized domain agents</li>
        <li>Live connectors for Open-Meteo, NOAA, Copernicus, INCOIS, and IMD</li>
        <li>Deterministic safety scoring, hazard alerts, and sea routing</li>
        <li>Interactive Leaflet map interface and containerized backend</li>
      </ul>
      <p><a href="https://github.com/akash20065ray-sys/ORCA">Repository</a></p>
    </td>
  </tr>
</table>

---

## Engineering Highlights

| Area | Verified Implementation / Measurement |
| :--- | :--- |
| **KV-Cache & Batching** | `nano-vllm` benchmark harness (`benchmark/results/benchmark_metrics.json`, 2,306-token workload): fragmentation reduced from **73.02%** (static contiguous) to **3.42%** (paged + prefix cache + continuous batching + swap); throughput scaled from **817.15** to **7,743.97 tok/s**. |
| **Storage, SIMD & Concurrency** | `VALENCE` implements dual-licensed (`MIT OR Apache-2.0`) shard-per-core storage in Rust with `_mm256` AVX2 CRLF parsing (`src/protocol/simd.rs`), `crossbeam` concurrency, and Criterion microbenchmarks (`benches/suite.rs`). |
| **Bare-Metal x86 Audio** | `Crimson Orbit` (`Assets/Documentation/BENCHMARK_RESULTS.json`, 1,000 iterations): **14.7 KB** real-mode kernel binary, **0.89 µs** mean dispatch latency, **11.8 ms** audio latency, and **12.4 MB** memory footprint. |
| **Grounded Agent Systems** | `ORCA` isolates LLM query planning from deterministic risk, routing, and oceanographic calculations across 8 domain agent modules under `backend/agents/`. |

---

## GitHub Activity

<div align="center">

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=akash20065ray-sys&theme=github_dark" alt="Akash Kumar GitHub contribution overview" width="100%" />

<img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=akash20065ray-sys&theme=github_dark" alt="Akash Kumar GitHub statistics" width="49%" />
<img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=akash20065ray-sys&theme=github_dark" alt="Akash Kumar top languages by repository" width="49%" />

</div>

---

## Connect

Open to internships, research collaborations, and AI systems or backend engineering roles.

- **GitHub:** [github.com/akash20065ray-sys](https://github.com/akash20065ray-sys)
- **Email:** [akash20065ray@gmail.com](mailto:akash20065ray@gmail.com)
- **Location:** Pune, India · B.Tech Computer Engineering, VIT Pune
