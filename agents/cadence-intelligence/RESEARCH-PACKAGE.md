# Cadence Intelligence — Research Package

Research workstream deliverable, Aug 6 2026. **Nothing sent. No Salesloft changes. No
ZoomInfo credits consumed. No production code.** Wave 0 remains paused and intact.

> ⚠️ **Partially superseded.** [RESEARCH-UPDATE.md](RESEARCH-UPDATE.md) corrects an
> overcorrection in this document: it treated *"zero observed orders in a partial payment
> sample"* as near-disqualifying for onboarding, gifting and uniform programs. That
> inference was invalid — 71 invoices against ~3,000 IDs cannot support an absence claim.
> Motion states, portfolio roles and the V1 test design in the update take precedence.
> The research findings below stand; the strategy calls built on that inference do not.

Evidence rules: **[research/evidence-grammar.md](research/evidence-grammar.md)** — every
finding below carries state (`VERIFIED`/`INFERRED`/`ESTIMATED`/`UNKNOWN`), provenance,
source, date, confidence and scope.

---

## ⚠️ Read this first — the three findings that change the strategy

**1. What we designed does not match what Apparel Boss has ever sold.**
`VERIFIED / customer_history` — onboarding kits, uniform programs and corporate gifting
have **zero observed orders** across 71 invoices and 42 customers (Jul 2023–Aug 2026).
They appear only in outbound copy. Company stores show 14 builds but **~zero paid store
orders in the one month accounting explicitly audited** — five of the fourteen are demos.
Meanwhile the revenue that exists comes from **local trades buying crew apparel** (40% of
customers) and **fitness/event brands buying drops** (47% of dollars).
*Fair counterweight: absence of orders is not proof of absent demand — these were never
marketed. But V1 as designed bets on an unproven offer, to a persona we have never closed,
in a geography with no revenue history. Three unproven bets at once.*

**2. It is three conversations, not ten industries — and one of them we would have sold
backwards.** Conversation **A** "outfit my crew" (an expense), **B** "help me sell merch to
my community" (a COGS/margin problem), **C** "N units by a hard date" (a project). Within A,
industry differences are vocabulary swaps. Between A/B/C the conversations differ
fundamentally. **In B the buyer is a reseller — price is not the objection, inventory risk
and margin are.** B is 47% of Apparel Boss's dollars, and pitching it like A would have
missed entirely.

**3. "Buyers prefer local" is not supported — but LOCAL/NON_LOCAL should still differ.**
`VERIFIED`: the #1 buyer priority in this industry is **turnaround speed** (68.8%);
proximity appears nowhere in the priority list. **61–67% of B2B buyers prefer a rep-free
buying experience.** Private-sector buy-local preference has **zero survey evidence** — all
buy-local data is B2C. And **no evidence exists anywhere for mileage bands**; where "local"
is legally defined it is by jurisdiction, never radius. Our own local skew is substantially
explainable by referral clustering and place-bound verticals — **a live, unresolved
confound that only a geo-holdout test can settle.**

---

## §1 Cadence Intelligence Model — what the agent knows and decides

**Decides:** which motions deserve active campaigns · when a motion becomes timely · which
conversation type (A/B/C) applies · which industries warrant distinct messaging · which
personas likely own the problem · whether geography changes the offer · which objections to
pre-empt · how cadences should evolve · what is approaching at 30/60/90/180 days.

**Does not:** create Salesloft people · enroll contacts · send · write to CRM · consume
ZoomInfo credits · maintain a prospect database. Those belong to the implementation session.

**Role separation** (kept strictly): *Cadence Intelligence* = what cadence families should
exist. *Prospect Intelligence* = what we know about this company. *Cadence Routing* = which
cadence fits this prospect. *Partnership Gap* = why we're relevant and what friction to
reduce.

**Decision inputs, in priority order:** conversation type (A/B/C) → motion → trigger with
lead time → persona → geography flag → objection pre-empt → cadence version.

**Every decision emits:** the selection reason, the evidence state of each input, and the
confidence. **A decision cannot be more confident than its weakest input.**

## §2 Sales Motion Map → [research/motion-map.md](research/motion-map.md)

