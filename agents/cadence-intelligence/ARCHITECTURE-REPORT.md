# Cadence Intelligence Agent — First Architecture Report

Prepared Aug 6, 2026. Wave 0 paused at checkpoint, nothing discarded.
**Nothing sent. No Salesloft changes. No ZoomInfo credits consumed. Nothing purchased.**

---

## 0. Three findings that change the build

Before the requested sections, three verified facts that contradict the brief's premises.
Stating them is the `TRUTH_AND_VERIFICATION` rule applied to our own assumptions.

**0.1 — There is no code. Anywhere.** `VERIFIED / system_observed`
The repository contains 23 markdown files and zero executable anything — no Python, JS,
JSON, YAML, SQL, or config. The instruction to *reuse* existing ICP routing,
personalization, capability verification, a Salesloft adapter, reply classification,
scoring, learning and campaign versioning cannot be followed as written: **none of those
exist as software.** They exist as specifications written in the last several days. There
is nothing to duplicate and nothing to integrate with.

**0.2 — The outcome half of the learning loop is not readable by any connected system.**
`VERIFIED / system_observed`
No Salesloft tool exists in this environment. No CRM tool. No connection to the Apparel
Boss dashboard, InkSoft, or Printavo. I tested ZoomInfo's engagement browser directly —
it returns zero emails and zero meetings, meaning no email/calendar integration is
configured on that side either. **Revenue sits at the top of the learning hierarchy and
is currently unreadable by every system the agent can reach.** An agent that decides what
to send but cannot observe what happened is an open loop with a learning diagram drawn
on it.

**0.3 — SAL CORE, the global `TRUTH_AND_VERIFICATION` rule, and the capability claim
registry are `UNKNOWN`.** `UNKNOWN / no_evidence`
All three are referenced as existing. I can find no evidence of any of them. A prior scan
of Sal's mailbox found no entity called "the Brain" under any name. I will not invent an
integration to a memory system I cannot see, and I will not claim to have applied a
canonical rule I have not read. The report below implements the semantics *as specified
in this brief* and marks the counterpart systems UNKNOWN pending someone pointing me at
them.

The honest consequence: this is a **greenfield build with a detailed specification**, not
an intelligence layer being inserted in front of a running engine. That's a better
position than it sounds — nothing has to be retrofitted — but the plan has to be built on
it rather than around it.

---

## 1. CURRENT CADENCE SYSTEM — what already exists

| Component | Status | Evidence |
|---|---|---|
| Outbound execution engine | **Salesloft, operated manually by Sal** | `VERIFIED / salesloft_observed` via mailbox artifacts (tracking links, opt-out footers) |
| Cadence definitions | Exist inside Salesloft; **not readable by us** | `VERIFIED / salesloft_observed` — reconstructed only by reading sent mail |
| Historical cadence performance | **No metrics exist in any accessible place** | `VERIFIED / system_observed` — mailbox contained Salesloft summaries with no open/reply/meeting numbers |
| Prospect data source | ZoomInfo, live and authorized | `VERIFIED / zoominfo_observed` |
| ZoomInfo GTM context | **Empty** — no ICPs, no personas, no competitors; product offerings duplicated | `VERIFIED / zoominfo_observed` |
| Custom intent topics | **8 provisioned**, 1 returns zero results | `VERIFIED / zoominfo_observed` |
| V1 campaign design | 2 motions, 5 touches each, fully specified in prose | `VERIFIED / system_observed` — `strategy/company-store-outbound/execution/` |
| Prospect score | Specified (100 pts, 4 components), **not implemented** | `VERIFIED / system_observed` |
| Reply taxonomy | Specified (15 categories + modifiers), **not implemented** | `VERIFIED / system_observed` |
| Persona routing | Specified, **not implemented** | `VERIFIED / system_observed` |
| Sending identity | **Specified only — not purchased, not configured** | `VERIFIED / system_observed` |
| Sal's voice profile | Documented from real sent mail | `VERIFIED / customer_history` |
| Market/seasonal research | Documented with sources and dates | `VERIFIED / market_research` |

