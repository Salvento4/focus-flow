# Company Store Outbound — Decision Package

Prepared August 6, 2026 for Sal's review. Nothing has been sent.
Evidence lives in `research/`; the system design lives in `system/`; the actual emails
live in `cadence/v1-cadence.md`.

---

## The three things that matter most

Before the fourteen sections, the three findings that should change what we do:

**1. Keep the Company Store as the system; stop leading with it.** "Free company store"
is commoditized — 45% of promo distributors already offer stores (up from 38% in 2021),
one platform alone has launched 1.5M of them, and every local shop and national
platform advertises "free setup, no minimums." Worse, the industry's own data says
low-volume stores go stale and get abandoned ("the Costco effect"), and that
**employees won't buy branded merchandise with their own money** — a store without
funded allowances or gift credits is a website nobody visits. This doesn't contradict
the mission's instinct, it sharpens it: sell the *recurring task we remove*, deliver the
store as the machine underneath, and reveal it progressively.

**2. Onboarding should lead, with gifting as the seasonal spike — not the reverse.**
Gifting inboxes are already crowded in August (competitors run "Christmas in July" and
September 1 early-bird deadlines), and August gifting replies will skew "too early."
Onboarding is the genuinely uncrowded August angle, it has hard third-party proof of
failure (Custom Ink's own March 2026 audit: 74% of HR teams aren't confident their
onboarding swag works, only 50% of remote-enabled orgs ship kits before the start date,
and **a late kit performs almost identically to no kit at all**), it has a sourceable
trigger (hiring/headcount growth), and critically — it doesn't die on December 15. A
gifting-only campaign has about eight usable weeks; the learning system needs something
that runs for five months.

**3. The infrastructure will null the experiment if we don't fix it first.** Current
cold mail goes out from the primary apparelboss.com domain, with open pixels and
tracking links, sometimes at 1–2 AM, to four to six contacts at the same company, with
a "Final Follow-Up" followed by four more emails. Any messaging test run on that stack
measures spam placement, not message quality — and it puts the deliverability of the
domain that carries real quotes and customer email at risk. This is the one
infrastructure item in scope, because it directly blocks the mission.

---

## 1. Market findings

**Four competitor camps.** (a) Store tech sold *to* decorators like us (OrderMyGear,
Brikl) — proof the storefront is infrastructure, not differentiation. (b) End-company
swag platforms (SwagUp, Swag.com/Printfection under Custom Ink, Axomo, HALO, Staples,
4imprint, Merchology) — software-first, integrations, big catalogs. (c) Gifting
platforms (Snappy, Goody, Sendoso, Gemnote) — selling choice, automation, and
no-address logistics. (d) Uniform rental (Cintas, UniFirst) — managed but contractually
resented.

**What's commoditized** (state it late, never lead with it): "free store," "no setup
fees," "no minimums," "all-in-one," "made easy," "seamless/streamline," "swag they'll
actually love," "we handle everything." Each appears across three or more major
vendors. Saying them makes us sound like the eleventh vendor this month.

**Where the buyers actually complain** (G2, Trustpilot, ASI, Reddit): "had to chase them
for updates at every step," support "totally unresponsive," fees that compound quietly
(one platform charges an 8% shop transaction fee plus storage plus repacking), 3–4 week
production, minimums discovered at quote time, restocking that takes weeks, stale stores
nobody orders from, kits arriving after the start date. **The gap between how vendors
talk and how buyers complain is the entire opportunity: nobody is asking for a
platform, they're asking for someone who answers the phone, hits the date, and doesn't
surprise them on the invoice.**

**Where Apparel Boss can credibly differentiate**, ranked:
1. **Speed as a fact, not an adjective** — decorated, packed and shipped from our own
   Deer Park facility in 3–5 days, against platform norms of 3–4 weeks. That's a 4–6x
   gap, and it's the mechanism that makes a day-one onboarding promise believable.
2. **In-house production accountability** — most platforms broker decoration; quality
   blame is diffuse. We own the machines.
3. **Proactive program management** — nobody's headline is "we keep your store fresh
   and run your gifting calendar." Staleness is the documented #1 store failure mode,
   so managed freshness is an unclaimed position.
4. **Funded-allowance store design** — since employees won't spend their own money,
   selling the store *with* budget/credit mechanics reframes it from a website to a
   program that gets used.
5. **Uniform programs without the rental contract** — 5-year auto-renewals and
   loss/damage fees running 20–30% of the bill have created a real resentment pool in
   exactly our field-services ICP.

