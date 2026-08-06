# Execution Package — New Client Outbound

Sal-only sender. **Nothing sent. Nothing purchased.** Ready for Sal's review of the
campaign and approval of the infrastructure.

---

## A. ONBOARDING CADENCE → [motion-a-onboarding.md](motion-a-onboarding.md)

Evergreen. 5 touches over 22 days: Day 0 / +4 / +9 / +15 / +22.

**Core promise, corrected:** *set it up once and every hire after that runs the same way
without anyone coordinating it.* Not "everything arrives before day one." Speed is
supporting proof only — copy says our own shop makes it "usually days rather than weeks,"
never guaranteed. **The promise survives a late shipment**, which matters because we
should not build a campaign on an operational commitment Apparel Boss hasn't confirmed it
can hold at volume.

| Touch | Job |
|---|---|
| E1 | Recognizable problem. 62 words, no pitch. "Is that yours, or does it sit with someone else?" |
| E2 | How it gets easier — approve once, hires pick their own size. "Same process whether it's two hires a month or twenty." |
| E3 | New angle: sizes specifically. Optional verified proof. "How are you handling that part today?" |
| E4 | January hiring as a reason to reconsider + honest setup effort ("about a week, most of it you telling us what you want") |
| E5 | Close. Referral, clean no, or a date to come back. Final — nothing follows it. |

Persona variants for Operations and Owner/President change the E1 opener only.

## B. GIFTING CADENCE → [motion-b-gifting.md](motion-b-gifting.md)

Seasonal, mid-Aug → early Dec. Same 5-touch spacing.

**Core promise:** *gifting stops being a project.* Not holiday swag. The pitch is removal
of the coordination between "we should do gifts" and "gifts arrived" — selection,
approvals, sizes, addresses, budget, distribution, leftovers.

| Touch | Job |
|---|---|
| E1 | "It starts as one decision and turns into a project." 55 words. Ownership check. |
| E2 | How it gets easier — you set the budget, they pick. "You're not collecting anything." |
| E3 | New angle: leftovers and wasted budget. "How did it go last year?" |
| E4 | Real October production math. "Now is the easy version of this conversation. In November it's a different one." |
| E5 | Close. Referral, or a January re-touch. Final. |

Persona variants for Office Admin and Marketing change the E1 opener only.

**Both motions kept fully separate** — different reasons to reply, separate results.

## C. PROSPECT SCORE → [prospect-score.md](prospect-score.md)

Transparent 100 points, no opaque model: **Company Fit 35 · Need Signal 30 · Intent 20 ·
Persona Fit 15.** Hard disqualifiers zero the score regardless of intent (school
districts, government, nonprofits, staffing agencies, other promo companies, unverifiable
headcount). No reachable target-persona contact means no entry.

Every prospect carries a written selection sentence:

> *"~180-employee specialty contractor, 4 locations, headcount up 14% this year, HR
> Manager reachable — Motion A on the hiring-growth signal."*

No sentence, no send. Sal can audit any prospect in five seconds.

## D. PERSONA ROUTING → [persona-routing.md](persona-routing.md)

**One primary contact per company.** Size sets the shape (Office Admin/Owner under 100,
HR from 100 up), motion adjusts it (Operations outranks HR for onboarding in uniform-heavy
industries; Marketing takes primary for gifting in brand-led businesses), record quality
breaks ties, Manager/Director beats C-level. Never Procurement, Talent Acquisition,
Facilities, IT or Finance.

A "not me" reply is treated as a result, not a failure: log it, start a fresh sequence to
whoever they name that opens with the referral, and re-point the cell at 25%+ referral
rate.

## E. PERSONALIZATION RULES → [personalization-rules.md](personalization-rules.md)

The angle comes from the selection reason. Hiring growth → onboarding. Multi-location →
distribution. Gifting intent → gifting. Marketing persona → recurring responsibility for
branded items. Large headcount → coordination scale.

Only four things vary: motion, persona variant of the E1 opener, verified employee scale,
industry vocabulary. **Never** reference intent data, invent observations, claim prior
contact, or state a location count we haven't verified.

## F. WAVE 0 → [wave-plan.md](wave-plan.md)

15 contacts. Motion A only, HR only, score ≥80, 100–500 employees, NY/NJ/CT, verified
email accuracy ≥90, ~8 with intent / ~7 without, zero Apparel Boss history. Sal reads all
15 selection sentences and rendered emails before send.

Validates 14 mechanics: Salesloft creation, dedupe, authentication, correct recipient,
correct personalization, merge fields, send timing, delivery, bounce capture, reply
capture, classification, human routing, unsubscribe, attribution.

