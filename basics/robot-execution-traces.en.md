# From software agents to robots: what establishes execution?

[Home](../README.md) · [中文](robot-execution-traces.zh-CN.md)

Sources reviewed: 2026-10-20; compiled: 2026-10-21. Engineering recommendations are not reproduced experiments.


## Separate plans, calls and outcomes

This is an interface exercise transferring software-harness knowledge to robotics, not a robot controller implementation.

| Layer | Example record | What it establishes |
| --- | --- | --- |
| Plan | Subgoal, selected skill, input observation ID | Intended behavior |
| Tool call | Request ID, arguments, send/acknowledgment times | Request issuance or receipt |
| Execution feedback | Controller state, sensor observations, action interval | What the robot reported or measured |
| Outcome assessment | Criterion version, supporting observations, quality checks, takeovers | Completion under a defined rule |

Do not merge tool success, model self-reported completion and physical success into one boolean. Concise decision summaries and inspectable evidence suffice for logs; action-policy learning needs trajectories with defined action semantics, not language reasoning in place of action labels.

## Connect to robot data

Preserve task, episode and part IDs, model/skill versions and observation times. Distinguish simulated events from real sensor evidence. [MCAP](https://mcap.dev/) stores multichannel timestamped logs but neither verifies physical outcomes nor defines task success.

Label timeout, grasp failure, fixture-not-ready and human takeover separately. Keep evaluation records independent of training, and do not automatically convert a model's explanation of one failure into a new label.

## First exercise

Construct a paper trace for “network disconnect after placement invocation”: completion is unknown. Specify new observations, pause conditions and recovery, explaining why a blind retry is insufficient. Leave actual execution evidence empty instead of fabricating sensor results.

Continue: [robot data contract](https://github.com/mingqian0850/awesome-harness-robot/blob/main/docs/robot-data-contract.en.md) · [demonstration fields](https://github.com/mingqian0850/awesome_vla_deployment/blob/main/docs/02-data-sources.md). No training, cloud compute or robot is required.
