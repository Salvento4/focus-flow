# Evidence Grammar — the rule every finding in this workstream obeys

Shared vocabulary between this research session and the implementation session. If a
record cannot be expressed in this grammar, it is not a finding and must not be encoded.

## Evidence states

| State | Means | Test |
|---|---|---|
| `VERIFIED` | Observed directly in a primary source or measured from a system | Can I point to the exact source and reproduce the observation? |
| `INFERRED` | Reasoned from verified evidence; the reasoning is stated | Can I name the evidence AND the inference step? |
| `ESTIMATED` | A derived number, with the derivation shown | Can I show the arithmetic and the sample size? |
| `UNKNOWN` | Not established | Default. Never silently upgraded. |

**Nothing becomes fact because it sounds reasonable.** A conclusion can never carry a
stronger state than its weakest input.

## Provenance tags

`sal_stated` · `system_observed` · `crm_observed` · `salesloft_observed` ·
`zoominfo_observed` · `gmail_observed` · `market_research` · `seasonal_calendar` ·
`customer_history` · `campaign_result` · `agent_inference`

**Never merge tags.** "Facilities accounts historically produced revenue"
(`customer_history`) and "facilities companies commonly face uniform-management problems"
(`market_research`) are two different findings. Combining them into "facilities is our
ICP" is an inference and must be tagged as one.

## Required fields on every finding

```
{ statement, evidence_state, provenance[], source (url|system|person),
  date_observed, confidence: LOW|MEDIUM|HIGH, scope, sample_size, last_reviewed }
```

**Scope** matters as much as the claim. "HR owns gifting" is false as stated; "HR owns
gifting at 100–500 employees in professional services, n=1 practitioner thread" is a
finding.

## Confidence

| | Criteria |
|---|---|
| `HIGH` | Multiple independent primary sources, or a measured system observation with adequate n |
| `MEDIUM` | One solid primary source, or several agreeing secondary sources |
| `LOW` | Single weak source, small sample, or sources with an interest in the answer |

**Vendor marketing describing buyer pain is `LOW` by default** and tagged
`market_research`, never `VERIFIED`. Roughly 60% of published material about merchandise
pain is written by companies selling the fix — that is a sampling problem, not a
consensus.

## Promotion ladder

`DATA → OBSERVATION → FINDING → EXPERIMENT → VALIDATED LEARNING → SAL CORE MEMORY`

Nothing skips a step. Small samples produce `HYPOTHESIS`, never policy.
When evidence is inadequate, the correct output is `INSUFFICIENT_DATA` — and that is a
successful result, not a failure.

## Minimum evidence thresholds

| Claim type | Minimum before it stops being a hypothesis |
|---|---|
| Directional signal worth watching | 30 completed sequences per arm |
| Cadence A beats cadence B | 100 completed sequences per arm, positive-reply gap beyond noise |
| Persona ownership for a segment | 50 sequences per persona arm, read with referral rate |
| Industry deserves its own variant | 50 sequences, plus a *qualitative* reason the problem differs |
| Seasonal boundary revision | 3+ independent accounts AND 2+ weeks consistent signal |
| LOCAL beats NON_LOCAL | 100 per arm, matched on motion and persona |
| Retire a motion | 150 sequences below half the campaign median positive-reply rate |
| Promote to VALIDATED LEARNING | Reproduced across 2+ waves or 2+ independent cells |

Explicitly insufficient, by prior agreement: one reply · one bounce · one objection ·
six people ignoring an email · one salesperson's feeling.
