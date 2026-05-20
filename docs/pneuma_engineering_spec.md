# Pneuma — Engineering Specification

**Author:** Andrew Soh Kian Heng
**Date:** 18 May 2026
**Status:** Build plan, not yet implemented (pillar C). Pillars A and B exist in distributed form across Pulse and GradientEdge.
**Builds on:** Existing FastAPI service at `127.0.0.1:8080`, `rainriver_core` package, framework v0.2.0

---

## Purpose

This document specifies how the existing decision logic distributed across Pulse, GradientEdge, and the `rainriver_core` package becomes a unified internal API called **Pneuma**. It does not propose rewriting what works. It proposes unifying what exists into a coherent, versioned engine with three documented pillars.

The end state: every product that needs a decision calls one endpoint. Every improvement to the engine reaches every product simultaneously. Every kill-switch flip applies consistently across the integration.

---

## Current state — what exists today

To avoid the trap of designing in a vacuum, here is what is already built:

### Infrastructure (deployed 16 May 2026)

- FastAPI service running locally at `127.0.0.1:8080`
- SQLite DB at `/Users/wayto/rainriver/rainriver.db`
- Products table with API keys
- `pulse` product registered: key starts `rr_sk_pulse_29Qz1otihcb2…`
- Admin auth: `rr_admin_andrew_2026`
- Admin dashboard at `/admin` (HTML)
- Kill switch tested ACTIVE ⟷ PAUSED in both directions
- One endpoint: `POST /v1/resonance`
- 13/13 unit tests passing on Python 3.14

### Logic (distributed across products as of 18 May 2026)

- **Pulse** (the dashboard at `pulse.gradientedgeai.com`) — embeds its own copy of resonance detection, signal generation, and watchlist/portfolio rendering. Calls a separate AWS Lambda for Yahoo Finance price data, NOT the FastAPI service. This is a temporary disconnect that must be reconciled.
- **GradientEdge** — has its own Gradient score logic (RSI 30%, CPI 20%, Fed 20%, Employment 15%, USD/SGD 15%) producing BUY/HOLD/SELL at thresholds 65/39-64/38. Currently independent of `rainriver_core`.
- **QuadraMetrics Global** — has its own MHS formula. Currently independent of `rainriver_core`.
- **`rainriver_core`** — the validated framework v0.2.0 with directional/state signal split, regime overlay using ^IRX, inversion logic. Installable Python package. Not yet consumed by any product in production.

So Pneuma is not a from-scratch build. It is a **consolidation**.

---

## The three-pillar architecture

### Pillar A — Signal Confidence

**Inputs:**
- Ticker symbol
- Current price series (sufficient history for indicators — minimum 30 trading days)
- Optional: macro indicators (CPI, Fed Rate, Employment, USD/SGD if applicable to the asset)
- Optional: regime override (if caller wants to test a hypothetical regime)

**Outputs:**
- `direction`: one of `"BUY"`, `"HOLD"`, `"SELL"`
- `strength`: integer 1, 2, or 3
- `score`: float 0.0–100.0 (the underlying weighted score that produced the direction)
- `regime`: detected Fed regime (one of `"AGGRESSIVE_HIKE"`, `"GENTLE_HIKE"`, `"NEUTRAL"`, `"GENTLE_CUT"`, `"AGGRESSIVE_CUT"`)
- `inverted`: bool — whether the regime overlay caused a direction inversion

**Implementation source:** consolidate from `rainriver_core` (regime overlay, inversion logic) and the existing Gradient score logic from GradientEdge (weighted indicator scoring). The framework v0.2.0 already specifies the decision tree. The engineering work is to package the scoring as a callable function with documented inputs/outputs.

**Strength derivation:** map the underlying score to strength bands.
- Score ≥ 80: strength 3
- Score 65–79: strength 2
- Score 50–64: strength 1
- (Below 50: this is HOLD territory, strength is still reported but the direction may be HOLD or SELL depending on threshold)

