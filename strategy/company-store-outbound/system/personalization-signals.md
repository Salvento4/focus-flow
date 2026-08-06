# Personalization System — Signals the Brain May Use

Rule zero: **relevance beats personalization, and honesty beats both.**
An email that names the right problem for the right role needs almost no
"personalization." A fabricated compliment destroys trust instantly and permanently.
Every personalized fragment must trace to a verifiable data field. If the Brain can't
cite the source field, the sentence doesn't ship.

## Signal tiers

### Tier 1 — Structural facts (always safe; drive segmentation more than wording)
| Signal | Source | How it's used |
|---|---|---|
| Company size band | ZoomInfo employee count | Cell assignment; scales the scenario ("collecting 80 sizes" vs "300 sizes") |
| Industry group | ZoomInfo industry codes | Vocabulary choice (crew/field team vs staff/team), scenario choice (uniforms vs office swag) |
| Multi-location structure | ZoomInfo sub-unit/hierarchy filters + manual verify (no direct locations-count field exists) | Multi-location scenario eligibility; a specific location count may be stated ONLY if verified per-account (their website, verified news) |
| Role/title + department | ZoomInfo contact record | Which pain scenario leads; how the "is this yours?" question is phrased |
| Geography | ZoomInfo | Shipping/seasonal nuance; nothing cute |

### Tier 2 — Dynamic signals (safe if fresh; verify recency before use)
| Signal | Source | How it's used |
|---|---|---|
| Hiring activity / headcount growth | ZoomInfo growth %, job postings | Onboarding angle eligibility + honest opener ("looks like you're hiring — congrats" only when demonstrably true and recent) |
| New locations / expansion news | ZoomInfo scoops/news | Multi-location angle trigger |
| Recent funding / growth news | ZoomInfo news | Onboarding volume inference — reference only the fact, never invented implications |
| Uniform-heavy workforce | Industry + title mix inference | Scenario selection only — never claimed in copy ("your crews" allowed for construction; "I know your crews wear uniforms" not allowed) |

### Tier 3 — Inference (allowed to steer, FORBIDDEN to state)
The Brain may use inferred likelihood (gifting complexity, onboarding volume, budget
season) to *choose* the angle and timing — but the email never asserts an inference as
fact about the company. "Companies your size usually…" is fine. "You're probably
drowning in…" is not — it presumes; a question form does the work instead ("does that
land on your team?").

### Forbidden
- Fake familiarity: "loved your recent post", "been following you" — never.
- Invented specifics: employee counts rounded to fake precision, guessed tools/vendors,
  assumed pain stated as fact.
- Scraped personal details (alma mater, hobbies, hometown) — creepy in this motion;
  Sal doesn't know them; the offer doesn't need them.
- Anything the Brain cannot cite to a stored field with a timestamp.

## How personalization actually appears in copy (V1)

Deliberately light. Four slots only:

1. **Scenario scale**: employee count rounded honestly ("~120 people" for 118) inside
   the pain sentence.
2. **Vocabulary**: industry-appropriate nouns (crews / techs / staff / team;
   gear / apparel / uniforms / swag).
3. **Angle selection** (invisible personalization): gifting vs onboarding vs
   multi-location chosen from signals — the most powerful personalization is which
   problem the email is about.
4. **Optional trigger line** (Tier 2 only, only when fresh + verifiable): one short
   sentence max, plain ("saw you're opening a Nashville location").

Everything else stays constant per cell so results stay readable.

## Verification pipeline

- Signal snapshot stored per contact at enqueue time (field, value, source, date).
- Any Tier 2 signal older than 60 days → downgraded to unusable.
- Render check before send: any sentence with a template variable whose source field is
  null/stale → falls back to the no-variable variant of that sentence (pre-written; no
  broken merge fields, no "Hi ," ever).
- Weekly spot-check: Sal reviews 5 random rendered emails against their signal
  snapshots. Any fabrication = stop-ship bug, fixed before next batch.
