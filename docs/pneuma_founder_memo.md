# Pneuma — Founder Memo

**From:** Andrew Soh Kian Heng
**For:** Stephen Riady (or sophisticated reader)
**Date:** 18 May 2026
**Subject:** The engine behind GradientEdge, QuadraMetrics, and RainRiver — and why it is a real moat, not a feature

---

## The question this memo answers

If a competitor with funding and engineering talent wanted to build what I am building, how long would it take them, and what would they miss?

The honest answer is the moat.

---

## What exists today

Three customer-facing products are in development, each at different stages of maturity:

1. **GradientEdge** — AI investment signal analyzer. Live at `gradientedgeai.com`. SaaS-only, no AUM, no MAS licence required. Pricing tiered Starter (free) / Pro (S$99/mo) / Enterprise (S$299/mo). Scoring engine: Gradient score with weighted inputs (RSI 30%, CPI 20%, Fed Rate 20%, Employment 15%, USD/SGD 15%). Decision thresholds locked at BUY ≥ 65, HOLD 39-64, SELL ≤ 38.

2. **QuadraMetrics Global** — Global wealth advisory platform. FastAPI backend with 16 endpoints, 13-screen dashboard. The MHS (Macro Health Score) formula is the marketing surface: (Inflation × 0.35) + (FedRate × 0.35) + (Employment × 0.15) + (Tactical × 0.15).

3. **RainRiver Rotation** — Quantitative rotation product. Periodic rebalancing across asset classes based on resonance and regime signals.

Behind these three products, a **shared internal engine** is running. FastAPI service at `127.0.0.1:8080`. Admin dashboard at `/admin`. Products register with API keys. Kill switch tested both directions on 16 May 2026.

That engine has a name as of today: **Pneuma**.

The customer-facing products are the surface. Pneuma is the breath behind them. None of the three products names Pneuma. None of them exposes it. But all three would lose their distinctive edge without it.

---

## What Pneuma does

Three coordinated outputs from one decision call:

**Pillar A — Signal Confidence.** BUY / HOLD / SELL with a strength (1, 2, 3). The directional layer. Already built into Pulse and GradientEdge.

**Pillar B — Resonance Strength.** Early pattern intensity (1, 2, 3) — detected before the directional signal confirms. The timing layer. Already built into Pulse.

**Pillar C — Position Sizing.** Recommended allocation given pillars A, B, and account context. The risk layer. Not yet built.

The three pillars together form a single sentence that's actionable: *"Strength-2 BUY with strength-3 resonance, allocate 4% of risk budget."* No single product surfaces all three to its users in this form. GradientEdge shows the signal and the strength. RainRiver shows the rotation directive (sized internally). QuadraMetrics shows narrative commentary backed by the score. The engine sees everything; each product reveals only what its audience needs.

---

## The thesis underneath

The work is not built on a marketing positioning. It is built on a thesis, validated empirically:

> *Resonance is the harmonized pattern that emerges when many humans react the same way to the same conditions.*

This is the same phenomenon described in physics: violin strings, the Millennium Bridge sway in 2000, stadium chants. Independent oscillators synchronize when subjected to common forcing. Markets are no different — fund managers, retail traders, and algorithmic systems are independent oscillators reacting to common macro forcing (rates, inflation, employment, currency).

The four empirical findings from a 10-year SPY backtest (16 May 2026):

1. Signals split into **directional** types (trade signals) and **state** types (environment descriptors). Not every signal is a trade.
2. **Regime sensitivity** transforms the same signal into different trades depending on Fed posture.
3. **Dovish regimes invert DOWN signals into BUY opportunities** — the GLD insight, confirmed against the historical record.
4. **Direction accuracy holds across measurement windows** (10-day and 30-day), suggesting structural rather than coincidental predictability.

Pneuma encodes these findings as production code. The thesis is the why; Pneuma is the how.

---

## Where the moat actually is

I want to be honest about what is and is not a moat here.

**Not a moat:** the math. Weighted scoring, resonance detection, regime overlay, Kelly-fractional sizing. These are known quant techniques. Any team with the right hires could replicate the formulas within months.

**Not a moat:** the dashboards. Pulse, the QuadraMetrics interface, the GradientEdge UI. These are competently built but reproducible.

**The real moat is the integration plus the conviction layer.**

Three things are hard to replicate, in compounding order:

**First — the lived context.** I have been a property agent in Singapore since 1997. That is 29 years across SARS, the GFC, every cooling-measure wave, COVID, and the 2023 ABSD spike to 60% for foreigners. That is not a backtest. It is a continuous, lived dataset that no academic study can reproduce. The resonance thesis was not derived from reading papers. It was derived from watching the same instrument behave under different regimes for three decades. A funded competitor can hire quants. They cannot hire a property agent who has seen 29 years of cycles in the same market.

