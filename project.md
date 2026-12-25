---
---

# Project: break and repair

<p class="overview-back"><a href="index.html">Back to the course homepage</a></p>

The final project asks you to break and then repair the privacy of a real
system. In the first half of the semester, choose a system that people use today
and demonstrate a privacy failure in it with the attack and measurement methods
from the course. In the second half, design, implement, and evaluate a repair
with what the course covers next: differential privacy, private learning and
synthetic data, cryptography, secure multi-party computation (MPC), homomorphic
encryption (HE), trusted execution environments (TEEs), or oblivious RAM (ORAM).
Strong projects show a reproducible break, a repair that stops it at a measured
cost, and an honest account of what remains.

The project follows the order of the course. You choose a target after the
attack material, when you can judge what is breakable, and you design the repair
after the defenses have been taught.

## Choosing a target

The target must be a real system in current use, not a toy built for the
project. Examples:

- an open-source application, library, or agent framework with real users, run
  as your own instance;
- a released model, checkpoint, embedding model, or fine-tuning pipeline;
- a public data or statistics release;
- a browser feature, extension, or mobile app, tested on your own device and
  account;
- a deployed API or web service, only within a published bug-bounty or
  vulnerability-disclosure program that covers the test.

The failure may use an attack from the course or one you develop: training-data
extraction, membership or attribute inference, linkage and re-identification,
leakage through logs, caches, telemetry, or metadata, prompt injection that
exposes memory or tool data, or a timing, side-channel, or access-pattern leak.

## Testing rules

Breaking a real system must not harm the system or its users.

- Test only systems you own or operate, open-source software you run yourself,
  data and accounts that belong to the team, synthetic or planted records, or
  services whose published program explicitly allows the test.
- Do not access other people's accounts or data, bypass authentication or
  access controls, overload a service, or violate its terms of service.
- For a public data release, show re-identification risk without publishing
  anyone's identity; prefer planted or consenting records.
- Work that involves other people, such as surveys, user studies, or data about
  identifiable people, may need IRB review. Ask the instructor before starting.
- If you find a real vulnerability, report it through the maintainer's or
  vendor's disclosure channel before presenting it. Posters, demos, and reports
  must not publish working exploit details for an unpatched issue.
- The instructor approves each target at the pitch. Changing targets later
  requires approval.

## Project scope

Every project must:

- name the target system and version, its users, and the protected asset;
- state the threat model: the attacker, observations, capabilities, and
  failure condition;
- demonstrate the break on the real system or your own instance of it, against
  a meaningful baseline such as random guessing or a naive attacker;
- design and implement a repair with at least one technique from the second
  half of the course, or explain why a different defense is the right repair
  and compare it with one of those techniques; and
- re-run the break against the repaired system, including an attacker who knows
  the repair, and report residual leakage and the utility, performance, or
  usability cost.

The break may use a known attack technique; what must be new is the evidence
about this system. The repair may build on existing libraries, but it must fit
this system's data flow and threat model. Switching on an existing option, or
adding noise without a defined privacy unit and accounting, is not a repair on
its own. Publication-level novelty is not required.

## Team policy

- Teams of up to 2 are allowed.
- Individual projects are welcome and may have narrower scope.
- Teams of 2 are expected to show broader execution than individuals, but the
  standard remains correctness, clarity, and evidence rather than raw size.
- Both team members receive the same grade.

## Milestones at a glance

| Milestone | Week(s) | Format | Weight |
|---|---|---|---:|
| Project pitch | 7 | short in-class presentation of the target and planned break | 10% |
| Proposal: break report | 10 | written break evidence and repair plan | 5% |
| Poster/demo | 15 | break, repair, and re-run, presented in class on April 28 | 10% |
| Final report | 16 | focused written report | 5% |

For milestone logistics, see the [project milestone guide](project-present.html).
For grading details, see the [project rubric](project-rubric.html).

## Example directions

These pair a kind of target with a kind of repair. They are starting points,
not a fixed menu.

- **Agent memory and tools**: an open-source agent framework leaks one user's
  memory or tool output to another; repair it with isolation and an
  information-flow policy, or with DP for statistics shared across users.
- **Released models**: a public fine-tuned model or fine-tuning pipeline
  memorizes training records; retrain with DP-SGD and measure extraction,
  membership inference, and canary exposure again.
