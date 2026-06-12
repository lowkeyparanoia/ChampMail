# ChampMail — In-House Outreach Service: Suite Extension Roadmap
**Date:** 2026-06-12
**Context:** ChampMail as the Champ suite's single in-house outbound mail spine —
no third-party ESP. Driven by champiq-sim-pack, copy by five-level-email-
personalizer, templates by ChampDocs / Image-to-HTML, signals by ChampGraph.

Research basis: provider docs + RFCs (Gmail/Yahoo/Microsoft bulk-sender rules,
RFC 8058/3464/8617), OSS references (Postal, Listmonk, Stalwart, rspamd).

---

## 0. Where ChampMail stands

Already has the hard parts: Go `mail-engine`, domain rotation, 8-step warmup,
open/click tracking, DKIM/SPF/DMARC verification, Celery/Redis pipeline, FalkorDB
graph, OpenRouter AI personalization. ~70% to production.

## 1. What this change set added (compliance gate — the #1/#2 priorities)

| Item | Status | Files |
|---|---|---|
| **RFC 8058 one-click List-Unsubscribe** (`List-Unsubscribe` + `List-Unsubscribe-Post: List-Unsubscribe=One-Click`) emitted on every send | ✅ done | `services/mail_engine_client.py`, `tasks/sending.py` |
| **Centralized, team-scoped suppression list** (do-not-contact) + send-path gate | ✅ done | `models/suppression.py`, `services/suppression_service.py`, `tasks/sending.py` |
| **Auto-suppress** on unsubscribe, hard bounce, complaint | ✅ done | `services/tracking_service.py`, `tasks/bounces.py` |

> ⚠️ One remaining must-do for the header to be honored: both List-Unsubscribe
> headers MUST be inside the DKIM `h=` signed set. Confirm/extend the Go
> `mail-engine` DKIM signer to include them (it now receives them in
> `data["headers"]`). Unsigned one-click headers are ignored by Gmail/Yahoo.

## 2. Hard numbers to encode as guardrails (from provider docs)

- Spam complaint rate: keep **< 0.1%**, **never reach 0.3%** (Gmail/Yahoo hard stop).
- Honor unsubscribe **within 2 days** (Yahoo) — build for instant (we suppress synchronously).
- Cold send ceiling: **50–100 emails / mailbox / day**.
- Hard bounce: pause ramp at **2%**, stop at **4%**.
- Seed inbox placement: advance warmup only if **> 85%**.
- Auth: SPF **+** DKIM **+** DMARC (min `p=none`, must pass + align). PTR/FCrDNS + TLS required.

## 3. Prioritized roadmap (compliance → deliverability → reply → intelligence)

**Phase 0 — Compliance gate (mostly done here)**
1. ✅ One-click List-Unsubscribe (finish: include headers in DKIM `h=`). — M
2. ✅ Suppression service + auto-suppress wiring. — M
3. ⬜ Consent/legal-basis records per contact (`legal_basis`, timestamp, source, LIA ref); CAN-SPAM physical address + honest headers. — S

**Phase 1 — Deliverability engineering**
4. ⬜ DSN/bounce parser (RFC 3464) in the Go mail-engine: parse `message/delivery-status`, classify `5.x` hard / `4.x` soft → structured events → suppression. Ref: rspamd `bounce.lua`. — M
5. ⬜ FBL/ARF ingestion (Yahoo CFL, Microsoft JMRP) → suppress + tenant alerting. — M
6. ⬜ Reputation ingestors: Google Postmaster Tools API + Microsoft SNDS → daily timeseries + dashboard. — M
7. ⬜ **Ramp-governor**: closed-loop per-domain throttle tied to live bounce(2/4%)/complaint(0.1/0.3%)/seed(>85%) thresholds; pause/slow on breach. Highest deliverability ROI. — M
8. ⬜ MTA-STS + TLS-RPT publish; formalize cold-email subdomain isolation from corporate/transactional. — S/M
9. ⬜ Pre-send copy spam-linter (rspamd) surfaced in UI. — S

**Phase 2 — Reply handling & scale**
10. ⬜ IMAP reply ingestion + thread match-back (`Message-ID`/`In-Reply-To`/`References`); discriminate bounce vs reply vs OOO (`Return-Path:<>`, `Auto-Submitted`, subject prefixes); **prospect-level auto-pause** on human reply. — L
11. ⬜ Per-destination Redis token-bucket throttles + DKIM key-rotation automation; Postfix/Stalwart per-transport tuning. — M

**Phase 3 — Intelligence**
12. ⬜ LLM reply-intent classifier (interested/not/OOO/unsub/referral) → FalkorDB conversation graph; free-text opt-out auto-suppress. — M
13. ⬜ Signal-based AI personalization + deliverability-aware copy scoring + by-model A/B on **reply rate**. — L

## 4. Suite integration (how ChampMail fits the Champ stack)

```
ChampIQ Canvas (champiq-sim-pack) — orchestration (Sim DAG)
   │  blocks/champmail.ts · tools/champmail.ts (POST /api/champmail/send)
   ▼
ChampGraph briefing (KG: why-now, signals)  ──► personalization context
   ▼
five-level-email-personalizer (POST /v1/personalize) ──► best variant (reply-likelihood)
   ▼
ChampMail  ──► suppression gate ─► DKIM-signed send (List-Unsubscribe) ─► tracking
   ▲                                                      │
   └────────── reply/bounce/complaint ◄───────────────────┘  (→ suppression + KG episode)

Template sources: ChampDocs marketing-HTML renderer · Image-to-HTML newsletters
Link tracking/attribution: ChampUTM
```

The integration is wired on the sim-pack side in `email/champmail-client.ts`
(real ChampMail REST dispatch) + `email/personalizer-client.ts` (5-level copy),
consumed by `email/send-service.ts::EmailService.sendLive()`. ChampMail's REST
API (`POST /api/v1/send`, `/api/v1/campaigns`, suppression) is the contract.

## 5. OSS references to mine (don't rebuild)
Postal (IP pools, webhook event schema, suppression), Listmonk (bounce pipeline,
throttle config), Stalwart (MTA/IMAP, native MTA-STS/TLS-RPT/ARC), rspamd
(`bounce.lua`, content scoring). See the cited research report for URLs.
