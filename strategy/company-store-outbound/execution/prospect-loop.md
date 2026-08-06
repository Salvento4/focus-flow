# The Automated New-Prospect Loop

The end-state system. V1 runs the loop with humans at three checkpoints; automation
replaces those checkpoints only as each one earns trust.

| Stage | What happens | V1 (human involvement) | End state |
|---|---|---|---|
| **DISCOVER** | Weekly pull: intent topics (score ≥70, <30 days) + firmographic queries (size, industry, growth) | Automated pull, Sal reviews the list | Fully automated, continuous |
| **QUALIFY** | Prospect score computed; disqualifiers applied; selection sentence written | **Human reviews every wave-1 account** — the intent-quality audit showed ~half the top-scoring pool is schools, nonprofits and junk records | Automated; human spot-checks 10% |
| **CONTACT DISCOVERY** | Find the persona contact: verified email, accuracy ≥85, one per company | Automated, reviewed | Automated |
| **PERSONALIZE** | Strongest signal routes motion + persona variant + scale + vocabulary | Automated render, **Sal audits 5/week** against selection sentences | Automated; audit continues at lower frequency |
| **SALESLOFT** | Dedupe against customers, active deals, prior contacts and suppression; create person; add to cadence | Automated with a hard dedupe gate | Same |
| **SEND** | Sal-identity mailbox, Tue–Thu 8am–noon local, 20–30/mailbox/day, tracking off | Automated within caps | Same |
| **FOLLOW-UP** | E2–E4 on schedule; **any reply halts the sequence immediately** | Automated | Same |
| **REPLY INGEST** | Replies captured, threaded, stored verbatim | Automated | Same |
| **CLASSIFY** | Reply → category + modifiers + confidence ([taxonomy](../system/reply-taxonomy.md)) | LLM classifies; **Sal confirms every positive and anything low-confidence** | Automated; human confirms positives only |
| **ROUTE** | Interested/meeting/pricing/examples → Sal now. Referral → new sequence opening with the referral. Timing → dated re-touch. Negative → suppress + log | Automated routing, Sal acts | Same |
| **OUTCOME** | Conversation → opportunity → order → revenue, attributed to motion, cell, persona and touch number | Sal records outcomes | CRM-linked |
| **LEARN** | League tables by motion, persona, industry, size, angle; verbatim pain language harvested into the copy bank | Reviewed weekly/bi-weekly | Allocation shifts automatically; Sal reviews exceptions |

## Dedupe gate (non-negotiable)

Before any prospect enters, check against: current customers, open deals, anyone
contacted in the last 90 days, everyone in the suppression list, and every other contact
at the same company. **One contact per company at a time.** The existing outbound sent
the same email to four to six people at one company inside 40 minutes — that pattern is
what makes a small campaign look like a blast, and it's the fastest route to a complaint.

## Suppression is permanent and global

Opt-outs, hostile replies and bounces persist across every tool and every future
campaign, forever. This survives tool migrations.

## Guardrails that stop the loop automatically

- Bounce rate ≥3% in a wave → halt, re-clean the list source.
- Any spam complaint → pause the wave, review targeting before resuming.
- Two hostile replies in one cell → pause that cell.
- Reply rate under 1% across 100+ completed sequences → stop sending, fix the list or the
  message. Low engagement itself degrades sender reputation.
- Any render failure or unsourced claim found in audit → stop-ship until fixed.

## What stays human indefinitely

Replying to interested people. The whole system exists to produce a small number of real
conversations that Sal has personally — automating that would defeat the purpose.
