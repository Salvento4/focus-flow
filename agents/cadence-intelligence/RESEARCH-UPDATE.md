# Research Update — Correcting the Overcorrection

Aug 6, 2026. Supersedes the strategy calls in RESEARCH-PACKAGE.md where they conflict.
**Nothing sent. No code. No credits. Wave 0 still paused.**

## What I got wrong, stated plainly

The prior package treated *"zero observed orders in the Printavo payment sample"* as
near-disqualifying for onboarding, gifting and uniform programs, and recommended demoting
them to small tests on that basis. **That inference was invalid.** The sample is 71 invoices
against ~3,000 invoice IDs, card payments only, one rep's book. It can support existence
claims. It cannot support absence claims. I applied a standard to the internal data that I
had been enforcing on every external source, and got it backwards.

The correction does not reverse everything — the *positive* findings stand (trades repeat,
fitness concentrates dollars, events have clean triggers). What changes is that onboarding
and gifting return to the portfolio as **funded exploration**, not as demoted afterthoughts.

---

## 1. Updated Motion Evidence Map → [research/motion-evidence-map.md](research/motion-evidence-map.md)

Nine motions, each with internal strength, external strength, concentration risk, persona
evidence, geography evidence, trigger evidence, evidence state, and testing role.

| Motion | State | Role |
|---|---|---|
| Crew / recurring apparel | `PROVEN_INTERNAL` | **CONTROL** |
| Event / drop merchandise | `PROVEN_INTERNAL` | **CONTROL** |
| Fitness / race merchandise | `PROVEN_INTERNAL_WITH_CONCENTRATION_RISK` | **CONTROL, capped** |
| Bulk apparel | `PROVEN_INTERNAL` | Substrate — weak as a lead |
| Company stores | `SUPPORTED_EXTERNAL` | **MECHANISM** (may lead in specific segments) |
| Employee onboarding | `SUPPORTED_EXTERNAL` | **EXPLORATION** |
| Employee gifting | `SUPPORTED_EXTERNAL` | **EXPLORATION** |
| Hi-vis / safety workwear | `EXPERIMENTAL` | **EXPLORATION** |
| Promotional products | `EXPERIMENTAL` | Attach-on |

## 2. Control motions

**Crew apparel into trades** · **Event/tournament merch** · **Fitness drops (volume-capped)**.
These carry ~65–70% of V1. Their job is to produce a **measured baseline** — reply rate,
qualified-conversation rate, cost per conversation — that exploration motions can be judged
against. Without a control, an exploration result is uninterpretable.

## 3. Exploration motions

**Onboarding** (strong external evidence: late kit ≈ no kit, 74% of HR unsure, only 50%
ship before start date; plus a real trigger in hiring activity) · **Gifting** (seasonally
perishable — test this year or wait one) · **Hi-vis/safety** (emerging internal signal into
the strongest ICP).

~30–35% of V1, split so no single unproven motion carries the wave. **Lower confidence
means lower volume — not exclusion.** Past revenue must not trap Apparel Boss inside its
current mix.

## 4. Company Store role

**Default: MECHANISM / enablement capability**, introduced after relevance is established.
It can enable onboarding, recurring ordering, uniform replenishment, allowances,
multi-location programs and gifting.

**But no universal prohibition.** Company Store *may lead* where segment evidence shows the
store itself is the buyer's primary problem. The one segment where internal evidence
actually supports that today is **youth sports / tournaments / boosters** — the only stores
with observed order flow (8 and 7 open orders at launch). There, "a store your families
order from" *is* the product. Elsewhere it stays the mechanism.

## 5. Three-conversation model — **PARTIAL**

Tested against both datasets rather than assumed.

**Where it holds:** the A/B distinction is real and economically grounded — in B the buyer
is a reseller, so inventory risk and margin replace price as the objection. That is
`VERIFIED` from independent gym-software sources and matches internal drop-buying behavior.
C is operationally distinct (hard dates, size curves, sponsor-logo reorders).

**Where it strains:** two observed accounts don't classify cleanly — an automotive retailer
($9,833: promo + apparel + a 500-hat event program, so A *and* C) and an aviation FBO
($7,227). Roughly 14% of observed customers were unclassifiable by industry at all. And the
model rests on n=42 customers from one mailbox.

