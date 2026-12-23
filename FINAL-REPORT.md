# FINAL REPORT — AvantLink Pig-Butchering Cluster: Full On-Chain Forensics

**Case:** scammer-site-analysis (avantlink.site task-scam / address-poisoning operation)
**Report date:** 2026-10-20 (UTC) — supersedes and corrects CLUSTER-REPORT.md (2026-10-13), CLUSTER-ANALYSIS.md and SECOND-HOP-ANALYSIS.md (2026-10-12)
**Data window analyzed:** 2026-10-10 20:56 UTC → 2026-10-20 23:06 UTC (live data pulled 2026-10-20 via Etherscan API v2, Blockscout, raw JSON-RPC; all raw responses preserved)
**Analyst:** BreakingCircuits Security Research
**Method:** full re-pull of every scammer-provided wallet (tiered: core POIs deep-pulled, all 94 prior cluster addresses status-checked, 82 new entities profiled)

---

## 1. Executive summary

The operation is **ALIVE and has scaled roughly 4x since the 2026-10-13 abuse reports** (Circle, Kraken, IC3, registrar/CDN). Nothing was frozen; no address was blacklisted; the lure site is still up.

| Metric | 2026-10-13 report | 2026-10-20 refresh |
|---|---|---|
| Hub token transfers | ~100 | **560** |
| Hub real USDC received | 8,277.95 | **36,995.31** (all-time, 42 txs, 37 senders) |
| Hub real USDC forwarded | 7,298.21 | **36,041.19** (183 txs, 86 recipients) |
| Hub payout addresses | 20 | **86** (60 brand-new wallets) |
| Zero-value poisoning canaries | 8 | **105** |
| Fake-token contracts deployed | 5 | **38** (7+ still minting/sending today) |
| Distribution-hub tx count | 180,984 | **200,086** (+19,102 in 7 days; still seeding) |
| Victim-pattern intake | 1 wallet documented | **18 wallets / 21,715.39 USDC** |

The core loop is unchanged and industrialized: distribution hub `0x466B…3064` seeds fresh "commission" wallets → a pool of gas-sponsor wallets (hub itself + 9 others) prepay gas → wallets forward USDC to collection hub `0x6875…480ae` → hub scatters to ~86 pass-through wallets → consolidation chain (`0xb40e…` → `0xf251…` → new `0x967c…`/`0x4795…` vanity families) → onward routing. In parallel, the hub runs a **personalized address-poisoning engine** — forging fake-token transfer events in victims' histories, including amount-matched 1,545 "U⁯S⁯Dꓚ" transfers from our victim's wallet to hub-lookalike addresses, executed AFTER our reports (2026-10-15/16).

**~$276,467 USDC + ~$4,534 PYUSD currently sits freezeable in cluster wallets** (see §7), including 163,199.94 USDC in `0x5e11…e17d` and 105,813.40 USDC in `0x9968…416f`.

Two material corrections to prior reports are documented in §2 — most importantly, the "$10M master-consolidator → Kraken" claim was a misattribution.

## 2. Due-diligence corrections to prior reports

1. **"$10,000,000 USDC from master consolidator to Kraken" — FALSE.** Raw re-pull shows **zero** transfers from any tier-1 wallet (hub, master consolidator, genesis funder, victim) to Kraken's `0x17dc…403a`. The $10M transfer to Kraken (tx `0x6de0adc83e6bfb28facff5b6d7bef45edee7027e6a4865da15965103cc5eb828`) was sent by `0xee7ae85f2fe2239e27d9c1e23fffe168d63b4055` — which the prior report mislabeled as the master consolidator's lane.
2. **`0xee7ae85f…b4055` is an institutional liquidity/OTC entity, not the scam operator.** First seen 2025-08-05; ≥1,200 transfers on day one; ≥$272.3M USDC inflows across 426+ sources in the sampled window; currently holds **$567.5M USDC**. Its Oct 15–20 transfers to Kraken total ~$89.5M — that is the entity's own flow, NOT scam proceeds. The scam cluster's attributable connection: the 61-recipient network sent it **~$60,379.56 USDC** (per the 2026-10-12 crawl, `recipients_cluster.json`), i.e. the operator likely **sold cluster USDC through this OTC desk**, which settles at Kraken. The desk's trade records (and Kraken's KYC on the desk's account) can identify who directed those sales. The 2026-10-12 Kraken freeze-draft email should be amended before any re-send: it currently claims Kraken "received $10M of scam proceeds," which is not supported.
3. **"$18.5M+ victim losses" framing — overstated.** The $17.8M second-hop figure was total observed flow through consolidation wallets, now known to include large institutional/OTC flows (0xee7a). Directly attributable victim-facing intake through the hub is **36,995.31 USDC + 683.25 PYUSD observed on-chain** (Oct 10–20), of which **21,715.39 USDC** arrived from 18 wallets matching the operator's victim-pattern (0x466B-funded + gas-sponsored). Additional victim deposits through not-yet-identified deposit addresses (like `0x7d60…b2f5`, still virgin) would be on top of this.

