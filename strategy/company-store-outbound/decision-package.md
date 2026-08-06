# Company Store Outbound — Decision Package

Prepared August 6, 2026 for Sal's review. Nothing has been sent.
Evidence lives in `research/`; the system design lives in `system/`; the actual emails
live in `cadence/v1-cadence.md`.

---

## The four things that matter most

Before the fourteen sections, the findings that should change what we do:

**0. "Time back" is our language, not theirs — and it's the weakest of the available
frames.** This is the finding I'd most want challenged, because it contradicts the
brief. Across every practitioner channel we could reach, nobody described this work in
hours saved. What they actually say is *"Part of my job, which I dunno why it is me, is
to order swag for the company"* and *"I feel like it's a waste of money 🥴"* and *"what
gifts should we give employees when nothing has universal appeal?"* Every "hours saved /
weeks hunting down addresses" phrasing we found traces back to a company selling swag
software. The two real feelings are **ownership confusion** ("this shouldn't be my job")
and **value doubt** ("I'm not sure this money is well spent"). Time-back is the *result*
we deliver; it is not the sentence that gets a reply. Recommended frame: *this shouldn't
be your job, and the money shouldn't be wasted.*

**1. Keep the Company Store as the system; never say the words in a cold email.** Two
independent problems. First, it's commoditized — 45% of promo distributors already offer
stores (up from 38% in 2021), one platform alone has launched 1.5M of them, and every
local shop and national platform advertises "free setup, no minimums." Second, and more
useful: **"company store" is vendor dialect.** Practitioners don't say it unprompted;
they say "swag," "the shirts," "holiday gifts," "new hire stuff." Writing outbound
around the phrase Company Store is writing in the seller's language to a reader who uses
a different one.

There's also a live objection waiting: stores "launch with an initial bump but then
flatline" and become "the thing no one clicks," because **employees won't spend their
own money on branded merchandise.** Reported engagement swings from roughly 12% to 90%+
only when the company funds the spend. So the funded allowance isn't a feature to
mention later — it's the part that makes the whole thing work, and it belongs in the
first email. Sell the recurring task we remove, lead with the budget mechanic, and let
the store be the machine underneath.

**2. Run onboarding as the durable spine, gifting as the seasonal spike — not gifting
alone.**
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

Full evidence and quality caveats: **[research/persona-reality.md](research/persona-reality.md)**.

**What this work feels like on the receiving end.** It isn't a project with a budget and
a plan. It's an interruption that arrives on top of a full job, recurring (every hire,
every holiday, every reorder), low-status, and asymmetric — it generates complaints when
it goes wrong and no credit when it goes right. The failure is also *public*: a new hire
with nothing on day one, or a gift that lands December 27.

**But the emotion isn't exhaustion — it's two other things.**

*Ownership confusion.* The clearest first-person complaint we found: "Part of my job,
which I dunno why it is me, is to order swag for the company." Not "this takes too
long." **"Why is this me."** The same shape appears in HR asking who is even supposed to
own service-anniversary gifts. This work has no natural home, so whoever it lands on
feels miscast rather than overworked.

*Value doubt.* "I feel like it's a waste of money 🥴" — from an HR practitioner, about
their own spend. "What gifts should we give employees when nothing has universal
appeal?" The recurring anxiety in Q4 is **will people actually want this**, not *will it
arrive on time*. Practitioners ask what to give; only vendors say you're running out of
time.

**What that means for the email.** The reader is bracing for a pitch that assumes they're
drowning. They're not drowning — they're unsure this is their job and unsure the money
is well spent. An email that says "we'll give you your time back" sounds like every SaaS
ad. An email that says "this always seems to land on you, and the way it's usually done
wastes half the budget" sounds like someone who's actually seen it.

**What earns a reply, from recipients directly:** do the research first ("if the
salespeople could only do their market research more thoroughly, then they would save
us, and themselves, a huge amount of time"); be honest and un-pushy, and they'll route
you — "if a sales person is upfront and honest, I will help direct them to the correct
person"; never fake prior interest (a pitch claiming their manager had shown interest
online was called "a total lie"); don't expect a decision from one touch. The line to
design toward: **"If we have a need, you have treated us with respect for our time, and
you aren't pushy — we will probably come to you first."**

**Two pains we should NOT build copy on.** Boxes stored in the office and hunting down
remote employees' addresses are asserted constantly by vendors and were unattested by
any practitioner we could reach. Naming a pain the reader doesn't actually have is
exactly what makes outreach feel like a template.