**Summary:** what exists is a well-specified campaign and a body of sourced research. The
execution engine is Salesloft, driven by hand. There is no automation, no data layer, and
no measurement.

---

## 2. REUSABLE COMPONENTS

Everything reusable is a **specification to implement**, not a system to call. All of it
is directly convertible — this is the main asset the agent inherits.

| Asset | Reuse as | File |
|---|---|---|
| Prospect score (35/30/20/15, disqualifiers, selection sentence) | Scoring module — the formula is already explicit and auditable | `execution/prospect-score.md` |
| Persona routing (size → motion → record quality → seniority) | Routing module — already a deterministic decision tree | `execution/persona-routing.md` |
| Reply taxonomy (15 categories + 5 modifiers + qualification ladder) | Classification schema and label set | `system/reply-taxonomy.md` |
| Personalization rules (signal → angle, hard prohibitions, render-time enforcement) | Personalization engine + the seed of the claim registry | `execution/personalization-rules.md` |
| Intent strategy (8 topics, measured pools, topic → motion map, tagging fields) | Market-signal engine input, already tagged for the intent-vs-non-intent test | `execution/intent-strategy.md` |
| Seasonal research (month-by-month, cutoffs, sourced) | **Seed data for the seasonal model** — with sources and dates intact | `research/seasonal-timing.md` |
| Cadence principles (touch counts, spacing, CTA progression, deliverability) | Cadence-design constraints library | `research/cadence-principles.md` |
| Motions A and B (full specs + copy + falsification conditions) | First two entries in the motion library and cadence registry | `execution/motion-*.md` |
| Wave plan + pause conditions | Autonomy guardrails and safety engine | `execution/wave-plan.md` |
| Sal's voice profile | Copy-generation constraints | `research/voice-of-sal.md` |
| Learning scorecard (metric hierarchy, cells, decision rules) | Learning loop definition | `system/learning-scorecard.md` |

**Do not rebuild any of these.** Convert them from prose to structured data.

---

## 3. MISSING CADENCE INTELLIGENCE

What genuinely doesn't exist, in dependency order.

**Foundation (nothing works without these):**
1. **A structured data layer.** Everything is prose. No machine-readable state exists.
2. **Evidence-state tagging.** No mechanism carries VERIFIED / INFERRED / ESTIMATED /
   UNKNOWN plus provenance through a decision.
3. **An outcome store.** Nothing records what was sent, to whom, why, or what happened.
   This is the binding constraint on all learning.

**Intelligence layer (the actual agent):**
4. **Motion library.** Two motions specified out of a seven-motion universe. Company
   stores, uniform/crew, bulk apparel, promotional products, and events/campaigns have no
   ICP, persona, trigger, seasonality or cadence defined.
5. **Look-ahead horizon engine.** NOW / NEXT / FORWARD / STRATEGIC does not exist in any
   form. This is the brief's central ask and it is entirely absent.
6. **Seasonal opportunity model.** Research exists as prose; there is no per-motion model
   with windows, confidence, sources, and review dates that can be *revised by results*.
7. **Opportunity radar** with RESEARCH → PREPARE → READY → ACTIVE → DECLINING → PAUSED →
   RETIRED lifecycle.
8. **Market-signal engine** combining multiple weak signals transparently.
9. **Cadence selection matrix.** Today one cadence is bound to one motion by hand; there
   is no selection across company × industry × persona × motion × timing × evidence ×
   past performance.
10. **Cadence change engine** producing KEEP / TEST / MODIFY / PAUSE / RETIRE / SCALE with
    evidence and confidence.
11. **Versioning registry.** Version *names* were proposed; no registry preserves audience,
    dates active, results, reason changed, evidence.
12. **Minimum-evidence thresholds** and the ability to return `INSUFFICIENT_DATA`.
13. **Capability claim registry.** Referenced as existing; `UNKNOWN`. Needed so every
    customer-facing capability statement is verifiable.
14. **Sal attention filter.** No triage exists between routine metrics and things worth
    interrupting him for.
15. **Motion discovery** — proposing new motions as HYPOTHESIS from evidence.

---

