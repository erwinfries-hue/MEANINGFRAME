# MEANINGFRAME — OPEN QUESTIONS

Version: 1.0
Created: 2026-08-01
Status: Tracks unresolved items identified while reviewing the product package before Phase 0. Per `00_START_HERE.md` §4, this register does not override `DECISION_REGISTER.md`; it lists what is not yet decided.

Each item is resolved by founder answer and then either promoted into `DECISION_REGISTER.md` (if binding and durable) or into `docs/implementation/` records (if operational/technical).

## Status legend

- `OPEN` — no founder answer yet
- `ANSWERED` — resolved, decision recorded below with date
- `DEFERRED` — explicitly postponed to a later phase per the package's own gating rules

## 1. Business and legal readiness

| ID | Question | Status |
|---|---|---|
| Q-001 | Are `meaningframe.com` / `.ch` / `.de` already registered? If yes, where, and is DNS available to point at Vercel? | OPEN |
| Q-002 | What is the AXIA4 legal entity name, address and VAT/commercial-register status to put in Terms/Privacy/Imprint (even as controlled placeholders pre-launch)? | OPEN |
| Q-003 | Are `hello@`, `support@` and `privacy@meaningframe.com` mailboxes set up yet? | OPEN |
| Q-004 | Which accounts already exist vs. still need creating: GitHub (repo exists), Vercel, Supabase, Stripe, Anthropic API, Recraft API, Resend, Inngest? | OPEN |
| Q-005 | Who is the operational owner for: customer support, Signature fulfilment/print submission, and Atelier Review (human reviewer) — or is Atelier Review disabled at launch? | OPEN |
| Q-006 | Swiss VAT/tax treatment for digital + physical goods — confirmed by accountant, or still to be obtained? | OPEN |

## 2. Physical product / print provider

| ID | Question | Status |
|---|---|---|
| Q-007 | Gelato, Prodigi or another candidate as primary Swiss print provider — or proceed to Phase 0 with both shortlisted and decide after samples (per `11_COMMERCE_FULFILLMENT_OPERATIONS.md` §5)? | OPEN |
| Q-008 | Has any print sample already been ordered/evaluated, or does that happen during/after Phase 6? | DEFERRED — package assigns this to the Phase 6 gate; only relevant now if founder wants to start it in parallel |

## 3. Product-content depth (below binding-decision level)

These are areas where `DECISION_REGISTER.md` fixes the direction but the package intentionally leaves exact content for Phase 2/3 implementation (per `05_UX_USER_FLOWS_AND_COPY.md`, trait/question lists are marked "suggested", not final).

| ID | Question | Status |
|---|---|---|
| Q-009 | Is the "suggested" DE trait-chip list in `05_UX_USER_FLOWS_AND_COPY.md` §Stage B final, or does the founder want to edit/extend it before Phase 2? | DEFERRED — Phase 2 scope |
| Q-010 | Any additional occasions beyond the four "initial occasions" (D-026) planned for MVP launch copy, or exactly those four? | OPEN |

## 4. Budget and timeline confirmation

| ID | Question | Status |
|---|---|---|
| Q-011 | Confirm the CHF 7,500–10,000 / 8–10 week frame (D-034) is still current, and whether a start date is fixed. | OPEN |

## 5. Visual direction (resolved) and derived feature question

| ID | Question | Status |
|---|---|---|
| Q-012 | Which of five landing-page creative directions (Gallery Minimal, Narrative Unfold, Meaning Constellation, Luminous Atelier, Veiled Reveal) should set the visual direction? | ANSWERED — see log below |
| Q-013 | The chosen and runner-up mockups used a live interactive "pick traits / Art World → composition assembles" demo embedded in the hero. Should this become an actual product feature? | ANSWERED — see log below |

## Resolution log

### 2026-08-01 — Q-001, Q-003, Q-004

Founder confirmed: none of domain registration, AXIA4 legal-entity documentation, or technical vendor accounts (Vercel, Supabase, Stripe, Anthropic, Recraft, Resend, Inngest) exist yet. GitHub repository is the only asset currently in place.

This does not block Phase 0. Per `FOUNDER_HANDOFF.md` §2, accounts are created progressively; Phase 0's job is to produce the exact timing/order for each. Domain (Q-001) and legal entity (Q-002) are required before Phase 8 (production launch) at the latest, and legal entity details are needed earlier for placeholder Terms/Privacy/Imprint copy in Phase 1/7. Status: OPEN, not currently blocking, revisit before Phase 1 exit and again before Phase 7.

### 2026-08-01 — Q-005 (Atelier Review ownership)

Founder decision: build the Atelier Review feature (UI, checkout, admin review queue) during implementation, but keep it gated off/unsellable until a qualified reviewer is assigned — consistent with `11_COMMERCE_FULFILLMENT_OPERATIONS.md` §1 ("never sell if no qualified reviewer is operationally available"). A feature flag or admin-configured availability toggle should control whether `ATELIER_REVIEW` is purchasable. Reviewer identity remains OPEN and must be resolved before the toggle is switched on; revisit before Phase 4/5 exit and again before Phase 8.

### 2026-12-06 — Q-012 (visual direction)

Founder reviewed five exploratory landing-page mockups (two deliberately on-palette, three deliberately off-palette per founder's explicit permission to deviate) and chose **Luminous Atelier**: light, warm, jewellery-house elegance — ivory/warm paper, brass/gold, deep emerald, warm charcoal-brown text; Instrument Serif (display) + Plus Jakarta Sans (UI). Confirmed binding. `DECISION_REGISTER.md` D-039–D-041 and `03_BRAND_CONTENT_DESIGN_SYSTEM.md` §6 updated accordingly; this supersedes the original "Contemporary Gallery" ivory/charcoal/oxide palette and the unnamed serif/sans placeholder. Logo direction (§7 of the brand doc) and layout rules (§6 Layout) are unchanged.

### 2026-12-06 — Q-013 (interactive hero demo as a real feature)

Founder decision: yes, build it as a real public feature. Recorded as `DECISION_REGISTER.md` D-044 and added to `04_MVP_SCOPE_AND_ROADMAP.md` §2, `05_UX_USER_FLOWS_AND_COPY.md` Flow 0, `06_FUNCTIONAL_REQUIREMENTS_AND_ACCEPTANCE.md` FR-PUB-004, and `13_IMPLEMENTATION_PHASES.md` Phase 1 scope. Placed in Phase 1 rather than Phase 3 because it is illustrative-only: generic client-side composition, no Anthropic/Recraft call, no visitor data sent to the server. This boundary is binding — it must not be connected to real AI generation without a new, separately approved decision, to protect the D-034 budget ceiling and the cost/abuse controls in `08_TECHNICAL_ARCHITECTURE.md` §16.
