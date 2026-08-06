# §9 Cadence Step Principles — evidence-backed follow-up design

Source: `strategy/company-store-outbound/research/cadence-principles.md` (2024–2026
industry datasets). Restated here as constraints for the cadence library, with evidence
states. **These are design constraints, not campaign-specific decisions.**

## What the data supports

| Principle | Evidence | State | Confidence |
|---|---|---|---|
| Replies flatten after step 4–5; sequences past 4 roughly triple unsubscribe and complaint rates | Belkins, 7.5M emails: step reply rates 0.59 / 0.32 / 0.30 / 0.34 / 0.29 / 0.28 | `VERIFIED` (published dataset) | HIGH |
| Steps 3–5 produce >half of email-sourced meetings; step 3 alone ~36% | Belkins, same dataset | `VERIFIED` | HIGH |
| Follow-ups collectively earn 40–60% of all replies | Belkins 58.6%; Instantly 42%; Woodpecker 55–65% | `VERIFIED` (3 independent) | HIGH |
| **Net: stop between 4 and 5 touches.** Two forfeits the meeting-heavy tail; six spends complaint budget for ~0.28% marginal reply | Derived from the two rows above | `INFERRED` | HIGH |
| 25–80 words for touch 1; never past ~100–125 | Lavender 231K emails (25–50 optimal); Gong (<100) | `VERIFIED` (2 independent) | HIGH |
| Widening gaps (3–4d → 5–7d → 7–10d), non-identical intervals | Woodpecker | `VERIFIED` | MEDIUM |
| Asking for *interest* beats asking for *time* in cold email; inverts only after engagement | Gong, 304,174 emails, outcome = meeting booked within 10 days | `VERIFIED` | HIGH |
| One CTA per email (+35–42% vs multiple); question form ~2× statement form | Aggregated practitioner datasets | `VERIFIED` | MEDIUM |
| Problem-led beats product-led; opening with a pitch cuts replies up to 57% | Gong / 30MPC | `VERIFIED` | HIGH |
| At most ONE pure bump per sequence; every other touch carries new value (+63% vs reminder-only) | HubSpot 2025; bump study n=26,000 | `VERIFIED` | MEDIUM-HIGH |
| Social proof lands best at touch 3, one proof point maximum | Convergent practice, limited isolated measurement | `INFERRED` | MEDIUM |
| Breakups still work; tone is the risk — professional close-the-loop beats guilt | Gem 1M+ emails (22.5% of replies from final touch); documented buyer backlash at guilt framing | `VERIFIED` (mechanism), `INFERRED` (tone) | MEDIUM |
| Relevance > personalization; trigger-anchored 15–30% vs 5–8% for mail-merge | Multiple 2025–26 sources | `VERIFIED` | MEDIUM-HIGH |
| Small lists outperform: <50 contacts 5.8% reply vs 500+ 2.1% | Woodpecker campaign-size analysis | `VERIFIED` | MEDIUM-HIGH |
| Founder/owner-sent outreach: 30–50% higher replies than SDR-sent | Mailshake + others; Belkins shows owners are also the most *responsive* recipients (0.57%) | `VERIFIED` | MEDIUM-HIGH |
| HR is a hard department (3.4% reply, below average); A-grade emails lift it 27%. Operations +58% | Lavender, 231K emails | `VERIFIED` | MEDIUM |
| Email-only cadences see ~77% lower response than multi-channel | Salesloft | `VERIFIED` | MEDIUM |

## Constraints this places on the cadence library

1. **4–5 steps.** Not encoded as a fixed number — 5 is the current hypothesis for both live
   motions, and step-level reply attribution will settle it. If steps 4–5 produce under
   10% of replies across 150+ sequences, shorten.
2. **Value must change per step.** Maximum one pure bump. Every other touch introduces a
   different problem angle, a different piece of evidence, or a different frame.
3. **CTA ladder ascends with earned trust:** interest/ownership check → permission →
   soft time ask → routing/release. Never a meeting ask at touch 1.
4. **The final touch is final.** No "Final Follow-Up" followed by more email — the prior
   Apparel Boss cadence did exactly this and it reads as automated.
5. **One contact per company at a time.** Also a prior-cadence failure (5 titles at one
   company in 40 minutes).
6. **Timing replies are data, not rejections.** "Call me in September" attaches to the
   account and schedules a dated re-touch; it revises a *seasonal phase* only at the
   threshold in the evidence grammar.
7. **Referral behavior:** a named referral starts a NEW sequence opening with the
   referral. Never a cold problem statement to someone an insider just sent us to.
8. **Email-only is a known handicap.** The −77% multi-channel finding is priced in: it is
   why lists stay small and relevance stays high, and it is an argument for adding a
   channel later — not for adding volume.

## Explicitly NOT encoded (insufficient evidence for Apparel Boss specifically)

- Optimal step count for *this* audience — `UNKNOWN`, awaiting step-level attribution
- Optimal spacing for *this* audience — `UNKNOWN`
- Whether breakups work on HR/Ops at 50–500 employees — `UNKNOWN`
- Whether same-thread or new-thread performs better here — `UNKNOWN`
- Send-day/time effects — real but second-order (~1.5–2.5 points); not worth a test slot
  before motion and persona are settled
