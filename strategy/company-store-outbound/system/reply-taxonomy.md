# Reply Taxonomy — Company Store Outbound

Every reply gets classified into exactly one **primary reason** plus optional modifiers.
This taxonomy is the Brain's main learning input: replies are cheap, honest market
research, and each category maps to a specific action AND a specific lesson.

The point is not bookkeeping. Each tag answers one of three questions:

1. **Is this person the buyer?** (targeting lesson)
2. **Did the angle land?** (messaging lesson)
3. **When should we come back?** (timing lesson)

## Primary reply categories

| Code | Category | What it teaches | Automated action | Sal action |
|------|----------|-----------------|------------------|------------|
| `INT` | Interested — wants to talk | Angle + persona + timing all correct | Stop sequence, alert Sal immediately | Reply personally within hours |
| `INT-EX` | Wants examples / "show me" | Interest exists, trust not yet earned | Stop sequence, alert Sal | Send example store / photos, no meeting push |
| `INT-PRICE` | Wants pricing | Shopping mode — may be comparing vendors | Stop sequence, alert Sal | Answer directly + one qualifying question |
| `INT-MTG` | Asks for a meeting | Highest-intent signal | Stop sequence, alert Sal, priority flag | Book same/next day |
| `REF` | Referral — "talk to X" | Wrong person, right company. **Persona-targeting gold** | Stop sequence, log correct role title | Sal emails referred person mentioning the referral |
| `TIM` | Timing — "not now / check back in Q_" | Right target, wrong moment | Stop sequence, schedule re-touch for stated window | Optional one-line ack |
| `HAS-VND` | Already has a vendor | Market is educated here; possible switch target later | Stop sequence, tag for "vendor dissatisfaction" nurture (V2+ decision) | None, or one-line "who do you use / what would make you switch" if reply was warm |
| `HAS-PRG` | Already has a program/store in-house | Segment may be over-served — targeting lesson | Stop sequence | None |
| `HND-GFT` | Gifting handled another way (bonuses, gift cards, nothing) | Gifting angle void for this segment | Stop sequence, suppress gifting angle for lookalikes | None |
| `HND-ONB` | Onboarding handled another way | Onboarding angle void for this segment | Stop sequence, suppress onboarding angle for lookalikes | None |
| `NOT-RESP` | "Not my job" (no referral given) | Persona mapping wrong for this size/industry | Stop sequence, log title-vs-size miss | None |
| `SMALL` | "We're too small for this" | Size floor discovery | Stop sequence, feed back into size threshold | None |
| `BUDGET` | No budget / too expensive assumption | Price-perception problem, not interest problem | Stop sequence, tag | None (lesson: cost framing in copy) |
| `NEG` | Not interested (plain) | Neutral negative — normal | Stop sequence | None |
| `NEG-HOT` | Annoyed / remove me | Message or targeting misfire — count against the cell | Stop sequence, global suppress, check cell for pattern | None |
| `OOO` | Out of office / auto-reply | No signal | Pause sequence, resume after return date | None |
| `UNSUB` | Unsubscribe request | Compliance | Global suppress immediately | None |

## Modifiers (stack on any primary)

- `+WARM` — friendly tone even if declining ("love the idea, but…"). Warm declines are a
  message-quality signal even when the answer is no.
- `+PAIN` — reply confirms the pain in their own words ("god, the size spreadsheet…").
  Harvest the exact phrasing into the language bank for future copy.
- `+COMP` — names a specific competitor. Log which one; builds the real competitive map.
- `+SEASON` — references holiday/gifting timing specifically.
- `+MULTI` — references multiple locations.

## Qualification ladder

A reply alone is not the goal. Definitions the Brain scores against:

- **Reply**: any human response (`OOO`/`UNSUB` excluded from reply-rate numerator).
- **Positive reply**: `INT`, `INT-EX`, `INT-PRICE`, `INT-MTG`, `REF`, or `TIM` with a
  stated window. (Referrals count positive: they route us to the buyer.)
- **Qualified conversation**: a positive reply from a company that fits ICP (size floor,
  US, real employee base) that turns into ≥2 message exchanges or a booked call.
- **Opportunity**: Sal judges there is a definable potential deal (store setup, gifting
  order, onboarding program) with a live next step.
- **Revenue**: closed order attributable to the campaign (first-order value AND 12-month
  expected value tracked separately — a company store is recurring; first order
  understates it).

## Learning loops per category

- `REF` concentrations by title → re-rank persona priority for that size band. If Office
  Managers keep routing to HR at 200+ employees, stop targeting Office Managers there.
- `NOT-RESP`/`REF` ratio per title = persona precision score.
- `HAS-VND` rate per industry = market saturation map → deprioritize or build a
  displacement angle in V2/V3 (different message: "what's your backup when they miss a
  deadline?" — only if warm-decline data supports it).
- `TIM` clusters → build the re-touch calendar; timing replies in Sept saying "check
  back after budget season" tell us when budget season actually is, per segment.
- `SMALL` responses set the empirical employee-count floor (we guess 25–50; replies will
  tell us the truth).
- `+PAIN` quotes → copy bank for V2 subject lines and openers. Nothing beats prospect
  phrasing.
- `NEG-HOT` ≥2 in one cell of ≤150 sends → pause the cell, review before resuming.

## Classification mechanics

- V1: the Brain auto-classifies with an LLM pass (reply text → category + modifiers +
  confidence). Anything under high confidence, or any `INT*`, goes to Sal for manual
  confirm. Sal's corrections are stored — they are training data for the classifier too.
- Every classified reply stores: category, modifiers, persona, title (actual), company
  size band, industry group, angle, email # in sequence that triggered the reply,
  days-since-first-touch, and the verbatim text.
- Weekly: reply-reason distribution reviewed per cell (see learning-scorecard.md).
