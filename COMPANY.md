---
schema: agentcompanies/v1
kind: company
slug: sales-pipeline
name: NAUCode Sales Pipeline
description: >
  Central pipeline for NAUCode enterprise deals. Lead intake, ICP matching,
  proposal drafting, deal tracking from prospecting to close. Spawns
  consulting-engagement repos on close. Reads ICP + LIFT pricing model from
  shared infrastructure. Distinct from gtm-au (regional GTM execution) —
  sales-pipeline is cross-region central pipeline.
version: 0.1.0
license: proprietary
tags:
  - sales
  - pipeline
  - enterprise
  - proposals
metadata:
  parent_org: NAUCode
  primary_language: en
  approval_required: true
  asset_type: operating-engine
  reads_from:
    - brand
    - knowledge
    - lift
    - compliance
  writes_to:
    - knowledge
  spawns:
    - engagement-<client>-<period>  # on deal close
  owner_role_qualify: managing-consultant
  owner_role_close: principal-consultant
  state_machine: true   # deals/ folder is state machine
---

# NAUCode Sales Pipeline

> **Lead intake → qualified → proposal → won → spawn engagement.**

Central pipeline for NAUCode enterprise deals. One instance — not per-region.
Regional GTM operating companies (gtm-au, future gtm-vn, gtm-us) feed into
this pipeline.

## Pipeline state machine

```
deals/
├── prospecting/      ← Raw leads, not yet qualified
├── qualified/        ← ICP match confirmed, fit verified
├── proposal-out/     ← Proposal sent, awaiting response
├── negotiation/      ← Active back-and-forth
├── won/             → spawn engagement-<client>-<period>
└── lost/             ← With reason coded for pattern learning
```

Lead moves between folders. AI workers update; humans approve threshold crossings.

## Agents (3)

| Slug | Role | Model |
|---|---|---|
| `inbound-router` | Receives raw inbound, classifies, ICP matches | Gemini Flash |
| `proposal-drafter` | Generates proposal from template + LIFT pricing model | Gemini Pro |
| `pipeline-tracker` | Cross-deal dashboard, flag stalls, propose moves | Gemini Pro |

## Skills (2)

| Slug | Purpose |
|---|---|
| `icp-matcher` | Score lead against NAUCode Ideal Customer Profile |
| `proposal-template-applier` | Adapt MSA + SOW templates per deal |

## Governance

| Deal value | Qualification | Closing | Reference |
|---|---|---|---|
| < AUD 5,000 | inbound-router auto-qualify if ICP match | Managing approval | `hq/routing-rules.md` |
| AUD 5,000 – 20,000 | Managing review | Managing approval | |
| AUD 20,000 – 50,000 | Managing review | Joint approval | `hq/quality-gates.md` G-01 |
| ≥ AUD 50,000 | Joint review | Principal approval (sale) + signature | G-01 + G-03 (SOW) |

## Reads from

- `tech-naucode/knowledge/03-ai-ready/lead-qualification_tree.md` for ICP scoring
- `tech-naucode/lift/license-models.md` for IP licensing component of deals
- `tech-naucode/compliance/contracts/msa-template.md` for contract structure
- `tech-naucode/compliance/contracts/sow-template.md` for engagement scope
- `tech-naucode/brand/` for voice in proposals
- `tech-naucode/gtm-au/` for regional context when AU-originated lead

## Spawn on win

When deal closes (moves to `deals/won/`):

1. `pipeline-tracker` generates new repo name: `engagement-<client-slug>-<YYYYqN>`
2. Creates engagement repo from template (TODO — engagement template not yet
   created; first close will scaffold it)
3. Copies signed contracts + SOW from this pipeline's deal record
4. Sends activation signal to `consult` for engagement workflow takeover
5. Archives this deal record in `deals/won/` with pointer to spawned engagement

## Distinct from gtm-au

| | `sales-pipeline` | `gtm-au` |
|---|---|---|
| Scope | All NAUCode deals, all regions | AU/NZ pilot client BD specifically |
| Stage handled | Inbound qualification → close | Outbound BD generation → handoff |
| Output | Closed deals → engagement spawns | Qualified AU leads → fed into sales-pipeline |
| Cadence | Continuous | Time-bound (Oceania launch window) |

GTM operating companies are the **front-end generators**. sales-pipeline is the
**central pipeline**. AU lead from gtm-au → enters `sales-pipeline/deals/qualified/`.

## Status

Skeleton with agents + skills + state machine folders. Production-ready when:

- Engagement template exists for spawn-on-win
- ICP defined explicitly in `knowledge/03-ai-ready/`
- First 3 deal qualifications calibrate ICP rules