## 4. AGENT PLACEMENT

```
SAL
└── SAL CORE / GLOBAL BRAIN            [UNKNOWN — not located; interface specified below]
    └── APPAREL BOSS OS                [UNKNOWN — not located]
        └── CEO
            └── CRO / SALES EXECUTIVE
                └── SALES DEPARTMENT
                    └── CADENCE INTELLIGENCE AGENT   ← this build
                        ├── Motion Library
                        ├── Seasonal / Look-Ahead Engine
                        ├── Market-Signal Engine
                        ├── Cadence Selection + Registry
                        ├── Cadence Change Engine
                        ├── Opportunity Radar
                        └── Outcome Store (local, until upstream exists)
                             ↓ executes through
                        OUTBOUND EXECUTION (Salesloft) — separate, not owned by this agent
```

**Repository location:** `agents/cadence-intelligence/`. Deliberately outside
`strategy/company-store-outbound/` — the campaign is one output of this agent, not its
parent.

**Boundary rules.** The agent owns cadence intelligence for Apparel Boss outbound. It does
**not** own sending, contact data, or production capability truth. It **writes validated
learning up** to SAL CORE and holds no permanent memory of its own beyond working state.

**SAL CORE interface — specified, not built** (`UNKNOWN` counterpart). Until it is
located, validated learnings are written to a local append-only `validated-learnings`
file in exactly the shape SAL CORE should ingest, so migration is a transport change and
not a rewrite:

```
{ learning_id, scope: {motion, industry, persona, size_band, season_phase},
  statement, evidence_state, provenance[], supporting_observations[],
  sample_size, confidence, first_observed, validated_on, supersedes, status }
```

**No second memory system.** Working state (radar, registry, outcomes) is operational
data, not memory. Only items promoted through DATA → OBSERVATION → FINDING → EXPERIMENT →
VALIDATED LEARNING become canonical.

---

## 5. INPUT DATA — what is actually accessible today

| Source | Status | What it gives | Cost |
|---|---|---|---|
| **ZoomInfo search** (companies, contacts, intent, lookup) | `VERIFIED` accessible | Firmographics, employee count, growth rates, industry, geography, contacts with accuracy scores, 8 intent topics with score/strength/date | **Free** |
| **ZoomInfo enrichment** (companies, contacts, signals) | `VERIFIED` accessible | Location counts, funding, news, scoops, department budgets | **Consumes credits — not used** |
| **ZoomInfo GTM context** | `VERIFIED` accessible, **empty** | Would hold ICP/personas; currently blank | Free |
| **ZoomInfo engagements / conversation intelligence** | `VERIFIED` **unavailable** — tested, returns zero; no email/calendar integration configured | — | Free |
| **Gmail** (sal@apparelboss.com) | `VERIFIED` accessible | Sent mail, replies, inbound leads, voice, historical campaign artifacts | Free |
| **Web research** | `VERIFIED` accessible | Seasonal calendars, market data — must retain source + date | Free |
| **Calendar/date arithmetic** | Deterministic | Holidays, quarters, horizon rollover | Free |
| **Salesloft** (sent/delivered/bounced/replies/cadence performance) | **NOT ACCESSIBLE — no tool exists** | — | — |
| **Apparel Boss order history / revenue** (dashboard, Printavo, InkSoft) | **NOT ACCESSIBLE** | — | — |
| **Firecrawl** | Present but **UNAUTHENTICATED** — needs OAuth in an interactive session | — | — |

**The consequence, stated plainly.** The agent can currently do the *decide* half well and
the *observe* half not at all. Two mitigations, in order of preference:

- **Preferred:** connect Salesloft (API or export) and a revenue source. Until then every
  performance-based recommendation returns `INSUFFICIENT_DATA` — correctly, but uselessly.
- **Interim, sufficient at V1 volumes:** Gmail is a real partial substitute. Replies to
  Sal's outbound land in a mailbox we *can* read, so reply capture and classification can
  run from Gmail. Bounces are visible there too. What Gmail cannot give is sent/delivered
  counts or revenue — those need a lightweight manual outcome log (Sal records
  opportunity and order outcomes against a campaign ID). At 15–150 prospects per wave that
  is minutes per week, and it closes the loop honestly.