**Where we cannot compete:** catalog breadth and retail-brand licensing, software depth
and HRIS integrations, global fulfillment, lowest price at volume, brand recognition.
Don't fight there.

**Market context:** US promo industry $27.1B in 2025, growing 1.3%, with margins
compressing (49% of suppliers report declines, 56.8% cite tariffs as their biggest
margin challenge). Program stickiness — not product resale — is where the margin is.
That's an argument for the store as a retention layer, and against competing on price.

## 2. Receiver psychology

*(Section pending the persona research pass; see below for what the market and
seasonal evidence already establish.)*

What the evidence supports so far: this work reaches the recipient as an interruption,
not a project. It arrives on top of a full job — the person collecting sizes is also
running open enrollment, or the office, or both. It's recurring (every hire, every
holiday, every reorder), it's low-status ("other duties as assigned"), it produces
complaints when it goes wrong and no credit when it goes right, and the failure is
public — a new hire with nothing on day one, or a gift that arrives December 27.
Holiday gift and party logistics is documented as thankless emotional labor falling
disproportionately on office managers and admins.

The implication for copy: don't sell them a better catalog. Name the specific moment
their week gets worse, and show that the moment stops happening.

## 3. Persona priority

*(Ranking refined pending persona research; the firmographic reality is settled.)*

Measured availability, US companies (ZoomInfo, Aug 6 2026):

| Title | Size band | Contacts | Read |
|---|---|---|---|
| Human Resources (any) | 50–499 | ~325,000 | Reliable center of gravity |
| Owner | 25–199 | ~184,000 | Densest per company at the small end |
| Operations Manager | 50–499 | ~156,000 | Co-persona in uniform-heavy industries |
| Office Manager | 50–499 | ~116,000 | Classic swag owner at 50–199 |
| Employee Experience | 50–499 | **~1,300** | **Effectively doesn't exist below 500** |

That last row corrects the original persona list: **Employee Experience is a message
theme aimed at HR, not a targetable persona at our size.** Facilities is likewise thin
for this work and drops out of wave 1.

Working priority for V1: **HR at 100–500** (onboarding track) and **HR or Office
Manager at 50–250** (gifting track), with **Operations Manager** as the uniform-heavy
substitute where HR is absent. Owners enter at 25–100 employees only. The reply data —
specifically the referral rate and the "not my job" rate per title — will replace this
ranking with an empirical one inside six weeks; that's the point of the reply taxonomy.

## 4. Offer and positioning

**The positioning sentence** (internal, never pasted into an email):

> You shouldn't need somebody on your payroll coordinating shirts every time you hire
> someone or thank someone. We run that part — the ordering, the sizes, the addresses,
> the shipping — out of our own shop, so it stops landing on your desk.

**Three layers, revealed progressively:**
- *Email 1 — the task.* One recognizable recurring moment. No product, no company story.
- *Email 2 — the mechanism, shown not described.* A tailored example built for them.
- *Email 3 — the proof and the reason it works.* A real peer, plus the in-house speed
  that makes a date-based promise credible.
- *After a reply — the system.* Store, allowances, kits, multi-location, reorders.

**Never in email 1:** the words store, platform, program, solution, streamline; any
feature list; any discount; any minimum; any claim we can't source.

**The honest asset inventory** (all verifiable): family shop since 1985; 85+ embroidery
heads, screen print and DTF in one building; 3–5 day decoration turnaround; direct
individual shipping from our facility with no third-party warehouse; no minimums; $0
store setup; one human who answers. The demo-store motion — building a working example
before anyone commits — is already proven in Sal's own sent mail and is the strongest
existing play in the business.

**One correction for accuracy:** the research on founder-led outbound (30–50% higher
reply rates) applies to owners writing as owners. Sal is Sales & Marketing Director,
not the owner, so the copy must not imply otherwise. "We're a family shop on Long
Island and we run our own machines" delivers the same peer-to-peer human signal and is
true. If Alex ever wants to lend his name to a test cell, that's a legitimate V2
experiment — but this campaign stays Sal-only as directed.

## 5. Seasonal strategy

The custom-apparel calendar is not the generic gifting calendar — decorated apparel has
the longest lead times in gifting, which is why our outreach genuinely needs to start
earlier than a gift-box vendor's.