**Second — the integration.** Three products, one validated thesis, one tested engine, one kill switch, one shared improvement cycle. Pneuma getting better lifts all three products simultaneously. A competitor who launches a single product never accrues this compounding benefit. A competitor who launches three products simultaneously dilutes their attention across three customer-acquisition challenges. The only way to build this is the way I am building it: one product at a time, validated thesis underneath, engine improving across all of them.

**Third — the conviction layer.** Most fintech ships features. Features get out-shipped. The teams that endure — Bridgewater, Renaissance, AQR — share a property: they operate from a coherent worldview about why markets behave the way they do, and they translate that worldview into both product and risk discipline. Bridgewater has "All Weather." Renaissance has the Medallion thesis. Their competitors have neither, and their competitors are not still around in 30 years.

Pneuma is the conviction layer made concrete. If GradientEdge's user asks "why did you recommend this?", the answer chain is: *the Gradient score said BUY → the score is built on the resonance thesis → the resonance thesis says harmonized human reaction produces measurable patterns → the patterns were validated against 10 years of SPY data → here are the four findings*. There is a trail. Most competing products have a number and a vibe.

---

## What is genuinely defensible

To be sharper: the defensibility lies in **the credibility of the engine across multiple products, backed by a thesis that has been written down, validated, and operationalized**.

A new entrant has to do all of:

1. Develop or adopt a coherent thesis about market behaviour. (Hard.)
2. Validate it against real historical data, including out-of-sample tests. (Time-consuming.)
3. Translate the thesis into a multi-pillar engine. (Engineering.)
4. Build three distinct customer-facing products that consume the engine. (Three product cycles, not one.)
5. Coordinate releases such that engine improvements lift all products without breaking any. (Operational discipline.)
6. Build a kill switch and a versioning scheme that protect paying customers when the engine misbehaves. (Risk infrastructure.)
7. Operate the three products long enough that each accumulates a track record. (Years, not months.)

The first six are doable with money and talent. The seventh is not — and the seventh is the actual moat. Time-in-market with consistent thesis-driven product behaviour. Renaissance's edge is not the formulas. It is decades of compounded refinement on a single coherent worldview.

I cannot promise Pneuma will become Renaissance. But I can build it on the same principles, with the same discipline.

---

## The Singapore advantage

A note on the geographic context, because it matters for distribution.

Singapore is small enough that a focused fintech with a coherent thesis can become known within the relevant audience (HNW individuals, private banking referral networks, property agency networks) in a way that is not possible in larger markets. My existing network — PropNex sales division, the property agency community, the Phillip Securities and Manulife alumni, the long-standing acquaintance with Stephen Riady — is a real distribution advantage that a foreign competitor cannot replicate quickly.

The combination of Singapore-specific market knowledge (SGX listings, ABSD dynamics, MAS regulatory posture, the bilingual investor base) plus the global engine (SPY, US assets, global property) is a wedge. Local credibility + global tooling. Most fintech teams have one or the other. Few have both.

---

## What I am asking for

I am not asking for capital today. The infrastructure runs on existing personal resources (Mac Mini, AWS at low cost, no employees). GradientEdge, QuadraMetrics, and the Pulse dashboard are all running.

What I am asking is for the strategic frame to be understood. When you see Pulse — the dashboard at `pulse.gradientedgeai.com` — what you are seeing is not the product. It is the surface where I can watch Pneuma breathe. The products are the three brands that consume Pneuma's output. The work is to build all four (Pneuma + 3 products) carefully over the next 12 to 24 months, with the same patience that produced the SPY validation.

If at the end of that work the three products have paying customers, a track record, and an engine that demonstrably outperforms what those customers could build themselves — then Pneuma may be commercializable as infrastructure, in the way Stripe commercialized payment infrastructure or Plaid commercialized bank-connection infrastructure. That is a five-year possibility, not a near-term plan.

Today's ask is simpler: that the integrated thesis-engine-products structure be recognized as a real strategic shape, distinct from "Andrew is building some apps."

---

## Honest limitations

Three things I want to flag, because they will be the questions any sophisticated reader asks:

**Single-ticker validation.** SPY was the test. Property is the next hypothesis. Other asset classes remain untested. The thesis may hold; it has not been universally proven.

**Solo operator risk.** I am one person. Faith is upskilling on Cloud DevOps and will support the engine side. Continuity-of-operations risk is real. The kill switch and the documented framework are partial mitigants.

**Regulatory positioning.** GradientEdge is structured as SaaS specifically to avoid MAS licensing. If Pneuma's outputs become more advisory in character, the regulatory shape may need to evolve. This is a known constraint, designed around for now.

I would rather flag these now than have them surface as surprises later.

---

## Closing

Pneuma is the engine. The three products are the surfaces. The thesis is the spine. The kill switch is the circuit breaker. The integration is the moat.

The math is implementation. The thesis is the work.

---

*Filed under: founder memo. Not for distribution beyond the named reader. References `pneuma_thesis.md` (companion document, technical thesis) and `pneuma_engineering_spec.md` (companion document, build plan).*
