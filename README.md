<!-- Visuals: original SVGs in assets/. Rebuild with python3 scripts/build_visuals.py. -->
<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="assets/hero-mobile-dark.svg">
  <source media="(max-width: 640px)" srcset="assets/hero-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" width="100%" alt="Heggria — Work that outlives the chat. An animated workflow schematic: branch, verify, hold, replay.">
</picture>

<p align="center">
  <b>Core developer at <a href="https://github.com/nexu-io/open-design">OpenDesign</a></b> · AI-native engineer · Shanghai<br>
  I ship with a fleet of coding agents — Claude Code, Codex and Antigravity in parallel — and merge on evidence, not trust.
</p>

<p align="center">
  <a href="#how-i-work"><b>How I work ↗</b></a> &nbsp;&nbsp; / &nbsp;&nbsp;
  <a href="#selected-work"><b>Work ↗</b></a> &nbsp;&nbsp; / &nbsp;&nbsp;
  <a href="https://heggria.github.io/writing/"><b>Writing ↗</b></a> &nbsp;&nbsp; / &nbsp;&nbsp;
  <a href="#lets-build-something"><b>Collaborate ↗</b></a>
</p>

## How I work

I don't use AI as a copilot. I run a small organisation of agents and spend my time on the decisions they can't make.

- **A fleet, not an assistant.** Claude Code, Codex and Antigravity work side by side, each in its own git worktree. One brief format and one report format, whichever vendor runs it.
- **Evidence over trust.** Deterministic checks go first, then a model from a *different* vendor reviews the diff. Every pass becomes a receipt bound to a commit SHA, and a release train merges only green units — so `main` stays green while several agents write to it.
- **Woken by events, not by me.** Pull requests, CI, reviews, tickets and chat feed a single fact log; rules decide when an agent should pick the work back up. Polling is the job I automate away first.
- **Memory with a lifecycle.** Every agent on every machine shares one memory, and each note carries a verified date, an expiry and the device it applies to.
- **Agents run my infrastructure too.** A Mac mini is my personal cloud — push-to-deploy, tunnels, encrypted secrets and external alerts, maintained mostly by agents.

<sub>Scale check: in one 14-day window I ran 640 agent sessions, more than half of them started by other agents. Driving agents by hand tops out around two billion tokens a day for one person — which is why I automate the driving.</sub>

## Selected work

  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/opendesign-dark.svg">
    <img src="assets/opendesign-light.svg" width="100%" alt="01 — OpenDesign. Core developer. Conceptual illustration.">
  </picture>

**OpenDesign · Core developer**<br>
The open-source, local-first AI design agent workspace — 110k+ stars on GitHub. I'm one of its core developers on the platform side: sign-in and authorization across web, desktop and mobile, the desktop client, and how coding agents plug into the product.

[Explore OpenDesign ↗](https://github.com/nexu-io/open-design) · [OpenMotion](https://github.com/nexu-io/openmotion) · [OpenGame](https://github.com/nexu-io/opengame)

<br>

  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/taskflow-dark.svg">
    <img src="assets/taskflow-light.svg" width="100%" alt="02 — taskflow. Agent workflows. Make the run inspectable.">
  </picture>

**taskflow · Creator & maintainer**<br>
Declarative workflows for coding agents. Verify the graph, inspect what happened, replay the trace, and recompute what changed.

[Explore the code ↗](https://github.com/heggria/taskflow) · [Read the docs](https://heggria.github.io/taskflow/) · [Try an example](https://github.com/heggria/taskflow/tree/main/examples)

<sub>v1.0 · MIT · [CI](https://github.com/heggria/taskflow/actions/workflows/ci.yml) · [Host support & limits](https://github.com/heggria/taskflow/blob/main/conformance/workspace/host-support-baseline.json)</sub>

## Fresh from the workbench

<sub>Recent public releases and writing. Dates show publication, not profile refreshes. Writing is in Chinese.</sub>

**Releases**
<!-- releases:start -->
- `2026-10-10` [taskflow v1.0.0](https://github.com/heggria/taskflow/releases/tag/v1.0.0)
- `2026-08-20` [taskflow v0.3.0-beta.1.2](https://github.com/heggria/taskflow/releases/tag/v0.3.0-beta.1.2) · prerelease
<!-- releases:end -->

**Writing**
<!-- writing:start -->
- `2026-10-10` [未来 AI 竞争，什么东西最值钱？](https://heggria.github.io/writing/ai-competition-what-is-valuable/)
- `2026-10-09` [Agent 卡住了，重启为什么不一定管用？](https://heggria.github.io/writing/agent-waiting-for-tool-result/)
<!-- writing:end -->

[All releases](https://github.com/heggria/taskflow/releases) · [All writing](https://heggria.github.io/writing/) · [RSS](https://heggria.github.io/rss.xml)

## Let's build something

Interested in **agent orchestration, incremental computation, or making runs auditable**? Bring a reproducible workflow, a host integration fix, or a small example we can ship together.

[Start with an issue](https://github.com/heggria/taskflow/issues) · [Contribution guide](https://github.com/heggria/taskflow/blob/main/CONTRIBUTING.md) · [Email](mailto:bshengtao@gmail.com)

<details>
<summary><b>Under the hood — a real run &amp; honest boundaries</b></summary>

The header is an animated schematic. This is a recorded Pi run from my existing profile:

```text
⊗ taskflow self-improve  6/7 · blocked · $0.095
    ✓ discover            agent
  ┌ ✓ write-runner-tests  agent
  ├ ✓ write-store-tests   agent
  ├ ✓ write-agents-tests  agent
  └ ✓ fix-stability       agent
    ✓ verify              gate    BLOCK 3 type errors in test files
    ⊘ report              reduce  skipped · Gate blocked
```

The verification gate stopped downstream work. The trace explains why.

The published Trusted Effects beta describes declared filesystem effects and ledger-backed explanations. **Beta, not GA or an OS sandbox.** Adapter availability is separate from verified host enforcement: read the [support baseline](https://github.com/heggria/taskflow/blob/main/conformance/workspace/host-support-baseline.json) and [security boundaries](https://github.com/heggria/taskflow#security-boundaries-we-state-plainly).

</details>

<details>
<summary><b>Notes, side projects &amp; why I build this way</b></summary>

Getting something to run once is only the beginning. I want the next person — including future me — to understand what happened and make the next run cheaper.

**Evidence outlives confidence. Constraints give a tool its character.**

- [Work should outlive chat](https://heggria.github.io/writing/work-should-outlive-chat/)
- [Trust comes from boundaries](https://heggria.github.io/writing/trust-comes-from-boundaries/)
- [Small tools, sharp edges](https://heggria.github.io/writing/small-tools-sharp-edges/)
- **Hermit** — my private, personal daily driver for governed long-running work.
- **cli-lab** — private CLI experiments.

[Personal site](https://heggria.github.io/) · [Bilibili](https://space.bilibili.com/20296120)

</details>

---

<p align="center"><sub>Made to be understood. Built to be revisited.<br>Original SVG studies · light / dark · reduced-motion aware</sub></p>
