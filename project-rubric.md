---
---

# Project rubric

<p class="overview-back"><a href="index.html">Back to the course homepage</a></p>

The break-and-repair project contributes **30%** of the course grade, split
across four milestones:

- **Project pitch (10%)**
- **Proposal: break report (5%)**
- **Poster/demo (10%)**
- **Final report (5%)**

Projects are assessed against their approved target, threat model, and
evidence. There is no project competition or common leaderboard. For
logistics, see the [project milestone guide](project-present.html).

## 1. Project pitch (10 points)

| Criterion | Points | Description |
|---|---:|---|
| Target and stakes | 2 | The pitch names a real, in-use system, its users, and the protected asset, and explains why the failure would matter. |
| Privacy failure and threat model | 2 | The suspected failure and the attacker's observations, capabilities, and success condition are concrete. |
| Break plan and authorization | 2 | The plan to demonstrate the break is concrete, uses a permitted instance, and has a fallback. |
| Repair direction and feasibility | 2 | The pitch names a plausible repair direction and a serious technical or scope risk. |
| Delivery and response | 2 | The presentation is focused, uses its time effectively, and answers a brief question accurately. |

## 2. Proposal: break report (5 points)

| Criterion | Points | Full-credit standard |
|---|---:|---|
| Target and threat model | 1 | Names the target system and version and states the threat model. |
| Break evidence | 1 | Demonstrates the failure on the real system or the team's instance of it and reports counts or rates against a baseline. |
| Authorization and disclosure | 1 | Explains why the test is permitted and gives a disclosure plan, or states why none is needed. |
| Repair design | 1 | Names the repair technique and where it sits in the data flow, and states the privacy property it provides. |
| Evaluation and execution plan | 1 | Plans a before-and-after re-run of the break with a cost metric and gives a timeline with a fallback. |

**Scoring:** Each row has two main requirements. Award **1** when both are
provided and supported, **0.5** when only one is, and **0** when neither is.
For partial or zero credit, identify the missing or unsupported part.
A documented failed break can earn full break-evidence credit when it reports
the attempts and a credible fallback target or attack.

## 3. Poster/demo (10 points)

| Criterion | Points | Description |
|---|---:|---|
| Break | 2 | The privacy failure is clearly demonstrated on the real system with concrete evidence. |
| Repair and technical substance | 3 | The repair is understandable, technically sound, and designed for the system's data flow and threat model. |
| Before-and-after evidence | 2 | The break is re-run against the repair, including an attacker who knows it, with residual leakage and cost reported. |
| Poster or demonstration quality | 2 | The poster or live demo makes the workflow and main result easy to inspect and is readable or reliable in the presentation setting. |
| Limitations and response | 1 | The team answers questions accurately and states limitations without overclaiming. |

## 4. Final report (5 points)

| Criterion | Points | Description |
|---|---:|---|
| Break and repair execution | 2 | The report explains a reproducible break and a correctly implemented repair. |
| Before-and-after evidence | 1 | Results compare the original and repaired system under the same attack budget, at a scale suitable for the claim. |
| Analysis, limitations, and disclosure | 1 | Conclusions match the evidence, address residual risk and adaptive attacks, and state the disclosure status. |
| Clarity and artifacts | 1 | The report is organized and cited, and supporting artifacts are documented appropriately. |

## Additional notes

1. **The break must be real, and the repair must fit it.** A break shown only
   on a toy reimplementation, or a repair tested only against the original
   attack, does not satisfy the requirement. Publication-level novelty is not
   required.
2. **Claims should match evidence.** A narrow, carefully tested conclusion is
   stronger than a broad claim with thin support.
3. **Auditability matters.** Include counts, splits, seeds, prompts, configs,
   examples, derivations, or logs as appropriate to the project.
4. **Testing rules apply.** Evidence gathered outside the
   [testing rules](project.html#testing-rules) does not count.
5. **Visuals support communication.** Figures and tables should make the main
   comparison or conclusion easy to see, but polish cannot replace evidence.
6. **Individual and group scope may differ.** Individuals may submit narrower
   projects. Teams of 2 should show broader experiments, stronger comparisons,
   or a more complete system.
7. **Both team members receive the same grade.**
