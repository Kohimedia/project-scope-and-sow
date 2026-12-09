# Project Scope and SOW

Draft a written scope of work for Malaysian agencies: deliverables, standards, timelines, client inputs, and exclusions.

## What it does

Agencies lose margin on work never written down. A verbal "yes" becomes unpaid revisions, and
the invoice argument is "I thought that was included." This skill turns an agreed engagement
into a written scope of work: what is delivered, to what standard, by when, what the client
provides, and what is explicitly **not** included. The output is a discussion-ready draft for
professional review, not a contract. **Non-goals:** proposal, price, legal terms, onboarding.

## When to use

**Use when:**
- A client has verbally agreed, or paid a deposit, and delivery must be defined.
- A fixed-fee project needs a written boundary before kickoff.
- A scope-creep dispute must be reset in writing.
- A retainer needs a monthly deliverable baseline.

**Do not use when:**
- The deal is still being sold. Use `proposal-drafter`.
- The question is "how much should we charge". Use `retainer-pricing-calculator`.
- The project is signed and delivery is starting. Use `client-onboarding-checklist`.
- The user wants an enforceable contract; refer to a lawyer.

Trigger phrases: "write the SOW", "scope this project", "what's included", "the client keeps
adding things".

## Install

This is a text-only Agent Skill. It needs no API keys, scripts, or services.

### Claude Code

```bash
git clone https://github.com/Kohimedia/project-scope-and-sow.git ~/.claude/skills/project-scope-and-sow
```

### OpenCode

```bash
git clone https://github.com/Kohimedia/project-scope-and-sow.git ~/.config/opencode/skills/project-scope-and-sow
```

### OpenAI Codex

```bash
git clone https://github.com/Kohimedia/project-scope-and-sow.git ~/.agents/skills/project-scope-and-sow
```

### Other agents

Place this folder wherever your agent loads `SKILL.md` files. The skill is
model-agnostic and follows the Agent Skills standard.

## Example

Labelled sections: Scope Summary; Parties and Objective; Scope Table; Deliverables and
Acceptance; Exclusions; Assumptions and Dependencies; Client Responsibilities; Timeline and
Milestones; Change Control; Commercial Reference; Sign-off; Review Notice.

Worked example (fictional): **Kawan Digital Sdn Bhd**, a Petaling Jaya agency, scopes a brand
refresh and website for **Selera Warisan Sdn Bhd**, a frozen-food SME in Klang.

| # | Deliverable | Format | Acceptance |
|---|---|---|---|
| 1 | Brand direction | 12-slide deck, two routes | One route chosen in writing |
| 2 | Logo suite | SVG, PNG, one-colour | Client brand review passes |
| 3 | Website | Six responsive pages, staged | Two rounds; staging sign-off |
| 4 | Handover | Admin guide, one call | Client admin completes a test edit |

Exclusions: product photography outside Klang Valley, copy beyond six pages, paid ads,
ongoing social media, hosting and domain fees, extra BM translation. Assumptions: client
supplies logo files and product facts by the agreed date; if late, the timeline shifts by the
same days. Client provides one decision maker and returns feedback within five working days.
Commercial reference: fixed fee per the separate pricing model. Review notice: discussion
draft for professional review, not legal advice.

## What's inside

- `SKILL.md` — the skill instructions.
- `references/sources.md` — sources used, with dates.
- `examples/example-output.md` — a worked example.
- `evals/cases.yaml` — 10 evaluation cases.

## Evaluation

This skill ships with 10 cases: 6 normal, 2 edge, 2 adversarial. See
`evals/README.md` and `evals/results/summary.md`.

Status: passed 9/10 cases (mean score 89.6) on 2026-12-06.

## Regional notes

- RM, Malaysian dates, BM/EN. Keep terms Malaysians use in English (SEO, landing page, API).
- Do not assert tax treatment; confirm SST and e-Invoice reporting with a qualified accountant
  and current LHDN guidance before invoicing.
- Deposit norms and payment terms are commercial decisions; state them and assume no default
  percentage.
- Confirm entity names against SSM records. Minimise personal data in briefs.
- SOW and contract templates are for discussion and professional review, not legal advice.

**Portability notes (SEA):** currency, registry, tax authority, and contract law change by
country. Keep the structure; swap local references and have a local professional review terms.

## License

MIT. Maintained by Kohi Media (Kohimedia on GitHub).
