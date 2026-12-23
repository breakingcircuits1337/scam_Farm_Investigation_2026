# AvantLink-Impersonation Task Scam: On-Chain Investigation

Research by **Breaking Circuits LLC** into a task/commission ("pig-butchering") investment fraud that impersonates AvantLink, a legitimate US affiliate-marketing company (`avantlink.com`), through `avantlink.site` and sibling domains. The legitimate company is **not** a suspect.

> **Snapshot, not live data.** Figures are as of the dates shown, mostly October 2026. Balances and site status may have changed. Re-verify on-chain before acting.

## Summary

Victims are induced to deposit stablecoins for fake "tasks". On Ethereum mainnet, the funds were observed moving through a collection hub, pass-through wallets and consolidators, alongside a counterfeit-token address-poisoning operation.

| Observed, Oct 10–20, 2026 | Value |
|---|---|
| USDC into collection hub | 36,995.31 (42 transfers, 37 senders) |
| PYUSD into collection hub | 683.25 |
| USDC out of collection hub | 36,041.19 (183 transfers, 86 recipients) |
| Intake matching the victim pattern | 21,715.39 USDC (18 wallets) |
| Zero-value poisoning transfers | 105 |
| Counterfeit token contracts seen | 38 |

"Victim pattern" means a fresh wallet funded by the distribution wallet and then gas-sponsored. It is an inference, not a confirmed victim count.

## Time-sensitive: stablecoin balances

As of **2026-10-20**, about **276,468 USDC and 4,534 PYUSD** sat in cluster wallets. A 2026-10-21 pass also saw about **156,943 USDT**, whose origin had **not** been traced. These are wallet balances, not proven scam proceeds.

| Role | Address | USDC (Oct 20) |
|---|---|---:|
| Secondary consolidator | `0x5e1108f3acd6a16db10f3a2a43cc226ef306e17d` | 163,199.94 |
| Consolidator | `0x9968f86863cd0b7ce2f965fba2ed2749aa36416f` | 105,813.40 |
| Master consolidator | `0xb40e5339861ad496ed6b65d5c259f1177e94d13f` | 1,927.29 |
| Collection hub | `0x687537376e0e26cd0e4701e69424f5684ff480ae` | 457.12 |

## Other key indicators

| Type | Indicator |
|---|---|
| Distribution/funding wallet (owner unknown) | `0x466ba3edd0783b0e0e675b50e7e59396b0433064` |
| Genesis gas funder of the hub | `0x87a455793c9c441be94c56b7cb199de7ef45da5e` |
| Lure domain | `avantlink.site` |
| Backend seen in site config | `api.avantlink.space` (not resolving, Oct 20) |
| Shared captcha endpoint | `167omjd.captcha-open.aliyuncs.com` |
| Helper domain | `uin.uddc.org` |

The Oct 21 notes report 45+ domains and 20+ impersonated brands sharing one kit. The supporting pivot report and domain list are not in this repository.

## Investigative leads

- **Issuers:** Circle (USDC), PayPal/Paxos (PYUSD) and Tether (USDT) can act on lawful requests concerning the wallets above.
- **OTC desk records:** about 60,379.56 USDC from the recipient network (Oct 8–12) reached `0xee7ae85f2fe2239e27d9c1e23fffe168d63b4055`, which appears to be an institutional OTC/liquidity entity that settles at Kraken. Its client records may identify the seller. The desk is **not** accused of wrongdoing.
- **Hosting:** the Alibaba Cloud captcha account, Cloudflare and the registrar (AfriRegister) may hold customer records.

## Corrections to earlier reports

- **Retracted:** a $10,000,000 transfer to Kraken being scam proceeds. It was the OTC entity's own flow.
- **Retracted:** "$18.5M+ victim losses". That total included institutional flows.
- **Superseded:** the distribution wallet being a likely exchange hot wallet. No attribution is established.
- **Typo:** `Livecase.md` gives the hub address with one `f` missing. The correct address is in the table above.

## Limitations

- No person, exchange account or final cash-out account has been identified.
- A wallet's presence in the graph does not show that its owner acted criminally.
- Token symbols are unreliable because of homoglyph fakes. Filter by contract address.
- Some analysis was AI-assisted. Verify claims against transaction data.

## Files

| File | Contents |
|---|---|
| `FINAL-REPORT.md` | **Start here.** Corrected analysis, Oct 20 |
| `Livecase.md` | Case status, Oct 21 |
| `findings` | AI review of Oct 27 monitoring alerts |
| `wallet-forensics-findings` | AI desk review with confidence levels, Oct 27 |
| `CLUSTER-REPORT.md` | Original Oct 13 report (historical, partly superseded) |
| `cluster.json`, `hub_txs.csv` | Oct 13 graph and hub transactions |
| `SHA256-MANIFEST.txt` | Hashes of Oct 12–13 artifacts |
| `cluster_tripwire_read_copy.txt`, `tw2450_agg_out.txt`, `covterms.txt` | Monitoring working files |
| `form-tcr.md` | Blank CFTC Form TCR text |

`cluster.json` and `hub_txs.csv` match their manifest hashes. Many other files listed in the manifest, including raw API responses, are not included here.

## Method

Read-only analysis using public and API-based chain data (Etherscan v2, Blockscout, JSON-RPC). No transactions were sent and the operators were not contacted.

## Contact

Breaking Circuits LLC: [bc@breakingcircuits.group](https://breakingcircuits.group)