Symmetric bands on the SELL side.

### Pillar B — Resonance Strength

**Inputs:**
- Same ticker symbol and price series as pillar A
- Volume series (matching the price series)
- Optional: lookback window (default 6 bars)

**Outputs:**
- `active`: bool — whether resonance is currently firing
- `direction`: one of `"UP"`, `"DOWN_MIRROR"`, `"DOWN_DISTRO"`, or `null` if not active
- `strength`: integer 1, 2, or 3 if active, else null
- `pattern`: one of `"accumulation"`, `"exhaustion"`, `"distribution"`, or null
- `vDelta`: float — the velocity change that triggered the pattern
- `volDelta`: float — the volume change at the same instant
- `late`: bool — true if confluence is present but the trend is already underway (warns against late entry)

**Implementation source:** the existing `detectResonance` function in Pulse.jsx, with the relaxed thresholds applied 18 May 2026. The logic moves from JavaScript into the Python engine. This is mechanical translation, not redesign.

**Known limitation to document:** the current resonance detection depends on volume series. The Lambda data fetcher returns a single volume ratio per call, not a per-bar volume series. Until the Lambda is upgraded to return per-bar historical volume, DOWN_DISTRO resonance (which requires real volume divergence) will rarely fire. UP and DOWN_MIRROR are velocity-driven and fire correctly. This is a data layer gap, not an engine gap.

### Pillar C — Position Sizing

**Inputs:**
- Signal direction and strength (from pillar A)
- Resonance direction and strength (from pillar B)
- Account context:
  - `total_capital`: float — total investable capital in account currency
  - `risk_budget_pct`: float — fraction of capital available for risk (default 20%)
  - `existing_exposure`: float — current allocation to this asset, if any
  - `correlation_adjustment`: optional float — reduces size if asset is correlated with existing positions
- Optional: `volatility_target`: float — annualized vol target (default 15%)

**Outputs:**
- `recommended_allocation_pct`: float — percentage of total capital to commit
- `recommended_allocation_amount`: float — same in account currency
- `sizing_basis`: one of `"kelly_fractional"`, `"volatility_target"`, `"conviction_weighted"`
- `reasoning`: short string explaining the size choice (for audit / UI display)

**Implementation approach:** Kelly-fractional with conviction multiplier.

Base Kelly bet (theoretical): `(p × b − (1 − p)) / b` where `p` is win probability and `b` is win/loss ratio.

Practical sizing: take **one quarter of full Kelly** as the baseline (literature consistently shows full Kelly is too aggressive for real-world conditions), then scale by conviction:

- Pillar A strength 1 → multiplier 0.5
- Pillar A strength 2 → multiplier 1.0
- Pillar A strength 3 → multiplier 1.5

Then further scale by resonance:
- Pillar B inactive → multiplier 0.8 (no resonance edge, smaller size)
- Pillar B strength 1 → multiplier 1.0
- Pillar B strength 2 → multiplier 1.2
- Pillar B strength 3 → multiplier 1.5

Final size = `base_kelly_quarter × pillar_a_mult × pillar_b_mult`, capped at the risk budget remaining.

**Important constraint:** never recommend size that would push total risk-budget usage above the configured limit. The engine is conservative by design.

**Win probability estimation:** historical hit rates from the validation data per signal strength tier. These need to be backfilled from the SPY backtest and updated as more validation data accumulates.

---

## API specification

### Endpoint

```
POST /v1/pneuma
Authorization: Bearer <product_api_key>
Content-Type: application/json
```

### Request body

```json
{
  "ticker": "SPY",
  "include_pillars": ["signal", "resonance", "sizing"],
  "account_context": {
    "total_capital": 100000,
    "risk_budget_pct": 0.20,
    "existing_exposure": 0
  }
}
```