**Honesty about this evidence:** Reddit blocks our research tooling and G2, Quora,
Glassdoor and Ask a Manager comment bodies returned 403s, so first-person depth is
thinner than it should be, and roughly 60% of what the open web says about this pain is
written by companies selling the fix. The three findings that would most change strategy
— that time-back is vendor framing, that marketing often owns this, and that size
collection is already solved by some buyers — should be re-validated through a channel
that can read Reddit and G2 review bodies before V2 locks.

## 3. Persona priority

**The correction that matters: this job is split, not owned — and it lands on marketing
more often than we assumed.** The single clearest "I'm stuck with this" quote we found
came from a marketing person, not HR. HR practitioners themselves describe the work as
distributed: "the marketing, sales and TA teams give out their preferred swag items."
The role-ownership consensus is that at large companies it's usually marketing, and at
small ones "it could be anyone: the office manager, HR, one of the VPs."

An HR-only target list will misfire a meaningful share of the time. That's why V1 tests
**marketing as a first-class persona**, not as an afterthought — and why the routing
question in the final email matters more here than in a normal campaign.

Measured availability, US companies (ZoomInfo, Aug 6 2026):

| Title | Size band | Contacts | Read |
|---|---|---|---|
| Human Resources (any) | 50–499 | ~325,000 | Reliable center of gravity |
| Owner | 25–199 | ~184,000 | Densest per company at the small end |
| Operations Manager | 50–499 | ~156,000 | Co-persona in uniform-heavy industries |
| Office Manager | 50–499 | ~116,000 | Classic swag owner at 50–199 |
| Employee Experience | 50–499 | **~1,300** | **Effectively doesn't exist below 500** |

That last row corrects the original persona list twice over: Employee Experience barely
exists as a title below 500 employees, **and** it appeared in zero practitioner
discussions we found. It's a message theme aimed at HR, not a persona. Facilities is
likewise thin for this work and drops out of wave 1.

**Working priority for V1:**
1. **HR / People at 100–500** — onboarding track. Deepest available pool, owns start
   dates.
2. **HR or Office Manager at 50–250** — gifting track. Office Manager is the classic
   owner at the small end; the two are tested head-to-head on identical firmographics.
3. **Marketing / brand at 50–250** — ownership-relief track. Highest-signal qualitative
   evidence, completely untested by us.
4. **Operations Manager** — the uniform-heavy substitute where HR is thin (trades,
   logistics, field services). Enters in V2 with the uniform angle.
5. **Owner/President at 25–100** — only where no HR or office function exists.

The reply data replaces this ranking with an empirical one inside six weeks. The two
diagnostic numbers are the **referral rate** (they know who owns it — we picked wrong)
and the **"not my job" rate** (they don't even know who owns it — the work is orphaned
there, which is itself a selling situation).

## 4. Offer and positioning

**The positioning sentence** (internal, never pasted into an email):

> This shouldn't be anyone's job, and the money shouldn't go to waste. People pick what
> they actually want, out of a budget you set and a list you approved — and we make and
> ship only what's chosen, out of our own shop, in days.

Two halves, and both are load-bearing. *Ownership relief* answers "why is this me."
*Spend control* answers "is this a waste of money" — and it is also the price answer in
a year when 55% of buyers report being more price-sensitive than last year, only 2% see
any easing, and 60% cut quantity first when budgets tighten. Convenience alone is a weak
argument against budget compression; **"you only pay for what someone actually picked"
is a cost argument, not a comfort argument.** It happens to also fix the store-adoption
failure mode, since a store people fund themselves is a store nobody uses.

**Three layers, revealed progressively:**
- *Email 1 — the task.* One recognizable recurring moment. No product, no company story.
- *Email 2 — the mechanism, shown not described.* A tailored example built for them.
- *Email 3 — the proof and the reason it works.* A real peer, plus the in-house speed
  that makes a date-based promise credible.
- *After a reply — the system.* Store, allowances, kits, multi-location, reorders.

**Never in email 1:** the words store, platform, program, solution, streamline, or "time
back"; any feature list; any discount; any minimum; any claim we can't source. Write the
object, not the category — "shirts," "the holiday gift," "new hire stuff."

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

1. **Ownership relief — "why is this me."** Highest-quality qualitative evidence we
   found, and the only angle drawn from a verified first-person complaint rather than
   vendor copy. Aimed at marketing (where that complaint came from). Completely
   untested by us, which is exactly why it's worth a V1 cell. *Test in V1.*
2. **Gifting — "picking something nobody hates."** Highest immediate revenue and a hard
   deadline, but reframed: the verified Q4 anxiety is taste and waste, not logistics.
   Funded choice answers both, plus the price objection. Seasonally perishable.
   *Test in V1.*
3. **Onboarding — "does it arrive before day one."** Specific, recurring, evergreen,
   third-party-validated failure mode (a late kit performs like no kit), sourceable
   hiring trigger, and our production speed is the credible mechanism. Note it is
   *narrower* than we first thought: size collection alone isn't differentiating, since
   some buyers already automate it via their ATS. The timing promise is the wedge.
   *Test in V1.*
