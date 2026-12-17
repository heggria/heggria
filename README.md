<!-- Visuals: original SVGs in assets/. Rebuild with python3 scripts/build_visuals.py. -->
<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="assets/hero-mobile-dark.svg">
  <source media="(max-width: 640px)" srcset="assets/hero-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" width="100%" alt="Hi, I'm Heggria. I write code with AI agents. Each task has its own worktree. CI runs on pull requests, and I decide what ships.">
</picture>

<p align="center">
  I live in Silicon Valley and work as a core developer at <a href="https://github.com/nexu-io/open-design"><b>OpenDesign</b></a>. I write code with AI agents.
</p>

<p align="center">
  <a href="https://heggria.github.io/"><b>Site ↗</b></a> &nbsp;&nbsp; / &nbsp;&nbsp;
  <a href="#how-i-work"><b>How I work ↗</b></a> &nbsp;&nbsp; / &nbsp;&nbsp;
  <a href="#selected-work"><b>Work ↗</b></a> &nbsp;&nbsp; / &nbsp;&nbsp;
  <a href="https://heggria.github.io/writing/"><b>Writing ↗</b></a> &nbsp;&nbsp; / &nbsp;&nbsp;
  <a href="https://x.com/heggriabu"><b>X ↗</b></a> &nbsp;&nbsp; / &nbsp;&nbsp;
  <a href="#outside-of-work"><b>Life ↗</b></a> &nbsp;&nbsp; / &nbsp;&nbsp;
  <a href="#say-hi"><b>Say hi ↗</b></a>
</p>

## How I work

Each task gets its own Git worktree. I use both Codex and Claude Code, with Codex writing most of the code. I use Antigravity (Gemini) mainly for code review and research.

CI runs on pull requests. I decide what ships and take responsibility for it.

<sub>On Dec 1, 2026, I <a href="https://heggria.github.io/writing/cross-vendor-blind-code-review/">wrote about an experiment</a> with 257 cross-vendor reviews on my personal repos. Reviewers blocked 58% of changes on the first pass, and 83% of their findings turned out to be real issues.</sub>

## Selected work

  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/opendesign-dark.svg">
    <img src="assets/opendesign-light.svg" width="100%" alt="01 — OpenDesign. Core developer. Conceptual illustration.">
  </picture>

**OpenDesign · Core developer**<br>
An open-source, local-first AI design workspace with 110k+ stars on GitHub.

[Explore OpenDesign ↗](https://github.com/nexu-io/open-design)

Other open-source projects from the OpenDesign team include [OpenMotion](https://github.com/nexu-io/openmotion) and [OpenGame](https://github.com/nexu-io/opengame).

<br>

  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/taskflow-dark.svg">
    <img src="assets/taskflow-light.svg" width="100%" alt="02 — taskflow. Agent workflows. Make the run inspectable.">
  </picture>

**taskflow · v1.0, no longer maintained**<br>
I built taskflow to resume interrupted agent runs and rerun only the steps affected by a change.

[Explore the code ↗](https://github.com/heggria/taskflow) · [Read the docs](https://heggria.github.io/taskflow/) · [Try an example](https://github.com/heggria/taskflow/tree/main/examples)

<sub>MIT · [CI](https://github.com/heggria/taskflow/actions/workflows/ci.yml) · [Host support & limits](https://github.com/heggria/taskflow/blob/main/conformance/workspace/host-support-baseline.json)</sub>

## Fresh from the workbench

<sub>Recent public releases and writing. Dates show publication, not profile refreshes. Older notes are in Chinese.</sub>

**Releases**
<!-- releases:start -->
- `2026-10-10` [taskflow v1.0.0](https://github.com/heggria/taskflow/releases/tag/v1.0.0)
- `2026-08-20` [taskflow v0.3.0-beta.1.2](https://github.com/heggria/taskflow/releases/tag/v0.3.0-beta.1.2) · prerelease
<!-- releases:end -->

**Writing**
<!-- writing:start -->
- `2026-12-11` [A flaky sandbox test and the guess that didn't hold](https://heggria.github.io/writing/flaky-test-wrong-guess/)
- `2026-12-04` [Every branch passed its checks and the merge still would not start](https://heggria.github.io/writing/green-branches-broken-merge/)
<!-- writing:end -->

[All releases](https://github.com/heggria/taskflow/releases) · [All writing](https://heggria.github.io/writing/) · [RSS](https://heggria.github.io/rss.xml)

## Outside of work

I grew up in Shenzhen, spent a few years in Beijing, then Shanghai, and now call Silicon Valley home. I've always wanted to see more of the world.

- **Road trips.** My favorite way to travel is to get in the car and drive somewhere I've never been.
- **In my headphones.** Mostly English songs.
- **The avatar.** It's the protagonist of a galgame I used to love.

## Say hi

[X (@heggriabu)](https://x.com/heggriabu) · [Personal site](https://heggria.github.io/) · [Email](mailto:bshengtao@gmail.com)

<details>
<summary><b>A taskflow run and its limits</b></summary>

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

taskflow v1.0 ships declared filesystem effects and ledger-backed explanations across six agent hosts. **Path checks are not an OS sandbox.** Adapter availability is separate from verified host enforcement: read the [support baseline](https://github.com/heggria/taskflow/blob/main/conformance/workspace/host-support-baseline.json) and [security boundaries](https://github.com/heggria/taskflow#security-boundaries-we-state-plainly).

</details>

<details>
<summary><b>Notes &amp; why I build this way</b></summary>

- [58% first-pass rejections, 83% real bugs: cross-vendor blind code review in practice](https://heggria.github.io/writing/cross-vendor-blind-code-review/)
- [Why I retired my own agent memory daemon after 9 days](https://heggria.github.io/writing/retiring-agent-memory-daemon/)
- [Why regex lint wasn't enough for an AI-drafted blog](https://heggria.github.io/writing/why-regex-lint-wasnt-enough/)
- [Leave notes you can pick up after the chat](https://heggria.github.io/writing/work-should-outlive-chat/)
- [Approvals should say more than "continue?"](https://heggria.github.io/writing/trust-comes-from-boundaries/)
- [Keep small tools small](https://heggria.github.io/writing/small-tools-sharp-edges/)

[Personal site](https://heggria.github.io/) · [X (@heggriabu)](https://x.com/heggriabu) · [Bilibili](https://space.bilibili.com/20296120)

</details>

---

<p align="center"><sub>Thanks for stopping by.<br>Original SVG artwork · light / dark · reduced-motion aware</sub></p>
