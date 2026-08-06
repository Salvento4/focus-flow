# Company Store Outbound — Execution Blueprint

New-client acquisition. Sal-only sender. Nothing sent, nothing purchased.
Companion documents: [Motion A](motion-a-onboarding.md) · [Motion B](motion-b-gifting.md) ·
[Prospect Score](prospect-score.md) · [Intent Strategy](intent-strategy.md) ·
[Personalization Rules](personalization-rules.md) · [Sending Identity](sending-identity-spec.md) ·
[Prospect Loop](prospect-loop.md)

## How the corrections landed

**Respectful framing.** No email says or implies "this shouldn't be your job." The
insight stays internal. Customer-facing, it becomes: *you shouldn't have to coordinate
every detail by hand.* Motion A asks "is that yours, or does someone else handle it?"
Motion B's marketing variant says brand ownership is a legitimate reason it follows them.
Nothing talks down to a recipient about their own role.

**Time back is the outcome, not the headline.** Every email opens on a recognizable
responsibility and lets relief follow from it: *fewer things to run per hire · nothing to
chase · nothing left in a closet in January.* Nobody is told they'll save hours.

**Company Store never appears in a cold email.** It's introduced at E2/E3 as *how* —
"people pick their own size from what you've approved" — once relevance exists.

---

# A. ONBOARDING V1 → [motion-a-onboarding.md](motion-a-onboarding.md)

Evergreen. Target 100–500 employees in outfitting industries; trigger is hiring growth
≥10%, company-store intent, or a uniform-heavy workforce; personas HR/People with
Operations as the substitute where HR is thin. Recognizes the per-hire restart and the
before-day-one deadline. Four touches over 19 days. Full copy, persona variants and
falsification conditions in the motion doc.

# B. GIFTING V1 → [motion-b-gifting.md](motion-b-gifting.md)

Seasonal, mid-Aug to early Dec. Target 100–500 employees weighted to professional
services, healthcare, finance/insurance, hospitality; trigger is recognition/swag intent
plus the seasonal window; personas HR, Office Administration and Marketing, all three
tested. Recognizes the choose-something-nobody-hates problem, not the logistics problem.
Four touches over 19 days, with framing that shifts as the season moves.

**Kept separate on purpose.** Same infrastructure, different reasons to reply, different
results. Collapsing them would leave us unable to tell whether an angle failed or a
season did.

# C. TARGETING SCORE → [prospect-score.md](prospect-score.md)

100 points across Company Fit (35), Need Signal (30), Intent (20), Persona Fit (15).
Wave 1 at ≥75, Wave 2+ at ≥55, nothing below 40. Hard disqualifiers zero the score
regardless of intent: school districts, government, nonprofits, staffing agencies, other
promo companies, unverifiable headcount. No reachable target-persona contact means no
entry. Every prospect carries a **written selection sentence** that Sal can read and
judge; no sentence, no send.

# D. ZOOMINFO INTENT STRATEGY → [intent-strategy.md](intent-strategy.md)

**Eight topics exist, not three** — including two unused geo topics. Measured pool, US
50–999 employees: 1,520 signals; **601 at score ≥70**; 328 at ≥90 within the last month;
**123 in NY/NJ/CT**; 136 in uniform-heavy industries. Feed is live (weekly stamps through
Aug 1). One topic returns zero and needs rebuilding.

**And the finding that governs how we use it:** of the ten highest-scoring companies in
our core size band, roughly half are unusable — a school district, a county parks
department, a sorority, a frozen yogurt shop tagged at 100–500 employees, a generic junk
record, and one whose listed website doesn't match its name. **Intent is a boost inside
the score, never a qualification.** It also silently picks the motion — and we never
imply we can see what they've been researching.

# E. PERSONALIZATION RULES → [personalization-rules.md](personalization-rules.md)

Signal → angle, with the selection reason as the personalization. Hiring growth →
onboarding. Multiple locations → distribution. Gifting intent → gifting. Large headcount
→ coordination scale. Marketing persona → brand-ownership framing. No cosmetic
personalization, no fabricated specifics, no reference to intent.

# F. FIRST WAVE — the smallest useful population

**Wave 0 — 15 prospects (infrastructure proof, not a marketing test).** One motion,
one persona, hand-picked from the highest-scoring tri-state accounts. Purpose: confirm
authentication passes, mail lands in inboxes, merge fields render, replies route to Sal,
and Salesloft behaves with tracking off. Fifteen is enough to catch a broken setup and
too few to burn anything. Gate to proceed: ≥97% delivered, zero authentication failures,
zero complaints, rendered emails match their selection sentences.