## 3. Wallet inventory — current state (2026-10-20)

| Role | Address | Last activity (UTC) | USDC held | Status |
|---|---|---|---|---|
| Collection/laundering hub | `0x687537376e0e26cd0e4701e69424f5684ff480ae` | **2026-10-20 22:40** | 457.12 | ACTIVE — 560 token transfers, 334 normal txs; holds 0.0813 ETH |
| Master consolidator | `0xb40e5339861ad496ed6b65d5c259f1177e94d13f` | **2026-10-20 18:28** | 1,927.29 | ACTIVE — took in 17,020.88 since Oct 15 |
| Secondary consolidator | `0x5e1108f3acd6a16db10f3a2a43cc226ef306e17d` | 2026-10-20 (tier2a) | **163,199.94** | DORMANT-ish but HOLDING $163K — prime freeze target |
| Consolidator | `0x9968f86863cd0b7ce2f965fba2ed2749aa36416f` | **2026-10-20 23:06** | **105,813.40** | ACTIVE — holds $106K |
| Tertiary consolidator | `0xf2510b2f5f9d674d76c886716d1df5380161a191` | 2026-10-20 | 0.00 | Swept onward to new vanity families (see §5) |
| Genesis gas funder | `0x87a455793c9c441be94c56b7cb199de7ef45da5e` | 2026-10-16 03:15 | — | Quiet since Oct 16 |
| Victim seed wallet | `0xc0bd7bdfccdda29f9060f78dc61a53c05fc8e4a1` | 2026-10-17 14:03 | 34.00 | Re-funded 34 USDC by 0x466B on Oct 17; actively poisoned (§6) |
| Distribution hub (funder) | `0x466ba3edd0783b0e0e675b50e7e59396b0433064` | **2026-10-20 23:00** | ~0 ETH | ACTIVE — 200,086 txs, 53 fresh recipients in last 100 transfers alone |
| New per-victim deposit addr | `0x7d603c745b531ce4bd112148fbb2293db00cb2f5` | never | 0.00 | VIRGIN on 8 chains (full workup 2026-10-20, see wallet dir); tripwire armed |
| OTC/liquidity conduit | `0xee7ae85f2fe2239e27d9c1e23fffe168d63b4055` | 2026-10-20 23:06 | 567,506,098.29 | Institutional entity; received ~$60.4K from cluster; settles at Kraken |
| Kraken hot wallet | `0x17dc4d78e8abca9408c43541beb3c8215655403a` | 2026-10-20 | — | Exchange infra; **zero direct deposits from any tier-1 wallet** |

Old-cluster liveness: **12/20** original hop-1 payouts active (repurposed as fake-token senders), **11/13** consolidators active, **46/61** recipient wallets active.

## 4. Hub `0x6875…480ae` — full profile (all-time)

- Born 2026-10-10 20:56 UTC; window of activity Oct 10 → Oct 20 22:40 UTC (STILL ACTIVE)
- Real USDC in: **36,995.31** / 42 transfers / **37 senders**
- Real USDC out: **36,041.19** / 183 transfers / **86 recipients**
- PYUSD in: 683.25
- Zero-value real-USDC poisoning canaries: **105**
- Fake-token contracts seen in its history: **38** (list in `tier2d_verify.json`); top active: `0x117dd977…` (n=28, last Oct 20 06:10), `0xa6576fc6…` (n=19), `0xec7d3e22…` 'ꓴ឵ՏᎠ឵Ⅽ឵' (n=16, last Oct 20 19:35), `0x38c7b60d…` (n=15), `0x3e654d2c…` (last Oct 20 21:16), `0x6713f41c…` (last Oct 20 21:21), `0x40391ff2…` (last Oct 20 21:47)
- ETH: 0.0813 (self-funded gas for sponsorship + canaries)

**New sender cohort (Oct 15–20, 22 wallets):** 18/22 match the victim-drainer pattern (funded by `0x466B…3064`, fresh wallets); 20/22 first seen ≤ Oct 20; 0 previously known. Total from victim-pattern senders: **21,715.39 USDC**. Top: `0xd319cf02…` (2,720 — hub-paid its gas), `0x1986e037…` (2,300), `0x8c5b16ac…` (2,211), `0x276181bb…` (1,805), `0x066fd1c0…` (1,500).

