# Targeting Data — ZoomInfo Validation (measured Aug 6, 2026)

21 count-oriented ZoomInfo calls (account: apparelboss org). No contact exports —
counts, field availability, and small samples only.

## Headline findings

1. **A warm pool already exists.** Apparel Boss has 3 custom intent topics provisioned
   in ZoomInfo — `Corporate Merch Fulfillment and Distribution`, `Employee Recognition
   and Reward Merch`, `Employee Swag and Merch Programs` — and a live check found
   **547 intent signals** (≈400–500 unique US companies, 50–999 employees) with fresh
   dates (late July–Aug 1, 2026), scores to 100. These companies are researching this
   category *right now*. This is the highest-probability wave-1 audience and nobody is
   apparently working it.
2. **TAM is not a constraint; precision is the game.** US companies 50–199: 227,548;
   200–499: 59,622; 500–999: 20,437. The four "uniform-heavy/distributed" industry
   clusters cover ~81% of the whole pool — industry filtering is a prioritization
   lever, not a scarcity problem. Small, well-chosen cells are the right design (which
   the mission already mandates).
3. **Persona reality check (contact title counts, US 50–499 employees):**
   "Human Resources" ~325k · "Operations Manager" ~156k · "Office Manager" ~116k ·
   "Owner" ~184k (at 25–199) · **"Employee Experience" ~1,300 — effectively
   nonexistent below 500 employees.** Consequence: EX is a *message theme* aimed at HR,
   not a targetable persona at our size. This corrects the original persona list.
4. **GTM context in ZoomInfo is empty** (no ICPs, no personas, no competitors; only 3
   duplicated product "offerings"). The ICP/personas from this package should be
   written back via `update_gtm_context` (admin) — ZoomInfo scoring improves when set.

## Pool sizes (measured)

| Segment | Band | Companies |
|---|---|---|
| All US | 50–199 | 227,548 |
| All US | 200–499 | 59,622 |
| All US | 500–999 | 20,437 |
| Trades/Field/Home services (`construction`,`consumerservices`,`energy`) | 50–999 | 48,939 |
| Logistics + Manufacturing (`transportation`,`mfg`) | 50–999 | 64,837 |
| Healthcare + Hospitality (`healthservices`,`hospitals`,`hospitality`) | 50–999 | 51,665 |
| Professional services (`bizservice`,`legal`,`finance`,`insurance`,`realestate`) | 50–999 | 84,024 |

(~93% of 50–999 companies sit at 50–499; per-cluster 50–499 numbers are ratio
estimates: trades ~45k, logistics/mfg ~60k, health/hosp ~48k, profsvc ~78k.)

## Who owns the problem at which size (title availability)

- **≤199 employees:** Owner/President (densest persona per company) + Office Manager.
- **50–499:** HR titles are the reliable center of gravity; Operations Manager is the
  co-persona in uniform-heavy industries.
- **500+:** People Ops / Employee Experience titles start existing; also where
  established vendors/programs are likeliest (later wave).

## Signals available for the Brain

**Free on every company record:** employee count, revenue, industry, city/state,
website. **Search-filterable:** 1yr/2yr employee growth rate (onboarding-demand proxy),
metro/state/zip-radius, business model, tech attributes, description keywords,
funding (via intent search), sub-unit/hierarchy filters (multi-location proxy).
**Contact-quality filters:** accuracy score (use ≥85), has-email, last-updated.

**Signal reliability at 50–1,000-employee scale (tested):** custom **intent** is the
most reliably populated; **news is sparse/stale; scoops rarely fire**. Use
enrich-signals only on already-qualified accounts, not for scanning.

**Not directly available:** an explicit number-of-locations field (approximate via
sub-unit filters or verify manually per account) and a job-postings feed (use growth-
rate filters instead). Multi-location personalization is therefore *inference-tier*
unless verified per-account.

## Recommended wave-1 filters

- **Tier 1 — Intent-active (warmest, start here):** `search_intent` on the 3 custom
  topics, US, 50–999 employees, score ≥70, pulled weekly. ~400–500 unique companies in
  the current window. Route: ≤199 → Owner + Office Manager; 200+ → HR titles.
- **Tier 2 — Core cold (uniform-heavy):** US, 50–499, industries
  [`construction`,`consumerservices`,`energy`,`transportation`,`mfg`], first cut with
  1-yr employee growth ≥10% (growing = onboarding volume; est. 10–25k companies).
  Persona pull: one title phrase per query ("Human Resources"; fallback "Operations
  Manager"/"Office Manager"), accuracy ≥85, email required.
- **Tier 3 — Seasonal gifting (Sept–Oct):** professional services + healthcare/
  hospitality clusters, HR + Marketing personas — merch is brand/gifting-led there.

## Mechanics gotchas (for the Brain's list-building code)

- `jobTitleList` with multiple phrases applies **AND** semantics — one phrase per
  call, or use `departmentList` ("Human Resources", "Operations", "C-Suite") /
  `managementLevelList` instead.
- Title counts are contains-matches (magnitude, not census).
- Default company sort surfaces revenue outliers/sub-unit records (e.g., 92-employee
  "EY Americas" at $24.7B) — expect hygiene filtering at list-build time.
- `enrich_company_signals` consumes credits; searches/lookups were credit-free.