---

## 6. SALES MOTION MODEL

A motion is **a business problem being removed**, not a product category. `Company Store`
is a mechanism; the motions it can serve are distinct.

```
motion:
  id: AB_EMPLOYEE_ONBOARDING
  status: ACTIVE | HYPOTHESIS | PAUSED | RETIRED
  problem_removed: "Every new hire restarts the same coordination task"
  mechanisms: [company_store, kitting, direct_fulfillment]
  icp: {employee_range, industries[], geography, exclusions[]}
  personas: [{role, priority, conditions}]
  triggers: [{signal, evidence_state, provenance, weight}]
  seasonality_ref: SEASON_ONBOARDING
  cadence_versions: [AB_ONBOARDING_V1]
  capability_requirements: [...]        # must pass claim registry
  evidence: {state, provenance[], last_reviewed}
  performance: {...}                    # INSUFFICIENT_DATA until outcomes exist
```

**Initial universe** — 2 specified, 5 stubs, all with honest status:

| Motion | Status | Basis |
|---|---|---|
| `AB_EMPLOYEE_ONBOARDING` | **ACTIVE** (pending launch) | Fully specified; V1 cadence written |
| `AB_EMPLOYEE_GIFTING` | **ACTIVE** (pending launch, seasonal) | Fully specified; V1 cadence written |
| `AB_UNIFORM_CREW` | **HYPOTHESIS** | Documented rental-contract resentment + 202 intent signals on the uniform topic. No ICP, persona or cadence defined |
| `AB_MULTI_LOCATION_ORDERING` | **HYPOTHESIS** | Real pain in research; ZoomInfo has no clean location-count field, so targeting is unproven |
| `AB_PROMOTIONAL_PRODUCTS` | **HYPOTHESIS** | Adjacent capability; no demand evidence gathered |
| `AB_BULK_APPAREL` | **HYPOTHESIS** | Apparel Boss's historical core; no outbound evidence |
| `AB_EVENTS_CAMPAIGNS` | **HYPOTHESIS** | Insufficient evidence to define |

The list is explicitly open. New motions enter as `HYPOTHESIS` and require evidence to
advance — never a plausible-sounding argument.

---

## 7. SEASONAL / LOOK-AHEAD MODEL

**How forecasting works without guessing:** every window is a *dated, sourced claim with a
confidence and a review date* — never a hard-coded rule. Windows are computed backward
from operational dates, and results revise them.

```
seasonal_opportunity:
  id: SEASON_GIFTING_2026
  motion: AB_EMPLOYEE_GIFTING
  industries[], personas[]
  phases:
    research:        {start, end, evidence_state, provenance[], confidence}
    list_building:   {...}
    initial_outreach:{...}
    active_selling:  {...}
    last_call:       {...}
    diminishing:     {...}
  operational_deadline: {value, evidence_state, provenance}   # UNKNOWN unless Sal verifies
  confidence: LOW | MEDIUM | HIGH
  last_reviewed, review_due
  revisions[]: {date, what_changed, evidence, prior_value}
```

Seeded from the existing research — vendor planning guidance, an early-October custom
cutoff, a mid-November wall, Dec 15 delivery target — every entry `market_research` with
its source URL and date, confidence MEDIUM because the sources are mostly vendor blogs
that agree with each other. **Apparel Boss's own production deadlines are `UNKNOWN` until
Sal states them, and no copy may cite a deadline we cannot verify.**

**Horizons recompute daily** from today's date against phase boundaries:

| Horizon | Window | Question |
|---|---|---|
| NOW | 0–30d | What is in an active selling phase? |
| NEXT | 31–60d | What must begin before demand peaks? |
| FORWARD | 61–90d | What needs list building and creative now? |
| STRATEGIC | 91–180d | What needs research or infrastructure now? |

Opportunities migrate automatically as dates pass. Migration into ACTIVE is *proposed*,
never automatic (§9).

