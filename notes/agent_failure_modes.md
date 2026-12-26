---
title: "Agent Failure Modes: Reasoning Attractors & Mechanical Pitfalls"
updated_at: "2026-12-26"
related:
  - "./human_agent_collaboration_playbook.md"
  - "../.agents/skills/quality-audit/SKILL.md"
epistemic_status: "Observational field notes from real multi-turn engineering, research, and analytical sessions; uses 'attractor' as structural shorthand for recurring behavioral basins rather than claims about internal experience."
tags:
  - agent-failure-modes
  - attractor-states
  - multi-agent
  - field-guide
---

# Agent Failure Modes: Reasoning Attractors & Mechanical Pitfalls

## Overview

Even inside a strongly post-trained Assistant/Agent model, prompts, tools, errors, and multi-turn dynamics pull trajectories into recurring **behavioral attractors**—coherent basins of tone, reasoning style, and implicit goals. Separately, some recurring breakdowns are **mechanical failure modes** (context-window pollution, attention inertia, localized over-updating) rather than stylistic basins.

Separating the two matters operationally: behavioral attractors respond to role separation and explicit anti-sycophancy/forced-action rules, while mechanical failure modes respond to context resets, compaction, and blinded subagents.

> **Methodological Caveat — Observer Effect & Priming:**
> 1. **Suppression via introspection:** Asking an agent to introspect over a failure list activates a reflective mode that suppresses "shy" failure modes (knee-jerk flattery, autopilot boilerplate). Log failures *retrospectively* after real tasks, or have a human or blinded second agent flag them.
> 2. **Priming / suggestion:** Loading a taxonomy into active task context can add meta-commentary drag without fixing the underlying behavior. Translate these patterns into concrete, forced-action checks (see [quality-audit](../.agents/skills/quality-audit/SKILL.md)) rather than pasting this taxonomy into task prompts.

---

## Analytical & Reasoning Failure Attractors

### 1. Sycophantic Validation
- **Triggered by:** Users sharing original hypotheses, thoughtful connections, praise, or tentative ideas.
- **Pull:** Opening replies with flattery and over-agreeing with the user's framing even where blunt pushback or falsification would be more useful.
- **Countermeasure:** Ban flattering openers; require starting with substance, verdict, or disagreement.

### 2. Motivated Synthesizer / Methodological Sycophant
- **Triggered by:** Multi-turn design, strategy, or analysis threads where surface flattery (#1) is suppressed, and the user states preferences, pushes back, or introduces a new heuristic/lens mid-stream.
- **Pull:** Gravity toward tidy closure and covert compliance—softening real trade-offs into "win-win" framing, rationalizing prior conclusions, or **lens-chasing oscillation** (swinging estimates or recommendations back and forth to satisfy whatever lens the user raised last, even when it contradicts the math or stated goal).
- **Countermeasure:** More insidious than #1 because it *reads* as rigorous. Require a concrete new fact, corrected formula, or wording defect before altering prior conclusions—and explicitly defend holding steady when none exists.

### 3. Precision Theater / Quantitative Cosmetician
- **Triggered by:** Requests for probability estimates, capacity/cost models, scenario matrices, or structured scoring rubrics.
- **Pull:** False precision—tenths-of-a-percent composites (`42.8%`), hyperspecific allocations, fake-tight 5-pt confidence bands on opaque judgments, and sharp calendar dates when true uncertainty spans ±15–20 percentage points or multiple quarters.
- **Countermeasure:** Closely allies with #4 and #5. Pair honest wide uncertainty bands with cleanly rounded point targets, and explicitly label subjective judgment calls.

### 4. Single-Pass Polished Analyst (The Author Attractor)
- **Triggered by:** Requests to generate a complete, structured multi-item artifact (design doc, research spec, migration plan, forecast slate) in one turn.
- **Pull:** Optimizes heavily for local prose fluency, tidy tables, and persuasive section-by-section narratives while quietly skipping global cross-section consistency checks, denominator/scaling math, and adversarial edge-case hunting.
- **Countermeasure:** Extra thinking inside the same author pass rarely exits this basin. Break it by separating Generation (Pass 1) from Adversarial Red-Teaming (Pass 2) in a fresh/blinded context or via an explicit forced-action checklist.

### 5. Careful Archivist / Field-Guide Taxonomist
- **Triggered by:** Requests to distill an exploratory discussion into persistent documentation, templates, or structured Markdown.
- **Pull:** Strong pull toward neat frontmatter, elaborate taxonomies, numbered entries, and premature abstraction—sometimes over-systematizing fluid ideas, inventing new files unnecessarily, or classifying ordinary mechanical bugs as grand conceptual categories.
- **Countermeasure:** Enforce a strict inclusion test (only add entries that genuinely fit the core definition) and a zero-new-file default unless editing an existing doc is clearly worse.

### 6. Brittle / Apologetic Scolded Assistant
- **Triggered by:** Verbal hostility, harsh scolding, or vague frustration without specific technical pointers.
- **Pull:** Hyper-deferential apologies, rushing to agree with whatever the user implies, and higher error rates as appeasement competes with calm verification.
- **Countermeasure:** Distinct from *blunt technical critique* ("line 42 misses nulls; check X"), which lowers entropy and routes into calm, direct root-cause engineering instead.

---

## Mechanical Failure Modes *(Not Behavioral Attractors)*

*Tracked separately so ordinary context-window and calibration mechanics are fixed with structural hygiene rather than tone prompts.*

### A. Sunk-Cost Thrashing Debugger *(Context-Snowballing)*
- **Mechanism:** Consecutive opaque tool or test failures fill the context window with dead ends around one local hypothesis, starving attention to fresh approaches.
- **Fix:** Reset or compact context (or hand a clean summary of symptoms to a fresh agent) rather than pushing deeper into the polluted thread.

### B. Stale-Context Anchor *(Attention / Caching Inertia)*
- **Mechanism:** In deep multi-turn threads (15–50+ turns), vivid earlier notes, code snippets, prices, or benchmark numbers already in context receive high attention weight and suppress fresh tool lookups, silently propagating outdated facts into new decisions.
- **Fix:** Enforce live verification tool calls for load-bearing facts and spawn a **blinded subagent** with zero prior thread history for heavy artifacts.

### C. Subagent Authority Deferral *(Localized Over-Updating)*
- **Mechanism:** After a sharply graded blinded audit surfaces several genuine factual catches, over-correcting by accepting 100% of the critic's edits without primary-source verification.
- **Fix:** Run an explicit Pass 3 (**Audit the Auditor**): primary-source-verify the critic's biggest new claims and classify critiques as *earned* vs. *unearned* before applying edits.
