<p align="center">
  <a href="https://portfolio-zd17.vercel.app"><img src="./assets/portfolio.svg" width="100%" alt="Play zd17z’s portfolio. SDET · Test automation &amp; QA"></a>
</p>

<p align="center">I design test systems. I’ve validated 100+&nbsp;pre‑production&nbsp;builds.</p>

<p align="center">
  <a href="https://github.com/zd17z/server-test-tracker"><picture>
    <source media="(max-width: 1023px)" srcset="./assets/tracker-compact.svg">
    <img src="./assets/tracker.svg" alt="Server Test Tracker. Servers would fail a test and just sit there. So I built a tracker. All 3 shifts picked it up. Test pass yield rose by about 25 percentage points.">
  </picture></a><br>
  <a href="https://github.com/zd17z/multi-model-agentic-architecture-overview"><img
    src="./assets/multi-model.svg" alt="Multi-Model Agentic Architecture. 44 releases in 9 days with zero rollbacks. 72.5% of bugs caught before release."></a><a
    href="https://github.com/zd17z/ai-vengers-overview"><img
    src="./assets/ai-vengers.svg" alt="ai-vengers. How I design workflows for AI agents and decide where each tool fits."></a><br>
  <a href="https://github.com/zd17z/cafai"><img
    src="./assets/caf-ai.svg" alt="CAF-ai. I designed a system that matches your project with the best tools. Describe what you’re building. No need to know them first."></a><a
    href="https://github.com/zd17z/portfolio-zd17z"><img
    src="./assets/rift.svg" alt="Portfolio Rift. An interactive 3D portfolio you can play. Custom lightweight renderer, no game engine. Rust · WebAssembly · WebGL2"></a>
</p>

<details>
<summary><strong>What I test and how</strong></summary>

I run automated tests and check for regressions before hardware and software go into production. I caught one issue early that would’ve hit hundreds of units. The firmware didn’t match the standard operating procedure (SOP).

With **Multi-Model Agentic Architecture**, I run up to 10 AI agents at once and keep them isolated. Before every merge, I require an independent check from a different model. I also built in human approval gates.

I caught 72.5% of bugs before release, including race conditions and buffer overflows.

I run 227 automated tests, including headless browser tests. Checks went from 4 minutes to 1 minute 15 seconds. I estimate my workflow is 90% more efficient.

I built the LLM tests for **CAF-ai** around fixtures so I can rerun the same cases. I track precision@3, capability recall@5, p95 latency and cost.

CAF-ai also has 116 browser checks and 8 accessibility checks. For **Portfolio Rift**, I run the browser tests at desktop and phone sizes.

</details>
