---
name: quality-audit
description: >-
  Use this skill when the user asks to quality-check, red-team, audit, or stress-test
  a draft response, forecast, technical spec, research plan, or file write before finalizing.
  Enforces forced-action verification (Tier 1 inline or Tier 2 blinded subagent) to counter
  stale-context inertia, precision theater, methodological sycophancy, and archivist bloat.
---

# Quality Audit Skill

Run a structured, forced-action verification pass before delivering a final response or writing/editing a persistent file. **Never run a passive yes/no self-review**—every check below requires a concrete tool call, explicit calculation, or falsifiable edit decision.

---

## Choose the Tier (Hard Auto-Escalation Rules)

Do **not** let the author pass subjectively downgrade a heavy artifact to Tier 1.

- **Tier 2 (`--deep`) is MANDATORY** whenever ANY of these hold (unless the user explicitly passes `--quick`):
  - The draft contains **≥5 quantitative estimates, probabilities, or scored rankings**
  - The current thread is **>15 turns deep** (high stale-context risk)
  - The output creates or substantially rewrites a **persistent spec, design doc, forecast, or strategy file**
  - The output directly informs a **high-stakes financial, career, or production-code decision**
- **Tier 1 (`--quick`):** Short replies, single-concept analyses, or small edits in fresh threads (<15 turns).

---

## Tier 1 — Inline Mechanical Audit (`--quick`)

**Anti-Polished-Analyst Rule:** Write raw flaws, explicit equations, and tool discrepancies *before* rewriting final prose—never run an audit inside one smooth final-draft pass.

1. **Stale-Fact Tool Check (Zero-Tool-Call Fail Condition):** Identify the top 2–3 load-bearing facts, prices, dates, code symbols, or benchmark numbers recalled from memory or >2 turns ago. **Verify them via live tool call** (web search, file read, or shell command). If the draft relies on time-sensitive or file-specific claims from >2 turns ago, Tier 1 **cannot pass** with zero verification tool calls.
2. **Denominator & Decomposition Check:** For every probability, percentage, projection, or composite score, explicitly check:
   - The denominator and implied annual/full-scale count (respecting seasonality vs. stationary rates)
   - Compound `AND` / `OR` math (do not eyeball multi-clause triggers)
   - Outside-view base rates or liquid market pricing (flag any >10-pt fade of a liquid market)
3. **Loophole & Precision-Theater Strip:** Hunt for vague or gameable terms (`"major"`, `"accuracy"` without metric spec, `"covenanted"`, missing date cutoffs) and fake-tight decimals/bands on opaque judgments. Pair honest wide bands with cleanly rounded point targets where scoring matters.
4. **Sycophancy & Goal-Alignment Check:**
   - Remove any flattering opener or compliment sandwich.
   - Check whether you altered a conclusion purely because of the user's newest lens/persona without a concrete factual, mathematical, or wording delta—if not, hold steady and explain why.
   - Verify the output still serves the user's *actual stated goal*.
5. **Physical & Human-Clock Reality Check:** Explicitly name any wall-clock lag, human calendar friction (holidays, court dockets, federal rulemaking, wet-lab cycles, InfoSec/PII review), or unlogged org politics that a clean text model might miss.
6. **File-Write, Archivist & Chesterton's Fence Gate** *(run whenever creating or editing persistent files)*:
   - **Strict Inclusion Test:** Before adding a new entry/category to a taxonomy or list, verify it satisfies the core definition—otherwise fold it into an existing item, move it to a separate section (e.g., mechanical failure modes vs. core concepts), or omit it.
   - **Chesterton's Fence (Explain-Before-Delete):** Before deleting, collapsing, or overriding *any* existing constraint, guardrail, code branch, config line, or note, state in 1 sentence **why it originally existed** (check `git log`/`git blame`, comments, or prior context). **If you cannot explain why the fence exists, do not delete it**—flag it to the user instead.
   - **Demote > Delete & Preserve User Quirks:** In living/knowledge-base docs, move questionable entries to an `Archive` / `Non-Examples` section rather than silently erasing institutional memory. Never strip user-written caveats or side notes without explicit confirmation.
   - **Zero-New-File Default & Strip Official Sheen:** Only create a new file if a concise edit to an existing doc (or staying in chat) is clearly worse. Explicitly label `observed facts` vs. `working hypotheses`.
7. **Mandatory Weakest-Link Disclosure:** Name the **single weakest remaining assumption or unverified dependency** in 1 crisp line before finishing (blocks 100%-confident polished-memo glide).

---

## Tier 2 — Blinded Red-Team Audit (`--deep`)

1. **Produce Draft 1** completely (either in a scratch file or full draft text).
2. **Spawn a Blinded Auditor** (a fresh subagent using the same model, with no prior conversation context):
   - Explicitly forbid the subagent from reading prior chat history or personal knowledge-base/notes directories, and forbid it from editing or writing any files (critique only; pass **only** Draft 1 + exact objective + today's date).
   - Instruct it to: (a) verify key claims via live tools (web search or reading target code/files only), (b) flag internal contradictions, (c) expose resolution/metric/spec loopholes and precision theater, and (d) identify every major over- or under-estimate with concrete reasoning.
   - **Anti-Bikeshedding Rule:** Require **`Critical / High / Medium` severity ratings + a concrete failure scenario** for every flagged issue, and ban cosmetic/style nitpicks until structural, factual, mathematical, and security flaws are exhausted.
3. **Audit the Auditor (Mandatory — Do Not Defer Blindly):**
   - Primary-source-verify the blinded auditor's biggest new factual claims before applying edits.
   - Explicitly decide which critiques are **earned** (factual/math/loophole fixes → apply) vs. **unearned** (misread context/timeline → reject with reason).
4. **Apply Fixes & Report Brief Audit Delta:** Deliver the revised final output plus a concise 2–5 bullet **Audit Delta** summarizing what actually changed and any single weakest remaining assumption.
