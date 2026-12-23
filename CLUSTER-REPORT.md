# CLUSTER-REPORT: USDC Collection/Laundering Hub with Address-Poisoning Payload

**Date:** 2026-10-13 (UTC)
**Investigated via:** Blockscout public API (Ethereum mainnet, chainid=1)
**Seed transaction:** `0xac530850e981db7572304369c57733c4b8436d397cea9068b5f4c3e42b3905a8` — Transfer of 1,545.00 USDC
**Block:** 26,179,658 — 2026-10-12 23:23:28 UTC
**Ethereum label lookup note:** Blockscout public API only. Etherscan label verification pending `ETHERSCAN_API_KEY`.

---

## 1. Executive summary

The destination wallet `0x687537376E0e26Cd0e4701E69424f5684fF480ae` is an **active, four-day-old collection / laundering hub** with a distinct **address-poisoning sub-operation**. Between 2026-10-10 and 2026-10-13 (a ~79-hour window) it received **$8,277.95 in real USDC + 109.44 PYUSD** and forwarded **$7,298.21 in real USDC** across 20 one-hop payout addresses, while simultaneously seeding victim histories with **homoglyph-impersonating fake tokens** (`ᑌ‍S‌Ⅾ​С` with Cyrillic glyphs, `U⁯S⁯Dꓚ`, `Е⁯ΤН⁯` lookalike-ETH) and **zero-value real-USDC transfers to vanity-generated lookalikes of its own payout addresses** — the canonical signature of an address-poisoning engine.

The victim-side sender of the seed transaction, `0xC0BD7BDfccDDa29F9060f78Dc61a53c05Fc8E4a1`, fits the **gas-sponsored drainer victim** pattern: brand-new wallet, pre-funded with USDC by an exchange-class hot wallet (`0x466B…3064`, 180,984 txs), received **0.0005 ETH gas from the collection hub itself** three minutes before forwarding the $1,545 USDC — the operator prepaid the transfer fee so the victim's wallet could not fail on gas.