## G. WAVE 1 → [wave-plan.md](wave-plan.md)

50 contacts, four cells of 12–13. **Three questions, nothing else:**

1. **Onboarding or gifting?** — Motion A (25) vs Motion B (25)
2. **Which persona owns it?** — HR vs Office/Marketing on identical gifting copy
3. **Does intent help?** — ~50% intent-tagged across all cells, read as a cross-cut

One subject per motion, one cadence, one CTA ladder. No subject tests, no CTA tests, no
length tests — those wait for V2.

**Launches at Wave 0's E2 (~day 6), not at Wave 0's completion.** Safety signals appear in
days; business signals take weeks and mature while later cohorts run. Cohorts overlap by
design.

## H. SCALE CONDITIONS → [wave-plan.md](wave-plan.md)

15 → 50 → 100 → 150 → steady state. Each gate is the *prior wave's early-touch health*,
never its completion: authentication clean, bounce <2%, zero complaints, no
wrong-recipient, rendering correct, and from Wave 2 a minimum reply threshold. Second
mailbox required above 30 sends/day. Volume rises because the last wave was clean, never
to hit a number.

## I. PAUSE CONDITIONS → [wave-plan.md](wave-plan.md)

**Full stop:** any authentication failure · bounce ≥3% · **any spam complaint** · wrong
recipient · personalization not matching the selection sentence · an unsubscribe not
honored · a reply not captured · an unsourceable claim in copy · domain reputation below
Medium.
**Cell pause:** two hostile replies · reply rate <1% over 100+ sequences · 40%+ wrong-person.
**Motion B pause:** past the honest production cutoff, and mid-December.
Restart needs written cause, fix, and Sal's sign-off.

## J. SENDING IDENTITY PURCHASE LIST → [sending-identity-spec.md](sending-identity-spec.md)

One lookalike domain (~$12–15/yr) + two Google Workspace mailboxes (~$14.40/mo) + bulk
email verification (~$2–5). **~$30–35 to launch, ~$15/month.** Postmaster, SNDS, SPF,
DKIM, DMARC all free configuration. No domain portfolio, no warm-up subscriptions.

21-day organic warm-up, no artificial engagement services. Salesloft tracking pixel and
link tracking **off**. Two items to verify rather than assume: whether Sal's Salesloft
seat can connect a mailbox on a second domain, and whether the Gmail connection that
dropped in February 2026 is stable.

**`apparelboss.com` is not a fallback.** It carries live customer correspondence, and a
complaint rate above 0.3% throttles the whole domain. If the identity isn't approved, the
campaign waits.

## K. SAL DECISIONS — what genuinely blocks launch

1. **Approve the sending identity** — ~$30 now, ~$15/month, then 21 days of warm-up.
   *This is the critical path.* Approving this week puts Wave 0 around Aug 31–Sep 2 and
   lands Motion B inside the strongest gifting window.
2. **Approve the copy** for both motions. Change anything that doesn't sound like you —
   the standard is "could Sal have written this to this person," and you're the only one
   who can answer that.
3. **Confirm what we can honestly promise operationally.** The current copy claims a
   repeatable process and says speed is "usually days rather than weeks." If even that is
   optimistic at volume, say so and the wording softens again. Nothing in the campaign
   should promise something production can't hold.
4. **Commit to the reply SLA** — every reply answered personally within one business day.
   At 15–50 prospects per wave that's minutes, and it's the entire point of running small.

**Not blocking:** verified customer examples for E3 proof lines (both cadences work
without them) · demo-store visual pass (no V1 email contains a link) · writing the ICP and
personas into ZoomInfo's empty GTM context · rebuilding the dead intent topic.

---

## Learning model and metrics

Every send records **WHO** (company, persona, role, size, industry) · **WHY**
(qualification reason, intent fields, motion) · **WHAT** (subject, message, CTA, cadence
version) · **WHEN** (send time, sequence step) · **RESULT** (delivered, bounced, replied,
reply class, qualified, opportunity, order, revenue).

Compared by motion, persona, industry, size, intent vs non-intent, pain angle, CTA,
sequence. Metric priority: **revenue → opportunities → qualified conversations → positive
replies → total replies → delivery.** Opens and clicks are diagnostic only — and tracking
is off in V1, so replies are the measure.

Reply classification (15 categories, with special attention to *why they said no*):
[reply-taxonomy.md](../system/reply-taxonomy.md).
Scorecard and decision rules: [learning-scorecard.md](../system/learning-scorecard.md).
Full loop from discovery to learning: [prospect-loop.md](prospect-loop.md).