**Verdict: `PARTIAL` — adopt as a routing hypothesis, not canon.** It explains the evidence
better than the many-industry model and collapses ten verticals into three testable
families, which is a real gain. But it must earn canonical status from reply data.
**Industry becomes a modifier** (vocabulary, constraints) rather than a top-level family —
that part is well supported.

## 6. Geography hypothesis

```
LOCAL_REVENUE_CONCENTRATION   = VERIFIED_INTERNAL
LOCAL_CAUSES_BUYER_PREFERENCE = UNKNOWN
```

Candidate confounds, none resolved: referral clustering · Sal's historical selling geography ·
place-bound industries (~34% of industry spend sits in inherently rooted verticals) · actual
buyer preference.

**Not resolvable by assertion or by more external research** — PPAI and ASI don't measure
buyer-supplier distance at all, confirmed. **Resolve by design:** matched LOCAL and
NON_LOCAL cells within the same motion and persona, same copy except the geography-dependent
line. That comparison is the only instrument that answers it. Built into §12.

## 7. Trigger + planning window model → [research/seasonal-triggers.md](research/seasonal-triggers.md)

Replaces any smooth seasonal curve. Each trigger carries **trigger date → planning window →
outreach window → execution window**.

| Trigger | Planning | Outreach | Execution |
|---|---|---|---|
| Race / tournament date | 8–12 wks prior | **6–10 wks prior** | 4–6 wks prior |
| Construction hiring ramp | Dec–Jan | **Jan–Feb** | Feb–Apr |
| Fall outerwear reorder | Jul–Aug | **Aug–Sep** | Sep–Oct |
| Brand drop cycle | 8–10 wks prior | 6–8 wks prior | 4–6 wks prior |
| Rental contract anniversary | 6 mo prior | **3–4 mo prior** | at window |
| 9–12 mo since last order | — | **at month 9** | on reply |
| Holiday party / year-end | Aug–Sep | **Sep–early Oct** | Oct–Nov |
| Decorated holiday orders | Aug–Sep | **Sep 8–Oct 5** | by early Oct |

⚠️ **Every execution window above is an *industry* norm, not an Apparel Boss commitment.**
No Apparel Boss deadline may be stated until Sal verifies actual capability.

## 8. Exploit / Explore portfolio

Cadence Intelligence manages a portfolio, not a repetition of history. **Exploit** = motions
with demonstrated internal demand. **Explore** = motions external evidence supports that
Apparel Boss has never marketed. Target ~70/30, reviewed each wave. An exploration motion
that beats control on qualified-conversation rate at threshold n gets promoted; one that
fails twice at adequate n gets retired. **Neither history nor market research alone sets the
mix.**

## 9. Concentration risks — quantified as far as the data safely permits

| Risk | Measure | State |
|---|---|---|
| Single account | One fitness/apparel brand = **30.0% of all observed revenue** ($36,061 / 15 invoices) | `VERIFIED` (within sample) |
| Top-5 customers | **61%** of observed revenue | `VERIFIED` (within sample) |
| Top-10 customers | **81%** | `VERIFIED` (within sample) |
| Agency-referral channel | **≥$13,229 = ~23% of fitness revenue, ~11% of total observed**, directly traceable to one creative-agency referral | `VERIFIED` minimum |
| Whether the 30% top account came via that referral | Not established | **`UNKNOWN`** |
| Whether fitness/event buyers are sourceable by cold outbound | Not established. The agency's own words — *"mainly fitness brands/gyms"* — suggest channel influence beyond the verified minimum | **`UNKNOWN`** |
| Promotional products | Nearly all from one automotive account | `VERIFIED` |

**Rule: a concentrated channel is not proof that cold outbound can recreate that market.**
Fitness stays a CONTROL motion (its internal demand is real) but at **capped volume** until
cold-sourceability moves from `UNKNOWN` to measured.

## 10. Claims NOT yet safe for copy

