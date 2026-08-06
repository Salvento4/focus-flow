# Sending Identity Spec — Requirements and Costs (NOTHING PURCHASED)

Nothing here has been bought, registered, or changed. Existing Salesloft mailboxes are
untouched. This is a specification for one approval decision.

## Why a separate identity

All observed Apparel Boss cold mail currently goes from `sal@apparelboss.com` — the
domain that also carries quotes, invoices, order confirmations and customer threads.
Cold outbound generates spam complaints as a matter of arithmetic, not quality. A
complaint rate above 0.3% triggers Gmail throttling on **the whole domain**, which would
put real customer mail at risk. The separation exists to protect the operating business,
not to hide anything: the domain is a visible Apparel Boss property, the sender is Sal's
real name, the signature carries the real address and phone.

## Specification

**Domain** — one lookalike, registered to Apparel Boss, 301-redirecting to
apparelboss.com. Candidates: `apparelbossny.com`, `getapparelboss.com`,
`apparelboss-team.com`. Not a subdomain of the primary (reputation bleeds both ways).
One domain is enough for V1 volumes; a second only if we exceed ~50 sends/day.

**Mailboxes** — 2 on that domain, both in Sal's real name
(`sal@`, `salvatore@`). Rationale from the wave plan: Wave 1 (~50 prospects × 4 touches
over 3 weeks) ≈ 10 sends/day — one mailbox handles it. Wave 3 (~200 prospects) ≈ 40
sends/day — needs two to stay under the 20–30/mailbox/day comfort band. Buying two up
front means both warm in parallel and the second is ready when volume arrives.

**Authentication** — all three, on the sending domain, before any send:
- **SPF** — TXT record authorising Google Workspace as sender.
- **DKIM** — 2048-bit key generated in Workspace, published, verified.
- **DMARC** — start `p=none; rua=mailto:dmarc@[domain]` with alignment; tighten to
  `p=quarantine` after 30 clean days.
Google and Microsoft both formally require SPF+DKIM+DMARC above 5,000/day; we'll be far
below that, but the spam-rate thresholds apply to everyone and full auth is the baseline
for landing in the inbox at all.

**Warm-up — organic only, 21 days minimum.** Real correspondence: Sal and the team
emailing the new address, replying, moving mail out of spam. **No automated warm-up
pool services** — Google has flagged artificial-engagement warm-up as a terms violation
and detection has improved. Manufacturing fake engagement is exactly the practice we're
avoiding.

**Ramp** — days 1–7: 5–10/day · days 8–14: 10–15 · days 15–21: 15–25 · week 4+: cruise
at 20–30/mailbox/day, hard ceiling 50.

**Salesloft compatibility — needs verification, not assumption.** Salesloft connects
sending accounts via Google Workspace OAuth. Two open questions for the admin:
(a) can Sal's existing seat connect a second mailbox on a different domain, or does that
need a licence change; (b) the Gmail connection on this account dropped once already in
February 2026 — confirm the reconnection is stable before it becomes the campaign's
single point of failure. **Also: turn off Salesloft's open-pixel and link tracking for
these cadences.** Tracking pixels cost measurable inbox placement and Apple's mail
privacy makes the data meaningless anyway. We measure replies.

**Monitoring** — Google Postmaster Tools enrolled on the sending domain (free);
Microsoft SNDS (free); weekly review of spam rate, domain reputation, authentication
pass rate.

**Bounce control** — verify every address within 30 days of send. Target bounce under
2%; investigate at 2%; halt and re-clean the list source at 3%.

**Complaint and unsubscribe control** — plain-language opt-out line in every signature
("Reply 'no thanks' and I'll stop"), which satisfies CAN-SPAM's opt-out requirement;
honored same day, permanently, across every tool. Physical postal address in every
email. Spam complaints: target under 0.1%, absolute ceiling 0.3%. At our volumes that
means roughly **one complaint per 1,000 sends is the entire budget** — a single
complaint inside a 300-send wave pauses the cell for review.

## Costs

| Item | Cost |
|---|---|
| Domain registration (1 yr) | ~$12–15 |
| Google Workspace Business Starter × 2 mailboxes | ~$14.40/mo (~$173/yr) |
| Email verification, ~400 contacts | ~$2–5 one-off |
| Google Postmaster / Microsoft SNDS | free |
| Optional seed-list placement testing | $0–50/mo (skippable in V1) |
| **To launch** | **~$30–35** |
| **Ongoing** | **~$15/mo** |

Pricing is from published list rates and should be confirmed at purchase.

## The single approval Sal needs

> Register one lookalike domain and add two Google Workspace mailboxes — about $30 to
> start, about $15/month — then start a 21-day organic warm-up. Nothing else changes;
> existing Salesloft mailboxes are untouched.

**Timeline consequence:** the 21-day warm-up is the critical path. Approving now puts
first sends around **August 31 – September 2**, which lands Motion B inside the strongest
gifting window (Sept 8 – early Oct). Every week of delay pushes into a worse window.

## If Sal declines the separate identity

V1 can still run from `sal@apparelboss.com` at reduced volume — cap 15/day, Wave 1 only,
tracking off, and stop at the first complaint. It is a real option, it costs nothing, and
it starts immediately. It is not the recommendation: it puts customer-facing mail
delivery on the line to save $30.