**Gas-sponsor pool (new infra):** the hub itself (3 wallets sponsored) plus 9 external gas wallets: `0xfba6c7fb…` (7 uses), `0xd211b218…` (3), `0x77fbdcc6…` (2), `0x184ddcc4…`, `0x31a004e2…`, `0x5645199f…`, `0xabe74774…`, `0x2c2e1e99…`, `0x8613148e…`. First-seen dates range 2026-09-21 → 2026-10-11 — a maintained operational gas pool.

**New outflow set (Oct 15–20):** 62 recipients, 60 never previously seen; 22,749.58 USDC; **37 were still active on Oct 20**; 50/60 show onward-forwarding as their last transfer (pass-through laundering); 32 single-transfer. Largest: `0x965c0727…` (1,340), `0x0a7d31be…` (1,175), five wallets at exactly 1,000.00.

## 5. Consolidation & cash-out chain (updated)

```
hub 0x6875…480ae ──> 86 payout/pass-through wallets
                          │
master consolidator 0xb40e…d13f  <── +17,020.88 since Oct 15
     inbound feeders: 0xa9d1e08c…e43 (13,667.85 — NEW upstream POI),
                      0x466B…3064 (1,689), 0xd69183cc…ddc8 (1,076),
                      0x7a128c3f…ebe2 (390), 0x7e0e51a3…c48a (198.03)
                          │
                    15,300 ──> 0xf2510b2f…a191 (tertiary consolidator)
                          │
     NEW VANITY FAMILIES (downstream of 0xf251):
       0x967c… family: 0x96730766 (99,000), 0x967cd9b2 (54,000), 0x967ca638 (45,000)
       0x4795… family: 0x4795c85f (65,950.09), 0x4795b65f (65,950.00),
                        0x4795826e (13,190)
       plus 0x9152… pairs (20,000 / 10,000 / 10,000)
                          │
OTC desk 0xee7ae85f…b4055  <── ~60,379.56 from 61-recipient network (Oct 8–12)
                          └──> Kraken hot wallet 0x17dc…403a
                               (~$89.5M Oct 15–20 — the desk's OWN flow;
                                the desk's trade records identify the USDC seller)
```

No mixer (Tornado-class) usage observed. Layering is via EOA chains, vanity families, and DEX hops (CoW Protocol, Dodo, Sky LitePSM per Oct-13 report), with professional OTC settlement at the exit.

## 6. Address-poisoning engine — escalated, personalized

- **105 zero-value real-USDC canaries** from the hub (writes plausible "sent" rows into victims' histories using the REAL USDC contract).
- **38 fake-token contracts** rotated in 10 days; several deployed/active on Oct 20 itself.
- **Amount-matched poisoning of OUR victim's wallet** (`0xc0bd…e4a1`), executed Oct 15–17 — after our reports: forged `U⁯S⁯Dꓚ` transfer events of exactly **1,545.00** (the victim's original payment amount) from the victim's wallet to **hub-lookalike addresses** `0x6875d11b78ac84ccfc37a6e669873de6639080ae` and `0x68756c2bc61a8442db4d75f615c8148d315b80ae` (both mimic the hub's `0x6875…80ae`), plus a `0x30cf…` lookalike pair at 296 units. If the victim re-copies a "recently sent" address from history, funds go to the operator's vanity wallet.
- Old hop-1 payout wallets have been **repurposed as fake-token distribution senders** (e.g. `0xea8f47b0…` sent 470 U⁯S⁯Dꓚ on Oct 20 21:49).

## 7. Freeze value currently at stake (2026-10-20)

| Wallet | USDC | PYUSD |
|---|---:|---:|
| `0x5e1108f3acd6a16db10f3a2a43cc226ef306e17d` | **163,199.94** | 0 |
| `0x9968f86863cd0b7ce2f965fba2ed2749aa36416f` | **105,813.40** | 0 |
| `0xb40e5339861ad496ed6b65d5c259f1177e94d13f` | 1,927.29 | 0 |
| `0x4db263e13bd168f2db2d852ffd170de27325dcb8` | 2,390.01 | 0.06 |
| `0x40fcbda9b0d684fd4ad79fe080c2f6d581ba4e91` | 1,712.61 | 3,156.43 |
| `0xab7803242b83ec29ff43ace6fc2b8d6522d937e7` | 804.18 | 713.39 |
| `0x687537376e0e26cd0e4701e69424f5684ff480ae` (hub) | 457.12 | 215.25 |
| `0x93cbfd95254a3fdd5534fb3b80b89d29ba3bae75` | 163.34 | 448.55 |
| **Total** | **≈276,468** | **≈4,534** |

USDC is centrally freezable by Circle; PYUSD by PayPal. These balances move constantly (pass-through), so freeze requests should cite the wallets AND the cluster evidence.

