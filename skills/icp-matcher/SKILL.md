---
name: icp-matcher
description: >
  Scores a lead against NAUCode's Ideal Customer Profile. Returns 0-100 score
  with breakdown across 4 dimensions: firmographic fit, engagement level,
  intent signals, timing indicators. Use whenever a new inbound is being
  triaged or a qualified lead needs re-scoring.
---

# ICP Matcher — NAUCode

Score: 0-100. Higher = closer to NAUCode's ICP.

## NAUCode ICP (current draft)

Based on Principal's initial enterprise focus + Oceania launch playbook
context. **Calibrate after 5+ deals.**

### Primary ICP

- **Industry:** SaaS, fintech, B2B software (knowledge work + LCNC contexts)
- **Company size:** 50-500 employees (sweet spot 100-300)
- **Region:** Australia / New Zealand (Oceania launch), Vietnam (domestic)
- **Buyer role:** CTO, VP Engineering, Head of Product, Director of Engineering
- **Pain signal:** "We can ship code but can't predict outcomes" / "Project planning is unreliable" / "We're using AI but uncertain about direction"
- **Buying signal:** Has consulting budget; has tried 1-2 methodologies before; not first-time with external consultants

### Secondary ICP (medium-fit, deprioritize but engage)

- Series A/B startups (30-100 employees) with technical CEO
- Enterprise innovation labs (within Fortune 1000)
- AI-product companies needing methodology framework

### Out-of-ICP (politely decline)

- Pre-product startups (< 10 employees) — wrong stage
- Pure dev-shop replacement (we don't compete on rate)
- Regulated industries requiring on-site work (healthcare, government)
- Companies seeking "AI strategy consulting" without engineering context
- Companies wanting team augmentation (we're methodology + delivery, not body shop)

## Scoring rubric — 4 dimensions × 25 points

### Dimension 1 · Firmographic fit (0-25)

| Signal | Points |
|---|---|
| Industry in primary ICP (SaaS, fintech, B2B software) | +10 |
| Company size 100-300 (sweet spot) | +8 |
| Company size 50-100 OR 300-500 | +5 |
| Region AU/NZ/VN | +5 |
| Region Singapore / other SEA | +3 |
| Region US/EU | +2 |

### Dimension 2 · Engagement level (0-25)

| Signal | Points |
|---|---|
| Specific NAUCode content cited (LIFT, Certainty Units) | +10 |
| Read deep content (LIFT method, lift.html deck) | +8 |
| Referred by named contact | +7 |
| Reached out via specific channel relevant to NAUCode | +3 |

### Dimension 3 · Intent signals (0-25)

| Signal | Points |
|---|---|
| Explicit ask: "we want to evaluate LIFT methodology" | +15 |
| Mention budget: "we have $X for this" | +5 |
| Decision timeline mentioned: "decision by [date]" | +5 |

### Dimension 4 · Timing indicators (0-25)

| Signal | Points |
|---|---|
| Recent leadership change (new CTO/VP Eng) | +5 |
| Recently funded (Series A+ in last 6 months) | +5 |
| Specific event mentioned (failed project, missed deadline) | +10 |
| Quarter-end / FY-end procurement window approaching | +5 |

## Classification thresholds

| Score | Classification | Action |
|---|---|---|
| 90+ | **Hot** | Immediate outreach, Principal involvement at discovery call |
| 70-89 | **SQL** (Sales Qualified) | Move to `qualified/`, schedule discovery |
| 50-69 | **MQL** (Marketing Qualified) | Nurture sequence, monitor for stronger signal |
| 30-49 | **Cold** | Add to monthly nurture, no immediate touch |
| < 30 | **Out-of-ICP** | Polite decline OR route to non-NAUCode resource |

## Output format

```yaml
icp_score: 78
classification: SQL
breakdown:
  firmographic: 23 / 25
  engagement: 15 / 25
  intent: 20 / 25
  timing: 20 / 25
notes: |
  Strong fit — SaaS, 200-employee, AU region, CTO is buyer, cited LIFT
  methodology in inbound. Timing weak (no specific event), but budget mentioned.
recommended_action: Move to qualified, schedule discovery call this week.
escalate_to: managing-consultant
```

## Calibration

After 5+ deals (won and lost):

- If too many false positives (SQL → lost): tighten thresholds
- If missing real-fit (low score → won via human override): loosen specific dimensions
- Re-publish updated rubric in this file with changelog

## Anti-patterns

- ❌ Score inflation to please pipeline volume metric
- ❌ Score 1 dimension above 25 max (treat as cap, not soft limit)
- ❌ Auto-classify before reading the inbound's actual content
- ❌ Use this rubric for renewal / upsell scoring — different model needed
- ❌ Forget to calibrate — rubric without feedback decays
