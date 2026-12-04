# FactoryMesh

> **Programmable manufacturing capacity for global brands.**

FactoryMesh turns fragmented factory capacity into a trusted, bookable and routable production network — starting with Bangladesh RMG and expanding globally.

## Latest founder / team materials — 4 December 2026

- [30-slide Bengali team and Ideathon presentation](docs/IDEATHON_PITCH_30_SLIDES_BN.md)
- [Competitive strategy, competitor reality and differentiation proof plan](docs/COMPETITIVE_STRATEGY_2026-12_BN.md)
- [Current production-readiness handoff](RESUME_HERE.md)

## Locked buyer promise

> **For your exact order, show which factory is truly available now, how much capacity is available, how fast it can produce, the expected cost and execution risk — then let you reserve that capacity immediately.**

The buyer pays for speed, certainty, lower sourcing workload and lower execution risk—not a directory listing.

## The product

**Order Brief / Tech Pack → Verified Capacity → Intelligent Routing → Capacity Reservation → Production → QC → Shipment → Outcome History**

FactoryMesh is not another supplier directory, RFQ marketplace, ERP, sourcing agency dashboard or bank software. Its intended differentiation is the capacity-orchestration layer: dated, evidence-backed production windows; confidence and freshness; factory reconfirmation; auditable reservation; and actual outcome feedback.

## Five product primitives

1. **Live 12-week Capacity Map** — time-bound production windows, not only static profiles.
2. **Capacity Confidence** — freshness, verification evidence, historical declaration accuracy and outcomes.
3. **Order Routing Engine** — capability, quantity, deadline, cost, quality and compliance.
4. **Capacity Reservation** — turn a recommended slot into a confirmed, auditable commitment.
5. **Real Outcome History** — promised vs actual dates, realised cost, defects/rework, cancellations and capacity accuracy.

The intended moat is the accumulated network and verified operating history, not a screen or an AI label. This moat must be earned through real transactions and is not mature today.

## Market and competition

Start with Bangladesh RMG and a narrow knitwear wedge. Competitors include FOURSOURCE, Sewport, Merchant Bay, NXRG, buying houses, factory ERP/MES and internal sourcing teams. We do not claim they lack similar private capabilities or that FactoryMesh is already superior.

See [Competitive Strategy — December 2026](docs/COMPETITIVE_STRATEGY_2026-12_BN.md).

## Business model

Proposed launch model: **2.5% of fulfilled/shipped manufacturing FOB GMV**, minimum **$1,000 per successful order**, with no standard success fee if the order does not ship. Orders at or above $250k may move toward 2% when scope and economics support it. The first five paid shipped orders are the pricing-validation cohort. This is a hypothesis, not validated willingness to pay.

## Current status — 4 December 2026

**Stage: MVP codebase / pre-commercial pilot validation.** The current single-factory workflow and interactive demo are built, but the product is not 100% production-ready and commercial traction is not yet verified.

A live check on 4 December 2026 found the website and demo reachable, but `/api/readiness` returned HTTP 503 and the connected `factorymesh-prod` Supabase project was INACTIVE. Demo factory capacity is synthetic, not a live verified network. Do not onboard real commercial orders until database/auth readiness and real-user verification pass.

The immediate objective is to prove one real loop repeatedly:

> **Brand order brief → verified live capacity → recommended route → reserved slot → monitored production → successful shipment → measurable outcome data.**

## Repository map

- [RESUME_HERE.md](RESUME_HERE.md) — production-readiness handoff
- [docs/IDEATHON_PITCH_30_SLIDES_BN.md](docs/IDEATHON_PITCH_30_SLIDES_BN.md) — Bengali 30-slide pitch and team guide
- [docs/COMPETITIVE_STRATEGY_2026-12_BN.md](docs/COMPETITIVE_STRATEGY_2026-12_BN.md) — competitor analysis and differentiation proof plan
- [docs/PRODUCT.md](docs/PRODUCT.md) — product flows and MVP scope
- [docs/GTM_AND_REVENUE.md](docs/GTM_AND_REVENUE.md) — customer acquisition and monetization
- [docs/METRICS.md](docs/METRICS.md) — north-star metrics and unit economics
- [docs/RED_TEAM.md](docs/RED_TEAM.md) — failure modes and kill conditions

**Long-term category:** Manufacturing orchestration infrastructure / global manufacturing control plane.
