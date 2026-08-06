# §10 Data Required From the Router · §11 Learning Requirements

The contract between Cadence Intelligence (this workstream) and the execution session.
Cadence Intelligence answers *what cadence families should exist and when*. It needs
prospect facts in, and outcome facts back.

## Role boundaries (keep these separate)

| Agent | Question it answers |
|---|---|
| **Cadence Intelligence** | What cadence families, positioning and seasonal approaches should exist? |
| **Prospect Intelligence** | What do we actually know about this company and person? |
| **Cadence Routing** | Which existing cadence best fits this specific prospect? |
| **Partnership Gap / Personalization** | What evidence-backed reason makes Apparel Boss relevant here, and what friction should the message reduce? |

Cadence Intelligence never enrolls, sends, writes to Salesloft or CRM, spends ZoomInfo
credits, or maintains a prospect database.

---

## §10a — What the Router receives about each MOTION

Supplied by Cadence Intelligence, consumed by routing and scoring. This is what lets the
system distinguish a **proven fit** from a **promising experiment** and apply different
confidence and volume ceilings to each.

```
motion: {
  id,
  evidence_state:      PROVEN_INTERNAL | PROVEN_INTERNAL_WITH_CONCENTRATION_RISK
                     | SUPPORTED_EXTERNAL | EXPERIMENTAL | HYPOTHESIS,
  internal_strength:   HIGH | MED | LOW | UNKNOWN,
  external_strength:   HIGH | MED | LOW | UNKNOWN,
  concentration_risk:  HIGH | MED | LOW | NA,
  geography_relevance: LOCAL_ADVANTAGED | NEUTRAL | UNKNOWN,
  trigger_relevance:   [{trigger_id, planning_window, outreach_window, execution_window}],
  persona_evidence:    [{persona, confidence}],
  experiment_status:   CONTROL | EXPLORATION | ATTACH_ON | HOLD,
  volume_cap           // absolute or % of wave; exploration and concentrated
                       // motions carry lower ceilings than controls
}
```

Values live in [motion-evidence-map.md](motion-evidence-map.md). **A motion whose
`evidence_state` is `HYPOTHESIS` must not be routable to cold outbound at all.**

## §10b — What Cadence Intelligence needs about each prospect

Every field carries `{value, evidence_state, provenance, date_observed}`. A missing field
is `UNKNOWN`, never a default. **Any field arriving without an evidence state is rejected.**

### Required — routing cannot proceed without these
| Field | Why it drives cadence choice |
|---|---|
| `employee_count` | Sets persona shape and whether gift/onboarding volume is material |
| `industry` | Selects vocabulary and whether the problem changes at all |
| `geography` (state, metro, distance band) | LOCAL/NON_LOCAL strategy — see §3 |
| `persona_role` + `department` + `seniority` | Which problem framing applies |
| `contact_reachability` (verified email, accuracy, last updated) | Below threshold = do not enter |
| `selection_reason` | The one-sentence WHY THIS COMPANY. No sentence, no send |

### Strongly wanted — materially improve the decision
| Field | Use |
|---|---|
| `employee_growth_1yr` | Onboarding motion trigger |
| `location_count` (+ verified?) | Multi-location motion eligibility |
| `intent {topic, score, audience_strength, date, influenced_selection}` | Prioritization and motion hint — never qualification |
| `workforce_type` (field/crew vs office vs distributed) | Uniform vs brand-led merch |
| `prior_contact_history` | Suppression and re-approach timing |
| `company_type` (private/nonprofit/government/franchise) | Disqualifiers and budget reality |

### Useful — refine but never block
`revenue_band` · `hiring_signals` · `expansion_news` · `founded_year` · `seasonal_business_flag`

### Fields Cadence Intelligence must NOT be given
Personal details unrelated to the business problem (alma mater, hobbies, hometown). They
cannot legitimately change a cadence decision, and their presence invites fabricated
personalization.

---

## §11 — What must come back from execution

Without this, every performance recommendation correctly returns `INSUFFICIENT_DATA` —
and the agent is decorative. This is the single highest-value dependency in the system.

### Per send
```
{ send_id, company_id, contact_id, cadence_version, step_number, sent_at,
  motion, persona, industry, size_band, geography_band,
  intent_influenced_selection, selection_reason, subject_variant, cta_type }
```

### Per outcome
```
{ send_id, delivered, bounced (hard|soft), replied_at, reply_text_verbatim,
  reply_class, reply_modifiers[], unsubscribed, complaint }
```

### Per qualified progression — the part that actually matters
```
{ company_id, campaign_attribution {cadence_version, step, first_positive_reply_at},
  qualified_conversation (bool, date), opportunity (bool, date, description),
  won (bool, date), first_order_value, 12mo_expected_value, motion_sold,
  loss_reason (if lost) }
```

**Verbatim reply text is mandatory, not optional.** Classification labels teach us
categories; the actual words teach us positioning, and buyer phrasing is the single best
input to the next version of the copy.

### Learning questions this data must be able to answer

| Question | Requires |
|---|---|
| Which motion drives revenue? | motion × won × order value |
| Does LOCAL outperform NON_LOCAL? | geography_band × outcome, matched on motion + persona |
| Which industries respond to which motions? | industry × motion × positive reply → opportunity |
| Which personas produce opportunities? | persona × opportunity, read with referral rate |
| Does hiring predict onboarding demand? | employee_growth × motion A outcome |
| Does intent improve timing or outcomes? | `intent_influenced_selection` × full funnel |
| Which objections repeat? | reply_class + verbatim clustering |
| Which seasonal windows produce qualified conversations? | sent_at × phase × qualified |
| Which value propositions convert? | cadence_version × opportunity |
| Which signals are noise? | any signal with no outcome separation at threshold n |

### Learning hierarchy (optimization order)

`REVENUE → WON BUSINESS → OPPORTUNITIES → QUALIFIED CONVERSATIONS → POSITIVE REPLIES →
REPLIES → DELIVERY`

Opens and clicks are excluded — open tracking degrades placement and Apple's mail privacy
makes the number meaningless. If click data ever exists it is diagnostic only and never
an optimization target.

### Current status of this contract

`VERIFIED / system_observed`: **no automated path exists today.** No Salesloft tool, no
CRM tool, no revenue source is reachable from this environment; ZoomInfo's engagement
browser returns empty (no email/calendar integration configured). Replies and bounces are
readable from Gmail. Qualified/opportunity/revenue require the execution session's
pipeline or a manual log from Sal.

**Until the qualified-progression block flows, the agent optimizes toward reply quality
and must say so explicitly rather than implying it optimizes toward revenue.**
