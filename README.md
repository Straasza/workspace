# Workspace

Reusable agent skills and field notes for ML engineering, software engineering, research, and analytical workflows.

## Contents

| Path | Type | Summary |
| --- | --- | --- |
| [`.agents/skills/quality-audit/SKILL.md`](.agents/skills/quality-audit/SKILL.md) | Agent Skill | Standalone forced-action verification pass (Tier 1 inline audit or Tier 2 blinded red-team subagent) that operationalizes checks against stale-context drift, denominator/math errors, precision theater, methodological sycophancy, and accidental deletions. |
| [`notes/human_agent_collaboration_playbook.md`](notes/human_agent_collaboration_playbook.md) | Playbook | Human-side workflow for high-stakes collaboration: 3-pass architecture (Author → Blinded Red-Team → Audit the Auditor), human-vs-agent division of labor, anti-oscillation prompt hygiene, and when to freeze. |
| [`notes/agent_failure_modes.md`](notes/agent_failure_modes.md) | Field Note | Compact taxonomy of 6 recurring LLM reasoning/behavioral failure attractors and 3 distinct mechanical failure modes that motivate the playbook and `quality-audit` skill. |

## Using Skills

Each skill under `.agents/skills/` is self-contained and has no runtime dependency on `notes/`. Copy or symlink it into your agent's skills directory:

```bash
cp -r .agents/skills/quality-audit /path/to/your/.agents/skills/
```

## License

[MIT](LICENSE)
