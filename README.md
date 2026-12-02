<!-- Visuals: original SVGs in assets/. Rebuild with python3 scripts/build_visuals.py. -->
<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="assets/hero-mobile-dark.svg">
  <source media="(max-width: 640px)" srcset="assets/hero-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" width="100%" alt="Hi, I'm Heggria. I write code with my AI teammates. An animated schematic: a change branches, pauses at a check, and can be replayed.">
</picture>

<p align="center">
  I live in Shanghai and I'm one of the core developers of <a href="https://github.com/nexu-io/open-design"><b>OpenDesign</b></a>.<br>
  Most days I work alongside a few AI teammates — Claude Code, Codex and Antigravity.<br>
  They write the code and check each other's work. I make the calls, and I catch what slips through.
</p>

<p align="center">
  <a href="#how-i-work"><b>How I work ↗</b></a> &nbsp;&nbsp; / &nbsp;&nbsp;
  <a href="#selected-work"><b>Work ↗</b></a> &nbsp;&nbsp; / &nbsp;&nbsp;
  <a href="https://heggria.github.io/writing/"><b>Writing ↗</b></a> &nbsp;&nbsp; / &nbsp;&nbsp;
  <a href="#outside-of-work"><b>Life ↗</b></a> &nbsp;&nbsp; / &nbsp;&nbsp;
  <a href="#say-hi"><b>Say hi ↗</b></a>
</p>

## How I work

My AI teammates aren't autocomplete to me — they're colleagues. Each one gets a clear brief and its own desk, and I spend my time on the decisions they can't make.

- **Everyone gets their own desk.** Claude Code, Codex and Antigravity work side by side, each in its own git worktree. Same brief format, same report format, whoever picks up the job.
- **We check each other.** Automated checks go first, then a teammate from a *different* vendor reviews the diff. A passing review is recorded against the commit, and only reviewed work gets merged — so `main` stays green even with several of us writing to it.
- **They come find me when something happens.** Pull requests, CI, reviews, tickets and chat all land in one log, and simple rules decide when someone should pick the work back up. Nobody sits there refreshing a page.
- **We share one memory.** Every teammate on every machine reads the same notes, and each note says when it was last checked, when it expires and which machine it's true on.
- **They help look after the house, too.** A Mac mini at home is my little personal cloud — deploys, tunnels, secrets and alerts, mostly kept running by the agents.

<sub>For a sense of scale: in one 14-day stretch we ran 640 agent sessions, and more than half were started by other agents. Steering them all by hand doesn't scale for one person — so I keep teaching them to steer themselves.</sub>

## Selected work

  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/opendesign-dark.svg">
    <img src="assets/opendesign-light.svg" width="100%" alt="01 — OpenDesign. Core developer. Conceptual illustration.">
  </picture>

**OpenDesign · Core developer**<br>
The open-source, local-first AI design agent workspace — 110k+ stars on GitHub. I'm one of its core developers.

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

## Outside of work

I grew up in Shenzhen, spent a few years in Beijing, and now call Shanghai home. I've always wanted to see more of the world.

- **Road trips.** My favourite way to travel is to get in the car and drive somewhere I've never been.
- **In my headphones.** Mostly English songs.
- **The avatar.** It's the protagonist of a galgame I used to love.

## Say hi

If you're into **AI teammates, agent workflows, or making their work easy to check**, I'd love to hear from you. An issue, a reproducible workflow, a small example we could ship together — or just an email to say hello.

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

<p align="center"><sub>Thanks for stopping by.<br>Original SVG artwork · light / dark · reduced-motion aware</sub></p>
