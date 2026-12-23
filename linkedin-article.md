# We Traced One Task-Scam's Crypto. It Led to a 15-Month-Old Factory.

*Alternative titles:*
- *Option A: "We Traced One Task-Scam's Crypto. It Led to a 15-Month-Old Factory." — leads with the reveal*
- *Option B: "A Scam Crew Sent Our Victim a Deposit Address. We Watched It for Ten Days." — leads with the chase*
- *Option C: "How to Lose $37,000 in Front of a Blockchain Analyst" — leads with the money*

---

Three weeks ago a would-be victim brought us a fake "AvantLink" — a task-scam site impersonating a real US affiliate-marketing company. Recruit via WhatsApp. Show the victim a dashboard of "tasks" and fake commission earnings. Tell them to deposit USDC to unlock the balance. Classic pig butchering, wearing a marketing company's name.

The victim went dark on the crew to protect the lead. So we did what we do: we stopped reading the website and started reading the blockchain.

What we found was not one scam crew. It was a franchise.

## The scam, in one paragraph

The lure site (registered Sept 27, Cloudflare-fronted, Mandarin-language tooling, a Chinese support-chat platform, Alibaba's captcha on the login) hands each victim a fresh USDC deposit address inside the authenticated app. Static page source never contains a wallet address — you only get one when you're already inside the funnel. That detail matters, because it means most fraud reports never capture the payment addresses at all.

## The money trail

The deposit addresses feed a collection hub — 0x687537376e0e26cd0e4701e69424f5684ff480ae. It was born Oct 10. In its first three days it took in about $8,300 in real USDC. We reported it, along with the cluster around it, to the issuer, an exchange compliance desk, and IC3, on Oct 13.

Here's the part that should make every fraud team uncomfortable: nothing was frozen, and the crew did not slow down. When we re-ran the full forensic pass a week later, that hub had grown from about 100 token transfers to 560. Total intake: 36,995 USDC across 37 senders in ten days. Out the other side: 36,041 USDC spread across 86 pass-through wallets. The abuse reports were a speed bump, not a wall.

The plumbing around the hub is worth understanding, because it's textbook now:

- A distribution wallet (0x466ba3edd0783b0e0e675b50e7e59396b0433064, 200,000+ transactions) seeds fresh "commission" wallets — the fake payouts that make the scam platform look like it pays.
- A pool of gas-sponsor wallets prepays ETH on those victim-facing wallets so the victim's transfer physically cannot fail. The scam buys its own success.
- The victim-facing wallet forwards everything to the hub, the hub scatters to 86 payout wallets, those forward onward within hours — 50 of 60 new ones we profiled passed funds through as their final act.
- A consolidation chain (master consolidator, then a set of freshly generated vanity wallets sharing 4-character prefixes) funnels the take before it exits through an institutional liquidity desk. That last hop is where the trail leaves the retail chain entirely.

About $276,000 USDC is sitting freezeable in cluster wallets as I write this. USDC can be frozen by its issuer on a lawful request. The freeze window is short and the money is moving daily.

## The poisoning engine — the part that should worry you personally

This crew doesn't just launder. It runs an address-poisoning operation, and it runs it like a SaaS.

Address poisoning works like this: the scammer sends a zero-value transfer of real USDC — or a fake token with a name like "USDC" built from Cyrillic homoglyphs — from a vanity wallet that visually mimics one you've legitimately transacted with. The zero-value transfer writes a plausible row into your wallet's history. Later, you copy the "address I sent to before." You just sent your money to the scammer's lookalike.

The numbers from this case: 105 zero-value canaries from the hub. 38 separate fake-token contracts rotated through in ten days. 9,472 unique wallet addresses sprayed by the currently active contracts — in roughly three days. And the most chilling detail: after we filed our reports, the operator forged fake-token transfers in the exact amount of our victim's original payment, 1,545 fake "USDC," from the victim's own wallet to two lookalikes of the collection hub. If our victim had ever re-copied a "recent" address from their history, the money would have gone to a wallet designed to look identical to the real one, digit for digit on both ends.

Deployer analysis made the "SaaS" conclusion hard to argue with: the 38 contracts trace to 15 deployer wallets that rotate daily — a fresh one every 24 hours, each creating about seven contracts. Only two or three of each day's batch served our case. The rest were for other crews. And their back catalogs include the same homoglyph suites — fake USDC, USDT, PYUSD, DAI, even WETH and stETH variants — minted in waves going back to June 2025. This vendor has been in business for over a year, serving multiple pig-butchering operations, and it is still deploying today.

## The franchise

Pivoting off shared infrastructure fingerprints — the same captcha tenant and helper domain reused by every site using this kit — public scan archives enumerate 45+ domains across at least 20 brand-skin fronts. Fake Monetate. Fake Landor. Fake Red Antler. Fake SoftwareONE. Fake Bidscube. Fake "task" stores with three-day-old domains, all running the same login flow, the same chat platform, the same backend pattern, all behind the same CDN.

AvantLink was one skin on a conveyor.

## The correction — because due diligence means checking yourself too

Our own early analysis said $10 million in scam proceeds hit a Kraken hot wallet. When we re-pulled raw histories for the final report, that claim collapsed. Zero transactions from any of the cluster's core wallets to that address. The $10 million transfer belonged to a large institutional liquidity desk — a $500M-scale entity whose exchange deposits are its own business — that received roughly $60K traceable from our cluster, almost certainly someone selling scam USDC through it.

The corrected picture is more useful than the dramatic one: the cluster's money exits through an OTC-style desk that settles at a major exchange. The desk's trade records, and the exchange's KYC on that account, can identify the seller. That's a subpoena-shaped lead, not a headline-shaped one. Which is exactly the point: the first number that fits your story is not evidence. Re-pull the raw data before you put your name on it.

## What I'd take from this

1. For exchanges and stablecoin issuers: the abuse-report-to-freeze pipeline is too slow for money that moves this fast. This cluster recycled about $103K through one distribution node in a week, in full view of public ledgers, after being reported.
2. For brand owners: your marketing-tech brand is being worn by task scams, and the kit rotates domains faster than takedown notices clear. Monitor the fingerprints, not the domain names.
3. For anyone holding crypto: never copy a recipient address out of your transaction history. Re-copy from your own records every time. Revoke stale approvals (revoke.cash). And if a wallet you don't recognize ever sent you a tiny amount of something that looks like USDC, treat your history as compromised.

The full cluster — wallets, contracts, flows, manifests — is documented and preserved under hash for defenders and law enforcement. If you're working a case that touches these indicators, reach out. If you're a victim of a task scam or one of the impersonated brands, BeforeDisaster.org routes intake and we'll take it from there.

The scammers asked for a player. They got a forensic team.

— Kenneth "BC" Peckinpaugh, BreakingCircuits LLC