Funds do not yet land at a labeled fiat on/off-ramp in the two hops sampled. The 1-hop payout addresses **immediately swap the USDC through DEX aggregators** (CoW Protocol: `0x69a52a0570636ca391175ce619bbb9d348040bbc` / `0x4ecd468e1010e006f768ec034e5a6d8803183469`; Sky's LitePSM: `0xdec408c7e44309cdcc21a6c18c965906d8def385`; a Dodo pool `0x97a7f8be1364759266cc5a619772458cc126b612`), converting the stablecoin into other assets before exit. This is deliberate chain-breaking — without an Etherscan/Arkham-attributed hop-3, the cash-out exchange cannot yet be named.

---

## 2. Wallets

### 2.1 Collection / laundering hub (POI)
`0x687537376E0e26Cd0e4701E69424f5684fF480ae`

| Metric | Value |
|---|---|
| Born | 2026-10-10 20:56 UTC (genesis gas from `0x87a4…da5e`: 0.107546 ETH) |
| Window | 2026-10-10 → 2026-10-13 (4 days) |
| Real USDC in | **8,277.95** across 8 inbound txs |
| Real USDC out | **7,298.21** across 20 payout addresses |
| Real PYUSD in | 109.44 |
| Fake-USD-like token in | 2,263.79 units of `ᑌ‍S‌Ⅾ​С` (homoglyph) from 3 senders |
| Fake-USD-like token out | 9,260.40 units of `U⁯S⁯Dꓚ` + 504 `ᑌ‍S‌Ⅾ​С` + 85.86 `ᑌ​S​ᗞ​Ϲ` + 0.39 fake `Е⁯ΤН⁯` |
| Zero-value USDC sends | 8 (address-poisoning CANARY — see §3) |

### 2.2 Victim wallet (the from= of the seed event)
`0xC0BD7BDfccDDa29F9060f78Dc61a53c05Fc8E4a1`

| Metric | Value |
|---|---|
| Token txs | 4 (all USDC) |
| Normal txs | 2 |
| Funded by | `0x466B…3064` — $35.00 → $1,510.00 → $34.00 USDC, 2026-10-12 18:31 / 20:28 / 2026-10-13 01:26 |
| Gas genealogy | received **0.000500 ETH from the hub `0x6875…80ae`** at 2026-10-12 23:22:47, one minute before forwarding $1,545 USDC to the hub |
| Behavior | Classic first-payment-flow: split test transfers from funding wallet, low initial balance, gas-less until operator tops it up |

**Interpretation:** Either (a) the hub operator runs a victim-facing "swap/payment" flow and controls both ends, or (b) the victim's wallet was drained by an approval mechanism the moment it touched the operator's dApp, and the operator used the hub-to-victim gas-sponsorship to push the victim's received USDC onward. The same operator also controls the hub end because the hub only paid gas to this one wallet — not to other payouts.

### 2.3 Likely exchange-side funder — **best attribution lead**
`0x466B…3064` (`0x466ba3edd0783b0e0e675b50e7e59396b0433064`)

| Metric | Value |
|---|---|
| Total txs | 180,984 |
| Token transfers | 203,628 |
| Recent activity pattern | Dense inbound/outbound USDC micro-flows, many tens of thousands of counterparties |

This is a **high-throughput USDC distribution wallet**. Everything seen so far is consistent with a CEX/payment-processor hot wallet. Identifying the owner via a labeled lookup (Etherscan label, Arkham entity, or the corresponding X-Ray / CoW Explorer attribution) is the top of the next-investigation stack. **Their compliance desk is also the recipient of the freeze request** — and they can corrollate the KYC of the account that sent the $35 / $1,510 / $34 transfers.

### 2.4 Genesis funder of the hub
`0x87a4…da5e` (`0x87a455793c9c441be94c56b7cb199de7ef45da5e`)
461 txs, low volume, no token transfer history in the window. Probable burner / throwaway. Worth a Chainabuse lookup — if it's been flagged on an earlier scam, it ties this cluster to a prior campaign.

---

## 3. Address-poisoning payload — the on-chain smoking gun

A generic laundering hub does not double as an address-poisoning engine; this one does. The following **triples (and a pair)** of addresses are vanity-lookalikes that share prefix and suffix nibble patterns, generated by a vanity-address tool (likely Profanity2 or an equivalent vanity-address miner) to induce "copy-paste the wrong address from your history" attacks:

| # | Real-looking payout addresses in this cluster | Lookalike fake addresses the hub also sends to |
|---|---|---|
| 1 | `0x8232fd54…cc0268` | `0x823262e6…cc0268`, `0x8232fbed…cc0268` |
| 2 | `0x5a6988de…e16f97bc` | `0x5a69f0c3…cce97bc`, `0x5a69f47a…63e4e97bc` |
| 3 | `0xfab213c9…f45fc1e9` | `0xfab2f6a4…fea9c1e9`, `0xfab29da1…e606c1e9` |
| 4 | `0xea8fee49…ddc7f5` | `0xea8fdbee…70c7f5`, `0xea8f47b0…d9cc7f5` |
| 5 | `0x7d6f8399…d1bd4cc` | `0x7d6f8f63…b8d4cc`, `0x7d6fb28b…b0d4cc` |
| 6 | `0xc9bdff68…2b2785` | `0xc9bd2259…382785` |

The hub sends each of these lookalikes **0-value fake-USDC** ("ᑌ‍S‌Ⅾ​С"/`U⁯S⁯Dꓚ`/similar) and **0-value REAL-USDC** transfers from the canonical contract `0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48`. The 0-value REAL-USDC calls still write a `Transfer` event to the victim's tx history so wallet UIs display a plausible-looking row under the "sent to" filter.

Homoglyph tokens seen in the hub's history:
- `ᑌ‍S‌Ⅾ​С` — uses Cyrillic homoglyph capitals
- `U⁯S⁯Dꓚ` — also uses non-ASCII lookalikes
- `Е⁯ΤН⁯` — fake-ETH symbol
- `ᑌ​S​ᗞ​Ϲ` — another variant

The minting contracts identified: `0xe3c1d50f989ccc1f73ba5830eba7d9cc337d3d2a`, plus distribution partners `0xba2c6099e69e293f8a14c57a1680778c02930c42`, `0xae4e76328209796150d48d284c0a5ec139643e88`, `0x78c20c36bd1d2f57c1534fe27a68910c3e08f69e`, `0xf7a11f6eccdf096fd5486c8361979eee15d5936d`.

---

## 4. Flow analysis (two hops)

Total in: **8,278 USDC** | Total out: **7,298 USDC** | Residual: ~980 USDC retained in hub OR sentinel

### 4.1 Hop-1 (hub → payout wallet): 20 addresses

| Payout address | Hub → payout USDC | Payout forwards USDC | Payout keeps |
|---|---:|---:|---:|
| `0xf61f5b03…` | 550.00 | 550.00 | 0 |
| `0x01e8c869…` | 494.40 | 76.67 | 417.73 |
| `0xea8f47b0…` | 450.00 | 520.00 | -70 (added own funds) |
| `0xd09fc2ba…` | 434.00 | 589.00 | -155 |
| `0x0698b572…` | 420.00 | 601.00 | -181 |
| `0x69a52a05…` | 400.00 | **7,770,833 across 699 forwards** | — DEX aggregator (CoW Protocol) |
| `0xfab29da1…` | 400.00 | 204.00 | 196 |
| `0x7cedb5e2…` | 300.00 | 1,148.00 | -848 |
| ... | ... | ... | ... |

Three are **payout addresses that pass through significantly MORE than they received** — they are consolidating for the same operator from outside this cluster.

### 4.2 Hop-2 (payout → out): DEX routing

The "convergence addresses" seen in 2-hop totals are all DEX aggregator contracts:
- `0x69a52a0570636ca391175ce619bbb9d348040bbc` — **CoW Protocol** settlement contract (7,050+ txs)
- `0x4ecd468e1010e006f768ec034e5a6d8803183469` — **PMMAdapter** (CoW adapter)
- `0x97a7f8be1364759266cc5a619772458cc126b612` — **Dodo Private Pool** (657k token transfers, only 5 normal txs → contract call proxy)
- `0xdec408c7e44309cdcc21a6c18c965906d8def385` — **Sky Protocol LitePSM** (USDC↔USDS)
- `0xcaf0beadeaefc66fef60ac6526ab566d58c8647a`, `0x6747bcaf9bd5a5f0758cbe08903490e45ddfacb5` — other DEX adapters

**Interpretation:** the laundering pipeline converts USDC via decentralized liquidity first, breaking the deterministic stablecoin paper-trail before any exchange deposit. This is now standard laundering tradecraft and explains why direct Etherscan labels alone will not surface the cash-out address in <3 hops.

The non-DEX 2-hop EOA destinations are still in the graph and are the next priority for a 3-hop follow-up with a paid API key:
- `0x47501b19d6db513308d126a3460382cdc61ab3a7` — single $363k transfer (CoW settlement nodal radiance)
- `0xade1e3b40b58e51df923cfbffcfb3502a5b07d1a` — received 863 from 2 hub payouts
- `0x06f183d52d92c13a5f2b989b8710ba7f00bd6f87` — 800 single
- `0x66d080abcfbd285f47d509ecd11a655e681d0362` — 601 across 3
- `0xdd180e98801f0a73e3aee03cbe6ab262e8c11148` — 550 single (matches one of the 1-hop forwards)

---

## 5. Indicators

| Type | Indicator |
|---|---|
| Collection/laundering hub | `0x687537376e0e26cd0e4701e69424f5684ff480ae` |
| Likely victim / gas-sponsored forwarder | `0xc0bd7bdfccdda29f9060f78dc61a53c05fc8e4a1` |
| Likely exchange hot wallet (attribution lead) | `0x466ba3edd0783b0e0e675b50e7e59396b0433064` |
| Genesis gas funder of hub | `0x87a455793c9c441be94c56b7cb199de7ef45da5e` |
| Fake-token contracts | `0xe3c1d50f989ccc1f73ba5830eba7d9cc337d3d2a` (homoglyph "ᑌ‍S‌Ⅾ​С") + lookalike-ETH/UI-painting tokens via `0x11fa35596d…` |
| Vanity-lookalike groups (pairs/triples) | see §3 table |
| DEX hubs used for launder | CoW `0x69a52a05…`, PMMAdapter `0x4ecd468e…`, Dodo `0x97a7f8be…`, LitePSM `0xdec408c7…`, `0xcaf0bead…`, `0x6747bcaf…` |

---

## 6. Recommended actions

Immediate (within 24h, freeze window):
1. **Circle USDC abuse** — abuse@circle.com / chainabuse — flag hub `0x6875…80ae`. Circle does freeze USDC on receipt of a lawful subpoena or a strong recommendation from law enforcement or sector partners.
2. **Etherscan label request** for all vanity-lookalike groups + the hub. Even a "Scam — Address-Poisoning" tag cuts future victim volume significantly.
3. **Chainabuse.com submission** referencing the cluster + this report's hash. Public attribution leads to wallet-UI blocklists in MetaMask / Coinbase Wallet within days.

Attribution:
4. **Identify `0x466B…3064`** — likely CEX hot wallet. Etherscan label + Arkham entity. If confirmed, file a fraud-flag with that exchange's compliance desk — they hold the KYC.
5. **Cross-reference `0x87a4…da5e`** (genesis funder) against Chainabuse / ScamSniffer DB. If linked to a prior campaign, this cluster extends an existing case.

Victim support:
6. If you are the sender of the 1,545 USDC, the wallet `0xC0BD…E4a1` is now burned — rotate to a fresh wallet, never reuse it, and revoke any open token approvals on it (revoke.cash).
7. If you have received small-value fake USDC-like tokens or 0-value USDC from this hub, treat every **"recently funded" address in your tx history** as suspect. Always re-copy recipient addresses from your ledger, never from history.

Larger work (recommended but beyond the free-API scope):
8. With `ETHERSCAN_API_KEY` configured, run the `scammer-wallet-tracker` skill's 3-hop BFS on the 20 non-DEX 2-hop EOAs to find the unlabeled exchange deposit address. Without that we sit at the DEX hop.

---

## 7. Artifact index

All files are in `/home/kbun/Desktop/lab/scammer-site-analysis/`:

- `cluster.json` — machine-readable node/edge graph (nodes, edges, lookalike triples, totals)
- `hub_txs.csv` — every hub transaction (USDC real + fake + zero-value canaries), 100 rows
- `SHA256-MANIFEST.txt` — hashses for every artifact, chain-of-custody
- `wallets/0x6875…80ae/hub_tokentxs_raw.json` — raw holder API response, immutable
- `wallets/0x6875…80ae/hub_real_usdc_outflows.json` — 1-hop payout set with raw tx refs
- `wallets/0x6875…80ae/hop1_progress2.json` — 1-hop payout wallet full token-transfer histories
- `wallets/0x6875…80ae/hop1_destinations.json` — 2nd-hop destination mapping
- `wallets/0x6875…80ae/cluster_fetch2.py` + `cluster_run.log` — fetcher script + run log
- `build_artifacts.py` — graph + manifest builder
- `summarize_hop1.py` — summary helper
- `CLUSTER-REPORT.md` — this file