**KEEP/EXPAND:** crew apparel replenishment (trades) · event/participant merch · fitness
brand drops. **TEST:** hi-vis/safety (strongest new wedge — ANSI/ISEA 107 logo limits can
void compliance, which turns decoration into verifiable expertise) · uniform-rental
displacement (the contract auto-renewal window is a dated, findable trigger) · onboarding
kits and gifting (real external demand, zero internal proof) · client gifting as a Q4
bolt-on. **DEPRIORITIZE:** trade-show exhibitor swag (zero buyer voice — every source was a
vendor) · recruiting merch (structural: campus recruiting is a large-employer motion, the
buyer doesn't exist in our ICP) · **service awards — hypothesis falsified**, Terryberry
(40,000+ clients), O.C. Tanner and Workhuman own it, and the moat is HRIS milestone
tracking we cannot build. **Company stores: expansion mechanic on existing accounts, not an
acquisition headline.**

One genuinely ownable fact found: IRS caps business gifts at $25/recipient, **but items
≤$4 permanently imprinted and distributed regularly are exempt and fully deductible as
advertising. Decoration is the tax qualifier** — no gifting platform can claim that.

## §3 Local vs Non-Local → [research/local-vs-nonlocal.md](research/local-vs-nonlocal.md)

**Use a binary same-metro flag. Do not build 25/50/100-mile tiers** — no evidence supports
mileage thresholds, and academic work models distance as *log*-distance, meaning
equal-width bands are the wrong functional form even if distance matters.
**LOCAL:** lead on turnaround and route-serviceable responsiveness (the evidenced benefit),
not "support a local business" (no private-sector evidence). **NON_LOCAL:** substitute
demonstrated contextual expertise, references and responsiveness for presence — buyers
want expertise, not presence, and expertise ships. **Company-store prospects are
proximity-neutral**: in a motion that ships to dispersed employees, none of the eight
candidate local benefits can operate.

## §4 Industry Modifier Map → [research/industry-conversation-map.md](research/industry-conversation-map.md)

Three conversations, not ten cadences. **Tier 1:** construction/trades (strongest — plus
the ANSI compliance differentiator) · fitness/gyms/event brands (highest dollars; sell
margin not price) · event organizers (hard dates, a *findable named role*, annual reorder
with updated sponsor logos, and a quantified unserved gap: **3% of races offer women's
sizing against 54% female participants**) · HVAC/field services.
**Structurally unfavorable:** franchises (approved-vendor lists make us a breach risk) ·
facilities/janitorial (uniform rental's home turf) · staffing, nonprofits, professional
services, home care (all `INSUFFICIENT_DATA` — vendor assertions only).

Vocabulary matters: contractors say *"shirts and hoodies," "company clothing," "the crew,"
"hi-vis."* They never say *"logo wear," "branded merchandise," "corporate apparel," "swag."*

## §5 Persona Ownership · §6 Objection Model → [research/persona-and-objections.md](research/persona-and-objections.md)

**Persona correction:** the people who have actually signed orders are **owners, office
managers, project managers**. HR and Marketing appear almost exclusively on the
company-store side — the side with no revenue. Prior wave-1 plans centered HR; the record
doesn't support that at these company sizes. **Procurement is a negative target**, not a
gatekeeper to win.

**Objections that messaging can genuinely reduce:** minimums and stuck inventory (our most
defensible answer) · price, reframed as risk via pre-order · "current process works," but
only by naming a specific recognizable friction · wrong person, via an explicit routing ask.
**Not addressable:** franchise vendor lists (disqualify) · rental lock-in (wait for the
dated window) · genuinely low order frequency (correctly disqualifying).

**The preventable half:** six self-inflicted frictions cost more qualified prospects than
any market objection — a storefront a tester called *"fake"*, emailing five people at one
company in forty minutes, a "Final Follow-Up" followed by four more emails, repeated
feature-list bullets, a booked call that never happened, and unverified capability claims.
All fixable without persuading anyone.

## §7 Seasonal Opportunity Map → [research/seasonal-triggers.md](research/seasonal-triggers.md)

**Model triggers with lead times, not a calendar.** Internal revenue shows no meaningful
quarterly concentration (Q1 19 / Q2 20 / Q3 16 / Q4 16). Demand is driven by dated events:
race and tournament dates (order 4–6 weeks out, +15–25% uplift), the construction hiring
ramp (recruit Feb–Mar → onboard Mar–Apr), fall outerwear reorders, brand drop cycles,
rental contract anniversaries, 9–12 months since last order, holiday parties.

**NOW:** fall event merch and trades outerwear. **NEXT (Sep 8–Oct 5):** the only real
gifting window this year. **FORWARD:** prepare the Feb–March construction ramp.
**STRATEGIC:** spring race-season list building over winter — race directors choose vendors
well before the 4–6 week order window.

## §8 Cadence Composition Rules

**Composable, not hundreds of sequences.** A modifier earns a variant **only if it changes
the value proposition or buyer psychology** — otherwise it's a merge field.

| Dimension | Changes strategy? | Treatment |
|---|---|---|
| **Conversation type (A/B/C)** | **Yes — fundamentally** | **Separate cadence families.** Non-negotiable |
| **Motion** | **Yes** | Separate cadence within a family |
| **Trigger + lead time** | **Yes — sets timing and urgency** | Drives send window and the "why now" line |
| **Persona** | **Yes** | Opener variant only; body constant |
| **Geography (binary metro flag)** | **Yes — but modestly** | LOCAL leads on turnaround; NON_LOCAL on expertise. **One variable, two states** |
| **Industry within a conversation** | **Mostly no** | Vocabulary + constraint slots (hi-vis class, scrubs, brand standards) |
| **Company size** | Partly | Scales the scenario; shifts persona at <50 vs >100 |
| **Intent** | **No** | Prioritization only. Never referenced in copy, never a qualifier |
| Seniority, revenue band, tech stack | **No** | Not variants |

**Rule of thumb: 3 conversation families × ~2 motions each × persona opener variants ×
2 geography states.** Roughly a dozen live cadences, not hundreds.

**Design the geo-holdout into V1.** Since the local/non-local confound cannot be settled
externally, matched LOCAL and NON_LOCAL cells within the same motion and persona are the
only way to answer it. This should be an explicit V1 objective.

## §9 Cadence Step Principles → [research/cadence-step-principles.md](research/cadence-step-principles.md)

4–5 steps (replies flatten after 4–5 while complaint rates roughly triple; but steps 3–5
produce over half of meetings). 25–80 words at touch 1. One CTA, question form. Interest
before time. At most one pure bump; every other touch changes angle. The final touch is
final. One contact per company. **Optimal step count and spacing for *this* audience remain
`UNKNOWN` — encode as hypothesis, settle with step-level reply attribution.**

## §10 Data Required From the Router · §11 Learning Requirements → [research/router-contract.md](research/router-contract.md)

Required in: employee count, industry, geography flag, persona/role, contact
reachability, **and a written selection reason**. Every field carries an evidence state; a
field without one is rejected.

Required back: per-send decision record, per-outcome result including **verbatim reply
text**, and the qualified-progression block (conversation → opportunity → won → order
value). ⚠️ **`VERIFIED`: no automated path exists today** — no Salesloft, CRM or revenue
source is reachable; ZoomInfo's engagement browser returns empty. Replies and bounces are
readable from Gmail. **Until the progression block flows, the agent optimizes toward reply
quality and must say so rather than implying it optimizes toward revenue.**

## §12 Current UNKNOWNs

**Blocking (must be answered before the affected copy ships):**
1. **Apparel Boss's real production lead times and capacity per motion** — every deadline
   in §7 is an *industry* norm, not ours. No turnaround may be promised until Sal states it.
2. **Whether the local skew is preference or marketing artifact** — geo-holdout test only.
3. **Whether ICP-B (fitness/events) is sourceable outside the one agency referral** that
   produced much of it. If not, it's a channel, not a market.

**Material but not blocking:** true company-wide revenue and industry mix (71 of ~3,000
invoice IDs observed, one mailbox) · genuine seasonality · margin by product or industry ·
customer employee counts · lead source for the historical base · company-store recurring
volume beyond one audited month · prevalence of career-fair-swag skepticism · staffing,
nonprofit, home-care and professional-services demand · whether facility visits matter at
all · shipping cost as a selection driver.

**Structurally unavailable:** PPAI Premium and ASI End-Buyer research (member-paywalled —
the two sources most likely to answer the proximity question directly) · Reddit, G2,
Glassdoor replies, ContractorTalk and HVAC-Talk full threads (blocked or paywalled). Where
only vendor sources existed, findings are marked `INSUFFICIENT_DATA` rather than upgraded.

## §13 Implementation Handoff

For the execution session. Machine-implementable, no production code written here.

**Entities to encode:** `conversation_type` (A/B/C) · `motion` (14 mapped, with verdicts) ·
`trigger` (dated, with lead time) · `persona` (with confidence) · `geography_flag`
(binary metro; **no mileage bands**) · `objection` (with pre-empt strategy) ·
`cadence_version` (immutable, versioned) · `capability_claim` (VERIFIED/UNKNOWN gate) ·
`evidence_record` (state + provenance + source + date + confidence + scope).

**Hard rules to enforce in code:**
1. Reject any prospect without a written selection reason.
2. Reject any copy containing a capability claim not `VERIFIED` in the registry.
3. Never reference intent data in copy; intent adjusts priority only.
4. One contact per company per window; enforce at enrollment.
5. A conclusion inherits the weakest evidence state of its inputs.
6. Cadence versions are immutable — material change creates a new version.
7. Below-threshold evidence returns `INSUFFICIENT_DATA`, never a guess.

**Recommended V1 revision** (this workstream's recommendation; Sal decides):
lead with **crew apparel replenishment into local trades** — the only motion where internal
revenue and external buyer voice independently agree — with **event merch** as the second
cadence, and keep onboarding and gifting as small tests rather than the main bet.