The `include_pillars` array allows callers to request only what they need. Pulse might request all three. GradientEdge might request only `["signal"]` for its main display. RainRiver Rotation might request `["signal", "sizing"]`.

### Response body

```json
{
  "request_id": "req_2026-05-18_22:35:12_abc123",
  "ticker": "SPY",
  "as_of": "2026-05-18T22:35:12+08:00",
  "engine_version": "1.0.0",
  "pillars": {
    "signal": {
      "direction": "BUY",
      "strength": 2,
      "score": 72.4,
      "regime": "GENTLE_CUT",
      "inverted": false
    },
    "resonance": {
      "active": true,
      "direction": "UP",
      "strength": 2,
      "pattern": "accumulation",
      "vDelta": 0.34,
      "volDelta": 0.12,
      "late": false
    },
    "sizing": {
      "recommended_allocation_pct": 0.04,
      "recommended_allocation_amount": 4000,
      "sizing_basis": "kelly_fractional",
      "reasoning": "Strength-2 BUY with strength-2 resonance. Quarter-Kelly base × conviction multiplier 1.2 = 4% allocation."
    }
  }
}
```

### Kill switch behaviour

If the product's API key is registered as `PAUSED`:

```json
{
  "request_id": "req_...",
  "ticker": "SPY",
  "engine_status": "PAUSED",
  "message": "This product is currently paused. Signals are not available. Contact your administrator.",
  "pillars": null
}
```

HTTP status: 503 Service Unavailable.

The product consuming Pneuma is responsible for handling 503s gracefully — displaying a "service paused" state, not an error.

---

## Versioning

The `engine_version` field is critical. Pneuma must support **multiple concurrent versions** during transition windows:

- `v1.0.0` — initial unified release (pillars A and B from existing code, pillar C newly implemented)
- `v1.1.0` — refinements (e.g., when the Lambda returns per-bar volume, DOWN_DISTRO becomes reliable)
- `v2.0.0` — breaking changes (e.g., new pillar added, new account context fields required)

Each consuming product pins to a specific minor version: `engine_version_required: "1.0"`. Major version bumps require explicit product migration.

This is how the engine improves without breaking deployed products. It is also how a bad release can be rolled back per-product if needed.

---

## Kill switch — design questions to resolve

The kill switch infrastructure exists. Its **policy** does not. These are the questions deferred from 16 May 2026 that need real attention before Pneuma serves production traffic:

1. **Manual vs automatic triggers.** Should the switch flip automatically on detected anomalies (signal-confidence drops below floor, drawdown exceeds threshold, data feed gaps), or only on manual admin action? My instinct: both. Manual primary, with optional automatic triggers per product that an admin can enable.

2. **Granularity.** Per-product, per-ticker, or per-pillar? Current design is per-product. There may be cases where one ticker's signal is unreliable (e.g., a specific asset's data feed is broken) but the engine overall is fine. Per-ticker kill switch may be needed.

3. **Customer communication.** When a product is paused, the consuming product must display something to its users. Default: a clear status banner — "Signals temporarily paused. Updates will resume shortly." Avoid technical detail. Avoid alarm.

4. **Reactivation handshake.** When reactivating a product, should the next call return a "you have been reactivated" message, or just resume normally? My instinct: silent resume. The customer-facing product can decide what to surface.

5. **Audit logging.** Every kill-switch flip must be logged with timestamp, admin user, and reason. The `products` table needs a `status_history` table associated.

6. **Legal framing.** Terms of service for GradientEdge / QuadraMetrics paying customers must include language acknowledging that signals may be paused at the operator's discretion without notice. This protects against any claim that paused signals constitute service failure.

These six questions deserve their own design session. They are noted here so they don't get lost.

---

## Implementation phases

A realistic build sequence:

### Phase 0 — Inventory (1 day)

- Confirm what exists in `rainriver_core` (the framework v0.2.0)
- Confirm what exists in Pulse, GradientEdge, QuadraMetrics
- Document the gap between what exists and what Pneuma's `/v1/pneuma` endpoint promises

