# LIVECASE — Full Case Status Report

**Written:** 2026-10-21 ~17:10Z (13:10 EDT) by the gateway-side Hermes session, at BC's direction,
for the report-writing agent. Purpose: complete current-state briefing so nothing has to be
re-analyzed. This file is the product of read-only analysis; creating it was the only action taken.
**Numbers rule:** every figure below is verbatim from the cited source or from a timestamped live
fetch. Nothing is extrapolated. Items not yet tx-verified are marked as such.

---

## 1. What this case is

Pig-butchering ("Sha Zhu Pan") task/commission investment fraud impersonating **AvantLink**
(legitimate US affiliate-marketing company, avantlink.com) via `avantlink.site` and sibling
domains. Victims deposit USDC/USDT for fake "tasks/commissions"; balances inflate on a fake
platform; withdrawals are blocked. On-chain: an industrial laundering pipeline (distribution hub
→ gas-sponsored victim wallets → collection hub → 86+ pass-through wallets → consolidators →
holdings) plus a rented address-poisoning engine (counterfeit homoglyph tokens, zero-value
canaries, amount-matched forgeries). Operation continued and scaled after the 2026-10-13 abuse
reports (Circle, Kraken compliance, IC3, registrar, Cloudflare). CFTC-charged precedent for the
archetype: *CFTC v. Zhu/Justby* (2023, first pig-butchering case) and *CFTC v. Debiex/Yang* (2024).

## 2. VERIFIED NUMBERS — use only these (all in FINAL-REPORT.md unless noted)

**Hub `0x687537376e0e26cd0e4701e69424f5684f480ae`** (created 2026-10-10 20:56 UTC), all-time Oct 10–20:
- USDC in: **36,995.31** (42 txs, 37 senders) · USDC out: **36,041.19** (183 txs, 86 recipients)
- PYUSD in: **683.25** · zero-value USDC poisoning canaries: **105** · fake-token contracts seen: **38**
- Victim-pattern intake (funded by `0x466B…3064` + gas-sponsored): **18 wallets / 21,715.39 USDC** (Oct 15–20)
- Original victim tx: **1,545.00 USDC**, 2026-10-12 23:23 UTC, tx `0xac530850e981db7572304369c57733c4b8436d397cea9068b5f4c3e42b3905a8`

**Distribution hub `0x466ba3edd0783b0e0e675b50e7e59396b0433064`**: 200,086 txs (Oct 20);
102,849.17 USDC inbound from 296 unique senders in the week before Oct 20; ~103K in / ~99K out
per week at this node.

**Master consolidator `0xb40e5339861ad496ed6b65d5c259f1177e94d13f`**: +17,020.88 USDC Oct 15–20;
held 1,927.29 USDC at Oct 20 18:28Z.

**Cash-out lane (traced, NOT an accusation against the intermediary):** the 61-wallet recipient
network sent **~60,379.56 USDC** to institutional OTC/liquidity entity `0xee7ae85f2fe2239e27d9c1e23fffe168d63b4055`
(Oct 8–12); that entity settles at Kraken; its trade records + Kraken KYC can identify the seller.
The entity's own flows are NOT scam proceeds (it holds $567.5M USDC; its Oct 15–20 Kraken
transfers ~$89.5M are its own).

**Freezable pool:**
- 2026-10-20 (FINAL-REPORT §7, itemized): **≈276,468 USDC + ≈4,534 PYUSD**
- 2026-10-21 15:39Z analyst pass (live-verified 16:01–16:18Z): **≈274,269.88 USDC + ≈156,943.34 USDT (≈$431K total) + ≈4.5K PYUSD**
  - `0x5e11…e17d`: 163,199.94 USDC + 55,790.0001 USDT · `0x9968…416f`: 106,373.53 USDC + 101,153.34 USDT · `0xb40e…`: 2,514.29 · hub: 2,182.12
  - **USDT provenance not yet traced** (arrived in larger historical legs before the Oct 10 window)

**The factory (BRANCH-PIVOT-REPORT.md, 2026-10-21):**
- 45+ domains / 20+ impersonated brands sharing one kit (Aliyun captcha account
  `167omjd.captcha-open.aliyuncs.com` — one paying Alibaba Cloud customer; helper `uin.uddc.org`)
- 38 counterfeit-token contracts deployed by 15 wallets, **fresh deployer daily (~7 contracts each)**,
  **15+ months** of history (2025-06 + 2026-01 waves)
- **9,472 unique victim-side addresses sprayed in ~3 days** (438 hit by multiple contracts) —
  shared poisoning vendor serving multiple scam crews