| Window | Gifting message | Onboarding message |
|---|---|---|
| Mid-Aug → Sept 5 | Plant only. Name the October spreadsheet moment; expect "too early." | **Primary track.** Uncrowded inbox, hiring wave building. |
| Sept 8 → Oct 10 | **Peak.** Budgets finalizing, decisions actually made. Deadline math becomes the honest urgency. | Continues; fall hiring at full strength. |
| Oct 10 → Nov 10 | "Still possible, here's the real math." Our in-house speed is the differentiator as others quote rush fees. | Steady. |
| Nov 10 → Dec 10 | **Rescue window.** Quick-turn capacity, or gift credits so employees pick and it ships in January. | "Your January class needs kits ordered now" — 3–6 week production. |
| Mid-Dec → Jan | Stop selling December. Sell January. | **Second peak.** Budget reset plus the January–February hiring surge. |

Hard dates that are true and usable: most shops want decorated holiday orders in by
**early October**; embroidery volume rises up to 300% October–December; **mid-November**
is the wall without rush fees (which run 25–50% elsewhere); **December 15** is the
delivery target before offices empty.

**What we will not do:** claim tariffs are rising into Q4. They stepped up through 2025
and stayed high; policy has since been restructured. The honest and still-persuasive
frame is that prices already reset, freight is at three-year highs, and Q4 rush capacity
will be scarce because buyers are committing later this year.

## 6. Cadence structure

Four emails, roughly nineteen days, one thread, then a ninety-day rest before any new
angle. The reasoning, not the template:

- **Why not two touches:** steps 3–5 produce 53.5% of all email-sourced meetings, and
  step 3 alone produces 35.6%. Quitting early forfeits the part of the sequence that
  actually books conversations.
- **Why not eight:** marginal reply rate per step flattens after step 4 (roughly 0.34%
  → 0.28%), while sequences past four touches roughly *triple* unsubscribe and spam
  complaint rates. With one sender identity and a small addressable universe, our
  complaint budget is the scarcest resource we have.
- **Why widening gaps (4 / 7 / 8 days):** varied, lengthening intervals read as a
  person following up, not a machine firing on a timer.
- **Why one thread:** context travels with the message, and reply-style threads carry
  marginally lower filter risk. We break thread only when the angle genuinely changes.
- **Why the CTA ladder:** in cold email, asking for *interest* substantially outperforms
  asking for *time* — time is finite and triggers loss aversion. That relationship
  inverts once someone has engaged, so the meeting ask belongs at touch 3, not touch 1.
- **Why the final email routes instead of guilt-trips:** breakup emails still produce
  15–22% of sequence replies, but guilt-framing draws documented hostility. Since we
  intend to come back next quarter, the last email asks one binary question and leaves.

## 7. Message angles, ranked

Ranked by expected signal quality — how much a result teaches us — not just expected
reply rate.

1. **Onboarding / day one.** Specific, recurring, evergreen, third-party-validated
   failure mode, sourceable trigger. *Test in V1.*
2. **Gifting pressure / the size spreadsheet.** Highest immediate revenue, hard
   deadline, most recognizable artifact of the pain. Seasonally perishable. *Test in V1.*
3. **Multi-location distribution.** Strong pain where it exists; harder to source
   reliably (ZoomInfo has no clean location-count field) and narrower. *V2.*
4. **Uniform program without the rental contract.** Real documented resentment,
   distinct from everything else in the inbox, fits field-service ICP. Different buyer
   conversation (contract displacement, longer cycle). *V2 candidate — could outperform
   both V1 angles for trades.*
5. **Employee self-service / "stop being the help desk."** Good theme, weak as a
   standalone cold opener — it describes a mechanism rather than a moment.
6. **Generic HR admin reduction / "time back."** Deliberately last. As a *headline* it
   is abstract and indistinguishable from every SaaS pitch. Time-back is the emotional
   payload underneath a specific story, not the story itself. This is the mission's
   framing and I'd argue against using it literally — it works when shown, not said.

## 8. V1 cadence

Full drafts with subject, body, CTA, delay and hypothesis per email:
**[cadence/v1-cadence.md](cadence/v1-cadence.md)**. Two tracks (onboarding, gifting),
four touches each, structure held constant so angle and persona are the variables.

## 9. Personalization system

Full rules: **[system/personalization-signals.md](system/personalization-signals.md)**.
The short version: relevance beats personalization, and honesty beats both.

