# Learning Scorecard — What the Brain Measures and Why

Purpose: after 3–5 months the system should be *materially smarter* — not "we sent more
emails" but "we know who buys, which pain opens the door, and what words earn replies."
That only happens if measurement is designed before Email 1.

## Metric hierarchy (in priority order)

Every review starts at the top. A lower metric is only interesting for explaining the
one above it.

1. **Revenue** — closed orders attributed to the campaign. Track first-order value and
   12-month expected value separately (a store program recurs; first order understates).
2. **Opportunities** — Sal-confirmed potential deals with a live next step.
3. **Qualified conversations** — positive reply + ICP fit + real exchange (≥2 replies or
   a call).
4. **Positive replies** — `INT*`, `REF`, `TIM`-with-window (see reply-taxonomy.md).
5. **Replies** — any human reply (OOO/unsub excluded).
6. **Delivery** — delivered rate, bounce rate, spam complaints, sequence completion.

Volume sits deliberately at the bottom: sends are a cost, not an achievement.

## The unit of learning: the cell

A **cell** = persona × company-size band × industry group × message angle (× cadence
variant when we test structure). Every contact belongs to exactly one cell. All metrics
roll up by cell AND by each dimension independently, so 6 small cells of 100 still
produce readable signal per-dimension (600 sends per angle-pair, ~300 per persona, etc.).

Minimum cell size before reading results: ~100 sends completed through email 3.
Below that, treat numbers as anecdote, not signal.

## Per-cell scorecard (weekly)

| Metric | Definition | Guardrail / target |
|---|---|---|
| Delivered % | delivered / sent | ≥ 97% |
| Bounce % | hard bounces / sent | < 2% (pause list source at 3%) |
| Spam complaint % | complaints / delivered | < 0.1% hard ceiling (Google cutoff is 0.3%; we act at 1/3 of it) |
| Reply % | human replies / delivered | calibrated in decision-package §12 |
| Positive reply % | positive / delivered | primary V1 optimization metric |
| Positive:negative ratio | positive / (NEG + NEG-HOT) | direction check for angle quality |
| Referral % | REF / replies | persona-precision signal |
| "Not my job" % | NOT-RESP / replies | persona-error signal |
| Qualified conversations | count | reviewed absolutely, not as rate |
| Opportunities / Revenue | count / $ | reviewed monthly + cumulative |
| Reply-by-email # | which touch produced each reply | validates cadence length — if E4–E5 produce <10% of replies, shorten |
| Angle resonance quotes | +PAIN verbatims harvested | copy bank input |

## Dimension rollups (the actual learning)

Reviewed bi-weekly, these answer the strategic questions:

- **Persona league table**: positive-reply % and referral-direction by title group ×
  size band. Output: who owns this problem at 50 vs 200 vs 500 employees — *empirically*.
- **Angle league table**: positive-reply % and +PAIN rate by angle. Output: which pain
  actually opens doors (gifting pressure vs onboarding vs multi-location).
- **Industry map**: reply quality + HAS-VND saturation by industry group. Output: where
  the underserved demand is.
- **Timing curve**: reply rates by calendar week overlaid on the seasonal calendar.
  Output: when gifting messaging actually peaks (we have a hypothesis; the data will
  correct it).
- **Copy signals**: subject-line open proxy (see note), first-line variant performance,
  CTA type → reply type mapping (does "want an example?" produce INT-EX replies that
  convert to conversations, or dead ends?).

**Tracking-pixel note:** open tracking degrades deliverability and lies (Apple MPP
auto-opens). V1 runs **without open tracking**. Subject lines are judged by reply rate
of their variant, not opens. Link tracking only from email 3+ where a link exists at all.

## Attribution rules

- A conversation/opportunity/revenue belongs to the cell + email # that produced the
  first positive reply.
- Inbound that arrives "dark" (website form, phone call) from a company in an active
  sequence within 30 days of a touch → tagged campaign-influenced, reported separately.
  Don't over-claim, don't ignore.
- `TIM` re-touches that convert later credit the original angle AND the re-touch — the
  pair is the lesson (right angle, wrong month).

## Review cadence

- **Daily (automated, minutes):** guardrails only — bounces, complaints, `NEG-HOT`,
  `INT*` alerts to Sal. Any guardrail breach auto-pauses the affected cell.
- **Weekly (Sal + Brain, 20 min):** per-cell scorecard, new reply classifications
  confirmed, +PAIN quotes reviewed, anything pausable/scalable flagged.
- **Bi-weekly:** dimension rollups; kill/scale/iterate decisions on cells.
- **Monthly:** funnel top-to-bottom (revenue backwards), V-next planning input.

## Decision rules (pre-committed, so results — not moods — decide)

- A cell 50% below the campaign-median positive-reply rate after 150 completed
  sequences → kill or rewrite; don't nurse it.
- A cell 50% above median → double its allocation next batch; draft a sharper variant.
- Persona with referral-rate > 25% of replies → retarget that cell to the *referred-to*
  title, keep the angle.
- Any structural change (touch count, spacing, CTA type) ships as a *new variant cell*,
  never as an in-place edit — otherwise the data means nothing.
- Never change subject + opener + CTA + audience at once in one cell. One meaningful
  variable per cell per version. (Angles differ across cells — that's the parallel test —
  but within a cell across versions, isolate the change.)

## What "smarter after 3–5 months" concretely means

By end of month 4 the Brain should be able to answer, with data:

1. Which 2 personas produce the most qualified conversations per 100 sends, per size band.
2. Which pain angle wins for each persona (and which produced warm-but-no).
3. Which industries are saturated (HAS-VND) vs open.
4. The empirical company-size floor and sweet spot.
5. Which CTA type produces conversations (not just replies).
6. The real seasonal timing curve for gifting interest.
7. A ranked language bank of prospect phrasing per pain (from +PAIN harvesting).
8. Cost per qualified conversation, and first-revenue attribution.

These eight answers ARE the deliverable of V1–V3. Revenue is the goal; these are what
make revenue repeatable.
