# Writ — Product vision & roadmap

**Status:** forward plan (post–BLI Legal Tech Hackathon 2 win).  
**North star:** turn BLI’s broader market story into a real product — without diluting the freeze-list core that already works.

---

## Vision

**Every on-chain asset freeze, hold, or release should be traceable to a verified legal directive — and should end the moment that directive ends.**

Writ becomes the compliance rail between courts (and other authoritative registries) and money movement: issuers, escrows, banks, and fintechs enforce orders automatically, audibly, and only for as long as the law allows.

## Mission

1. **Verify** legal directives against primary sources (dockets, registries), not PDFs alone.  
2. **Decide in code** what may freeze, hold, or release — models extract; they do not rule.  
3. **Enforce** those decisions on-chain (transfer gates, escrow state, attestations).  
4. **Expire and dissolve** automatically so zombie freezes and stale holds never outlive the order.

---

## The four market pillars (integrate all)

BLI’s winners framing implied four prospects. Writ today owns **#2** strongly. This roadmap upgrades the product so **#1–#4** are one system, not four slogans.

| # | Pillar | What it means in product | Today | Target |
|---|---|---|---|---|
| **P1** | **Court-linked escrow** | Hold funds until a verified order says release, continue hold, or redirect | Not built (freeze list only) | `WritEscrow` keyed to `orderId`; CRE attestations drive `hold` / `release` / `refund` |
| **P2** | **Issuer / compliance freeze ops** | Automated TRO/PI freezes on stablecoin transfer lists | **Shipped** (CourtListener → `OrderRegistry` → wUSD `isFrozen` + Rule 65 + cron) | Production adapters for issuer APIs; real USDC/EURC paths; multi-chain |
| **P3** | **Dispute-resolution money rails** | Escrow / custody that moves with **case outcomes** (not OFAC screens or delivery milestones) | Partial — dissolve/expiry lifts freezes; no dispute escrow UX | Case timeline UI + escrow actions bound to docket events (grant / deny PI / dissolve / settle) |
| **P4** | **Auditable legal→on-chain bridge** | Verifiable directives as infra for banks, issuers, fintechs | Partial — DON-signed reports on Sepolia demo token | Signed attestation API, webhook/export, LEI/KYB binding, SOC2-minded audit log |

**Principle:** one **Directive** object (court order, later: insolvency notice, regulator letter) → many **Effectors** (freeze list, escrow, attestation feed). Do not fork four products.

```
                    ┌─────────────────────────┐
  Primary source ──►│  Writ CRE (verify+sweep) │──► Directive attestation
  (CourtListener,   │  AI extracts / code rules │         │
   GLEIF, …)        └─────────────────────────┘         ▼
                                              ┌──────────────────┐
                                              │ Effector layer   │
                                              │ • Freeze list P2 │
                                              │ • Escrow     P1/P3│
                                              │ • Attest API P4  │
                                              └──────────────────┘
```

---

## Product prospect (vs LEI-shaped TAM)

| | Narrow Writ (P2 only) | Writ + P1–P4 |
|---|---|---|
| Buyer | Circle / Tether / bank compliance | Same **plus** escrow platforms, litigation finance, B2B settlement, RWA custodians |
| Stickiness | High if one issuer lands | High — directives reuse across freeze + escrow + audit |
| TAM | Smaller, urgent | Closer to LEI Gate’s “before money moves” story **without** competing as generic KYB |
| Differentiation | Court lifecycle + Rule 65 | **Case outcomes move money** — white space no finalist fully owned |

**LEI / KYB (selective absorb, don’t become LEI Gate):**  
Optional **counterparty binding** on escrow release (GLEIF ACTIVE + wallet↔entity attestation / vLEI). That closes LEI Gate’s honest gap and expands P1/P3 TAM; it stays a *module*, not the headline.

---

## Milestones

### M0 — Preserve the win (now)

- Keep README truthful: freeze list + Rule 65 + cron dissolve.  
- Pin Sepolia lifecycle txs; document “AI proposes / code decides.”  
- No rewrite of core verify/sweep until P1 design is locked.

**Exit:** public narrative = accurate finalists blurb + this roadmap linked.

---

### M1 — Directive model & attestation API (P4 foundation) · ~4–6 weeks

**Build**

