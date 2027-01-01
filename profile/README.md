Layer's cheapest monthly VPS is the L1G at **$7.49/month**, with 1 GB DDR5 RAM, 25 GB NVMe storage, 1,500 GB of bandwidth and a 10 Gbit port. The entry plan, L512M, costs $20 per year and is sold on annual billing only. Most people should buy the **L2G at $9.99/month**: the $2.50 difference over the L1G doubles the RAM and adds 25 GB of storage. This layer.ae review goes through the current plan list, the real annual total, the benchmark numbers that have been published, and the restrictions that appear in the terms instead of the pricing page.

> **Default pick: L2G at $9.99/month** (2 GB DDR5, 50 GB NVMe, 3,000 GB bandwidth, 10 Gbit port, DDoS mitigation, backup slots). Choose the L1G at $7.49 only if a single small service is all you run, and move up to the L4G at $14.99 when you need a second core. 👉 [See all six Layer VPS plans and current prices](https://my.layer.ae/aff.php?aff=267)

<img width="2779" height="1258" alt="image" src="https://github.com/user-attachments/assets/8e4c0a78-d155-45de-944c-4c7d4afb6a10" />

| Plan | CPU / RAM | NVMe | Bandwidth | Price | Order |
| --- | --- | --- | --- | --- | --- |
| L512M | 1 core / 512 MB DDR5 | 10 GB | 500 GB | **$20/year**, annual only | [ L512M order page](https://my.layer.ae/aff.php?aff=267) |
| L1G | 1 core / 1 GB DDR5 | 25 GB | 1,500 GB | $7.49/mo | [ L1G order page](https://my.layer.ae/store/amd-ryzen-10gbit-nvme/1gb?aff=267) |
| L2G | 1 core / 2 GB DDR5 | 50 GB | 3,000 GB | $9.99/mo | [ L2G order page](https://my.layer.ae/store/amd-ryzen-10gbit-nvme/2gb?aff=267) |
| L4G | 2 cores / 4 GB DDR5 | 100 GB | 6,000 GB | $14.99/mo | [ L4G order page](https://my.layer.ae/store/amd-ryzen-10gbit-nvme/4gb?aff=267) |
| L6G | 2 cores / 6 GB DDR5 | 150 GB | 9,000 GB | $19.99/mo | [ L6G order page](https://my.layer.ae/store/amd-ryzen-10gbit-nvme/6gb?aff=267) |
| L8G | 2 cores / 8 GB DDR5 | 200 GB | 12,000 GB | $24.99/mo | [ L8G order page](https://my.layer.ae/store/amd-ryzen-10gbit-nvme/8gb?aff=267) |

Prices checked on 31 December 2026, all in USD. Bandwidth figures are for the US and UK nodes; Singapore allocations are lower on the L1G and L2G (1,000 GB and 2,000 GB).

## What the hardware gives you

Every plan runs on the same platform: AMD Ryzen desktop-class processors, DDR5 memory, NVMe disks, a 10 Gbit network port, DDoS Watch filtering and the VirtFusion control panel with full root access. Layer operates nodes in Spokane (USA), Coventry (UK), Eygelshoven (Netherlands) and Singapore. Older reviews from early 2026 still list three locations, so the Dutch node is a recent addition.

One detail to check before ordering: Layer's homepage now advertises Ryzen 9950X processors for its VPS line, while the 2026 plan reviews and benchmark posts describe Ryzen 7950X. Either chip is a desktop part with fast single-core performance, which is why Node.js apps, game servers and compilation jobs do well here. The exact CPU model is listed on the plan page, so confirm it there if the model matters.

DDoS Watch is included on all six plans rather than sold as an upgrade. That matters for game servers and any public-facing service. VirtFusion handles reboots, OS reinstalls, console access, rDNS and backups without a ticket, and you can upload your own ISO.

Layer's homepage states that every VPS includes **3 off-site backup slots**; some reviews mention 5. Slot count is worth confirming at checkout if you rely on it, and extra premium slots cost $1/month for 5.

## Monthly versus annual: what you actually pay

Layer gives two months free when you prepay a year, so annual billing costs 10 monthly payments instead of 12.

- L1G: $89.88 billed monthly, **$74.90 prepaid**, saving $14.98
- L2G: $119.88 monthly, **$99.90 prepaid**, saving $19.98
- L4G: $179.88 monthly, $149.90 prepaid
- L6G: $239.88 monthly, $199.90 prepaid
- L8G: $299.88 monthly, $249.90 prepaid
- L512M: $20/year, about $1.67/month, with no monthly option

Layer lists one price per plan and does not publish a separate renewal rate, so the figure you see is the one to budget for. A forum thread about the company warns that prices can be raised at short notice. Prepaying a year fixes your cost for those twelve months if that worries you.

The same logic applies to add-ons. An extra 2 GB of DDR5 costs $3/month and an extra CPU core costs $5/month, so stacking both on the L2G comes to $17.99/month. The L4G at $14.99 already includes that second core and 2 GB more RAM, plus 50 GB more NVMe and 3 TB more bandwidth. On the L1G, adding 2 GB of RAM alone brings the price to $10.49, higher than the L2G at $9.99, which also gives you 25 GB more storage. Compare the next tier before adding extras.

👉 [Open the L2G order page, listed at $9.99/month or $99.90 for the year](https://my.layer.ae/store/amd-ryzen-10gbit-nvme/2gb?aff=267)

## How it performs in published tests

The most detailed public numbers come from an independent benchmark run on a Layer 4-core/16 GB instance, published on VPSBenchmarks in late November 2026. Geekbench 6 scored 2,379 single-core and 6,827 multi-core. Fio measured 1,884 MiB/s for 64k random reads and 1,894 MiB/s for writes. Iperf3 hit 3,881 Mbit/s down and 8,335 Mbit/s up against Leaseweb's Singapore endpoint, 1,516/1,198 Mbit/s against Amsterdam, 781/1,096 against London, 1,116/419 against New York, and 955 down against Los Angeles.

That Los Angeles run reported only 15 Mbit/s up, which is an outlier in an otherwise fast set of results, and one run on one server tells you about that server rather than the plan you order. A separate review on an Indonesian tech site tested a Singapore node with a Ryzen 9 7950X at 4.5 GHz and recorded better single-core scores than similarly priced Xeon-based VPS, with a week of Freshping uptime monitoring showing no outages. VPSBenchmarks also has a Singapore result for a 4-core/8 GB Ryzen 7950X configuration.

## Limits that decide whether it fits

Layer's VPS is unmanaged, Linux only, and port 25 is blocked by default (they will open it on request). Support covers the network and access, not your applications. If you have never used a command line, budget time for the learning curve.

The rest of the restrictions matter mostly to people running particular workloads:

- CPU allocation is fair-share, so the "2 cores" on the L4G and above are shared. Layer's VDS line is the dedicated-core product.
- A first order goes through fraud screening. Use accurate details and do not order through a VPN, or the order can be rejected.
- Prohibited uses include adult content, spam, phishing, hacking tools, DDoS attacks, public proxies, crypto mining, port scanning, TOR, IRC and public torrent trackers.
- Singapore nodes get less bandwidth than the US and UK at the L1G and L2G tiers.
- Windows is not supported.

## Refunds, uptime and payment

There is a 5-day money-back guarantee, and add-ons and licences are not refundable. Five days is a short window, so run your actual workload in the first couple of days rather than at the end of the period.

Layer's homepage claims 99.95% uptime while its terms of service state 99%; the terms are the contractual figure. Payment goes through Visa, Mastercard, American Express, PayPal, Stripe and cryptocurrency, so the older review claims that Layer takes PayPal only are out of date.

👉 [Start on the L1G order page at $7.49/month and test it inside the 5-day window](https://my.layer.ae/store/amd-ryzen-10gbit-nvme/1gb?aff=267)

## What buyers and reviewers report

On Trustpilot, the recurring themes are performance and ticket speed. One customer had a Red Hat ISO mounted shortly after opening a ticket. Another called out the DDoS-protected game servers as fast and secure. A longer-term user who has moved through more than 25 providers says most of his nine VPS are now at Layer. Support also gets credit for restoring a terminated server after a missed payment.

The negative side is thinner but worth knowing. A forum post says support "can be lazy" and warns about price increases at short notice. ServerVerify currently lists a single customer review, so the aggregate ratings you see on smaller sites do not carry much weight. The benchmark and review coverage is real but limited to a handful of tests.

## Where Layer's other product lines fit

Layer also sells VDS with dedicated cores, storage VPS with NVMe boot and large HDD capacity, dedicated servers and email spam filtering. A price catalogue site lists 21 Layer VPS configurations from about $1.66 to $150/month and dedicated servers from $250/month, so the six plans above are the entry end of a much longer list. If your workload needs guaranteed cores, the VDS line is the one to ask about.

The dedicated web hosting plans are single-tenant and include the Enhance control panel, one-click installs, free SSL and email accounts. Current US pricing:

| Plan | CPU / RAM | NVMe | Bandwidth | Price | Order |
| --- | --- | --- | --- | --- | --- |
| Basic | 2 Ryzen 9 cores / 4 GB | 100 GB | 6 TB @ 10 Gbps | $14.99/mo | [ Go to Layer's order page](https://my.layer.ae/aff.php?aff=267) |
| Standard | 2 Ryzen 9 cores / 6 GB | 150 GB | 9 TB @ 10 Gbps | $19.99/mo | [ Go to Layer's order page](https://my.layer.ae/aff.php?aff=267) |
| Premium | 2 Ryzen 9 cores / 8 GB | 200 GB | 12 TB @ 10 Gbps | $24.99/mo | [ Go to Layer's order page](https://my.layer.ae/aff.php?aff=267) |

Basic at $14.99 costs the same as the L4G VPS. Take the web hosting plan if you want a panel and email rather than root access, and take the VPS if you want to configure the stack yourself.

## Final selection rules

A single tiny always-on service (a bot, a DNS relay, a status page) is the only reason to pick the L512M at $20/year, and 512 MB is tight even then. A personal site, a VPN, a small self-hosted tool or a game server for a few friends fits the L2G at $9.99. Real traffic, multiple containers or anything that needs a second core justifies the L4G at $14.99. Only move to the L6G or L8G if 6–8 GB of RAM is the binding constraint, since the CPU count does not increase above the L4G.

Before you pay, confirm the CPU model shown on the plan page, ask about port 25 and backup slot count if you depend on them, and plan what you will test during the 5-day refund window. 👉 [Pick your plan on Layer's order page](https://my.layer.ae/aff.php?aff=267)