4. **Uniform program without the rental contract.** Real documented resentment (5-year
   auto-renewals, loss/damage fees at 20–30% of the bill), completely distinct from
   everything else in the inbox, and it fits the trades/field-services ICP where HR is
   thin. Different buyer conversation and a longer cycle. *Strong V2 candidate — could
   outperform all three V1 angles in trades.*
5. **Service-anniversary / tenure gifts.** An HR-owned, recurring, explicitly
   ownership-confused surface ("who is responsible for those?") that no competitor is
   pitching. Small but genuinely unclaimed. *V2/V3.*
6. **Multi-location brand control.** Real where it exists, but framed by practitioners
   as brand integrity rather than time, and hard to source reliably — ZoomInfo has no
   clean location-count field. *V2, targeting-limited.*
7. **Employee self-service / "stop being the help desk."** Describes a mechanism rather
   than a moment. Weak as a cold opener.
8. **Generic admin reduction / "time back."** Last, deliberately. As a headline it is
   abstract, indistinguishable from every SaaS pitch, and — per the research — not how
   the buyer describes their own experience. Time-back is the payload underneath a
   specific story, never the story. **This is the mission's stated framing and the
   evidence argues against using it literally.**

Note what dropped out: **"boxes in the office" and "chasing remote addresses" are not
on this list.** Both are asserted constantly by vendors and were unattested by any
practitioner we could reach.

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
- Don't write "company store," "corporate apparel program," or "logo wear" in a cold
  email. That's seller dialect — buyers say shirts, swag, holiday gifts, new hire stuff.
- Don't lead with "we'll give you your time back." It's the one frame the research
  actively contradicts, and it sounds like every SaaS ad in their inbox.
- Don't build copy on boxes piling up in the office or hunting down remote employees'
  addresses. Vendors assert both constantly; no practitioner we could reach mentioned
  either. Naming a pain the reader doesn't have is what makes an email feel generated.
- Don't pitch a bare store without the funding mechanic. "We tried that and nobody used
  it" is the objection waiting for us, and it's usually true.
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

**The "Whose Job Is This" test — 360 contacts, 5 weeks, prepared for Sal's approval.**

Four cells of roughly 90 contacts, all four V1 touches, Tuesday–Thursday mornings,
20–30 sends per day. Each cell pairs an angle with the persona most likely to feel it,
because a persona-angle mismatch would tell us nothing useful:

| Cell | Audience | Angle | Question it answers |
|---|---|---|---|
| **A** | HR, 100–500, hiring signal (≥10% headcount growth) | Onboarding — "day one" | Does the late-kit moment convert, given size collection is partly solved? |
| **B** | HR, 50–250, professional services + healthcare/hospitality | Gifting — "nobody hates it" | Does taste-and-waste framing beat logistics framing in August? |
| **C** | Office Manager/Admin, 50–250, same firmographics as B | Gifting — "nobody hates it" | **Who actually owns gifting at this size — HR or the office?** |
| **D** | Marketing/brand, 50–250 | Ownership relief — "why is this me" | Does the strongest qualitative finding hold up against real inboxes? |

B versus C isolates persona on identical firmographics and identical copy — the
cleanest read in the test. A versus B versus D compares the three angles. Intent-active
companies are seeded across all four cells and *tagged* rather than given their own
cell, so the intent lift reads as a cross-cut without spending a cell on it.

Roughly 40% of contacts should come from the ~400–500 intent-active companies already
sitting in ZoomInfo; the rest from cold firmographic pulls. One contact per company, no
exceptions.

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
   Recipients told us directly what earns their business — "if we have a need, you have
   treated us with respect for our time, and you aren't pushy, we will probably come to
   you first." The response SLA is that promise kept.

**What success looks like at five weeks:** not a revenue number — 360 contacts won't
produce one reliably, and pretending otherwise would set up the wrong decisions. Success
is roughly 18–35 replies, 9–15 of them positive, 5–9 qualified conversations, at least
one opportunity, and above all a clear read on which cell earns 70% of V2's volume.

If gifting wins, V2 front-loads it hard before the October wall. If onboarding wins, we
have an engine that runs straight through the January hiring surge. If the marketing
cell wins, our entire persona model was wrong in an expensive-to-discover way — and
we'll have found it out in five weeks for the price of 90 emails.

The deeper deliverable is the language. Every reply that confirms the pain in the
reader's own words gets harvested, and V2 gets written in their phrasing rather than
ours. That's the difference between a campaign that runs for five months and a system
that's measurably smarter at the end of them.
