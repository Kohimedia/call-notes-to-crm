# Call Notes to CRM

Turns raw post-call notes or transcripts into a structured CRM update draft with fields, next step, task, and redaction flags.

## What it does

After a discovery call, notes live in a notebook, a voice memo, or a chat thread, and the CRM
stays empty. A week later nobody remembers the next step and the forecast is a guess. This skill
converts **raw post-call notes or a transcript into a structured CRM update draft**: fields to
fill, a qualification snapshot, the agreed next step and task, and the data to redact. It captures
at the source without turning the rep into a data-entry clerk, and it never lets an AI silently
write personal data into the CRM.

## When to use

**Use when:**
- A discovery or follow-up call just ended and notes or a transcript exist.
- A rep needs the call turned into fields, a next step, and a task.
- Qualification needs a consistent snapshot for the pipeline.
- A manager wants call notes standardised across the team.

**Do not use when:**
- The call has not happened; use `discovery-call-prep`.
- The user wants historical records repaired; use `crm-data-cleanup`.
- The user wants an automatic CRM write or follow-up. Refuse; a human applies and sends.
- The notes contain health, financial, or identity data without a lawful basis and redaction.

Trigger phrases: "turn these call notes into CRM fields", "update the deal from this call", "log
this call", "summarise the call for the CRM".

## Works with

Claude Code, OpenAI Codex, OpenCode, and any Agent Skills-compatible tool.

## Install

This is a text-only Agent Skill. It needs no API keys, scripts, or services.

| Tool | User-level install | Project-level install |
|---|---|---|
| Claude Code | `~/.claude/skills/call-notes-to-crm` | `.claude/skills/call-notes-to-crm` |
| OpenAI Codex | `~/.agents/skills/call-notes-to-crm` | `.agents/skills/call-notes-to-crm` |
| OpenCode | `~/.config/opencode/skills/call-notes-to-crm` | `.opencode/skills/call-notes-to-crm` |
| Other Agent Skills tools | your tool's skills directory | your project's skills directory |

### Claude Code

```bash
git clone https://github.com/Kohimedia/call-notes-to-crm.git ~/.claude/skills/call-notes-to-crm
```

### OpenAI Codex

```bash
git clone https://github.com/Kohimedia/call-notes-to-crm.git ~/.agents/skills/call-notes-to-crm
```

Older Codex builds read `~/.codex/skills/call-notes-to-crm` instead. If Codex does not
detect the skill, enable skills in `~/.codex/config.toml`:

```toml
[features]
skills = true
```

### OpenCode

```bash
git clone https://github.com/Kohimedia/call-notes-to-crm.git ~/.config/opencode/skills/call-notes-to-crm
```

### Other agents

Place this folder wherever your agent loads `SKILL.md` files. The skill is
model-agnostic and follows the Agent Skills standard.

## Example

A CRM update draft with labelled sections:

```
## Call Summary
## CRM Field Draft
## Qualification Snapshot
## Next Step & Task
## Conflicts with Current Record
## Data Minimisation & Redactions
## Audit Line
```

Worked example (fictional, illustrative): **Teratai Works Sdn Bhd**, a fictional Shah Alam agency,
logs a call with a prospect.

| CRM field | Proposed value | Source |
|---|---|---|
| Deal stage | Discovery completed | "still exploring" |
| Pain | Manual stock reconciliation | "reconcile in Excel monthly" |
| Decision role | Operations director buys | "she signs off" |
| Next step | Send checklist by Friday | agreed on call |

Health details about a staff member are redacted and excluded.

## What's inside

- `SKILL.md` — the skill instructions.
- `references/sources.md` — sources used, with dates.
- `examples/example-output.md` — a worked example.
- `evals/cases.yaml` — 10 evaluation cases.

## Evaluation

This skill ships with 10 cases: 6 normal, 2 edge, 2 adversarial. See
`evals/README.md` and `evals/results/summary.md`.

Status: passed 9/10 cases (mean score 88.3) on 2026-12-06.

## Regional notes

Malaysia-first: calls may mix English, BM, and Manglish; write field values in the CRM's language
but keep quotes faithful. Use RM and Malaysian date format.

PDPA: minimise personal data, redact sensitive data, and never store health or financial details in
free-text fields without a lawful basis. Do not export call data to a third-party model without a
lawful basis and redaction.

**Portability notes (SEA):** data-protection law and recording-consent rules change by country;
keep the method and confirm the lawful basis.

## License

MIT. Maintained by Kohi Media (Kohimedia on GitHub).