**Wave 1 — 50 prospects.** Split 25 Motion A / 25 Motion B, prospect score ≥75, drawn
from intent-active and high-fit cold accounts. Purpose: first read on reply quality and
targeting accuracy. At four touches over three weeks this is ~10 sends/day — comfortably
inside one warmed mailbox.

Wave 1 is deliberately too small to produce statistical confidence, and that is the
point: it is a **safety and accuracy check**, not the experiment. The experiment
accumulates across waves.

# G. SCALE PLAN

| Wave | Prospects | Cumulative | Advance only if |
|---|---|---|---|
| **0** | 15 | 15 | Delivery ≥97%, auth clean, zero complaints, rendering correct |
| **1** | 50 | 65 | Bounce <2%, zero complaints, ≥1 human reply, no "wrong person" pattern, selection sentences hold up on review |
| **2** | 100 | 165 | Bounce <2%, complaints 0, reply rate ≥3%, positive replies ≥1, no cell at 2+ hostile replies |
| **3** | 150 | 315 | Same guardrails; both motions still viable or the losing one rewritten |
| **4** | ~100–150 | ~360–450 | Steady state; allocation follows the league tables |

Each wave holds for one full sequence (≈3 weeks) before the next launches, so problems
surface before they scale. **Any guardrail breach pauses everything, not just the
offending cell** — at these volumes one bad batch is a meaningful share of total sends.
Wave 3+ requires the second mailbox to stay under 30 sends/day.

Volume never increases to hit a number. It increases because the previous wave was
clean.

# H. SENDING IDENTITY → [sending-identity-spec.md](sending-identity-spec.md)

One lookalike domain, two mailboxes in Sal's real name, SPF + DKIM + DMARC before any
send, 21-day organic warm-up (no artificial engagement services), 20–30 sends/mailbox/day,
Postmaster + SNDS monitoring, verified lists, plain-text opt-out honored same day.
Salesloft open-pixel and link tracking **off**. Cost: ~$30 to launch, ~$15/month.
Two things need verifying rather than assuming: whether Sal's Salesloft seat can connect
a mailbox on a second domain, and whether the Gmail connection that dropped in February
is now stable.

**Nothing purchased. One approval needed** (§J). The 21-day warm-up is the critical path.

# I. LEARNING PLAN — what turns V1 into V2

Metrics, cells and decision rules: [learning-scorecard.md](../system/learning-scorecard.md).
Reply classification: [reply-taxonomy.md](../system/reply-taxonomy.md).
Version sequencing: [test-roadmap.md](../system/test-roadmap.md).

V1 closes when both motions have run ~150 prospects through a full sequence. The five
questions it must answer, each with a pre-committed consequence:

1. **Which motion earns better replies?** → winner takes ~70% of V2 volume.
2. **Who actually owns this?** Referral rate and "not my job" rate by persona → V2
   retargets to whoever the referrals point at.
3. **Does intent lift anything?** Intent-tagged vs cold within the same motion → if flat,
   intent drops out of the score; if strong, it becomes the primary gate.
4. **Which pain sentence resonates?** Harvested verbatim replies → V2 copy gets written
   in prospect phrasing, not ours.
5. **Where does the funnel actually leak** — no replies, replies without conversations,
   or conversations without opportunities? Each has a different fix and V2 fixes exactly
   one.

V2 also inherits three queued items: the uniform/no-rental-contract motion (a genuinely
distinct pitch for trades, where documented resentment of 5-year auto-renew contracts is
an open flank), the demo-store link test once the storefront has had its visual pass, and
proof lines added to E3 as verified examples become available.

# J. SAL DECISIONS — the only things genuinely blocking launch

1. **Approve the sending identity** — one domain, two mailboxes, ~$30 now and ~$15/month,
   then a 21-day warm-up. *This is the critical path.* Approving this week puts first
   sends around Aug 31–Sep 2 and lands Motion B inside the strongest gifting window.
   Declining is workable — V1 runs from the primary domain at 15/day, Wave 1 only — but
   it risks customer mail delivery to save $30.
2. **Approve the copy** for both motions, in Sal's voice. Change anything that doesn't
   sound like him; the drafts are a starting point, not a finished script.
3. **Confirm the operational promise before we make it in writing** — can Apparel Boss
   reliably ship a single new hire's item before their start date, at volume, without
   Sal personally shepherding each one? Motion A's entire premise is that promise. If the
   honest answer is "usually," the copy softens accordingly.
4. **Commit to the reply SLA** — every reply gets a personal answer within one business
   day. A warm lead already slipped once this year. At 15–50 prospects per wave this is
   minutes of attention, and it is the whole point of running small.

**Not blocking, do when convenient:** supply verified customer examples for E3 proof
lines; schedule the demo-store visual pass; write the ICP and personas into ZoomInfo's
GTM context (currently empty) so its own scoring improves; rebuild or retire the dead
intent topic.