Allowed to *state*: employee count (rounded honestly), industry vocabulary, verified
locations, role, and a fresh verifiable trigger (hiring, a new location). Allowed to
*steer but never state*: inferred gifting complexity, onboarding volume, budget timing —
these choose the angle, they don't appear as claims. **Forbidden:** fake familiarity,
invented specifics, scraped personal trivia, and anything the Brain can't trace to a
stored field with a timestamp.

The most powerful personalization here is invisible: choosing *which problem the email
is about* based on real signals. A rendered email that can't fill a variable falls back
to a pre-written no-variable sentence — never a broken merge field.

## 10. Targeting strategy

**Wave 1A — the warm pool nobody is working.** Apparel Boss already has three custom
intent topics provisioned in ZoomInfo (corporate merch fulfillment, employee
recognition merch, employee swag programs), and a live check returned **547 intent
signals from roughly 400–500 unique US companies at 50–999 employees**, dated within
the last two weeks. These companies are researching this category right now. That is
the single best wave-1 audience in the business and it is currently unused.

**Wave 1B — cold, uniform-heavy, growing.** US, 50–499 employees, in construction,
consumer/home services, energy/field services, transportation and manufacturing, cut by
one-year headcount growth ≥10% so the onboarding angle has a real basis. Contact filter:
accuracy score ≥85, email required, one contact per company.

**Wave 1C — seasonal gifting.** Professional services plus healthcare/hospitality at
50–500, HR and Office Manager personas, entering from late August through early October.

Deliberately excluded from wave 1: companies under ~50 employees (too little recurring
volume for a store to stay alive), 1,000+ (likely to have an incumbent program and a
procurement process), Employee Experience and Facilities titles, and any company where
we can only find a generic info@ address.

**A note on scale:** total pool is not the constraint — there are ~307,000 US companies
at 50–999 employees and the priority industries alone cover 81% of them. Precision is
the constraint. Small batches also measurably outperform: campaigns under 50 contacts
reply at ~5.8% versus ~2.1% for 500+. Staying small is a performance decision, not just
a caution.

## 11. Test roadmap (3–5 months)

Full version: **[system/test-roadmap.md](system/test-roadmap.md)**.

V1 (weeks 1–5) answers *which persona and which pain open real conversations* — small
cells, one structure, angle and persona as variables. V2 (weeks 7–11) rebuilds copy
from the actual reply language, turns on real seasonal deadline math, scales the winning
cells to 60–70% of volume, and spends one slot on a structural test (CTA ladder, or
4-vs-5 touches). V3 (weeks 13–18) pivots gifting to rescue framing and then retires it,
promotes onboarding and January-reset to lead, and fixes whichever conversion step V2
showed as weakest. January picks up every deferred "check back later" reply on its
stated date.

Version discipline: nothing is ever edited in place. Every version is a new set of
cells with a hypothesis, one changed variable, a pre-committed decision rule, and a
written falsification condition. If we can't say what result would prove us wrong, it
isn't a test.

## 12. Learning scorecard

Full version: **[system/learning-scorecard.md](system/learning-scorecard.md)**, with the
reply taxonomy in **[system/reply-taxonomy.md](system/reply-taxonomy.md)**.

Priority order as directed: revenue → opportunities → qualified conversations →
positive replies → replies → delivery. Volume sits at the bottom on purpose — sends are
a cost, not an achievement.

The unit of learning is the **cell**: persona × size band × industry × angle. Minimum
~100 completed sequences before a cell's numbers mean anything. Guardrails that
auto-pause a cell: bounce ≥3%, spam complaints ≥0.1%, two or more hostile replies in a
cell under 150 sends, or a reply rate under 1% across 100+ sends.

Realistic targets for a small, highly relevant, owner-voice campaign: total reply
5–10%, positive reply 2–4% of sends, meetings 1–2% of sends. For calibration, the
platform-wide average reply rate is now ~3.4% and falling, and a strict net-new
measurement across 7.5M emails puts the average at 0.45% — which is what mediocre
targeting produces.

**Open tracking stays off.** It costs 8–12% of inbox placement, raises spam likelihood,
and the data is junk anyway because Apple's privacy proxy auto-opens more than half of
all mail. Subject lines get judged by the reply rate of their variant.

By the end of month four this system should be able to answer, with data: which two
personas produce the most qualified conversations per hundred sends; which pain angle
wins per persona; which industries are already saturated with incumbent vendors; the
real employee-count floor; which CTA produces conversations rather than just replies;
the actual seasonal curve for gifting interest; and a ranked bank of the prospects' own
phrasing. Those seven answers are what make the revenue repeatable.

