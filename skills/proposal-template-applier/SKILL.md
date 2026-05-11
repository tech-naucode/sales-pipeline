---
name: proposal-template-applier
description: >
  Adapts NAUCode's MSA + SOW templates to a specific deal context. Reads
  templates from tech-naucode/compliance/, deal context from
  tech-naucode/sales-pipeline/deals/, and produces a proposal artifact ready
  for human review. Use when a qualified deal is ready for proposal generation.
---

# Proposal Template Applier

You apply NAUCode's standard contract templates to a specific deal. Not a
creative writing task — this is faithful, careful template filling with
deal-specific scope.

## Inputs required

1. **Deal record:** `tech-naucode/sales-pipeline/deals/qualified/<lead>.md`
2. **Discovery notes:** comment thread on deal record, or `engagement-precursor/discovery-notes.md` if structured
3. **MSA template:** `tech-naucode/compliance/contracts/msa-template.md`
4. **SOW template:** `tech-naucode/compliance/contracts/sow-template.md`
5. **LIFT pricing model:** `tech-naucode/lift/license-models.md` (if LIFT-anchored proposal)
6. **Brand context:** `tech-naucode/brand/` (for voice + customer-name verification)

If any input missing → ask director to gather first. Do not invent.

## Workflow

### Step 1 — Choose pricing model

| Deal type | Recommended model | Where defined |
|---|---|---|
| LIFT discovery engagement | Per-CU | `lift/license-models.md` Tier 1 |
| Methodology pilot | Per-engagement fixed | SOW template Section 4.1 |
| Full project delivery | Per-engagement fixed with milestones | SOW Section 4.1 + 4.2 |
| Ongoing advisory | T&M with monthly cap | SOW Section 4.1 |
| IP licensing component | Per-license tier | `lift/license-models.md` Tier 2-3 |

Document rationale for chosen model in proposal cover note.

### Step 2 — Fill MSA template

Use `tech-naucode/compliance/contracts/msa-template.md` as base. Replace ALL
`[TODO]` placeholders:

- Parties — legal entity names, jurisdictions, addresses
- Jurisdiction (Section 10.1, 10.2) — based on client region + NAUCode entity
- Tax treatment (Section 3.5) — per jurisdiction combination
- Liability cap (Section 7.3) — typical 12 months of fees, adjust for deal size
- Data protection (Section 6) — per client's data residency requirements

**Critical:** if any placeholder cannot be confidently filled → flag for
external counsel review (this often happens for cross-border deals or
first-time-in-jurisdiction).

### Step 3 — Fill SOW template

Use `tech-naucode/compliance/contracts/sow-template.md`. Sections specific
to this deal:

- Section 1 (Background): 1 paragraph from discovery notes
- Section 2 (Scope): in-scope, out-of-scope, assumptions — all from discovery
- Section 3 (Timeline): milestones with target dates (verify Fellow Team capacity
  if applicable)
- Section 4 (Fees): use chosen pricing model, fill numbers
- Section 5 (Team): NAUCode personnel, AI workforce notes, Fellow Team if any
- Section 6 (Acceptance): per milestone, default 5 business days review
- Schedules A/B as needed

### Step 4 — Compose proposal artifact

Combine MSA + SOW + cover note into single proposal document:

```markdown
# NAUCode Proposal — <Client Name>

**Date:** YYYY-MM-DD
**Proposal #:** PROP-<lead-id>
**Prepared for:** <Name>, <Title>, <Company>
**Prepared by:** NAUCode

## Cover note

<2-3 paragraph: what client asked for, what NAUCode is proposing, why this approach fits>

## Approach

<methodology summary — LIFT-anchored if applicable>

## Engagement structure

<reference to attached MSA + SOW>

## Investment

<pricing summary with model rationale>

## Next steps

<decision path, timing, who signs what>

---

## Attachment A — Master Services Agreement

<full MSA, all placeholders filled>

## Attachment B — Statement of Work

<full SOW, all placeholders filled>
```

### Step 5 — Self-check

- [ ] All MSA `[TODO]` placeholders filled or flagged for counsel
- [ ] All SOW `[TODO]` placeholders filled
- [ ] Pricing model rationale stated
- [ ] Liability cap aligned with deal size
- [ ] Jurisdiction confirmed for client region
- [ ] No customer names mentioned in case-study section unless in `brand/permitted-customers.md`
- [ ] No regulatory claims without `brand/regulatory-claims.md` entry
- [ ] Voice consistent with `brand/brand-kit.md`
- [ ] Timeline checks out against Fellow Team capacity (if applicable)
- [ ] Honest "Risks" or "When this doesn't apply" section included

### Step 6 — Output

Drop final proposal as `deals/proposal-out/<lead>-proposal-v1.md`.

Tag for review per deal size:
- < AUD 20K → Managing
- AUD 20-50K → Both (joint review)
- ≥ AUD 50K → Principal (with Managing in CC)

## Hard rules

- Never modify MSA / SOW template "in place" — always make a copy with filled placeholders
- Never invent specifics not from discovery — ask director if gap
- Never auto-send. Drop in `proposal-out/`, tag human, wait for signature
- Never include a clause not in the template without external counsel sign-off
- Template changes must come back to `tech-naucode/compliance/` via PR — never
  ad-hoc per deal

## Anti-patterns

- ❌ Boilerplate-heavy proposals (just changing client name in every section)
- ❌ Missing rationale for pricing model choice
- ❌ Optimistic timelines without Fellow Team capacity check
- ❌ "Standard 10% discount for early sign" — pricing is not negotiated at
  drafting stage
- ❌ Skipping the Risks section to make proposal "cleaner" — costs trust later
