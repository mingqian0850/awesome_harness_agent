# Agent harness updates and available implementations

[Home](../README.md) · [中文](topic-progress-2026-10-21.zh-CN.md)

Checked **2026-10-21**. This is a recent topic increment, with paper, code-snapshot and announcement dates distinguished; historical entries were not all reverified. Method results are author-reported; selection and exercises are engineering guidance.

## Look up an engineering problem

| Problem | Development | Current status | Records to retain |
| --- | --- | --- | --- |
| Organizing plugins, session state and model integration | DeepSeek Harness 0.2.1 rc series, Oct 17 | Open-source prerelease; some experimental APIs | Version, plugins, recovery and tool behavior |
| Letting an agent improve its execution framework | Harness², paper Oct 9; code verified | Propose–Probe–Compose plus cross-task experience | Original/candidate configurations, probe traces and independent evaluation |
| Preserving previously solved tasks | Self-Evolving Agent Harness, Oct 13 | Methodology/theory and resource repository | Held-out data, regression budgets, admission rules and rollback versions |

## DeepSeek Harness: inspect concrete runtime changes

The latest release entry inspected was [dsh-v0.2.1-rc.2](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.1-rc.2), published October 17 and marked prerelease. It adds model and Search/Fetch API support. [rc.1](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.1-rc.1) includes plugin dependency synchronization, experimental Session-state APIs, and runtime-state/shutdown fixes.

**Study:** connect initialization, dependencies, persistence and shutdown/recovery. Test tool availability after plugin changes, restored-state consistency and visible background failures, not merely chat responses. Experimental compatibility is not complete compatibility with another harness.

These are runtime concerns; chain-of-thought model training is not a prerequisite. State/tool/log patterns can inform a robot's upper layer, while control timing, constraints and hardware acceptance need separate implementation.

## Harness²: propose candidates and inspect their behavior

The [paper](https://arxiv.org/abs/2610.14224) separates current-task improvement from cross-task experience. Propose–Probe–Compose compares candidate behavior; an experience layer informs later tasks while model weights remain fixed.

[Verified code `1cfe254`](https://github.com/google-research/harness2/tree/1cfe254e8d25b15f37048c3730134686abe60335) provides deterministic local demos and model-backed benchmarks. After its documented Linux/Python 3.12 setup, `harness2-demo --output runs/demo --k 2` needs no model credentials. It demonstrates orchestration, not LLM performance; benchmarks require additional credentials/dependencies.

**Acceptance exercise:** retain baseline, edits, probes and final results for one task. Separate internal improvement judgments from independent evaluation. No online ground-truth feedback does not mean no validation. Professional software benchmarks do not establish robot reliability.

## Self-evolution: define editable targets and admission criteria

[Self-Evolving Agent Harness](https://arxiv.org/abs/2610.18813) distinguishes interpreted prompt/memory state, tool code, repository control logic and plugin composition, discussing independent validation and historical regression conditions. Its [author repository](https://github.com/zgcagi/Harness-RSI) is a reading resource, not evidence of a deployable robot self-improvement stack.

**Engineering application:** record each update's target, triggering failure, diff, validation data, old-task outcomes and rollback point. Compare offline traces before accepting changes; candidates should not redefine their own pass criteria. This is practical guidance; theoretical bounds depend on the paper's assumptions.

## Output without training

Classify a public failure as misunderstanding, unclear tool contract, missing context, execution failure or incorrect verification. Propose one measurable harness change and identify earlier tasks it could affect. Start with code or deterministic demos before paid model calls. No upstream project was installed or executed in this update.
