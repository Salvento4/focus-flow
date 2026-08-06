# §3 Local vs Non-Local Strategy

**Verdict: differentiate LOCAL from NON_LOCAL — but not for the reason sellers usually
give, and not with mileage tiers.**

## The finding that matters most: mileage bands are not justified

`VERIFIED` — and this is a confident "no evidence exists," not a gap in searching. The
question was attacked from four directions (procurement policy, academic literature,
industry research, trade press). Three independent lines converge:

1. **Where "local" is legally defined, it is defined by jurisdiction — never by radius.**
   A procurement-policy review listing eleven operative questions for defining a "local
   vendor" covers jurisdictional boundary, tax nexus, ownership, physical presence,
   remit-to address, branch offices. **Not one mentions distance, radius, or miles.**
   Philadelphia, Chicago, Placer County and Chico all define local by jurisdiction;
   Spokane County reports local spend by **ZIP code**.
2. **Academic research measures proximity as log-distance plus a same-city dummy.** The
   log form matters practically: it implies constant *proportional* effect, so 10→20 miles
   is the same-sized step as 100→200. **Equal-width bands are the wrong functional form
   even if distance does matter.**
3. **The only radius definitions found live in local-*food* procurement** ("within 100
   miles of the county courthouse"), driven by labeling rules, not supplier psychology.

**Use instead:** a binary or three-state **metro flag** — same metro/CBSA (Long Island +
NYC), adjacent region, everything else. If an operational cut is needed, use **drive-time
/ route reachability**, which is a *supplier cost* variable with real support — not a
*buyer perception* variable. Never present mileage tiers as reflecting buyer psychology.

## The eight candidate local benefits, rated separately

**None of the eight is directly evidenced by a buyer survey in this category.**

| Benefit | Evidence | State | Confidence |
|---|---|---|---|
| **(c)(d) Faster samples / delivery** | PPAI (Oct 2025): **68.8% of distributors report end buyers prioritize faster turnaround and rush delivery — the #1 priority**, above customization (64.6%) and price (60.4%). **Geographic proximity appears nowhere in the priority list.** ASI (Sept 2024): the 25–34 cohort will spend more with partners who "help them save time and get products faster" | `VERIFIED` that *speed* is the priority; `INFERRED` that proximity delivers it | MED-HIGH / MED |
| **(f) Supporting a local business** | Real, codified — **but essentially only in government procurement.** 11 states have local-preference laws (1.5–10% preferences). NIGP *opposes* them; held unconstitutional in IL, CA, NY, GA courts. **Zero private-sector B2B survey evidence found** | `VERIFIED` (public sector) / `UNKNOWN` (private) | HIGH / — |
| **(a) Trust / reduced vendor risk** | Peer-reviewed supply-chain work finds proximity reduces information asymmetry via "soft information… hard to communicate by digital tools." **But those studies examine listed firms, R&D investment and trade credit** — not $3,000 embroidery orders | `INFERRED`, weak transfer | LOW-MED |
| **(g) Easier problem resolution** | Responsiveness clearly drives retention (80% of B2B buyers have switched over service misalignment). **No evidence proximity is what produces it** | `INFERRED` | LOW |
| **(h) Shipping cost/time** | No buyer survey, industry study, or research quantifying this as a selection driver | `UNKNOWN` | — |
| **(b) Visiting the facility** | **Complete blank.** No evidence visits occur, are wanted, or influence awards. One of the most asserted local benefits in seller marketing and the least evidenced | `UNKNOWN` | — |
| **(e) Face-to-face relationship** | ⚠️ **ACTIVE COUNTER-EVIDENCE.** Gartner (n=632 buyers): **61% prefer a rep-free buying experience**, rising to 67% in 2026. But buyers *do* want seller involvement "for tasks requiring contextual expertise, such as assessing product fit." **They want expertise, not presence** — and expertise ships remotely | `VERIFIED` | MED-HIGH |

## ⚠️ The confound: our own local skew may not mean what it looks like

Internal data `VERIFIED` that Apparel Boss's paying base is Long Island / NYC metro. Two
competing explanations survive, and **no external source can separate them:**

- **Referral clustering.** Word-of-mouth is the dominant discovery channel for distributors,
  and referral networks are geographically clustered. This produces local revenue
  concentration **with no buyer preference for proximity at all.** Apparel Boss's own data
  supports this — one agency referral generated the largest observed invoice and multiple
  fitness accounts.
- **Place-bound verticals.** PPAI's sales-by-industry breakdown: Education 13.0%, B2B
  services 12.5%, Construction 9.4%, Healthcare 7.5%, Nonprofit 6.6%, Government 4.9%.
  `ESTIMATED`: the four inherently site-bound verticals ≈ **33.9% of industry spend**.
  These buyers are rooted *as institutions* — a local shop's book skews local because the
  biggest buying verticals are place-bound, not because buyers prefer nearby suppliers.

**A geo-holdout test in outbound is the only way to settle this.** It should be an explicit
V1 design goal — see §8.

## One corroborating behavioral data point

Spokane County FY2008 purchase orders: local vendors took **44.60% of PO count but only
29.13% of dollar value**; non-local took 55.40% of count and **70.87% of value**.
`INFERRED`: proximity correlates with **more, smaller** orders; larger awards go non-local.
Single jurisdiction, single year, 2008, public sector — LOW-MED confidence.

**Worth noting:** this is the same shape as Apparel Boss's internal split — local trades
are 40% of customers but 20% of dollars, while the large-dollar concentration sits
elsewhere. Two unrelated datasets, same pattern. Not proof, but it is the kind of
convergence worth designing a test around.

## Where proximity matters least: company stores

`VERIFIED`: online sales reached **$6.83B = 25.5% of industry sales in 2024** (+35.85%),
with **online inventoried stores at $2.35B**. **Large distributors generate 68% of
inventoried-store sales** — scale advantage in exactly the motion where proximity cannot
operate. `INFERRED` from channel mechanics (never directly tested): in a company-store
motion shipping direct to dispersed employees, **none of the eight candidate benefits can
function** — nobody visits, nobody picks up. **Treat company-store prospects as a
proximity-neutral segment.**

## What substitutes for proximity when non-local

- **Demonstrated contextual expertise, not presence** — the most actionable finding.
  Lead with applied specificity (decoration method for their garment and use case, sizing
  and spec guidance, compliance knowledge), not relationship-building or "come see our shop."
- **Reviews, references and peer proof** — reported as the most trusted source in late-stage
  B2B buying, though the data is vendor-published and tech-skewed (LOW-MED).
- **Responsiveness as a trust proxy** — reportedly 29% of B2B companies don't respond to
  basic inquiries at all. If accurate, reliable responsiveness is a cheap, entirely
  location-independent differentiator.

## Two citations to never reuse

1. **The PPAI "locally sourced products" stat** (20% of distributors saw greater preference
   for locally sourced products) is about **where the product is manufactured** —
   carbon footprint and traceability — **not buyer-to-supplier distance.** It is widely
   miscited as proximity evidence. Do not.
2. **A uniform-rental company's "Local vs National" page** lists nine local advantages and
   zero national ones, citing a survey with no date, methodology, sample or link that could
   not be located. Marketing, not evidence.

## Blocked sources

Reddit (confirmed blocked, zero results) · G2 · ScienceDirect (403) · Gartner press
releases (403) · **PPAI Premium Research and ASI End-Buyer Research Series — both
member-paywalled, and both the sources most likely to answer this directly.** PPAI's
34-page flagship sales study was fetched and confirmed to contain **no geographic or
regional breakdown of any kind. The industry does not measure this.**

## Bottom line for cadence design

The evidence does not support *"buyers prefer local suppliers."* It supports: buyers
prefer **speed** and **applied expertise**; a majority prefer **low-touch digital buying**;
the fastest-growing channel is one where **proximity cannot operate**; and our own local
skew is **substantially explainable by referral clustering and place-bound verticals**.

- **LOCAL cadences:** lead on turnaround and route-serviceable responsiveness — the
  evidenced benefit. Not "support a local business," which has no private-sector support.
- **NON_LOCAL cadences:** substitute proof of contextual expertise, references, and
  responsiveness for presence.
- **Company-store prospects:** proximity-neutral. A local-flavored pitch has no evidenced
  advantage.