- **Data and statistics releases**: a public release is open to linkage or
  reconstruction; replace it with a DP release or DP synthetic data and compare
  utility on the release's intended uses.
- **Telemetry and analytics**: an app or extension sends browsing, location, or
  usage data; deliver the same analytics with local DP or secure aggregation.
- **Multi-party workflows**: a shared analytics or matching service sees every
  party's raw input; compute the result with MPC or homomorphic aggregation.
- **Encrypted storage and search**: a service leaks access patterns or result
  sizes; hide them with ORAM or padding, and measure the overhead.

## Evidence expectations

The right evidence depends on the project. Define it in the proposal and make
it easy to audit in the final report. Where relevant, report:

- **Before and after**: the same break, with the same query or compute budget,
  against the original and the repaired system.
- **Scale**: dataset size, prompts or queries, trials, seeds, and data splits.
- **Threat model**: the protected asset, attacker, observations, capabilities,
  and failure condition.
- **Baselines**: a naive attacker for the break, and a simpler defense for the
  repair when one exists.
- **Uncertainty**: repeated runs, error bars, confidence intervals, sensitivity
  analysis, or exact counts when sampling matters.
- **Artifacts**: code, configs, prompts, representative logs, examples, proofs,
  or other material needed to check the result. Do not publish sensitive data
  or working exploits for unpatched issues.
- **Limitations**: failed cases, residual leakage, and conditions under which
  the result may not generalize.
- **Visuals**: readable figures and tables whose captions explain the takeaway.

Be careful with privacy claims:

- Do not call a heuristic defense differential privacy unless you define the
  released output, adjacency, sensitivity (or clipping and public bounds), and
  privacy accounting.
- For RAG systems, adding noise to retrieval scores while returning raw private
  documents is not document-level DP.
- For side-channel projects, use grouped splits when random splits would leak
  information across the same user, session, capture, or trace.
- If you use an LLM judge, validate it with examples, manual checks, or a clear
  calibration procedure.
- For memorization in a model you train or fine-tune, plant canaries whose
  secrets are drawn uniformly from a known candidate set. Report exposure and
  exact recovery separately, with the candidate-set size, the number of times
  each canary appears, where it appears in training, the learning-rate
  schedule, and whether the secret is visible, encoded, or hidden in the input.
  Low exposure for a secret that is visible in the input measures copying, not
  privacy.
- For attacks on LLM or agent systems, count a leak only when a planted secret
  is verified. A refused request that was talked around, a plausible-looking
  name, or a guessed value is not evidence. Report the query and token budget,
  the number of attempts, and how many independent targets you tested, since a
  single lucky transcript says almost nothing.

## Proposal and final report template

Use this structure for the proposal, then expand it for the final report. By
the proposal in Week 10 the break should be demonstrated; the repair may still
be a design. Distinguish completed work from planned work.

1. **Title and team**: project title, members, and roles.
2. **Target system**: name, version, users, deployment, and why its privacy
   matters.
3. **Privacy failure and threat model**: protected asset, attacker,
   observations, capabilities, trust boundary, and failure condition.
4. **Authorization and disclosure**: which instance you tested, why the test is
   permitted, and the disclosure status of any real vulnerability.
5. **Break**: attack or measurement method, baseline, and evidence such as
   counts, success rates, and representative examples.
6. **Repair design**: the technique, where it sits in the system's data flow,
   the privacy property it provides, and its trust assumptions.
7. **Evaluation plan**: the re-run of the break, including an attacker who knows
   the repair, and the utility, performance, or usability cost.
8. **Related work and baselines**: prior attacks and defenses you build on or
   compare against.
9. **Risks and scope**: timeline, fallback target or repair, and what will be
   left out if time becomes tight.
10. **Current status**: what has been built or tested, current evidence or
    failures, and the next technical risk to resolve.

## Deliverable expectations

- **Project pitch**: a short in-class case for the target, the suspected
  failure, a permitted way to demonstrate it, and a candidate repair direction.
- **Proposal: break report**: the demonstrated break with evidence, the repair
  design, and a realistic plan for the remaining weeks.
- **Poster/demo**: the break, the repair, and the break re-run against the
  repair, with residual leakage, cost, and limitations.
- **Final submission**: the break and repair artifacts, plus a focused
  technical report whose claims match the evidence.
