# Md Zesun Ahmed Mia — AI Agent Tooling for Hardware + ML Systems

<!-- BEGIN GENERATED PROJECT GUIDE -->

## Purpose and first steps

Find and choose the hardware-agent tools in this portfolio.

**Who it is for:** Engineers choosing hardware-agent tools and readers evaluating the portfolio.

**First task:** Follow the small FIFO walkthrough to see RTL review, simulation, and synthesis together.

**What to expect:** A map of the tool family, a recorded example, and links to individual tools.

**Current scope:** The hub links to checked examples, the agent benchmark and architecture comparisons. Each tool retains its own repository.

**Start here:** [FIFO walkthrough](examples/end-to-end-demo/README.md).

**Related projects:** [hw-agent-scaffold](https://github.com/zesun33/hw-agent-scaffold), [agentic-asic](https://github.com/zesun33/agentic-asic), [kernel-forge](https://github.com/zesun33/kernel-forge).

[Choose another project](https://github.com/zesun33/personal-projects/blob/main/GETTING_STARTED.md).
<!-- END GENERATED PROJECT GUIDE -->

> PhD candidate in Electrical Engineering at Penn State · Ex-Micron ML engineer intern · Ex-Intel graduate technical intern.
> I build MCP servers, agent skills, and CLIs that turn AI coding agents into capable hardware and ML-systems engineers.

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](./LICENSE)
[![CI](https://github.com/zesun33/hw-agent-tooling/actions/workflows/verify.yml/badge.svg)](https://github.com/zesun33/hw-agent-tooling/actions/workflows/verify.yml)
[![Standard: Strict](https://img.shields.io/badge/engineering%20standard-strict-blueviolet)](#engineering-standard)
[![Platforms: Linux-first](https://img.shields.io/badge/platforms-linux--first-lightgrey)](#verified-on)
[![Made by zesun33](https://img.shields.io/badge/maintained%20by-zesun33-0a0a0a)](https://github.com/zesun33)
[![Landscape: 100+ tools](https://img.shields.io/badge/landscape-100%2B%20tools%20surveyed-informational)](./LANDSCAPE.md)

---

## Identity

- **Name:** Md Zesun Ahmed Mia
- **Role:** PhD Candidate, Electrical Engineering, Penn State
- **Focus:** Neuromorphic computing · Compute-in-Memory (CIM) · ML accelerators · Hardware-aware ML
- **Industry:** Ex-Micron ML engineer intern (CIM-NVM pathfinding & LLM serving disaggregation) · Ex-Intel graduate technical intern (thin film process & AI process models)
- **Selected work:** [TrilinearCIM (arXiv 2604.07628)](https://arxiv.org/abs/2604.07628) · [RMAAT (ICLR 2026)](https://openreview.net/forum?id=sTkJdbVxsI)
- **Website:** [zesun33.github.io](https://zesun33.github.io)

This repository is the **landing page** for a family of open-source hardware-agent tools. Shipped items clear the engineering gates below; planned items are sequenced in [ROADMAP.md](./ROADMAP.md) and are not installable yet.

## Engineering case studies

| Study | Demonstration | Limit |
|---|---|---|
| [ASIC workflow](https://github.com/zesun33/agentic-asic) | Nominal 2 ns SKY130 counter with extracted timing and a top-level layout comparison | The 10 ns register file missed global-route timing. |
| [Hardware agents](https://github.com/zesun33/agentic-asic) | Six bounded tasks and 54 scored submissions in `benchmark/` | All three conditions tied with equivalent public observations. |
| [Spiking network](https://github.com/zesun33/lif-spiking-core) | Buffered event delivery and synchronized mesh timesteps | Higher burst throughput also raised queueing latency. |

These results describe the source repositories. Published releases can have older interfaces. In a sibling checkout of agentic-asic, run `./bin/asic audit results/sky130-counter/run.json` to inspect the preserved example.

## One-step install (`npm` vs `npx`)

| | |
| :--- | :--- |
| **npm** | Node's package installer. Puts a package in `node_modules` or globally (`npm i -g`). |
| **npx** | Runs a package once. No global install. `npx pkg` downloads (if needed) and executes. |
| **One-step** | `npx @zesun33/create-hw-agent my-asic` writes a project whose `.cursor/mcp.json` starts every MCP server with `npx -y` (for example `@zesun33/mcp-verilog`). Then `make images` pulls `ghcr.io/zesun33/{verilog,asic,fpga,spice}`. |

```bash
npx @zesun33/create-hw-agent my-asic
cd my-asic && make images && make sim
```

Packages are public on npm. MCP servers default to `ghcr.io/zesun33/{verilog,asic,fpga,spice}`.

---

## AI Agent Tools — the new family

These are agent-facing tools: MCP servers, agent skills, and CLIs that any modern coding agent or AI IDE (**Cursor**, **Windsurf**, **GitHub Copilot / OpenAI Codex**, **Claude Code**, **Google Antigravity**, **OpenCode**, **Cline**) can call via the open Model Context Protocol (MCP).

| Repo | Stack | What it does | Status |
|---|---|---|---|
| [`eda-docker-images`](https://github.com/zesun33/eda-docker-images) | Docker · Podman | Shared Verilog / SPICE / FPGA / ASIC images on public GHCR (`ghcr.io/zesun33/...`). | ✅ Shipped |
| [`eda-devcontainer`](https://github.com/zesun33/eda-devcontainer) | Dev Containers | VS Code / Cursor profiles on top of those images. | ✅ Shipped |
| [`mcp-verilog`](https://github.com/zesun33/mcp-verilog) | TypeScript · MCP | Lint, compile, simulate, VCD summaries, Verilator coverage, testbench generation. | Verified from source |
| [`hw-agent-skills`](https://github.com/zesun33/hw-agent-skills) | Markdown · Skills | 8 portable skills (rtl-reviewer, synthesis-triage, kernel-roofline, asic-flow-operator, formal-operator, signoff-operator, fpga-operator). | ✅ Shipped |
| [`mcp-cocotb`](https://github.com/zesun33/mcp-cocotb) | TypeScript · MCP | Run cocotb testbenches, collect results, and surface failing assertions. | ✅ Shipped |
| [`mcp-yosys`](https://github.com/zesun33/mcp-yosys) | TypeScript · MCP | Synthesize RTL, return cell count, hierarchy, and warnings as structured JSON. | ✅ Shipped |
| [`mcp-rtl-review`](https://github.com/zesun33/mcp-rtl-review) | TypeScript · MCP | Static RTL review (width mismatches, missing resets, blocking vs non-blocking). | ✅ Shipped |
| [`mcp-openroad`](https://github.com/zesun33/mcp-openroad) | TypeScript · MCP | Floorplan, place, CTS, PDN, route, STA (Nangate45 + Sky130). | ✅ Shipped (v0.2.4) |
| [`mcp-gds`](https://github.com/zesun33/mcp-gds) | TypeScript · MCP | GDSII stream-out, KLayout DRC smoke, Netgen LVS, Magic extraction. | ✅ Shipped |
| [`mcp-formal`](https://github.com/zesun33/mcp-formal) | TypeScript · MCP | SymbiYosys BMC/prove (smtbmc+z3) with distinct bounded and inductive verdicts. | ✅ Shipped |
| [`mcp-fpga`](https://github.com/zesun33/mcp-fpga) | TypeScript · MCP | iCE40/ECP5 synth, nextpnr P&R, bitstream packing, iceprog/openFPGALoader. | ✅ Shipped |
| [`mcp-spice`](https://github.com/zesun33/mcp-spice) | TypeScript · MCP | ngspice batch simulate + `.meas` JSON. | ✅ Shipped |
| [`hw-agent-scaffold`](https://github.com/zesun33/hw-agent-scaffold) | Node · npx | One-step: `npx @zesun33/create-hw-agent` scaffolds RTL + all MCP servers. | ✅ Shipped |
| [`kernel-forge`](https://github.com/zesun33/kernel-forge) | Python CLI · CUDA | Developer CLI with portable CUDA device selection, microbenchmarking, and modeled Roofline analysis. Measured GEMM comparisons: [results](https://github.com/zesun33/cuda-gemm-optimization/blob/main/BENCHMARKS.md). | ✅ Shipped |
| [`agentic-asic`](https://github.com/zesun33/agentic-asic) | Python CLI · MCP Client | EDA orchestration, evidence audit, fixed-clock exploration and blinded RTL repairs. The SKY130 counter has an extracted timing report and top-level LVS evidence. | Verified from source |
| [`gh-actions-for-hw`](https://github.com/zesun33/gh-actions-for-hw) | GitHub Actions | Reusable hardware CI composites on GHCR EDA images (lint, sim, cocotb, yosys, OpenROAD, ngspice). | ✅ Shipped |

Legend: 🚧 Building · 📋 Planned · ✅ Shipped · ⛔ Blocked

---

## ⚡ Quick Tour: The Autonomous Hardware Agent in Action

How the entire stack works together in closed-loop design:

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│ 1. COGNITIVE LAYER (hw-agent-skills)                                        │
│    Agent checks rtl-reviewer & verilog-testbench-writer rubrics.            │
│    Enforces: non-blocking '<=', latch prevention, $fatal assertion suites.  │
└──────────────────────────────────────┬──────────────────────────────────────┘
                                       │ generates clean RTL & testbench
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ 2. PROTOCOL BRIDGE (mcp-verilog)                                            │
│    Agent calls verilog_simulate or verilog_lint over stdio JSON-RPC.        │
│    Replaces 5,000 lines of noisy terminal output with `< 100 tokens` of JSON. │
└──────────────────────────────────────┬──────────────────────────────────────┘
                                       │ dispatches command with timeout guard
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ 3. ISOLATED RUNTIME (eda-docker-images & eda-devcontainer)                  │
│    Executes iverilog 12.0 / Verilator 5.050 inside rootless Podman.         │
│    Zero host install, zero sudo, single-user namespace compatible.          │
└─────────────────────────────────────────────────────────────────────────────┘
```

### The 3-Step Closed-Loop Execution

#### 1. Static Audit via `hw-agent-skills`

Before compiling, the agent applies the [`rtl-reviewer`](https://github.com/zesun33/hw-agent-skills/blob/main/skills/rtl-reviewer/SKILL.md) skill to detect common synthesis hazards:

```text
✔ Checked: All sequential assignments use non-blocking '<='
✔ Checked: All combinational branches cover default values (no inferred latches)
✔ Checked: Active-low asynchronous reset (rst_n) cleanly decoupled from clock
```

#### 2. Dispatched via `mcp-verilog` (`< 100` Tokens)

The agent calls `verilog_simulate` to execute the design against its self-checking testbench:

```json
{
  "method": "tools/call",
  "params": {
    "name": "verilog_simulate",
    "arguments": {
      "files": ["counter.v", "counter_tb.v"],
      "top_module": "counter_tb"
    }
  }
}
```

#### 3. Bounded Simulation inside `eda-docker-images` (318ms)

The server mounts the workspace into the `eda-docker-images` Verilog container and returns structured results:

```json
{
  "success": true,
  "exitCode": 0,
  "timedOut": false,
  "stdout": "PASS: Counter testbench completed successfully with count=5\n",
  "errors": []
}
```

---

> **See [LANDSCAPE.md](./LANDSCAPE.md)** for the full competitive analysis: 100+ tools surveyed across 14 domains — RTL, FPGA, synthesis, P&R, verification, SPICE, TCAD, device physics, neuromorphic/SNN, analog AI, architecture simulation, emerging devices (FeFET/MRAM/memristor), PCB, and quantum hardware.
>
> **Optional, deferred:** `astromorph` and `trilinearcim` (paper-linked research code) are intentionally not in this wave. They can be added later if there is a need for paper-aligned open-source software.

---

## Hardware + ML Systems

Code that demonstrates the underlying competence the agent tools sit on.

| Area | Evidence |
|---|---|
| ML accelerators / CIM | TrilinearCIM (DG-FeFET, 3-operand MAC, runtime-reprogram-free attention). |
| Efficient attention | RMAAT — astrocyte-inspired long-context transformer (ICLR 2026). |
| Hardware-aware ML | Mixed-precision, quantization, sparsity, kernel co-design experience. |
| ASIC / RTL | Verilog, SystemVerilog, synthesis, P&R, DFT, static timing (cadence + academic tools). |
| EDA | Cadence Virtuoso, HSPICE, TCAD Sentaurus, yosys, OpenROAD, Verilator, cocotb. |
| Programming | Python, CUDA, C/C++, Triton, PyTorch, TensorRT, ONNX, MATLAB, Verilog. |

---

## Existing Systems Work

The systems projects include measured implementations, unfinished exercises, and roadmap stubs. Choose based on the current artifacts below.

| Repo | Topic |
|---|---|
| [`cuda-gemm-optimization`](https://github.com/zesun33/cuda-gemm-optimization) | Five FP32 kernels compared on the RTX A5000, including register tiling and cuBLAS. |
| [`cuda-memory-benchmark`](https://github.com/zesun33/cuda-memory-benchmark) | Stride and block size study with 480 recorded copy measurements. |
| [`parallel-computing-lab`](https://github.com/zesun33/parallel-computing-lab) | Three checked OpenMP exercises covering thread creation, parallel loops and reductions. |
| [`resnet-tensorrt-bench`](https://github.com/zesun33/resnet-tensorrt-bench) | Roadmap for a future FP32/FP16/INT8 inference study; no implementation yet. |
| [`triton-flash-attention-lite`](https://github.com/zesun33/triton-flash-attention-lite) | Roadmap for tiled attention and online softmax; no kernel yet. |

---

## Research

| Venue | Paper | Year |
|---|---|---|
| ICLR | [RMAAT: Astrocyte-Inspired Memory Compression and Replay for Efficient Long-Context Transformers](https://openreview.net/forum?id=sTkJdbVxsI) | 2026 |
| arXiv | [Trilinear Compute-in-Memory Architecture for Energy-Efficient Transformer Acceleration](https://arxiv.org/abs/2604.07628) | 2026 |
| IEEE TCDS | [Delving deeper into astromorphic transformers](https://ieeexplore.ieee.org/document/10976578/) | 2025 |
| ICONS | [Neuromorphic Cybersecurity with Semi-Supervised Lifelong Learning](https://doi.org/10.1109/ICONS69015.2025.00043) | 2025 |
| MWSCAS | Toward Variation-Tolerant Ferroelectric Neural Computing | 2025 |
| Matter (Cell) | [Self-sensitizable neuromorphic device based on adaptive hydrogen gradient](https://www.cell.com/matter/fulltext/S2590-2385(24)00108-5) | 2024 |

Google Scholar: [j-zfUj8AAAAJ](https://scholar.google.com/citations?user=j-zfUj8AAAAJ)

---

## Skill Matrix

| Skill | Strongest evidence today |
|---|---|
| DevOps / EDA containers | `eda-docker-images`, `eda-devcontainer` |
| Existing systems depth | `cuda-gemm-optimization`, `cuda-memory-benchmark`, `parallel-computing-lab` |
| ML systems awareness | `triton-flash-attention-lite`, research (CIM / RMAAT) |
| Research depth | ICLR 2026, IEEE TCDS, Matter (Cell Press) |
| MCP / agent tooling (shipped) | `mcp-verilog`, `hw-agent-skills`, `agentic-asic`, nine EDA MCP servers, `npx @zesun33/create-hw-agent` |

---

## Verified On

CI for this landing page runs on `ubuntu-latest`. Container tools are verified on Linux hosts (Docker/Podman). macOS/Windows can pull the same public GHCR images — not claimed as CI-verified yet.

| Repo | Linux | macOS | Windows | Agents verified |
|---|---|---|---|---|
| `hw-agent-tooling` | ✅ (CI) | — | — | n/a |
| `eda-docker-images` | ✅ (local smokes) | —¹ | —¹ | n/a |
| `eda-devcontainer` | ✅ (local smokes) | —¹ | —¹ | n/a |
| `mcp-verilog` | ✅ (CI) | 📋 | 📋 | ✅ |
| `hw-agent-skills` | ✅ (CI) | 📋 | 📋 | ✅ |
| `mcp-cocotb` | ✅ (CI) | 📋 | 📋 | ✅ |
| `mcp-yosys` | ✅ (CI) | 📋 | 📋 | ✅ |
| `mcp-rtl-review` | ✅ (CI) | 📋 | 📋 | ✅ |
| `mcp-openroad` | ✅ (CI) | ⛔ | ⛔ | ✅ |
| `mcp-gds` | ✅ (CI) | ⛔ | ⛔ | ✅ |
| `mcp-formal` | ✅ (CI) | 📋 | 📋 | ✅ |
| `mcp-fpga` | ✅ (CI) | 📋 | 📋 | ✅ |
| `mcp-spice` | ✅ (CI) | 📋 | 📋 | ✅ |
| `hw-agent-scaffold` | ✅ (CI) | 📋 | 📋 | n/a |
| `kernel-forge` | ✅ (CI) | 📋 | 📋 | ✅ |
| `agentic-asic` | ✅ (CI) | ⛔ | ⛔ | ✅ |
| `gh-actions-for-hw` | ✅ (CI) | 📋 | 📋 | n/a |

¹ Container images may run on macOS/Windows hosts; not part of current CI.

> "Agents verified" = installed and exercised in **Claude Code, OpenCode, OpenAI Codex, and Cursor** with one happy-path and one failure-path transcript recorded in the repo.

---

## How to use this portfolio

- **Recruiters / hiring managers:** Start with the [Skill Matrix](#skill-matrix); the end-to-end demo lives in `agentic-asic` (`asic demo`, Sky130 `regfile32x32`).
- **Hardware engineers:** Use `eda-docker-images` / `eda-devcontainer` today; pull `ghcr.io/zesun33/{verilog,asic,fpga,spice}`.
- **Agent builders:** `npx @zesun33/create-hw-agent` plus `hw-agent-skills` is the install path.
- **Researchers:** See the [Research](#research) section for the papers behind the design choices.

---

## Engineering Standard

Every repo in this family ships behind the same gates. No repo goes public without clearing all of them. See [CONTRIBUTING.md](./CONTRIBUTING.md) and the per-repo `## Verification` sections.

| Gate | What it catches |
|---|---|
| Spec lock | Scope creep, ambiguous contracts |
| Static quality | Formatter, linter, type errors |
| Unit tests | Logic regressions |
| Fixture integration | Real-world toolchain mismatches |
| Packaging / install | "Works on my machine" failures |
| Protocol / contract | MCP JSON-RPC drift, schema breakage |
| Docs verification | Stale quickstarts, broken links |
| Agent integration matrix | Client-specific breakage |
| Release candidate | Last-mile regressions |
| Post-publish smoke | Tag-vs-source drift |

---

## Contact

- Email: `zesun.ahmed@psu.edu`
- Website: [zesun33.github.io](https://zesun33.github.io)
- LinkedIn: [linkedin.com/in/zesun-ahmed](https://www.linkedin.com/in/zesun-ahmed)
- ORCID: [0009-0004-3509-8455](https://orcid.org/0009-0004-3509-8455)
- Scholar: [j-zfUj8AAAAJ](https://scholar.google.com/citations?user=j-zfUj8AAAAJ)

---

## License

[Apache-2.0](./LICENSE). © 2026 Md Zesun Ahmed Mia.