- First public urlscan record of avantlink.site (created by this case's analysis):
  `https://urlscan.io/result/01a15dd7-6049-7700-bac9-abc6c76ed044/`

## 3. CORRECTED CLAIMS — do NOT use these figures anywhere

1. **"$10,000,000 USDC from master consolidator to Kraken" — FALSE.** Misattributed transfer
   (tx `0x6de0adc8…c5eb828`) belonged to the OTC entity's own institutional flow. Zero direct
   tier-1-wallet → Kraken deposits exist. The 2026-10-12 Kraken freeze-draft email contains this
   error and must be amended before any re-send.
2. **"$18.5M victim losses" — overstated.** The $17.8M second-hop figure was total flow-through
   including institutional flows. Attributable victim-facing intake is the **36,995.31 USDC +
   683.25 PYUSD** observed on-chain Oct 10–20 (plus any deposits to not-yet-found per-victim
   addresses).

## 4. Live state as of 2026-10-21 (all times UTC; sources: monitor fetches + 1539Z alert)

**Deposit address `0x7d603c745b531ce4bd112148fbb2293db00cb2f5`:** still virgin — zero history on
8 chains (workup 2026-10-20, `2026-10-21/0x7d60…b2f5/WALLET-REPORT.md`); all monitor ticks through
12:56 EDT Oct 21 confirm counters still 0. Tripwire armed.

**Hub `0x6875…480ae` — active payer today (balance-observed, tx-level analysis PENDING):**
- 2,275.12 @13:36Z → 2,182.12 @14:19Z (−93.00: **tx-verified** payout at 14:17:47Z → `0x10bc9f85…`;
  a second payout 182 USDC → `0x6f81dd76…` was reported in `TRIPWIRE-ALERT-2026-10-21-hub.md`)
- → 1,742.12 (observed ~16:2xZ, **−440.00 UNANALYZED**)
- → 1,485.12 @~16:44Z (**−257.00 UNANALYZED**, +5 txs/+5 tt)
- → 1,203.004497 @17:07Z (**−282.12 UNANALYZED**, counters flat at txs=289/tt=494 — likely
  Blockscout indexer lag vs the balance node; re-verify via Etherscan before treating as real)
- Only the 93-USDC payout is tx-verified. The −440/−257/−282 are balance observations awaiting a pass.

**Master consolidator `0xb40e…d13f`:** 2,514.288639 USDC @17:07Z, unchanged since 15:39Z. Today's
tx-verified event: **+147.00 USDC at 15:07:47Z** from repeat collector `0xd69183cc7dfba9b7db2b77bcdee304f0ba98ddc8`
(tx `0xf8ae9da58b734a65d506910c74a68098dc969ae8ccc6b6c1be739b297bd49d5e`) — collector totals
777 USDC over 3 days (268+362+147) + 446 USDT → `0x9a47f32897…` (Oct 20). Unreported earlier
inbound: +440.00 USDC 02:09:59Z from `0x7a128c3f1c…` (tx `0xbebeab7cca35380a…`; fake-440 followed
02:15:23Z from contract `0x16b3217bb5`). New POIs from the 1539Z pass: gas rails `0xb42f812a44…`,
`0xc066ac5d38…`; side-pocket lane `0xe3478b0bb1…` / `0xe347a7aa40…`.

**Holding `0x5e11…e17d`:** USDC 163,199.937550 unchanged. **USDT 57,440.0001 @17:07Z — up
+1,650.00 vs the 16:01Z figure (55,790.0001). NEW, UNANALYZED** (captured by the usdt monitor
field deployed today). Also +3 txs/+~35 tt since 15:39Z with no USDC change — unanalyzed.

**Holding `0x9968…416f`:** USDC 106,414.749320 (cached read ~16:1xZ; 17:07Z fetch failed, retried
by the watch). Stream at last tx-level analysis (1539Z pass): ≈64 USDC/h + ≈220 USDT/h, rows of
1–2 units, **zero outbound**; 93 rows/128.448920 USDC reconciled exactly over the 13:36–15:39Z
window; top repeat sender `0x11e776ebd9b1…` ×13. Token-transfer counter jumped **+1,430** vs the
15:39Z tick — rate anomaly, **not tx-verified**, needs a reconciliation pass.

## 5. Open / unanalyzed items (priority order for the next analyst pass)

1. Hub's Oct-21 outflows beyond the tx-verified 93: the −440 / −257 / −282 balance drops — pull
   Etherscan rows, identify recipients (are they the 86-payout pattern? new wallets? convergence?)
2. 5e11's +1,650 USDT and +3 txs/+35 tt — first holdings-side movement in days; could be the
   USDT consolidation leg
3. 9968's tt +1,430 rate anomaly + USDT provenance (the ≈157K USDT pool)
4. Onward hops of payout wallets `0x10bc9f85…` (93) and `0x6f81dd76…` (182)
5. `0x7d60…b2f5` — stays virgin; no action until first activity (automated)

## 6. Monitoring currently running (3 monitor-gated Hermes cron jobs — all silent unless state changes)

| Job | ID | Schedule | Watches | Output dir |
|---|---|---|---|---|
| scam-tripwire-0x7d60 | a6b1d86e95bb | 15m | deposit addr 0x7d60…b2f5 | `2026-10-21/0x7d60…b2f5/` |
| scam-cluster-tripwire | a326047793ba | 15m | hub, b40e, 5e11, 9968 | `2026-10-21/cluster-watch/` |
| scam-factory-sitesweep | 1fcf39dde332 | Mondays 6am | new sibling scam domains (urlscan) | `2026-10-21/cluster-watch/infra/` |

Scripts: `~/.hermes/scripts/{scam_wallet_tripwire.py, cluster_tripwire.py, factory_sitesweep.py}`.
Hygiene pass deployed Oct 21 (per BC "Proceed"): `[cached]` stale-markers so fetch failures can't
mask real events; `usdt=` balance fields on the two holdings; window-scaled stream-noise protocol
in the cluster job's prompt (stream ≈64 USDC/h + ≈220 USDT/h; thresholds scale by hours since
last OK tick). Cluster alerts deliver to this case thread and save as
`2026-10-21/cluster-watch/TRIPWIRE-ALERT-<ts>.md`.
API keys available in the Hermes environment: Etherscan v2, urlscan.io (names only — values never
printed to case files).