| Claim | Status | What's needed |
|---|---|---|
| **"Decorating hi-vis can void ANSI/ISEA 107 compliance"** | Technical claim `VERIFIED` via secondary sources (3M bulletin, Ergodyne, HiVis Supply, PIP). **Standard itself paywalled — not primary-verified** | Primary standard text, and confirmation the specific area limits apply as stated |
| **"Apparel Boss provides compliance expertise"** | ⚠️ **`UNKNOWN` — a different claim entirely** | Sal must confirm actual operational capability: does the shop check logo area against garment class today? **No copy permission** |
| **"Only 3% of races offer women's sizing; women are 54% of participants"** | Single source (RaceDirectorsHQ). **Scope unverified:** what population of races, what year, how measured, whether 54% is US-wide or that source's sample | Verify both figures' scope and date, and confirm the scope matches the prospect being emailed |
| **Any Apparel Boss turnaround or deadline** | `UNKNOWN` | Sal states real lead times per motion → capability registry |
| **Uniform-rental contract terms** (auto-renewal, liquidated damages) | MED, **adversarial sources** (competitors and cancellation consultancies) | Independent verification before naming in copy |
| **Company store adoption/engagement figures** | Vendor-sourced | Do not cite |

**Gate: nothing in this table may appear in a prospect-facing email until its row resolves.**

## 11. Updated Router input contract

Per motion, the Router receives:

```
motion: { id, evidence_state, internal_strength, external_strength,
          concentration_risk, geography_relevance, trigger_relevance,
          persona_evidence, experiment_status, volume_cap }
```

This lets routing distinguish **PROVEN FIT** from **PROMISING EXPERIMENT** — and lets the
scorer apply different confidence and volume ceilings to each. Prospect-level fields are
unchanged: see [research/router-contract.md](research/router-contract.md).

## 12. Updated V1 test design

**Four questions, in priority order — and only these:**
1. Do CONTROL motions produce a measurable baseline? (Without this, nothing else is readable)
2. Does EXPLORATION beat, match, or trail control at equal effort?
3. Does LOCAL positioning add incremental value over NON_LOCAL? (the geo-holdout)
4. Which persona actually owns each conversation?

**Cell design** — small, matched, deliberately not testing everything:

| Cell | Conversation | Motion | Role | Geo |
|---|---|---|---|---|
| 1 | A | Crew apparel — trades | CONTROL | **LOCAL** |
| 2 | A | Crew apparel — trades | CONTROL | **NON_LOCAL** |
| 3 | C | Event / tournament merch | CONTROL | mixed |
| 4 | A | Onboarding | EXPLORATION | mixed |
| 5 | B or A | Gifting | EXPLORATION | mixed |

Cells 1 vs 2 are the **geo-holdout**: identical motion, persona and copy except the
geography-dependent line. That is the only design that separates preference from artifact.
Cells 1+2+3 vs 4+5 is the control-vs-exploration read. Volume follows the 70/30 split.

Wave 0 (15 contacts, system validation) is unchanged and still runs first.

## 13. What this research changed

- **Onboarding and gifting are restored** to funded exploration. My earlier demotion rested
  on an invalid absence inference.
- **A portfolio replaces a single bet.** Control motions give the baseline; exploration
  keeps the upside. Neither history nor market research alone decides.
- **Company Store is the mechanism by default, but may lead** where segment evidence
  supports it — and youth sports/boosters is the one segment where it currently does.
- **The three-conversation model is `PARTIAL`**, adopted as a routing hypothesis. Industry
  demotes to a modifier — that part is well supported.
- **Geography splits into two separate propositions**, one verified and one unknown, with a
  designed test instead of an assertion.
- **Seasonality becomes triggers with four-stage windows** rather than a calendar.
- **Concentration is quantified**, including the honest limit: the agency referral accounts
  for a *verified minimum* of 23% of fitness revenue, with the largest account's origin
  still `UNKNOWN`.
- **Two attractive findings are quarantined** from copy until their scope and our capability
  are verified.

## 14. What remains unknown

**Blocking specific copy:** Apparel Boss's real lead times per motion · whether the shop has
actual hi-vis compliance capability · the true scope of the 3%/54% race-sizing figures ·
independent verification of rental contract terms.

**Blocking strategic confidence:** whether local causes preference or merely reflects reach ·
whether fitness/event buyers are cold-sourceable outside the referral channel · whether the
30%-of-revenue top account came through that channel · true company-wide revenue and industry
mix (71 of ~3,000 invoices, one rep, card payments only).

**Structurally unavailable:** PPAI Premium and ASI End-Buyer research (member-paywalled, and
the likeliest direct answers on proximity) · Reddit, G2, Glassdoor replies, ContractorTalk
and HVAC-Talk full threads. Where only vendor sources existed, findings stay
`INSUFFICIENT_DATA` rather than being upgraded.

**One standing methodological rule, learned the hard way here:** a partial sample can prove
that something happened. It cannot prove that something did not.