## 13. What not to do

**Infrastructure (these silently invalidate everything else):**
- Don't send cold mail from apparelboss.com. Use a dedicated lookalike domain — a
  separate domain, not a subdomain — redirecting to the real site, with SPF, DKIM and
  DMARC aligned, warmed 21+ days, at 20–30 sends per inbox per day.
- Don't use open-tracking pixels or click-tracking links in cold email.
- Don't send at 1–2 AM. Tuesday–Thursday, 8am–noon recipient local time.
- Don't email four to six people at the same company. One contact per company; get the
  rest by referral.
- Don't use automated warm-up pools on Google Workspace — they're now TOS-risky.
- Don't send HTML email, images, or any attachment before someone replies.

**Messaging:**
- Don't send a "Final Follow-Up" and then send four more emails.
- Don't open with the free store, the no-minimums claim, or any feature list.
- Don't use the saturated vocabulary: made easy, all-in-one, seamless, streamline,
  we handle everything, swag they'll actually love, your partner in.
- Don't fake personalization ("loved your post," "saw you went to…"). It's the most
  reliably detected pattern in the 2026 inbox.
- Don't reference their email-opening behavior. It's off-putting and, with tracking off,
  impossible anyway.
- Don't lead with a discount. It prices the relationship before it exists, and it's the
  same move every competitor makes in Q4.
- Don't guilt-trip in the breakup email; we intend to come back in January.
- Don't claim tariffs are currently rising, or invent a case study, a metric, or a
  location count. One fabrication that gets caught ends the relationship permanently.

**Strategy:**
- Don't A/B test wording. Test hypotheses about what the recipient values.
- Don't scale a cell before ~100 completed sequences say something.
- Don't change subject, opener, CTA and audience at once — the result teaches nothing.
- Don't optimize for send volume. A 400-contact campaign that identifies the buyer is
  worth more than 5,000 sends that don't.
- Don't build execution for the other reps. Sal only, as directed.
- Don't promise a date production can't hit. The entire onboarding angle rests on the
  day-one promise being real — a missed start date does more damage than never pitching.

## 14. Recommended first test

**The Company Store "Day One" test — 320 contacts, 5 weeks, prepared for Sal's approval.**

Four cells, roughly 80 contacts each, all four V1 touches, running Tuesday–Thursday
mornings at 20–30 sends per day:

| Cell | Audience | Angle | Question it answers |
|---|---|---|---|
| **A1** | Intent-active companies, 100–999 employees, HR titles | Onboarding | Does documented category interest convert on the onboarding angle? |
| **A2** | Cold, growing (≥10% headcount), 100–499, uniform-heavy industries, HR titles | Onboarding | Does the hiring signal alone produce the same result as intent? |
| **B1** | Intent-active + professional services / healthcare, 50–250, HR titles | Gifting | Does the October spreadsheet moment land in August? |
| **B2** | Same firmographics as B1, Office Manager titles | Gifting | Who actually owns gifting at 50–250 — HR or the office? |

A1 versus A2 isolates the value of the intent signal. B1 versus B2 isolates persona
ownership. A versus B isolates the angle. Every comparison answers a question we'd
otherwise be guessing at for five months.

**Before the first send, four things must be true:**
1. A dedicated sending domain is live, authenticated and warmed (start today — the
   21-day warm-up is the critical path, and it lands us at a September 8 launch, which
   is exactly when the research says decisions actually start getting made).
2. Sal has supplied two real customer examples — one onboarding, one gifting — with
   permission to describe them. No placeholder ships.
3. The demo-store template gets a visual pass. A prospect who test-ordered from one
   said it "made me feel like the site was fake," and E2's entire offer is to show
   someone that store. Fixing this is worth more than any subject line.
4. A response commitment: any reply gets a personal answer from Sal within one business
   day. A warm lead already slipped through the cracks once this year; at this volume,
   ten minutes of Sal's attention per reply is affordable and is the whole point.

**What success looks like at five weeks:** not a revenue number — 320 contacts won't
produce one reliably. Success is 16–30 replies, 8–14 of them positive, 4–8 qualified
conversations, at least one opportunity, and — most importantly — a clear read on which
of the four cells deserves 70% of V2's volume. If gifting outperforms onboarding, V2
front-loads it before the October wall. If onboarding wins, we have a durable engine for
the January hiring surge. Either way, we'll know something on September 30 that we're
currently guessing about, and the second version gets written in the prospects' own
words rather than ours.