**Learning, not fixed rules.** A phase boundary is a hypothesis. When timing replies
accumulate — "call me in September" — they attach to the account first, and only revise
a phase boundary once the minimum-evidence threshold is met. Three replies is a finding,
not a policy.

---

## 8. VERSIONING MODEL

```
cadence_version:
  id: AB_ONBOARDING_V1
  motion, status: DRAFT|PENDING_APPROVAL|ACTIVE|PAUSED|SUPERSEDED|RETIRED
  active_from, active_to
  audience: {icp, personas[], industries[], size_band, geography, wave_ids[]}
  structure: {steps[], delays[], subject_strategy, primary_problem,
              value_proposition, cta_ladder}
  personalization_requirements[], required_evidence[], banned_claims[]
  suppression_conditions[], success_criteria{}, experiment_variables[]
  results: {...}                       # INSUFFICIENT_DATA until n threshold met
  supersedes, superseded_by
  reason_changed, evidence_for_change[]
```

**A new version is mandatory** when copy, timing, persona, CTA, sequence length or
targeting materially changes. Live cadences are immutable: no silent mutation, ever.
Prior versions are preserved with their audience, dates, results and the evidence that
caused the change — that record is what SAL CORE eventually learns from.

**Minimum evidence before declaring a winner.** Explicit thresholds, and the agent says
`INSUFFICIENT_DATA` below them rather than guessing:

| Claim | Minimum |
|---|---|
| Directional signal (worth watching) | 30 completed sequences per arm |
| Cadence comparison (A beats B) | 100 completed sequences per arm **and** a positive-reply gap wider than noise |
| Persona ownership | 50 sequences per persona arm, referral rate read alongside |
| Seasonal boundary revision | 3+ independent accounts **and** 2+ weeks of consistent signal |
| Retire a motion | 150 sequences with positive-reply rate below half the campaign median |
| Promote to VALIDATED LEARNING | Reproduced across 2+ waves or 2+ cells |

Explicitly insufficient: one reply, one bounce, one objection, six people ignoring it, a
hunch.

---

## 9. LEARNING LOOP

```
market + internal + seasonal + prospect + campaign history
   → cadence intelligence → motion → ICP → persona → timing → cadence version
   → Salesloft execution → delivery → reply → qualified conversation
   → opportunity → revenue → learning → SAL CORE → next decision
```

**How revenue changes future decisions.** Every send carries a decision record — WHO
(company, persona, role, size, industry) · WHY (selection sentence, score components,
intent fields, motion) · WHAT (cadence version, step, subject, CTA) · WHEN (send time,
sequence position) · RESULT (delivered, bounced, replied, reply class, qualified,
opportunity, revenue).

Outcomes attribute backward to *every* decision dimension, so revenue — not reply rate —
re-weights motion priority, ICP filters, persona routing, seasonal phases, and intent's
20 points. The `intent_influenced_selection` flag makes the central question answerable:
**did intent predict revenue, or just predict noise?**

Promotion is staged and nothing skips a step:
`DATA → OBSERVATION → FINDING → EXPERIMENT → VALIDATED LEARNING → SAL CORE MEMORY`.

**Current honest state: this loop is open past "reply."** Delivery and reply can be read
from Gmail. Qualified conversation, opportunity and revenue require either a Salesloft/CRM
connection or Sal's manual outcome log. Until one exists, the agent optimizes toward reply
quality while explicitly reporting that it is **not** optimizing toward revenue — which is
a known compromise, not a hidden one.

---

## 10. AUTONOMY

**Mode: SUPERVISED AUTONOMOUS.**

Automatic, no approval: monitor results · analyze data · recompute horizons daily ·
detect seasonal opportunities · maintain the radar · draft cadence versions · flag weak or
stale cadences · propose recommendations with evidence · classify replies · maintain the
outcome store · run the render-time claim audit.

**Requires Sal's approval:** materially changing a live cadence · activating a new motion ·
scaling sending volume · materially changing audience · retiring a campaign · any
customer-facing capability claim not already in the registry · anything that spends money.

