# Prospect Score — Why Is This Company Being Emailed?

A transparent 100-point score. Its output is not just a ranking — it is a **written
selection reason** that must be renderable as one plain sentence, and that sentence
drives which motion and which angle the prospect receives.

If the Brain cannot produce that sentence, the prospect does not enter the campaign.

## The four components

### 1. COMPANY FIT — 35 points
| Input | Points | Source |
|---|---|---|
| Employee count 100–500 | 15 | ZoomInfo `employeeCount` |
| Employee count 50–99 or 501–999 | 9 | " |
| Employee count 25–49 | 4 | " |
| Industry in a target cluster | 10 | `industryList` |
| Distributed/multi-site structure evident | 5 | sub-unit types, verified per account |
| US, reachable, real operating company | 5 | manual/derived |
| **Disqualifiers (score → 0):** school district, government body, nonprofit/association, franchise single-unit, staffing agency, another promo/apparel company, employee count unverifiable | | |

### 2. NEED SIGNAL — 30 points
| Input | Points | Reasoning |
|---|---|---|
| 1-yr employee growth ≥ 10% | 12 | Hiring = recurring onboarding volume — the strongest legitimate need proxy we can source |
| 1-yr growth 3–10% | 6 | " |
| Uniform-heavy / field workforce | 8 | Recurring apparel need is structural, not seasonal |
| ≥ 3 locations (verified) | 6 | Distribution complexity |
| 100+ employees (gifting scale) | 4 | Gift logistics get real above ~100 people |

### 3. INTENT — 20 points
| Input | Points |
|---|---|
| Signal score ≥ 90, within 30 days | 20 |
| Signal score 70–89, within 30 days | 14 |
| Signal score ≥ 70, 31–60 days old | 7 |
| NY-region topic (home-market proximity) | +3 (cap 20) |
| No signal | 0 |

**Intent can never lift a company past the fit gate.** A company failing COMPANY FIT
is out regardless of a score of 100 — this is exactly what the intent-quality audit
demands (roughly half the top-scoring pool is schools, nonprofits and junk records).
Intent ranks companies **inside** an already-qualified population. It never rescues fit.

**Intent fields tagged on every prospect** (whether or not intent fired), so the
intent-vs-non-intent comparison is possible later:

| Field | Example |
|---|---|
| `intent_topic` | "Employee Recognition and Reward Merch {Apparel Boss}" |
| `intent_score` | 91 |
| `intent_audience_strength` | B |
| `intent_date` | 2026-07-25 |
| `intent_influenced_selection` | true / false |
| `intent_points_awarded` | 14 |

`intent_influenced_selection` is true only when the intent points changed the outcome —
i.e. the prospect would have scored below its wave threshold without them. That's the
field that makes the eventual question answerable: **did intent predict revenue, or just
predict noise?**

### 4. PERSONA FIT — 15 points
| Input | Points |
|---|---|
| Target-department contact, verified email, accuracy ≥ 90 | 15 |
| Target-department contact, verified email, accuracy 85–89 | 11 |
| Adjacent title only (e.g. exec at a small company) | 7 |
| No reachable target contact | **excluded — do not enter** |

## Thresholds

| Score | Action |
|---|---|
| **75–100** | Wave 1 eligible. Highest-conviction, human-reviewed. |
| **55–74** | Wave 2+ eligible. |
| **40–54** | Hold. Re-score if a new signal fires. |
| **< 40** | Do not contact. |

## The selection sentence (mandatory output)

Every enqueued prospect carries a one-line reason, stored and reviewable:

> *"~180-employee specialty contractor, 4 locations, headcount up 14% this year,
> HR Manager reachable — entering Motion A (onboarding) on the hiring-growth signal."*

> *"~120-employee law firm in NY, no growth signal, fired the recognition-merch intent
> topic at score 91 eleven days ago, Office Administrator reachable — entering Motion B
> (gifting) on the seasonal window."*

Rules for that sentence:
1. Every clause traces to a stored field with a timestamp.
2. It states the **strongest single** reason, not all of them — that reason picks the
   angle (see personalization-rules.md).
3. It never references intent as something we observed about them. Internal only.
4. Sal can read any prospect's sentence and immediately judge whether the email should
   go. That's the point: the score is auditable, not a black box.

## What the score deliberately does NOT include

- Revenue (unreliable at this size; sub-unit records carry wild figures — a 92-employee
  record showed $24.7B).
- Tech stack (no plausible link to merch ownership).
- Seniority-for-its-own-sake — an HR Manager is a better target than a CHRO here.
- Anything we cannot cite. No inferred "probably has gifting complexity" points.
