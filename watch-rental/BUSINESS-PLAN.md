# Wristday: Short-Term Luxury Watch Rental

*Working plan, December 2026. "Wristday" is a placeholder name: check trademark and domain availability before launch.*

## The idea

Rent authenticated luxury watches for **2 to 29 days**, with **no membership**, secured by a **refundable security deposit** that shrinks as a renter builds a track record.

Who it's for: weddings, interviews, pitches, galas, trips, and people who want to try a watch before buying one.

## Competitors

| Company | Model | Length | Pricing | Deposit | Status |
|---|---|---|---|---|---|
| **Watch Lending Club** (US) | Membership tiers | 90 days per watch (+30-day extension) | One-time fee ($3k–$50k by tier) + $150–$1,500/mo (sources conflict) | None found | Appears active |
| **Luxury Watches USA** (NYC) | Per-rental, "zero subscription" | Weekend / 1 week / 2 weeks | $250/weekend for $7–10k watches up to $1,500/weekend for $50k+. 1 week = 2× the weekend price, 2 weeks = 3×. $100 shipping each way | Up to **100% of market value** (their own pages conflict: one says $900–$4,000) | Active. **Closest direct competitor** |
| **Axess Chronos** (US) | Per-day, 3-day minimum | 3–26+ days | Speedmaster $34/day falling to $11/day | Fixed, ~10–25% of value (e.g. $790 Speedmaster, $1,350 Rolex OP) | **Paused**: "temporarily not taking rental orders" |
| **Ourwatch** | Peer-to-peer | Set by each owner | Set by each owner | 20–50% of value, card authorization | Live |
| **Vivrelle** | Luxury membership (mostly bags and jewelry) | 3-month minimum | $49–$800+/mo | None | Active |
| **Breitling Select** | Brand subscription | 12 months | $450 + $129/mo (2021) | Not stated | Reportedly quietly ended |
| UK: Icon Watch Hire, Rentoodle, The Luxury Hire, Borrowed Time | Per-day hire | Daily/weekly | Rolex £60–£500/day | Mostly not shown | Mixed |

**Closed companies and what killed them:**
- **Eleven James** (US, 2013–2018): an annual-membership "Netflix of watches" that raised about $40M. It shut down when its lender pulled the credit line funding its inventory. Lesson: don't finance the collection with debt you can't service if a lender walks.
- **Toke Match** (Japan, 2024): a peer-to-peer service where owners lent watches to the company. About 900 watches (~$13M) disappeared and the founder was arrested for fraud. Lesson: consignment from the public brings custody and trust risk. Avoid it early on.

## Where the gap is

1. **No one combines any-length short rentals with a moderate deposit.** Clubs lock you in for 90 days. The main short-term shop asks up to 100% of value as a deposit, which rules out most customers. Axess Chronos had the moderate-deposit model, and it's paused.
2. **Fixed blocks vs. flexible days.** Competitors sell weekend/week/2-week blocks; we price any 2–29 days.
3. **Trust terms are vague everywhere.** No one publishes clear ID checks, deposit timing or damage rules. Publishing them is a differentiator in itself.
4. **Rent-to-own credit** is rare among active players.
5. **Geography.** The direct competitor is NYC-centric. Same-day local delivery in Miami, LA, Las Vegas or Chicago is open.

## Pricing (as built into the site)

- Daily rate ≈ **0.6–0.8% of market value** (Submariner ~$14k → $89/day).
- Step-down: days 1–3 full rate, days 4–7 −20%, days 8–14 −40%, days 15–29 −55%.
- Examples: Submariner 3 days $267, 7 days $552. GMT 3 days $417. Luxury Watches USA charges roughly $250–$500/weekend for similar pieces, so we're competitive, especially at 4–10 days where their blocks are rigid.
- **Worry-Free Care** add-on: 8% of the daily rate per day (min $15). It covers cosmetic wear. This is high-margin.
- Shipping is listed at $45 round trip. **Check this against real quotes.** Insured, signature-required overnight shipping for a $20k+ watch may cost more, and Luxury Watches USA charges $100 each way.

**Payback example:** a Submariner bought at ~$13k renting 12 days a month at an average of ~$70/day earns ~$840/mo, about 15 months to pay back before resale value. Rolex steel sports models have historically held value, which is the core of the model. Model this conservatively.

## Security deposit design

| Tier | Deposit | Unlocks |
|---|---|---|
| First rental | 30% of value | Watches ≤ $25k, rentals ≤ 14 days |
| Returning (2+ on-time) | 20% | Watches ≤ $60k, full 29 days |
| Trusted (5+ on-time) | 10% | Everything |

**Holding the deposit (important operational detail):** card pre-authorizations typically expire after about 7 days (Stripe's default for online card payments). So:
- Rentals of **≤ 6 days**: pre-authorize (hold) and release.
- Rentals of **≥ 7 days**: capture at shipment and refund after inspection.

Confirm with your payment processor. Stripe also charges fees on captured amounts that may not be returned on refund, so price that in or use ACH for large deposits.

**Why not 100%?** A 100% deposit kills conversion. A 30% deposit plus strong verification plus insurance covers the realistic loss cases.

## Risk controls (non-negotiable before launch)

1. **Verification:** government ID + selfie liveness check (Stripe Identity, Persona or Veriff), card in the renter's own name, and billing address = shipping address, or a verified business address. Hold off on freight forwarders and PO boxes.
2. **Insurance:** a standard jeweler's block policy often **excludes** property out on rental. Get rental/bailee coverage that explicitly covers watches in renters' possession and in transit. Talk to a specialist broker before buying any inventory.
3. **Rental agreement:** have a lawyer draft it, covering conversion/theft (non-return), late fees, care terms, damage valuation, and chargeback evidence (signed agreement + ID + delivery signature).
4. **Condition records:** timestamped photos and video of every watch before shipping and on return, plus serial numbers logged.
5. **Tracking:** consider a discreet strap-mounted tag for high-value pieces (disclose it in the terms).
6. **Inventory funding:** start with owned inventory (5–10 pieces), not debt or customer consignment.

## Launch steps

1. Pick the final name and register the business, domain and trademark search.
2. Get insurance quotes and the rental agreement first. They set the real deposit and pricing limits.
3. Buy a starter collection of 5–8 high-demand, value-stable pieces: Submariner, GMT, Datejust, Speedmaster, Santos, Black Bay. Hold off on AP/Patek until you have rental history.
4. Set up Stripe (payments, holds) and Stripe Identity or Persona (ID). Replace the site's email-request form with real checkout.
5. Soft launch locally (one metro) with in-person handoff, then add insured shipping.
6. Marketing: wedding planners, groomsmen packages, career coaches, local event venues, Instagram/TikTok "rented a Rolex for my wedding" content.

## Open questions for you

- Which city do you launch in first?
- How much capital is available for starting inventory?
- In-person handoff only at first, or shipping from day one?