### Phase 1 — Pillar A unification (3-5 days)

- Move Gradient score logic into `rainriver_core` as a documented function
- Wire `rainriver_core` framework v0.2.0 logic (regime, inversion, directional/state split) into the score function
- Endpoint `/v1/pneuma` returns valid `signal` pillar
- GradientEdge migrates from its local logic to calling `/v1/pneuma` for the `signal` pillar
- Unit tests pass

### Phase 2 — Pillar B unification (2-3 days)

- Translate Pulse's `detectResonance` from JavaScript into Python in `rainriver_core`
- Endpoint returns valid `resonance` pillar
- Pulse migrates from its local logic to calling `/v1/pneuma`
- Unit tests pass

### Phase 3 — Pillar C implementation (5-7 days, the new work)

- Backfill win probabilities per signal strength tier from SPY backtest
- Implement Kelly-fractional sizing with conviction multipliers
- Endpoint returns valid `sizing` pillar
- Unit tests covering edge cases (zero existing exposure, full risk budget consumed, very small accounts)

### Phase 4 — Kill switch policy (3 days, design + light implementation)

- Resolve the six questions above
- Implement per-product kill switch reactivation logging
- Decide on customer-facing communication for paused products
- Update terms of service language

### Phase 5 — Integration & deployment (3-5 days)

- All three products consume `/v1/pneuma` instead of their local logic
- AWS Lambda upgrade to return per-bar volume (unblocks reliable DOWN_DISTRO detection)
- Production deployment of FastAPI service (move from `127.0.0.1` to a stable internal hostname, possibly behind Cloudflare Tunnel for remote access)
- End-to-end test: each product hits Pneuma, receives expected response shape, renders correctly

**Total estimate:** 17-23 days of focused work, assuming evening/weekend cadence. Can be compressed with full-time focus.

---

## Non-goals

Things Pneuma will **not** do, deliberately:

- **Will not store user data.** Pneuma takes ticker + context, returns decision. It does not know who is calling beyond the product API key. No user PII, no portfolio data, no trade history. The products handle all of that.
- **Will not execute trades.** Pneuma is decision-only. The products (or eventually users) execute.
- **Will not sell signals to external parties.** Internal only. The hidden-engine moat depends on this.
- **Will not be exposed publicly.** No public API documentation. No marketing copy. No mention by name in customer-facing products.
- **Will not aspire to high-frequency capability.** Daily-bar signals only, for now. Intraday is a different engine.

---

## What success looks like

Pneuma is working when:

1. All three products consume `/v1/pneuma` for their decision needs
2. An engine improvement (e.g., a new resonance refinement) deployed once lifts all three products
3. The kill switch policy is documented, tested, and operational
4. There is at least 90 days of production traffic with no engine-related incidents
5. The SPY backtest has been re-run against the unified engine and produces results consistent with the original 16 May 2026 validation
6. The hit rates feeding pillar C's sizing logic are populated from real data, not placeholders

Once those six are true, Pneuma has earned its name. Until then, it is an aspirational specification.

---

## Final note

The temptation when reading this spec is to start coding immediately. Resist it. The thesis came first. The validation came second. The naming came third. The engineering is fourth.

Build phase 1 only when phase 0 is complete and documented. Build phase 2 only when phase 1 is in production and stable. Each phase is a checkpoint — if the inventory in phase 0 reveals that pillar A's logic is more divergent than expected across the products, the right move is to fix the divergence, not paper over it with a new abstraction.

Pneuma's value is in its coherence. Rushing the build dilutes the coherence. The framework took ten years of property cycles and one focused weekend of SPY validation. The engine deserves the same patience.

---

*Filed under: engineering specification. References `pneuma_thesis.md` (companion document, thesis) and `pneuma_founder_memo.md` (companion document, strategic frame). Implementation begins after a fresh review of this spec a week from now.*
