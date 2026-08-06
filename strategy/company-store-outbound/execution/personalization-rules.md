# Personalization Rules — Signal Determines Message

The personalization is **the reason they were selected**, not decoration sprinkled on a
generic email. If the Brain can't name why this person is receiving this specific
message, the email doesn't go.

## Signal → angle routing

Evaluated in priority order. The **strongest single signal wins** and sets the motion,
the persona variant, and the opening line. Signals do not stack in the copy — one email,
one reason.

| Rank | Signal (verified) | Motion | Opening angle |
|---|---|---|---|
| 1 | Employee growth ≥10% in 12 months | **A** | Recurring onboarding — the per-hire restart |
| 2 | Gifting/recognition intent, score ≥70, <30 days | **B** | Seasonal gifting, choice and budget |
| 3 | Company-store/fulfillment intent, score ≥70, <30 days | **A** | Per-person fulfillment |
| 4 | ≥3 verified locations | **A** | Distribution across sites; ordering without routing through one person |
| 5 | Uniform-heavy / field workforce | **A** (uniform motion in V2) | Ongoing crew apparel rather than one-time |
| 6 | Employee count ≥250, no other signal | **B** in season, **A** off-season | Coordination at scale |
| 7 | Marketing persona (any of the above) | either | Brand ownership: the logo follows them |
| 8 | Company ≤100 employees, owner-level contact | **A** | Nobody owns this full-time at that size |

Where two signals tie, prefer the one that is **freshest and most verifiable** — growth
rates and location counts beat intent, because intent is probabilistic and we can't cite
it to them anyway.

## What actually varies in the email

Deliberately narrow, so results stay readable:

1. **Motion** (A or B) — the largest personalization by far, and invisible to the reader.
2. **Persona variant of the E1 opener** — pre-written per motion; never improvised.
3. **`[~N]` employee scale** — from verified headcount, rounded honestly (118 → "about
   120"). Null → the pre-written no-number sentence renders instead.
4. **Industry vocabulary** — crews/techs/field staff vs. team/staff/people; gear vs.
   apparel vs. shirts. Chosen from the industry code, not guessed.

Emails 2–4 are constant within a motion. If touch 1 didn't earn attention, more variable
copy downstream won't fix it — and holding them constant is what makes the E1 test mean
something.

## Hard prohibitions

- **Never reference intent data.** No "saw you were looking into," no "noticed your team
  researching." It's probabilistic, it invites "how do you know that," and it's unsettling.
  Intent silently raises priority and picks the angle. That's all it ever does.
- **No fake familiarity.** No "loved your recent post," no "been following [Company]," no
  invented shared connections.
- **No claimed prior contact or prior interest.** Recipients call this out explicitly —
  one described a vendor's claim that their manager had shown interest online as "a total
  lie." It ends the relationship on contact.
- **No inferred pain stated as fact.** "Companies your size usually…" is acceptable.
  "You're probably drowning in…" is not — a question does that work instead.
- **No scraped personal detail** (alma mater, hobbies, hometown). Sal doesn't know these
  people; pretending otherwise is the tell.
- **No specific location count unless verified per account.** ZoomInfo has no clean
  locations field, so "across your 6 locations" requires checking their own site first.

## Render-time enforcement

1. Every variable resolves from a stored field with a source and timestamp, or the
   pre-written fallback sentence renders. No broken merge fields, ever — no "Hi ,".
2. Tier-2 signals (growth, news, expansion) older than **60 days** stop qualifying.
   Intent stops boosting after **30 days**.
3. The rendered email is stored alongside its selection sentence.
4. **Weekly audit:** Sal reads five random rendered emails against their selection
   sentences. Any claim that doesn't trace to a field is a stop-ship bug fixed before the
   next wave — not a copy note.