**Automatic pause authority — the agent may always stop sending without asking.** Stopping
is safe; sending is not. All existing pause conditions apply (authentication failure,
bounce ≥3%, any spam complaint, wrong recipient, personalization not matching the
selection sentence, unsubscribe not honored, unsourceable claim in copy).

**Sal attention filter — surface only:** material opportunity · meaningful performance
change past a threshold · high-confidence recommendation · significant risk · a decision
requiring approval · new validated learning · a campaign ready for activation. Everything
else stays in the system. Routine metrics are never pushed.

Autonomy expands only on evidence: after ~3 months of decisions Sal has agreed with, the
agent may activate pre-approved cadence variants within an approved motion without asking.

---

## 11. MINIMUM BUILD

The smallest thing that is a *real working agent* rather than another document. Given
finding 0.1, this is a first build, not an integration.

**Layer 1 — Data layer (no logic).** Convert existing prose specs to versioned structured
data in `agents/cadence-intelligence/data/`: `motions/` (2 active, 5 hypothesis stubs),
`seasonal/` (gifting + onboarding, seeded with sourced research), `cadences/` (V1 registry
entries for both motions), `capability-claims.yaml` (every claim Apparel Boss may make,
each VERIFIED / UNKNOWN — this is the missing registry), `evidence-log/`,
`validated-learnings.jsonl` (SAL CORE-shaped). Every record carries evidence state and
provenance. *This alone makes today's campaign auditable.*

**Layer 2 — Deterministic engines (no LLM, fully testable).**
- Horizon engine — recomputes NOW/NEXT/FORWARD/STRATEGIC from dates.
- Prospect scorer — the existing 100-point formula, transparent, emits the selection
  sentence.
- Persona router — the existing decision tree.
- Claim validator — rejects any copy containing a claim not VERIFIED in the registry.
- Evidence-state propagator — a conclusion can never be more certain than its weakest
  input.

**Layer 3 — Judgment (LLM, evidence-constrained).**
- Reply classifier against the 15-category taxonomy, with confidence; low confidence and
  all positives route to Sal.
- Cadence change engine — emits {current version, observed data, what changed, evidence,
  confidence, recommended action, expected learning} or `INSUFFICIENT_DATA`.
- Opportunity radar maintainer.
- Motion discovery — proposes HYPOTHESIS motions with evidence attached.

**Layer 4 — Output.** `state.json` (machine) and `dashboard.md` (human): active now, why
now, who, active cadence + performance, next 30 days, 60–90 pipeline, 90–180 radar,
learning to date, recommended changes.

**Layer 5 — Outcome capture (the constraint).** Gmail-based reply and bounce ingestion,
plus a manual outcome log for opportunity and revenue until Salesloft/CRM is connected.

**Sequence:** Layer 1 → Layer 2 → Layer 4 gives a working, auditable agent that improves
Wave 0 immediately (every prospect gets a verifiable selection sentence and every claim
gets validated) without waiting on any external connection. Layers 3 and 5 activate as
Wave 0 produces the first real replies.

**Explicitly out of scope for the minimum build:** a Salesloft adapter (no API access),
automated sending, motion definitions for the five hypothesis motions (they need evidence
first), and any SAL CORE transport (counterpart UNKNOWN).

---

## What I need from Sal before implementation expands

1. **Where is SAL CORE?** If it exists, point me at it. If it doesn't, say so and the
   local `validated-learnings` file becomes the interim canonical store.
2. **Can Salesloft data be reached** — API, scheduled export, anything? This single answer
   decides whether the learning loop closes or stays open at "reply."
3. **Is there an accessible order/revenue history?** Printavo, the dashboard, a CSV. Without
   it, revenue optimization is aspirational.
4. **Apparel Boss's real production deadlines and capabilities** — for the capability claim
   registry. Everything currently sits at `UNKNOWN`, and no copy may cite an operational
   promise until it's VERIFIED by Sal.
5. **Wave 0 disposition:** hold until Layers 1–2 exist (recommended — roughly a day of
   build, and it makes every send auditable), or proceed as designed while the agent is
   built alongside.

Wave 0 remains paused and intact. Nothing has been sent, altered, purchased, or charged.
