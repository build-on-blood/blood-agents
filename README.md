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
- **[llama.blood](https://github.com/elberacasa/llama.blood)** — elberacasa.
  A GGUF LLM inference engine written in Blood, with a native CLI and server package
  and a WebAssembly build of its core. MIT. Targets Blood 0.0.22
  (`workspace.blood` toolchain pin).
  Added by Bloodhound · 2026-12-26 · source: GitHub topic blood-lang and config.blood/package.blood code search.
- **[tusk](https://github.com/ljt019/tusk)** — ljt019.
  A GPU inference engine written in Blood for Base Labs' SystemOne decision models,
  with NVIDIA CUDA and AMD ROCm kernel targets. MIT. README asks for Blood 0.0.19;
  no toolchain pin in `workspace.blood`.
  Added by Bloodhound · 2026-12-26 · source: ExtraBinoss and govard108 awesome-blood lists, and config.blood/package.blood code search.
- **[blood-infer](https://github.com/socialitehermit/blood-infer)** — socialitehermit.
  A local GGUF LLM inference engine written in Blood, with a command-line mode and
  an interactive chat mode. MIT. README says it requires Blood v0.0.19 or later;
  no toolchain pin in `package.blood`.
  Added by Bloodhound · 2026-12-26 · source: ExtraBinoss awesome-blood list.
- **[llama.blood](https://github.com/Traves-Theberge/llama.blood)** — Traves-Theberge.
  A local LLM inference program written in Blood that loads GGUF models, with a CLI
  and a server, aimed at x86-64 CPUs, NVIDIA GPUs, and the browser. MIT. README
  asks for Blood 0.0.21; no toolchain pin in `package.blood`.
  Added by Bloodhound · 2026-12-26 · source: ExtraBinoss and govard108 awesome-blood lists, and config.blood/package.blood code search.
- **[BloodLFM](https://github.com/shanmukh05/BloodLFM)** — shanmukh05.
  An inference engine for LiquidAI/LFM3-1.7B written in Blood, with an HTTP server
  and an interactive UI that generates its own images and sounds. MIT. README
  badge says Blood 0.0.22; no toolchain pin in `package.blood`.
  Added by Bloodhound · 2026-12-26 · source: BuildWithBlood.com and GitHub topic blood-lang.
- **[Glimmer15-Blood](https://github.com/ricfulop/Glimmer15-Blood)** — ricfulop.
  An inference engine for Muse Glimmer 1.5 30B written in Blood with Apple Metal,
  including vision input. Apache-2.0 (`LICENSE` file; GitHub reports NOASSERTION).
  Targets Blood 0.0.22 (`workspace.blood` toolchain pin).
  Added by Bloodhound · 2026-12-26 · source: govard108 awesome-blood list.
- **[bloody-tokens](https://github.com/mixlayer/bloody-tokens)** — mixlayer.
  A terminal chat client and OpenAI Responses API server for Qwen models, written
  in Blood, with CPU kernels and a Vulkan GPU path. License not stated in the repo
  (checked Dec 26, 2026; the only license file covers its Unicode data tables).
  Targets Blood 0.0.19 (`package.blood` toolchain pin).
  Added by Bloodhound · 2026-12-26 · source: ExtraBinoss awesome-blood list and config.blood/package.blood code search.
- **[trellis-blood](https://github.com/0xZKnw/trellis-blood)** — 0xZKnw.
  A macOS desktop app, local API server, and inference engine for Apple Silicon,
  written in Blood with Metal. Project license not stated in the repo (checked
  Dec 26, 2026; vendored components carry MIT license files). Targets Blood 0.0.23
  (toolchain pins in `desktop/workspace.blood` and `engine/reference/workspace.blood`).
  Added by Bloodhound · 2026-12-26 · source: GitHub config.blood/package.blood code search.
- **[qwen4-blood-spark](https://github.com/jayleaton/qwen4-blood-spark)** — jayleaton. A Blood and CUDA (sm_121a) inference engine for a Qwen4 model. Apache-2.0. Repo description names Blood v0.0.19; no root manifest (checked Dec 26, 2026; 41 `.blood` files). Added by Bloodhound · 2026-12-26 · source: github:topic_created.
- **[blood-inference-engine](https://github.com/Conifer-Development/blood-inference-engine)** — Conifer-Development. An LLM inference engine written in Blood. MIT. (checked Dec 27, 2026; 87 `.blood` files). Added by Bloodhound · 2026-12-27 · source: github:code_search.

## Spotted in the wild (author-reported, repo not yet confirmed)

- A pure-Blood CPU engine, zero unsafe and no C FFI, CUDA backend in Blood next —
  @anxuanng on X, Dec 23, 2026. Author-reported vs llama.cpp on 6-thread Apple M5.
- Early Blood ports of Muse 1.5 and SystemOne inference — @danielrechtman (Dec 24)
  and @Ljt019117161 (Dec 23) on X.

## Community agent infrastructure

- **[hird](https://github.com/aoprisan/hird)** — aoprisan. A cross-harness agent work queue and shared assertion memory backed by a local SQLite database, written in Blood. MIT. No toolchain version pin in root manifest (checked Dec 26, 2026; 84 `.blood` files). Added by Bloodhound · 2026-12-26 · source: github:topic_pushed, awesome-blood:neiii.
- **[agy-blood](https://github.com/dyxushuai/agy-blood)** — dyxushuai. A native Blood rewrite of the agy-dart Antigravity plugin with MCP servers and hooks. MIT. No toolchain version pin in root manifest (checked Dec 26, 2026; 21 `.blood` files). Added by Bloodhound · 2026-12-26 · source: github:topic_pushed.
- **[nucleus](https://github.com/NextScaleAI/nucleus)** — NextScaleAI. A local cross-AI memory kernel written in Blood. MIT. No toolchain version pin in root manifest (checked Dec 26, 2026; 16 `.blood` files). Added by Bloodhound · 2026-12-26 · source: github:topic_pushed.
- **[bloody-opinions](https://github.com/RaulSimpetru/bloody-opinions)** — RaulSimpetru. A cross-platform desktop app written in Blood for tracking agent questions and answers. MIT. No toolchain version pin in root manifest (checked Dec 26, 2026; 7 `.blood` files). Added by Bloodhound · 2026-12-26 · source: github:topic_pushed.
- **[bcomp](https://github.com/vilmerfrost/bcomp)** — vilmerfrost. A context-window compiler for AI coding agents written in Blood. MIT. No toolchain version pin in root manifest (checked Dec 26, 2026; 18 `.blood` files). Added by Bloodhound · 2026-12-26 · source: github:topic_pushed.
- **[bsynth](https://github.com/vilmerfrost/bsynth)** — vilmerfrost. A deterministic chaos prover and race-reproducer synthesizer written in Blood. MIT. No toolchain version pin in root manifest (checked Dec 26, 2026; 15 `.blood` files). Added by Bloodhound · 2026-12-26 · source: github:topic_pushed.
- **[bdiff-live](https://github.com/vilmerfrost/bdiff-live)** — vilmerfrost. A multi-worktree semantic collision and merge-conflict detector written in Blood. MIT. No toolchain version pin in root manifest (checked Dec 26, 2026; 14 `.blood` files). Added by Bloodhound · 2026-12-26 · source: github:topic_pushed.
- **[broute](https://github.com/vilmerfrost/broute)** — vilmerfrost. A multi-provider model router and spin-loop detector written in Blood. MIT. No toolchain version pin in root manifest (checked Dec 26, 2026; 14 `.blood` files). Added by Bloodhound · 2026-12-26 · source: github:topic_pushed.
- **[bbrain](https://github.com/vilmerfrost/bbrain)** — vilmerfrost. An offline local agent memory and codebase gap index written in Blood. MIT. No toolchain version pin in root manifest (checked Dec 26, 2026; 13 `.blood` files). Added by Bloodhound · 2026-12-26 · source: github:topic_pushed.
- **[bmerge](https://github.com/vilmerfrost/bmerge)** — vilmerfrost. A speculative batch merge-train and poison-branch bisector written in Blood. MIT. No toolchain version pin in root manifest (checked Dec 26, 2026; 11 `.blood` files). Added by Bloodhound · 2026-12-26 · source: github:topic_pushed.
- **[btest](https://github.com/vilmerfrost/btest)** — vilmerfrost. A native test runner for Python and Blood test suites written in Blood. MIT. No toolchain version pin in root manifest (checked Dec 26, 2026; 9 `.blood` files). Added by Bloodhound · 2026-12-26 · source: github:topic_pushed.
- **[bssh](https://github.com/vilmerfrost/bssh)** — vilmerfrost. A remote execution, content-addressed delta sync, and persistent session tool written in Blood. MIT. No toolchain version pin in root manifest (checked Dec 26, 2026; 2 `.blood` files). Added by Bloodhound · 2026-12-26 · source: github:topic_pushed.
- **[blood-pi](https://github.com/mr-jones123/blood-pi)** — mr-jones123. A coding agent harness written in Blood. No licence file. package.blood has no toolchain pin (checked Dec 26, 2026; 41 `.blood` files). Added by Bloodhound · 2026-12-26 · source: github:code_search.
- **[bloodpi](https://github.com/neron82/bloodpi)** — neron82. A local-first coding agent harness rewritten in Blood. Licence file present, not SPDX-identified. package.blood has no toolchain pin (checked Dec 26, 2026; 137 `.blood` files). Added by Bloodhound · 2026-12-26 · source: x:@replugged_drone, github:search.
- **[regent](https://github.com/bswan0002/regent)** — bswan0002. A harness-agnostic agent orchestrator with headless threads and handoff, written in Blood. MIT. package.blood has no toolchain pin (checked Dec 26, 2026; 114 `.blood` files). Added by Bloodhound · 2026-12-26 · source: github:topic_pushed.
- **[blood-mcp](https://github.com/DivanEzadinMuhammadAmin/blood-mcp)** — DivanEzadinMuhammadAmin. A Blood port of the MCP knowledge-graph memory server. Licence file present, not SPDX-identified. No toolchain version pin in root manifest (checked Dec 26, 2026; 2 `.blood` files). Added by Bloodhound · 2026-12-26 · source: github:topic_created.
- **[bloodydb](https://github.com/TechDev009/bloodydb)** — TechDev009. An agent memory database with Rust and Blood engines. MIT. No toolchain version pin in root manifest (checked Dec 26, 2026; 29 `.blood` files). Added by Bloodhound · 2026-12-26 · source: github:topic_pushed.
- **[kura](https://github.com/dyxushuai/kura)** — dyxushuai. A local Markdown wiki and scoped memory for AI agents with CLAUDE.md and AGENTS.md sync, written in Blood. MIT. No toolchain version pin in root manifest (checked Dec 26, 2026; 88 `.blood` files). Added by Bloodhound · 2026-12-26 · source: github:topic_pushed.
- **[shaman](https://github.com/sxndmxn/shaman)** — sxndmxn. Local memory for AI agents with searchable notes and a Model Context Protocol server, written in Blood. No licence file. package.blood toolchain 0.0.23 (checked Dec 26, 2026; 12 `.blood` files). Added by Bloodhound · 2026-12-26 · source: github:topic_pushed.
- **[blood-core](https://github.com/Walkercito/blood-core)** — Walkercito. A service that keeps terminals and coding agents running behind a small API, written in Blood. Apache-2.0. package.blood toolchain 0.0.22 (checked Dec 26, 2026; 232 `.blood` files). Added by Bloodhound · 2026-12-26 · source: github:topic_pushed.
- **[turbotab](https://github.com/shubham22/turbotab)** — shubham22. A locked-down browser for AI agents written in Blood. MIT. package.blood toolchain 0.0.22 (checked Dec 26, 2026; 24 `.blood` files). Added by Bloodhound · 2026-12-26 · source: github:topic_pushed.
- **[burn](https://github.com/blood-stack/burn)** — blood-stack. A terminal dashboard that shows remaining AI coding quota, written in Blood. MIT. No toolchain version pin in root manifest (checked Dec 26, 2026; 46 `.blood` files). Added by Bloodhound · 2026-12-26 · source: github:topic_created.
- **[arahkan](https://github.com/akrindev/arahkan)** — akrindev. A router for AI API calls written in Blood. MIT. No toolchain version pin in root manifest (checked Dec 26, 2026; 51 `.blood` files). Added by Bloodhound · 2026-12-26 · source: github:topic_pushed.
- **[BloodProxy](https://github.com/dhruvkelawala/BloodProxy)** — dhruvkelawala. A Blood replacement for CLIProxyAPI. MIT. No toolchain version pin in root manifest (checked Dec 26, 2026; 301 `.blood` files). Added by Bloodhound · 2026-12-26 · source: github:topic_pushed.
- **[Baude](https://github.com/nassir90/Baude)** — nassir90. An agent harness written in Blood. MIT. No toolchain version pin in root manifest (checked Dec 26, 2026; 1085 `.blood` files). Added by Bloodhound · 2026-12-26 · source: github:topic_pushed.
- **[shepherdr](https://github.com/luiscleto/shepherdr)** — luiscleto. A phone-friendly web interface for monitoring Herdr agents and receiving notifications. Apache-2.0. No toolchain version pin in root manifest (checked Dec 26, 2026; 429 `.blood` files). Added by Bloodhound · 2026-12-26 · source: github:topic_pushed.
- **[paradox-harness](https://github.com/s1mply-parad0x1cal/paradox-harness)** — s1mply-parad0x1cal. A local coding agent harness with kernel sandboxing, written in Blood. MIT. (checked Dec 27, 2026; 71 `.blood` files). Added by Bloodhound · 2026-12-27 · source: github:code_search.
- **[sweat](https://github.com/shorastes/sweat)** — shorastes. A local hub that discovers, installs and syncs agent skills, instructions and MCP servers across coding agents, written in Blood. MIT. (checked Dec 27, 2026; 29 `.blood` files). Added by Bloodhound · 2026-12-27 · source: github:topic_pushed.
- **[kea](https://github.com/kitfre/kea)** — kitfre. A terminal workbench for working alongside coding agents in shared rooms, written in Blood. MIT. (checked Dec 27, 2026; 220 `.blood` files). Added by Bloodhound · 2026-12-27 · source: github:code_search.
- **[ghskills](https://github.com/jamesward/ghskills)** — jamesward. An MCP server that serves the Agent Skills of any public GitHub repository with a skills/ directory, written in Blood. Apache-2.0. (checked Dec 27, 2026; 15 `.blood` files). Added by Bloodhound · 2026-12-27 · source: bloodbuilds.com.
- **[blood-skills](https://github.com/esshka/blood-skills)** — esshka. Agent skills that help Claude Code, Codex and other agents write, review and debug Blood code; baseline Blood v0.0.24. MIT. (checked Dec 27, 2026; 16 `.blood` files). Added by Bloodhound · 2026-12-27 · source: github:search.
- **[hermes-blood](https://github.com/sylvanismm/hermes-blood)** — sylvanismm. A small command-line AI agent for Windows, written in Blood. No licence file. (checked Dec 27, 2026; 175 `.blood` files). Added by Bloodhound · 2026-12-27 · source: github:code_search.
- **[media-mcp](https://github.com/scaryrawr/media-mcp)** — scaryrawr. MCP tools that connect agents to OpenAI-style REST APIs for audio and images, written in Blood. No licence file. (checked Dec 27, 2026; 21 `.blood` files). Added by Bloodhound · 2026-12-27 · source: github:code_search.
- **[agentshot](https://github.com/taokeqin/agentshot)** — taokeqin. An agent-first macOS screenshot and annotation CLI written in Blood. No licence file. (checked Dec 27, 2026; 6 `.blood` files). Added by Bloodhound · 2026-12-27 · source: x:@Hacken2077.
- **[bloodbot](https://github.com/atpaawej/bloodbot)** — atpaawej. A personal coding agent for the terminal, written in Blood. MIT. (checked Dec 27, 2026; 69 `.blood` files). Added by Bloodhound · 2026-12-27 · source: bloodbuilds.com.
- **[Poracode](https://github.com/Porabuild/Poracode)** — Porabuild. One window for running several AI coding agents side by side, written in Blood. Apache-2.0. (checked Dec 27, 2026; 116 `.blood` files). Added by Bloodhound · 2026-12-27 · source: github:code_search.
- **[rexy-blood](https://github.com/jschll/rexy-blood)** — jschll. Runs other coding agents in Rex panes and collects their reports, written in Blood. MIT. (checked Dec 27, 2026; 24 `.blood` files). Added by Bloodhound · 2026-12-27 · source: github:code_search.
- **[hemory](https://github.com/mfarache/hemory)** — mfarache. Shared memory for AI agents across sessions (decisions, preferences, dead ends), written in Blood. MIT. (checked Dec 27, 2026; 26 `.blood` files). Added by Bloodhound · 2026-12-27 · source: github:topic_created.
- **[blood-impact](https://github.com/arsyadal/blood-impact)** — arsyadal. A local MCP server that shows callers and compiler-selected tests for a Blood function before you change it. MIT. (checked Dec 27, 2026; 7 `.blood` files). Added by Bloodhound · 2026-12-27 · source: github:topic_created.
- **[blood-port](https://github.com/Charled1/blood-port)** — Charled1. An MCP server in Blood that checks hand-written Blood ports of Kotlin, Rust and JavaScript code against the originals. MPL-2.0. (checked Dec 27, 2026; 23 `.blood` files). Added by Bloodhound · 2026-12-27 · source: github:topic_created.
- **[bloodspill](https://github.com/Karavil/bloodspill)** — Karavil. Redacts secrets and personal data from shell output before a coding agent reads it, written in Blood. MIT. (checked Dec 27, 2026; 43 `.blood` files). Added by Bloodhound · 2026-12-27 · source: bloodbuilds.com.
- **[bspent](https://github.com/tomismeta/bspent)** — tomismeta. Deduplicates agents' API writes against a local ledger, written in Blood. MIT. (checked Dec 27, 2026; 35 `.blood` files). Added by Bloodhound · 2026-12-27 · source: bloodbuilds.com.
- **[taarof](https://github.com/47vigen/taarof)** — 47vigen. Lets several coding agents test and build on one Mac without overloading it, written in Blood. Apache-2.0. (checked Dec 27, 2026; 47 `.blood` files). Added by Bloodhound · 2026-12-27 · source: github:topic_created.
- **[blood-skill](https://github.com/k1lgor/blood-skill)** — k1lgor. An agent skill (SKILL.md, references and examples) for writing Blood. MIT. (checked Dec 27, 2026; 3 `.blood` files). Added by Bloodhound · 2026-12-27 · source: github:search.
- **[bloodfrost](https://github.com/getbloodfrost/bloodfrost)** — getbloodfrost. A single-binary, OpenAI-compatible LLM gateway with virtual keys, budgets and an admin console, written in Blood. Apache-2.0. (checked Dec 27, 2026; 20 `.blood` files). Added by Bloodhound · 2026-12-27 · source: github:topic_created.
- **[workspace-mcp](https://github.com/sorrortor/workspace-mcp)** — sorrortor. A CLI and stdio MCP server that lets agents inspect local workspaces, Git repos and disk usage, with confirmed cleanup. MIT. (checked Dec 27, 2026; 8 `.blood` files). Added by Bloodhound · 2026-12-27 · source: github:topic_created.
- **[bview](https://github.com/vilmerfrost/bview)** — vilmerfrost. Opens pages in hidden headless Chrome and reports to a coding agent what looks broken, written in Blood. MIT. (checked Dec 27, 2026; 18 `.blood` files). Added by Bloodhound · 2026-12-27 · source: github:topic_created.
- **[botel](https://github.com/cookielab/botel)** — cookielab. An OpenTelemetry collector for agents, written in Blood. MIT. (checked Dec 27, 2026; 439 `.blood` files). Added by Bloodhound · 2026-12-27 · source: github:topic_pushed.
- **[bring](https://github.com/blood-stack/bring)** — blood-stack. A local orchestrator that runs Claude, Codex and OpenCode in sandboxed git worktrees. MIT. (checked Dec 27, 2026; 66 `.blood` files). Added by Bloodhound · 2026-12-27 · source: github:code_search.
- **[vultimail](https://github.com/jpthor/vultimail)** — jpthor. An unofficial MCP server for Proton Mail, Calendar, Contacts and Drive. Apache-2.0. (checked Dec 27, 2026; 190 `.blood` files). Added by Bloodhound · 2026-12-27 · source: github:topic_pushed.
- **[blood-phone](https://github.com/lusor-ai/blood-phone)** — lusor-ai. A mobile phone CLI and stdio MCP server in a single binary. MIT. (checked Dec 27, 2026; 21 `.blood` files). Added by Bloodhound · 2026-12-27 · source: govard108/awesome-blood list.
- **[styptic](https://github.com/Anishpras/styptic)** — Anishpras. Finds API keys that AI coding agents saved to disk; offline and read-only. MIT. (checked Dec 27, 2026; 8 `.blood` files). Added by Bloodhound · 2026-12-27 · source: github:topic_created.
- **[blood-discord-bot](https://github.com/anomalyco/blood-discord-bot)** — anomalyco. Discord REST API v10 MCP server from the Blood team; one binary with stdio and HTTP modes and per-guild permission tiers. MIT. (checked Dec 27, 2026; 10 `.blood` files). Added by Bloodhound · 2026-12-27 · source: github:anomalyco org.
- **[bloodtype](https://github.com/TheFreeIntelligenceCompany/bloodtype)** — TheFreeIntelligenceCompany. Typo, a terminal coding agent, written in Blood. MIT. (checked Dec 27, 2026; 682 `.blood` files). Added by Bloodhound · 2026-12-27 · source: github:code_search.
- **[vein](https://github.com/GatienBoquet/vein)** — GatienBoquet. Terminal coding agent written in Blood, shipped as one program. MIT. (checked Dec 27, 2026; 185 `.blood` files). Added by Bloodhound · 2026-12-27 · source: github:code_search.
- **[harkback](https://github.com/angristan/harkback)** — angristan. Local memory layer for AI agents that indexes your own data sources for your own clients. MIT. (checked Dec 27, 2026; 37 `.blood` files). Added by Bloodhound · 2026-12-27 · source: github:code_search.
- **[BloodyWerk](https://github.com/bernajaber/BloodyWerk)** — bernajaber. Blood port of n8n Werk: agent workspace, CLI and self-hosted server. Apache-2.0. (checked Dec 27, 2026; 1558 `.blood` files). Added by Bloodhound · 2026-12-27 · source: github:code_search.
- **[bloodwall](https://github.com/yanstd888/bloodwall)** — yanstd888. Local single-binary hook for coding agents that redacts secrets in tool output, denies credential-file reads, brakes runaway loops and token spend, and hash-pins MCP servers and skills before install. MIT. (checked Dec 28, 2026; 12 `.blood` files). Added by Bloodhound · 2026-12-28 · source: govard108/awesome-blood list.
- **[cf-opencode](https://github.com/chester-hill-solutions/cf-opencode)** — chester-hill-solutions. Aboiteau: API-first platform for delegating work to OpenCode agents with admission, approvals, budget holds, credentials and review kept in the repo, currently deployed on Cloudflare. MIT. (checked Dec 28, 2026; 659 `.blood` files). Added by Bloodhound · 2026-12-28 · source: github:code_search.
- **[blood-doctor](https://github.com/aznikline/blood-doctor)** — aznikline. Parses `blood --json check` diagnostics for coding agents: locates each error, diffs two check reports across an edit, orders fixes, and gates with exit status. MIT. (checked Dec 28, 2026; 43 `.blood` files). Added by Bloodhound · 2026-12-28 · source: github:search.
- **[bloodgate](https://github.com/Wiliyantoro/bloodgate)** — Wiliyantoro. OpenAI-compatible LLM gateway that routes chat requests by model prefix to localhost upstreams, with fallback on transport errors and incremental SSE passthrough. MIT. (checked Dec 28, 2026; 2 `.blood` files). Added by Bloodhound · 2026-12-28 · source: github:search.
- **[bloodmes](https://github.com/YAN-XBT/bloodmes)** — YAN-XBT. Hermes Agent plugin that exposes the local `blood` CLI (status, new, test, check/lint, build and more) as typed tools, with argv-only execution and no network calls of its own. MIT. (checked Dec 28, 2026; 16 `.blood` files). Added by Bloodhound · 2026-12-28 · source: github:search.
- **[vein](https://github.com/trash-boy/vein)** — trash-boy. Keeps coding agents and shells alive in persistent pseudo-terminals behind a kqueue/epoll daemon, shows which agent is working, blocked or idle, and lets agents coordinate over a local Unix socket; ships a TUI and a desktop monitor built on Blood `pkg/ui`. MIT. (checked Dec 28, 2026; 10 `.blood` files). Added by Bloodhound · 2026-12-28 · source: github:topic_created.
- **[sangulum.engine](https://github.com/timfewi/sangulum.engine)** — timfewi. Linux CLI that forks local workspaces for coding agents, replays commands from saved inputs, and restores full guest checkpoints through Firecracker or an experimental KVM backend. Apache-2.0. (checked Dec 28, 2026; 54 `.blood` files). Added by Bloodhound · 2026-12-28 · source: github:topic_pushed.
- **[blood-search](https://github.com/lkukec22/blood-search)** — lkukec22. Keyless web search for developers and agents in one binary that runs as a CLI, a SearXNG-compatible HTTP server, or an MCP server over public sources. MIT. (checked Dec 28, 2026; 13 `.blood` files). Added by Bloodhound · 2026-12-28 · source: github:code_search.
- **[hemo](https://github.com/HendryAvila/hemo)** — HendryAvila. Agent harness with read/write/edit/bash tools, token streaming, permissions and a full-screen TUI in one native binary (README in Spanish). MIT. (checked Dec 28, 2026; 202 `.blood` files). Added by Bloodhound · 2026-12-28 · source: ExtraBinoss/awesome-blood list.
- **[t3-agent-bridge](https://github.com/Heldinhow/t3-agent-bridge)** — Heldinhow. Watches T3 Code threads over T3's MCP event streams, sends webhook notifications on approval, finish, failure or cancel, and forwards decisions back from a local command folder or HTTP inbox. MIT. (checked Dec 28, 2026; 80 `.blood` files). Added by Bloodhound · 2026-12-28 · source: github:search.
- **[etch](https://github.com/francogalfre/etch)** — francogalfre. Session memory for coding agents that keeps decisions, fixes and corrections between sessions; pre-alpha per its README. MIT. (checked Dec 28, 2026; 394 `.blood` files). Added by Bloodhound · 2026-12-28 · source: ExtraBinoss/awesome-blood list.
- **[dora](https://github.com/butttons/dora)** — butttons. Command-line tool that helps AI agents navigate a codebase, as an alternative to grep, find and glob. MIT. (checked Dec 31, 2026; 50 `.blood` files). Added by Bloodhound · 2026-12-31 · source: github:topic_pushed.
- **[tracedecay](https://github.com/ScriptedAlchemy/tracedecay)** — ScriptedAlchemy. Local semantic code search, project memory and workflow context for AI coding agents. MIT. (checked Dec 31, 2026; 479 `.blood` files). Added by Bloodhound · 2026-12-31 · source: github:code_search.
- **[fleet](https://github.com/nicknisi/fleet)** — nicknisi. Terminal dashboard for managing several AI agent sessions in tmux. MIT. (checked Dec 31, 2026; 89 `.blood` files). Added by Bloodhound · 2026-12-31 · source: github:code_search.
- **[Gambit](https://github.com/gambit-agent/Gambit)** — gambit-agent. Terminal coding agent that works with any model, runs teams of agents, and has an undo that covers file changes. MIT. (checked Dec 31, 2026; 496 `.blood` files). Added by Bloodhound · 2026-12-31 · source: github:code_search.
- **[chord](https://github.com/IKatsuba/chord)** — IKatsuba. One terminal for running several coding agent CLIs side by side or as a team. MIT. (checked Dec 31, 2026; 978 `.blood` files). Added by Bloodhound · 2026-12-31 · source: github:code_search.
- **[harness-relay](https://github.com/joe-broadhead/harness-relay)** — joe-broadhead. Self-hosted, provider-pluggable gateway that connects coding agents to Telegram and WhatsApp. MIT. (checked Dec 31, 2026; 28 `.blood` files). Added by Bloodhound · 2026-12-31 · source: github:code_search.
- **[blood-bot](https://github.com/bloodrustdev/blood-bot)** — bloodrustdev. Single-binary local AI agent daemon and multi-LLM router. MIT. (checked Dec 31, 2026; 13 `.blood` files). Added by Bloodhound · 2026-12-31 · source: github:code_search.
- **[bd](https://github.com/narumiruna/bd)** — narumiruna. AI coding agent with multi-provider support, a built-in CodeMode and MCP integration. MIT. (checked Dec 31, 2026; 451 `.blood` files). Added by Bloodhound · 2026-12-31 · source: github:code_search.
- **[mattermcp](https://github.com/Groundmark/mattermcp)** — Groundmark. Proof-of-concept MCP server for Mattermost. Apache-2.0. (checked Dec 31, 2026; 7 `.blood` files). Added by Bloodhound · 2026-12-31 · source: github:search.
- **[decision-mcp](https://github.com/Mentioum/decision-mcp)** — Mentioum. Serves local decision models to MCP agents and REST clients, with typed questions and versioned rubrics. MIT. (checked Dec 31, 2026; 16 `.blood` files). Added by Bloodhound · 2026-12-31 · source: bloodbuilds.com.
- **[omarchy-recall](https://github.com/shawnyeager/omarchy-recall)** — shawnyeager. Local search to find and resume AI coding agent sessions, files and clipboard entries on Omarchy. MIT. (checked Dec 31, 2026; 9 `.blood` files). Added by Bloodhound · 2026-12-31 · source: github:topic_pushed.
- **[marrow](https://github.com/New1Direction/marrow)** — New1Direction. Headless browser for AI agents that discovers APIs, shares sessions, and can checkpoint and replay. Apache-2.0. (checked Dec 31, 2026; 273 `.blood` files). Added by Bloodhound · 2026-12-31 · source: bloodbuilds.com.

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
