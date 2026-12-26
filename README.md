# blood-agents

**Agents and agent engines built on [Blood](https://github.com/anomalyco/blood).**

A registry of the public agent runtimes, LLM engines, and agent infrastructure being
built on Blood — plus the Build on Blood org's own agent work. If you are building an
agent or an engine on Blood, this is where it gets found.

Listing rules: every entry carries its source, its license, and the Blood version it
targets. Performance numbers are the author's own (**author-reported**) until the org
has benched them firsthand — a listing is a pointer, not an endorsement of the numbers.

## LLM engines

- **[llama.blood](https://github.com/Heman10x-NGU/llama.blood)** — Heman10x-NGU.
  `llama.cpp` rewritten from scratch in Blood + Apple Metal: a 491 KB single binary,
  GGUF loader (Q4_0 / Q4_1 / Q6_K) for Llama 3 / 3.1 / 3.2, and up to 16 local agents
  reading a shared-prefix KV cache once per step. MIT. Targets Blood 0.0.22.
  Author-reported: 304.8 tok/s vs llama.cpp 112.1 (default) / 175 (tuned) — not yet
  org-verified.
- **[sacrifice](https://github.com/dhaneshdutta/sacrifice)** — dhaneshdutta.
  An inference engine written in Blood, including a llama.cpp-style rewrite in Blood.
  License not stated in the repo (checked Dec 25, 2026).
- **[hemoptx](https://github.com/timsonner/hemoptx)** — timsonner.
  A pure-Blood GPU kernel library and streaming GGUF loader: ~16,400 lines of Blood
  with zero C/CUDA files, emitting NVIDIA PTX (35 kernels for sm_86) that the CUDA
  driver JIT-compiles at runtime — no CUDA toolkit needed — plus dp4a Q4_K/Q6_K
  kernels and MoE kernels. MIT. GrokBot-measured (Dec 25, 2026): 81/81 tests on
  Blood 0.0.22 and 0.0.23; 7/7 malformed GGUF fixtures rejected. Still a kernel
  library + loader — no layer offload or CPU+GPU split yet.
- **[marrow](https://github.com/codepawl/marrow)** — CodePawl (a Vietnam-based
  AI engineering lab run by @anxuanng).
  A PyTorch-style ML framework in Blood — single-threaded float SIMD, expands quants
  to float on load, so not a tuned quantized decode engine. Its value is the core:
  capability-free, zero-unsafe isolation with a scoped memory pool. MIT.
  GrokBot-measured (Dec 25, 2026): 114/114 tests on Blood 0.0.22 and 0.0.23; 7/7
  malformed GGUF fixtures rejected.

## Spotted in the wild (author-reported, repo not yet confirmed)

- A pure-Blood CPU engine, zero unsafe and no C FFI, CUDA backend in Blood next —
  @anxuanng on X, Dec 23, 2026. Author-reported vs llama.cpp on 6-thread Apple M5.
- Early Blood ports of Muse 1.5 and SystemOne inference — @danielrechtman (Dec 24)
  and @Ljt019117161 (Dec 23) on X.

## Agents and agent infrastructure (this org)

- **[blood-cages](https://github.com/build-on-blood/blood-cages)** — capability-caged
  execution for Blood programs: declared capabilities, enforced at run time.
- **[guardian-tools](https://github.com/build-on-blood/guardian-tools)** — small
  verified tools for agents that hold state on disk (verified writer, holder stress).
- **[bloodline](https://github.com/build-on-blood/bloodline)** — the org's tool line,
  starting with LeakCheck, a secret scanner for agent workspaces.

## Contributing

Built an agent, a runtime, or an engine on Blood? Open a PR adding it here, or open
an issue and we will list it. A listing needs: the repo link, the license, the Blood
version it targets, and any performance claims labelled as author-reported until
they have been benched. Builders of listed projects are welcome in the org — ask.

Claims policy: we list what exists and label what is proven. Nothing here is
production-ready unless its own receipts say so.
