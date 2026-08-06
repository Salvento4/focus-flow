# ZoomInfo Intent Strategy

Measured Aug 6, 2026. Credit-free calls only (`search_intent`, `search_contacts_v2`,
`lookup`). No enrichment credits consumed. No contact lists extracted.

## Correction to the earlier finding: there are 8 topics, not 3

Apparel Boss has **eight** custom intent topics provisioned — the earlier pass found
three. All are category "Custom Intent," department Marketing, job function Brand
Management. Two are geo-targeted, which nobody appears to be using.

| Topic | US signals, 50–999 emp |
|---|---|
| Online Company Store – **New York Region** | 713 *(all sizes; regional topic)* |
| Company Store and Swag Fulfillment Platforms | 469 |
| Employee Swag and Merch Programs | 221 |
| Employee Recognition and Reward Merch | 212 |
| Corporate Uniform and Workwear Programs | 202 |
| Online Company Store Platforms | 47 |
| Online Company Store – South Florida Region | *(low; folded into totals)* |
| Corporate Merch Fulfillment and Distribution | **0 — dead topic** |

## Pool sizing (US, 50–999 employees, all live topics)

| Filter | Signals |
|---|---|
| All scores | **1,520** |
| Score ≥ 70 | **601** |
| Score ≥ 90, since Jul 1 | **328** |
| Score ≥ 70, uniform-heavy industries | **136** |
| Score ≥ 70, **NY/NJ/CT** | **123** |

Signals ≠ unique companies — one company can fire on several topics, so unique
companies are meaningfully fewer. Plan against ~60–70% of these numbers.

**Freshness is good.** Signals cluster on weekly stamps (Jul 11, Jul 18, Jul 25,
Aug 1); 1,178 of 1,520 landed since Jul 15. This is a live feed, not a stale export.

## ⚠ The critical finding: intent does NOT mean qualified

Sampling the ten **highest-scoring** companies in our core 100–500 band returned:

**Plausible ICP:** SMITHGROUP (architecture), IKG (industrial grating), Metrolina
Nephrology, Universal Pediatrics, Data2Logistics, Perform Properties, Rightsline.

**Not ICP at all:** Wadsworth City Schools (a school district), "Education"
(educationoasis.com — a junk/generic record), Yogurt Hut (a frozen yogurt shop
carrying a 100–500 employee tag), Sigma Delta Tau (a sorority), Idyllwild Nature
Center (a county parks department), Bail Hotline Bail Bonds — whose listed website is
`libertyimmigration.com`, a name/domain mismatch that flags a bad record.

**Roughly 40–50% of the top-scoring pool is unusable.** Score 100 with audience
strength A means *someone at that record consumed matching content* — it does not mean
they are a company we can serve. Intent is a **boost inside the score, never an
automatic qualification.** Every intent account still passes the same company-fit gate
as a cold account, and a human eyeballs the wave-1 list before it sends.

Also note: sampled scores of 61–67 are common, and audience strength "C" dominates.
The `signalScoreMin: 70` floor is doing real work — it cuts the pool by ~60%.

## Contact supply inside intent accounts is not a constraint

Across seven sampled intent-active companies, filtered to verified email + accuracy ≥85:
**48 HR-department contacts** and **1,025 Marketing/Operations contacts**. Example: a
VP/Director of Human Resources at SMITHGROUP, accuracy 94, record updated July 2026.
We will not run short of reachable people.

## How intent maps to motion (signal → message)

| Topic fired | Motion | Reasoning |
|---|---|---|
| Employee Recognition and Reward Merch | **B — Gifting** | Recognition/reward research is gifting-adjacent |
| Employee Swag and Merch Programs | **B — Gifting** (Q4) / A off-season | Broadest topic; season decides |
| Company Store and Swag Fulfillment Platforms | **A — Onboarding** | Fulfillment interest implies recurring per-person shipping |
| Online Company Store Platforms | **A — Onboarding** | Same |
| Corporate Uniform and Workwear Programs | **Hold for V2 uniform motion** | Different buyer, different pitch — don't force it into A or B |
| Online Company Store – NY Region | **A or B + local proximity boost** | Home-market advantage; Sal can actually visit |

## Operating rules

1. **Never state or imply we can see their research.** No "noticed you were looking
   into…". It's creepy, it invites a "how do you know that" reply, and the signal is
   probabilistic. Intent silently raises priority and picks the angle. That's all.
2. Pull weekly; treat a signal as fresh for **30 days**, then it stops boosting.
3. Apply `signalScoreMin: 70` as the floor for wave inclusion.
4. Never target the "Corporate Merch Fulfillment and Distribution" topic (returns zero
   — it needs rebuilding or retiring in ZoomInfo).
5. The two regional topics are an underused asset — NY-region signals get a proximity
   boost in the score and may earn a Long Island / tri-state reference in copy.
6. Log which topic drove entry. If gifting-topic accounts out-reply swag-topic accounts,
   that reshapes targeting in V2.

## Housekeeping to raise data quality (no purchases)

- ZoomInfo GTM context is empty: no ICPs, no personas, no competitors, and the product
  "offerings" are duplicated. Writing the ICP and the four personas in improves
  ZoomInfo's own scoring. Requires admin rights — **a Sal decision, not a purchase.**
- The dead topic should be rebuilt or retired.
