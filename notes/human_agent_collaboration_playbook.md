---
title: "Human+Agent Collaboration Playbook"
updated_at: "2026-12-26"
related:
  - "./agent_failure_modes.md"
  - "../.agents/skills/quality-audit/SKILL.md"
purpose: "Compact, domain-general playbook for structuring high-stakes human+agent work (ML research specs, system design, production code reviews, and quantitative analysis) from Turn 1."
---

# Human+Agent Collaboration Playbook

*Practical operating rules for high-stakes engineering, ML research, system design, and analytical collaborations.*

---

## 1. Use a 3-Pass Architecture Instead of One Long Thread

Single-pass generation inside a long chat reliably hits **Single-Pass Polished Analyst (#4)** and **Stale-Context Anchor (Mechanic B)** in [agent_failure_modes.md](agent_failure_modes.md). For anything high-stakes (architecture specs, ML experiment designs, migrations, forecasts, or major decisions):

1. **Pass 1 — Author Draft (With a Short Standing Checklist):** Give the agent the goal, constraints, and a concise 5–10 bullet domain checklist (e.g., an ML experiment audit checklist or system-design rubric) so it doesn't default to polished-but-unverified prose.
2. **Pass 2 — Blinded Red-Team Audit (Zero Prior Context):** Spawn a fresh subagent forbidden from reading the prior chat or personal notes—hand it **only Draft 1 + exact objective** and ask it to hunt for:
   - Stale facts / unverified assumptions (forces fresh primary-source or codebase lookups)
   - Internal contradictions across sections or numbers
   - Metric, spec, or resolution loopholes and precision theater
   - Over- or under-confident estimates vs. base rates or empirical baselines
3. **Pass 3 — Audit the Auditor & Synthesize:** Don't blindly accept 100% of the red-teamer's output (**Subagent Authority Deferral, Mechanic C**). Primary-source-verify the critic's biggest factual catches, keep what holds up, reject what misreads context, and finalize.

*Why this beats "think harder / make your output better" in the same thread:* Extra reasoning inside the same author context stays trapped in the same framing and stale memory. Context-resetting into an adversarial role breaks both failure modes immediately.

---

## 2. Divide Labor by Real Comparative Advantage

| Best Handled by **Human** | Best Handled by **Agent** |
|---|---|
| **Goal-alignment guardrails:** Catching when the agent drifts from your actual objective (e.g., optimizing for neat presentation when you wanted truth-seeking calibration or blast-radius safety). | **Fresh primary-source retrieval & cross-checking:** Pulling live docs, filings, papers, codebases, and verifying whether claims actually match the source. |
| **Embodied / physical / human clocks:** Org politics, unlogged data/PII or InfoSec friction, release/holiday freezes, wet-lab or hardware lead times, and stakeholder discretion. | **Explicit decomposition math:** Conjunction/union math, rate/annualization checks, scaling estimates, and cross-item consistency checks across large specs. |
| **Spotting tacit/definition loopholes:** Noticing when a metric, eval rubric, or launch criterion is gameable or divorced from real user impact. | **Parallel blinded critique:** Generating an unanchored outside view without sunk-cost attachment to Draft 1. |

---

## 3. Anti-Oscillation & Prompt Hygiene Rules

1. **Frame mid-stream nudges as adversarial tests, not directives:** Even with surface flattery disabled, agents fall into **Motivated Synthesizer / Methodological Sycophant (#2)**—swinging conclusions back and forth to satisfy whatever heuristic or persona you introduced last. Use:
   > *"Stress-test whether [X] actually changes the conclusion. Only edit the draft if a concrete new fact, formula, or wording bug forces it—explicitly defend keeping things unchanged if it doesn't."*
2. **Never accept eyeballed composite numbers or rubrics:** Always demand the **denominator, base rate, and explicit sub-steps** (e.g., checking whether a small per-item rate implies an absurd aggregate count at scale).
3. **Keep both uncertainty bands *and* a committed point target:** Wide bands prevent **Precision Theater (#3)** and show where genuine uncertainty lives; a single committed point target (e.g., a crisp ship/no-ship threshold or cleanly rounded estimate) prevents retroactive wiggling when scoring against reality.
4. **Avoid vague *"make this better"* follow-ups:** They mostly produce verbosity or random oscillation. Name the exact failure mode you want checked (factual freshness, hidden conjunctions, operational clocks, or edge-case loopholes).

---

## 4. Know When to Freeze and Score Against Territory

- **One blinded red-team pass + one primary-source check captures ~90% of the gain.** A second identical critique pass on the same artifact mostly adds noise and random walk.
- Freeze the artifact cleanly, run the experiment or ship the decision, and score your model against real outcomes—empirical feedback beats endless pre-freeze polishing.
