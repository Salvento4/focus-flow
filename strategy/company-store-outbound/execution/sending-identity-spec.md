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

## J. PURCHASE LIST — nothing bought, for Sal's approval

| # | Item | Spec | Cost |
|---|---|---|---|
| 1 | Domain registration | One lookalike, 1 year, auto-renew on, WHOIS privacy | ~$12–15 |
| 2 | Google Workspace Business Starter | 2 mailboxes × ~$7.20/user/mo | ~$14.40/mo |
| 3 | Email verification | ~400–500 addresses, one-off bulk | ~$2–5 |
| 4 | Google Postmaster Tools | Enrollment | free |
| 5 | Microsoft SNDS | Enrollment | free |
| 6 | DNS records | SPF, DKIM, DMARC — configuration only | free |
| | **To launch** | | **~$30–35** |
| | **Ongoing** | | **~$15/month** |

Pricing from published list rates; confirm at purchase. No portfolio of domains, no
warm-up service subscriptions, no deliverability SaaS. One domain, two mailboxes.

**Configuration checklist (after purchase, before any send):**
1. Domain registered, 301-redirect to apparelboss.com live
2. Both mailboxes created in Sal's real name
3. SPF TXT record published and verified
4. DKIM 2048-bit key generated, published, verified in Workspace
5. DMARC published at `p=none` with `rua` reporting; tighten to `p=quarantine` after 30
   clean days
6. Postmaster Tools + SNDS enrolled
7. Salesloft connection tested on both mailboxes; **open-pixel and link tracking off**
8. 21-day organic warm-up complete
9. Test send to a seed inbox set confirms inbox placement

## The single approval Sal needs

> Register one lookalike domain and add two Google Workspace mailboxes — about $30 to
> start, about $15/month — then start a 21-day organic warm-up. Nothing else changes;
> existing Salesloft mailboxes are untouched.

**Timeline consequence:** the 21-day warm-up is the critical path. Approving now puts
Wave 0 around **August 31 – September 2**, which lands Motion B inside the strongest
gifting window (Sept 8 – early Oct). Every week of delay pushes into a worse window.

## The primary domain is not an alternative

`apparelboss.com` carries quotes, invoices, order confirmations and live customer
threads. It is not available for scaled cold prospecting. Cold outbound generates
complaints as a matter of arithmetic, and a complaint rate above 0.3% throttles the
entire domain — putting customer correspondence at risk to save about $30. If the
sending identity isn't approved, the campaign waits; it does not fall back to the
primary domain.