## 8. Scam-site / infrastructure status (2026-10-20)

- `avantlink.site` — **STILL LIVE** (Cloudflare-proxied). `config.js` byte-identical to the 2026-10-13 snapshot (same API endpoints, Aliyun captcha IDs `167omjd`/`qay9fht00`, ichat99/talkvv support-chat stack). Registrar (AfriRegister) and Cloudflare abuse reports from Oct 13 did not take it down.
- `api.avantlink.space` (app backend in config.js) — dead (DNS/connect fail).
- `zjw.c1lloia.lol` — 404 from non-Cloudflare IP `95.41.45.64` (Wangsu/PWS HKG egress) — iteration retired.
- Per-victim deposit addresses are delivered inside the authenticated app/chat flow, not static assets (hence `0x7d60…b2f5` reaching us via the victim-side lead).

## 9. Monitoring posture

- `0x7d603c745b531ce4bd112148fbb2293db00cb2f5` (new deposit addr): Hermes cron `scam-tripwire-0x7d60` polling every 15 min, baseline zero; on activation it auto-runs the profiler and alerts (first-funder attribution + cluster convergence). Full Oct-20 workup in `wallets/0x7d60…/WALLET-REPORT.md`.
- Not yet monitored: the hub, master consolidator, the two big holding wallets (`0x5e11…`, `0x9968…`), and the new vanity families. Recommended before infra monitoring begins (see §10.6).

## 10. Recommended actions (final)

1. **Circle blacklist/freeze request — refresh with current numbers.** Cite hub `0x6875…480ae`, master consolidator `0xb40e…d13f`, `0x5e1108f3…` (163,199.94), `0x9968f868…` (105,813.40), and the 86-recipient scatter set. ~$276K USDC is sitting on-chain right now. Attach this report + `tier2d_verify.json`.
2. **Amend the Kraken submission before re-sending.** Corrected attribution: cluster USDC was sold through OTC desk `0xee7ae85f…` (~$60.4K), which settles at Kraken. Request the desk's client records for the Oct 8–12 USDC sales, not a "scam proceeds at Kraken" freeze.
3. **Chainabuse submissions:** hub, the 38 fake-token contracts (top: `0x117dd977…`, `0xec7d3e22…`), the new vanity families (`0x967c…`, `0x4795…`), and the lookalikes targeting our victim (`0x6875d11b…80ae`, `0x68756c2b…80ae`, `0x30cf…` pair).
4. **Etherscan label requests:** hub + master consolidator + the two big holding wallets + active fake-token contracts ("Scam / Address-Poisoning").
5. **IC3 addendum** with corrected loss figures: ≥$37.7K direct victim-facing intake through the hub (Oct 10–20), $276K freezeable currently at stake, poisoning evidence including the amount-matched 1,545 forgery against the victim wallet, and the 0x466B gas-sponsor victim-drainer pattern (18 documented cases).
6. **Extend tripwires** to hub counters, master consolidator, `0x5e11…`/`0x9968…` holdings (balanceOf deltas), and `avantlink.site` liveness/config-hash — then begin continuous infra monitoring per your plan.
7. **Victim guidance (unchanged, re-validated):** wallet `0xc0bd…e4a1` remains actively poisoned; never copy addresses from history; revoke approvals (revoke.cash); treat any small-value or fake-token "receipt" rows as hostile.

## 11. Evidence index

Oct-20 refresh artifacts (all under `wallets/refresh-2026-10-20/`):
- `raw/tier1_deep.json` — full hub/consolidator/funder/victim histories (Etherscan)
- `raw/tier1_capped.json` — capped pulls for Kraken hot wallet + distribution hub
- `tier1_diff.json` — since-Oct-13 diffs, classified flows (real/fake/canary)
- `tier2a_status.json` — liveness of all 94 previously-known addresses + Kraken scan
- `tier2b_new.json` — 22 new senders + 60 new payout wallets, pattern-classified
- `tier2c_focus.json` — 0xee7a deep, 0xf251 outflows, gas sponsors, fake-token checks
- `tier2d_verify.json` — holdings (balanceOf), $10M-claim debunk, hub all-time totals, 38-contract list
- `SHA256-MANIFEST-refresh.txt` — hashes of all refresh artifacts

Prior artifacts (Oct 12–13) remain valid and are indexed in `SHA256-MANIFEST.txt`; corrections to their narrative claims are listed in §2 of this report.

Prior-reports status: CLUSTER-REPORT.md, CLUSTER-ANALYSIS.md, SECOND-HOP-ANALYSIS.md, WALLET-ANALYSIS.md are historical records; this file is the current statement of fact for the case.
