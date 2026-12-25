---
---

# Project milestone guide

<p class="overview-back"><a href="index.html">Back to the course homepage</a></p>

This page covers the four milestones of the Spring 2027 break-and-repair
project. Each project demonstrates a privacy failure in a real, in-use system
and then repairs it. The pitch comes after the attack material, the proposal
reports the break, and the final deliverables show the repair. Projects are not
placed in a shared competition. All grading criteria are centralized in the
[project rubric](project-rubric.html), and the testing rules are on the
[project page](project.html#testing-rules).

## 1. Project pitch (Week 7, 10%)

**Objective**

Propose a target system and a privacy failure to demonstrate, get feedback, and
get the target approved.

**Format**

- The class devotes one full meeting to live pitches.
- Each project receives a short timed slot.
- Use one slide. All team members should be present and ready to answer a brief
  question.

**Expectations**

- Name the target system, its users, and the protected asset.
- State the suspected privacy failure and the threat model.
- Explain how you will demonstrate the break, on which instance, and why the
  test is permitted.
- Show any early evidence, such as a first probe or a planted-record test.
- Name a candidate repair direction and one serious feasibility risk. The
  repair may change once the second half of the course has covered it.

## 2. Proposal: break report (Week 10, 5%)

**Objective**

Show that the break works and turn the repair into a realistic plan.

**Expectations**

- Write 1-2 pages.
- Describe the target, the threat model, and why the test is permitted.
- Report the break: method, baseline, counts, and success rate or leakage
  measure, with representative examples. If the break is partial or failed,
  document the attempts and give a fallback target or attack.
- Propose the repair: the technique, where it sits in the system's data flow,
  the privacy property it provides, and its trust assumptions.
- Explain how you will re-run the break against the repair, including an
  attacker who knows the repair, and which utility, performance, or usability
  cost you will measure.
- Give a disclosure plan if the break is a real vulnerability.
- Include a timeline and fallback scope.

## 3. Poster/demo (Week 15, 10%)

**Objective**

Present the break and the repair clearly to classmates who may not know the
target. The class holds one poster/demo session in class on Wednesday, April 28.

**Expectations**

- Use a research-style poster or a structured live demo.
- Show the break, the repair, and the break re-run against the repair.
- Report residual leakage and the cost of the repair.
- Include a representative failure or boundary case when it helps explain the
  conclusion.
- Do not show working exploit details for an unpatched issue.
- Make plots and tables readable from a normal viewing distance.

## 4. Final report (Week 16, 5%)

**Objective**

Submit a focused technical write-up whose claims match the completed break,
repair, and evidence.

**Expectations**

- Explain the target, threat model, break, repair, evidence, and limitations.
- Cite the main sources and tools on which the work depends.
- Keep the report focused on what the evidence supports rather than inflated
  claims.

**Final report checklist**

- Name the target system and version and state why its privacy matters.
- State the threat model and the privacy property the repair provides.
- Explain why each test was permitted and give the disclosure status.
- Describe the break and the repair in enough detail to reproduce them.
- Compare the original and repaired system under the same attack budget,
  including an attacker who knows the repair.
- Report exact counts, splits, seeds, queries, or trials when they matter.
- Report the utility, performance, or usability cost of the repair.
- Use uncertainty estimates, repeated runs, sensitivity analysis, or exact
  counts when the result depends on sampling.
- Distinguish supported conclusions from inconclusive or unsupported claims.
- Explain residual risks and threats to validity plainly.
- Link code, configs, notebooks, or other artifacts when appropriate, without
  publishing sensitive data or working exploits for unpatched issues.

Common pitfalls to avoid:

- A break shown only on a toy reimplementation, rather than the real system or
  your own instance of it, does not satisfy the project requirement.
- A repair tested only against the original attack, and not against an attacker
  who knows the repair, is not fully evaluated.
- Do not call a heuristic defense differential privacy unless you define the
  released output, adjacency, sensitivity (or clipping and public bounds), and
  privacy accounting.
- For RAG or retrieval systems, distinguish noisy ranking from privacy for the
  returned documents.
- For side-channel experiments, avoid random splits that mix the same session,
  capture, user, or trace across train and test when testing generalization.
- If you use an LLM judge, include validation examples, manual checks, or a
  calibration procedure.