- Canonical `Directive` schema: court, docket, entry, wallets, status, `expiresAt`, evidence hashes, CRE report id.  
- Read API / webhooks: `GET /directives/:id`, `isFrozen(address)`, subscription for status changes.  
- Export pack: PDF hash, CourtListener ids, on-chain tx, human-readable timeline (issuer audit desk).

**Why first:** banks/fintechs buy **infra** before they replace freeze ops; P4 is the wedge into broader TAM.

**Exit:** third party can consume Writ attestations without owning wUSD.

---

### M2 — Court-linked escrow (P1) · ~6–8 weeks

**Build**

- `WritEscrow`: create hold with `orderId` + beneficiaries; states `Held` / `Released` / `Refunded` / `Frozen`.  
- CRE reports already trusted by `OrderRegistry` also authorize escrow transitions (same DON / forwarder pattern).  
- UI: “Open escrow on this order” from an active directive.

**Rules (code, not model)**

- Release only if directive `Active` and order text authorizes payee/wallets.  
- Auto-refund or continue-hold on dissolve/deny per policy flags set at create time.  
- Expiry mirrors Rule 65 arithmetic already in `legal.ts`.

**Exit:** demo tx path: TRO verified → funds held → PI denied → refund; or settle → release.

---

### M3 — Dispute rails UX (P3) · ~4–6 weeks (overlaps M2)

**Build**

- Case timeline: entries since ECF N; each mapped to effector actions (freeze / unfreeze / escrow release).  
- Policies: templates for TRO, PI pending, settlement stipulation.  
- Attack panel expanded: forged order, wrong wallet, post-expiry release attempt, double-release.

**Exit:** a litigator/compliance user can explain *why money moved* from the docket alone.

---

### M4 — Issuer production path (P2 hardening) · parallel with M1–M3

**Build**

- Adapter interface: `FreezeEffector` (WritToken today → issuer allowlist API / Circle-like freeze endpoint later).  
- Multi-chain registry or message bridge (start: same CRE report consumed on 2 testnets).  
- Jurisdiction packs: PACER/CourtListener federal first; stub UK/EU later — do not fake coverage.

**Exit:** one pilot issuer (or sandbox) runs freezes from Writ without using demo wUSD.

---

### M5 — Counterparty binding module (TAM vs LEI) · after M2

**Build**

- Optional GLEIF check on escrow *release* (ACTIVE / ISSUED / renewal).  
- Wallet↔entity binding: signed attestation or vLEI — **do not** claim LEI alone proves address ownership.  
- Compose with ClearRelease-class screens later (OFAC) as optional gates, not core identity.

**Exit:** B2B escrow can require “court directive OK **and** payee LEI OK” before release.

---

### M6 — Mainnet / commercial · only after pilot

- Security review, formal CRE deployment runbooks, SLA for sweep latency.  
- Pricing: attestation API subscription + per-directive verify; escrow fee bps optional.  
- Legal: “not legal advice”; issuer remains decision-maker; Writ is verification + automation.

---

## Sequencing (summary)

```
M0 preserve
  └─► M1 attestation API (P4)
        ├─► M2 WritEscrow (P1)
        │     └─► M3 dispute timeline UX (P3)
        ├─► M4 issuer adapters (P2↑)
        └─► M5 LEI/vLEI module (optional TAM)
              └─► M6 commercial / mainnet
```

**Do not** start with generic dispute marketplace or full KYB suite. Sequence is: **attest → escrow on directives → case UX → issuer adapters → optional LEI.**

---

## Non-goals (protect vision)

- Becoming a law firm, court, or PACER replacement.  
- Letting an LLM decide freezes, releases, or LEI pass/fail.  
- Competing as “another OFAC screener” or “another freelance escrow.”  
- Copying LEI Gate’s headline; absorb binding as a module only.  
- Fake multi-jurisdiction claims before primary-source coverage exists.

---

## Success metrics

| Horizon | Signal |
|---|---|
| 90 days | External consumer of attestation API; escrow happy path on testnet with dissolve/refund |
| 180 days | Pilot issuer or escrow partner in sandbox; ≥1 public post-mortem of a forged-order reject |
| 12 months | Paid attestation or escrow pilot; zombie-freeze rate on pilot book → near zero vs baseline |

---

## One-line pitch (internal)

**Writ verifies legal directives, then runs freeze lists and court-linked escrow so money only moves while the order says it may — and stops the moment the order ends.**

That is how P1–P4 become one product, and how the market story gets wider than the README without lying about what ships today.
