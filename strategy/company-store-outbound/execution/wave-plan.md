# Wave Plan — Wave 0, Wave 1, Scale and Pause Conditions

## F. WAVE 0 — 15 contacts · system validation

**Not a marketing test.** Fifteen contacts cannot tell us anything about messaging. This
wave exists to prove the machine works before it touches a meaningful audience.

**Exact selection criteria:**

| Criterion | Value |
|---|---|
| Motion | **Motion A only** (evergreen — no seasonal clock wasted on a systems test) |
| Persona | **HR/People only** (single variable) |
| Prospect score | **≥ 80** |
| Employee count | 100–500, verified |
| Geography | **NY / NJ / CT** — if something goes wrong, these are recoverable relationships in Sal's home market |
| Industry | 2 clusters max: professional services + one uniform-heavy (construction or logistics) |
| Contact quality | Verified email, accuracy **≥ 90**, record updated within 90 days |
| Intent | ~8 with intent ≥70, ~7 without — first read on whether the tag correlates with anything |
| Exclusions | No current customers, no open deals, no prior contact ever, no company with any Apparel Boss history |
| Review | **Sal reads all 15 selection sentences and all 15 rendered E1s before send** |

**The 14 checks Wave 0 must pass:**

1. Salesloft person creation succeeds · 2. Dedupe blocks a known duplicate (test one
deliberately) · 3. SPF, DKIM and DMARC pass on every message · 4. Recipient matches the
intended contact · 5. Personalization matches the selection sentence · 6. No broken or
empty merge fields · 7. Sends land Tue–Thu, 8am–noon recipient local · 8. Delivery ≥97% ·
9. Bounces captured and suppressed automatically · 10. Replies captured and threaded ·
11. Reply classifier assigns a category · 12. Positive replies alert Sal within minutes ·
13. Unsubscribe request honored same day, globally · 14. Every send logged with the full
WHO/WHY/WHAT/WHEN/RESULT record.

**Any serious systems failure → PAUSE.** Serious means: authentication failure, wrong
recipient, broken personalization, a reply not captured, or an unsubscribe not honored.
Cosmetic issues get fixed in flight.

---

## G. WAVE 1 — 50 contacts · the first real experiment

**Launches when Wave 0 clears checks 1–14 through E2 — roughly day 6.** We do not wait
for Wave 0's full 22-day cadence. Safety signals (auth, delivery, bounce, wrong-recipient,
complaints) are visible within days; business-response signals take weeks and mature while
later cohorts run. Waiting for every cohort to finish would turn a 3–5 month program into
a 10-month one.

**Three questions only:**

| # | Question | How Wave 1 answers it |
|---|---|---|
| **Q1** | Onboarding or gifting — which produces stronger qualified interest? | Cells 1+2 (Motion A, n=25) vs cells 3+4 (Motion B, n=25) |
| **Q2** | Which persona actually owns the problem? | Cell 3 (HR) vs cell 4 (Office/Marketing) — identical Motion B copy, identical firmographics |
| **Q3** | Does intent meaningfully improve outcomes? | ~50% intent-tagged across all four cells, read as a cross-cut |

**Design — 4 cells × 12–13 contacts:**

| Cell | Motion | Persona | n | Intent split |
|---|---|---|---|---|
| 1 | A — Onboarding | HR/People | 13 | ~half |
| 2 | A — Onboarding | Operations *(uniform-heavy industries)* | 12 | ~half |
| 3 | B — Gifting | HR/People | 13 | ~half |
| 4 | B — Gifting | Office Admin / Marketing | 12 | ~half |

**Held constant:** one subject per motion, one cadence structure, one CTA ladder, five
touches, same send windows. The only deliberate variables are motion, persona and intent.
No subject-line tests, no CTA tests, no sequence-length tests — those come in V2, once we
know which motion and persona to optimize.

Cells of 12–13 are too small for statistical significance and that's understood: Wave 1
reads **direction and safety**, and its cells accumulate with Waves 2 and 3 into the
~150-per-motion sample where the numbers start meaning something.

**Volume:** 50 prospects × 5 touches over 22 days ≈ 11 sends/day. One warmed mailbox
covers it, with Wave 0's tail included.

---

## H. SCALE CONDITIONS

| Wave | Prospects | Cumulative | Launches when |
|---|---|---|---|
| **0** | 15 | 15 | Infrastructure ready, warm-up complete, Sal approved copy |
| **1** | 50 | 65 | Wave 0 clear through E2: auth clean, delivery ≥97%, zero complaints, no wrong-recipient, rendering correct |
| **2** | 100 | 165 | Wave 1 clear through E3: bounce <2%, zero complaints, ≥2 human replies, no hostile-reply pattern, selection sentences hold on audit |
| **3** | 150 | 315 | Wave 2 clear through E3: bounce <2%, complaints 0, reply rate ≥3%, ≥1 positive reply, both motions viable *or* the weaker one rewritten |
| **4+** | ~100–150/mo | ~450 | Steady state. Allocation follows league tables. **Second mailbox required above 30 sends/day** |

Cohorts overlap by design: a new wave launches while the prior wave's E3–E5 are still
running. The gate is always the *prior wave's early-touch health*, never its completion.

Volume never rises to hit a number. It rises because the last wave was clean.

---

## I. PAUSE CONDITIONS

**Immediate full stop — all sending, both motions:**
- Any authentication failure (SPF/DKIM/DMARC) on a live send
- Bounce rate ≥3% in any wave
- **Any spam complaint** — at these volumes one complaint per ~1,000 sends is the whole
  budget
- An email delivered to the wrong recipient, or personalization that doesn't match the
  selection sentence
- An unsubscribe not honored, or a reply not captured
- A factual claim in copy that can't be traced to a source field
- Gmail Postmaster domain reputation dropping below "Medium"

**Pause the affected cell only:**
- Two hostile replies (`NEG-HOT`) within one cell
- Reply rate under 1% across 100+ completed sequences in that cell
- A persona cell exceeding 40% "wrong person" replies — re-point before continuing

**Pause Motion B specifically:**
- Past the honest production cutoff for the promise being made in copy
- Mid-December, when the motion retires for the year

**Restart requires:** written cause, the fix, and Sal's sign-off. Pauses are cheap;
a damaged sending domain is not.