## 7. FILE MAP — where everything lives NOW

**Case root** `/home/kbun/Desktop/lab/scammer-site-analysis/` — UNTOUCHED (sealed originals):
- `FINAL-REPORT.md` (2026-10-20 — **the current statement of fact**; supersedes/corrects the Oct 12–13 reports)
- `CLUSTER-REPORT.md`, `cluster.json`, `hub_txs.csv`, `SHA256-MANIFEST.txt` (2026-10-13 originals)
- `evidence/` (site analysis, wallet-cluster evidence, abuse emails, IC3 draft — 2026-10-12)
- `wallets/0x687537376e0e26cd0e4701e69424f5684f480ae/` (hub cluster evidence, 2026-10-13)
- `Livecase.md` — this file

**`2026-10-21/`** (created 2026-10-21 per BC; ongoing-monitoring home going forward):
- `README.md` (layout doc) · `SHA256-MANIFEST.txt` (custody hashes, 157 files + TCR draft)
- `TCR-NARRATIVE-DRAFT.md` — CFTC whistleblower Form TCR draft (BC reviewing; corrected figures only;
  180-day relate-back deadline ~April 10, 2027 from the IC3 disclosure; do NOT publish the case
  writeup before the TCR is filed)
- `0x7d603c745b531ce4bd112148fbb2293db00cb2f5/` — **was `wallets/0x7d60…b2f5/`**: WALLET-REPORT.md
  (8-chain virgin workup), `virgin-snapshot-2026-10-20/` (frozen raw JSONs), profile_fetch.py,
  multichain probes, `etherscan_raw/` (21 raw responses), tripwire state/log
- `cluster-watch/` — **was `wallets/refresh-2026-10-20/`**: BRANCH-PIVOT-REPORT.md, the four
  `TRIPWIRE-ALERT-2026-10-21-*.md` analyst passes, tier1/tier2 analysis scripts+JSONs,
  `branch_t1_contracts.json` (9,472-target extraction), `branch_t3_upstream.json`,
  `raw/` (tier1_deep.json etc.), `infra/` (urlscan pivots, sitesweep state),
  `SHA256-MANIFEST-refresh.txt`, cluster tripwire state/log

**Relocation note (why a "damage check" flagged wallets/):** on 2026-10-21 the two
ongoing-monitoring directories were moved into `2026-10-21/` and the scripts/jobs re-pointed.
Nothing was deleted; contents are byte-identical; custody manifests were maintained. The Oct-12–13
sealed evidence was not touched. Any path expecting `wallets/refresh-2026-10-20/` or
`wallets/0x7d60…/` should use the `2026-10-21/` paths above. **Do not move, rename, or delete
anything further without BC's explicit instruction.**

## 8. Actions pending — ALL gated on BC's explicit approval (nothing gets filed without his word)

1. Circle (USDC): refresh blacklist/freeze request with current figures (≈274K USDC + new POIs)
2. **Tether abuse desk: NEW separate exhibit — ≈156,943.34 USDT on 0x9968 + 0x5e11** (once provenance pass done)
3. Kraken compliance: amended submission (corrected OTC-desk attribution; request the desk's Oct 8–12 trade records)
4. IC3 addendum #2: multi-crew framing (shared poisoning factory, 9,472-target list, 45+ sites)
5. Chainabuse: hub + fake-token contracts + vanity families + victim-lookalike addresses
6. Etherscan label requests: hub, master consolidator, holdings, active fake-token contracts
7. Alibaba Cloud abuse: the shared captcha account (single customer serving 45+ fraud sites)
8. Cloudflare: one bulk abuse ticket with the full domain table
9. CFTC Form TCR: draft ready (`2026-10-21/TCR-NARRATIVE-DRAFT.md`) — BC reviewing

## 9. Standing rules (bind all agents on this case)

- Every filing/submission to any external party requires BC's explicit approval first.
- Read-only on-chain analysis; never send transactions; never engage or contact the scammers.
- Evidence policy: new artifacts go under `2026-10-21/`; sealed originals are never written to;
  append SHA-256 hashes of new artifacts to `2026-10-21/SHA256-MANIFEST.txt`. (Note: per BC's
  2026-10-21 no-action order, this file's own hash has NOT been appended yet.)
- Numbers discipline: only the verified figures in §2; the §3 corrections are binding; anything
  balance-observed but not tx-verified must be labeled as such.
- When in doubt about scope, ask BC — do not assume.
