# CloudSilk VPS Review: Is 9929 Actually on the Return Path? Full Plan Tables, CNY Pricing, Third-Party Test Data, and the Refund Rule to Read Before Paying

CloudSilk (白丝云, formerly idc.best) is a small Chinese-run provider founded in 2021 that sells KVM VPS aimed at mainland China users, with two locations: Frankfurt, Germany and San Jose, USA. Entry pricing is low: the cheapest plan currently listed is US San Jose 4837 Plan A at ¥159.99/year (CNY), and the flagship Frankfurt 9929 line starts at ¥299.99/year. The short version of this review: hardware and international performance look solid for the price, but one recent third-party route test did not confirm the advertised premium return paths, and the terms of service allow no refunds. Both points matter before you commit to an annual payment.

This article covers the full plan list for all three product lines, what the latest independent test actually measured, where the marketing and the test results disagree, the official restrictions, working discount codes, and which plan fits which use case.

> **Quick picks**
> Most people should start small. If you want the cheapest entry with big bandwidth, US San Jose 4837 Plan A (1C/512MB/10G SSD, 800GB traffic at 2.5Gbps, ¥159.99/year) is the lowest-risk way in. If your audience or business is in Europe, Frankfurt 9929 Plan A (¥299.99/year) is the line this provider is known for.
> 👉 [Check current US 4837 Plan A price and stock](https://cloudsilk.io/store/mei-guo-sheng-he-sai-da-lu-you-hua-bgp4837/mei-guo-tao-can-a?aff=1081)

## Full plan and price list (all CNY)

All plans are KVM virtualized on AMD EPYC-Milan CPUs with SSD RAID10 storage. Three lines are on sale: Frankfurt 9929, San Jose 4837, and San Jose 9929.

### Frankfurt Germany · Premium China-optimized BGP (9929)

| Plan | Config (vCPU/RAM/SSD) | Traffic/Port | Price | Order |
| --- | --- | --- | --- | --- |
| A | 1 / 512MB / 10G | 500G / 500Mbps | ¥39/mo · ¥299.99/yr | [ Order A](https://cloudsilk.io/store/de-guo-fa-lan-ke-fu-da-lu-jing-pin-you-hua-bgp/de-guo-jing-pin-da-lu-you-hua-bgptao-can-a?aff=1081) |
| B | 1 / 1GB / 15G | 1000G / 500Mbps | ¥79/mo | [ Order B](https://cloudsilk.io/store/de-guo-fa-lan-ke-fu-da-lu-jing-pin-you-hua-bgp/de-guo-jing-pin-da-lu-you-hua-bgptao-can-b?aff=1081) |
| C | 2 / 2GB / 20G | 2000G / 500Mbps | ¥129/mo | [ Order C](https://cloudsilk.io/store/de-guo-fa-lan-ke-fu-da-lu-jing-pin-you-hua-bgp/de-guo-jing-pin-da-lu-you-hua-bgptao-can-c?aff=1081) |
| D | 2 / 4GB / 20G | 4000G / 500Mbps | ¥319/mo | [ Order D](https://cloudsilk.io/store/de-guo-fa-lan-ke-fu-da-lu-jing-pin-you-hua-bgp/de-guo-jing-pin-da-lu-you-hua-bgptao-can-d?aff=1081) |
| E | 4 / 4GB / 40G | 6000G / 500Mbps | ¥499.99/mo | [ Order E](https://cloudsilk.io/store/de-guo-fa-lan-ke-fu-da-lu-jing-pin-you-hua-bgp/de-guo-jing-pin-da-lu-you-hua-bgptao-can-e?aff=1081) |
| F | 4 / 8GB / 80G | 8000G / 500Mbps | ¥799/mo | [ Order F](https://cloudsilk.io/store/de-guo-fa-lan-ke-fu-da-lu-jing-pin-you-hua-bgp/de-guo-jing-pin-da-lu-you-hua-bgptao-can-f?aff=1081) |
| G | 8 / 16GB / 80G | 10000G / 500Mbps | ¥1299/mo | [ Order G](https://cloudsilk.io/store/de-guo-fa-lan-ke-fu-da-lu-jing-pin-you-hua-bgp/de-guo-jing-pin-da-lu-you-hua-bgptao-can-g?aff=1081) |

### San Jose USA · China-optimized BGP (4837)

| Plan | Config (vCPU/RAM/SSD) | Traffic/Port | Price | Order |
| --- | --- | --- | --- | --- |
| A | 1 / 512MB / 10G | 800G / 2.5Gbps | ¥26/mo · ¥159.99/yr | [ Order A](https://cloudsilk.io/store/mei-guo-sheng-he-sai-da-lu-you-hua-bgp4837/mei-guo-tao-can-a?aff=1081) |
| B | 1 / 512MB / 10G | 2000G / 2.5Gbps | ¥52/mo · ¥299.99/yr | [ Order B](https://cloudsilk.io/store/mei-guo-sheng-he-sai-da-lu-you-hua-bgp4837/mei-guo-tao-can-b?aff=1081) |
| C | 2 / 1GB / 20G | 4000G / 2.5Gbps | ¥90/mo | [ Order C](https://cloudsilk.io/store/mei-guo-sheng-he-sai-da-lu-you-hua-bgp4837/mei-guo-tao-can-c?aff=1081) |
| D | 3 / 2GB / 20G | 8000G / 2.5Gbps | ¥154/mo | [ Order D](https://cloudsilk.io/store/mei-guo-sheng-he-sai-da-lu-you-hua-bgp4837/mei-guo-tao-can-d?aff=1081) |
| E | 4 / 4GB / 40G | 12000G / 2.5Gbps | ¥299.99/mo | [ Order E](https://cloudsilk.io/store/mei-guo-sheng-he-sai-da-lu-you-hua-bgp4837/mei-guo-tao-can-e?aff=1081) |
| F | 5 / 8GB / 80G | 16000G / 2.5Gbps | ¥499.99/mo | [ Order F](https://cloudsilk.io/store/mei-guo-sheng-he-sai-da-lu-you-hua-bgp4837/mei-guo-tao-can-f?aff=1081) |
| G | 6 / 16GB / 80G | 20000G / 2.5Gbps | ¥849.99/mo | [ Order G](https://cloudsilk.io/store/mei-guo-sheng-he-sai-da-lu-you-hua-bgp4837/mei-guo-tao-can-g?aff=1081) |

### San Jose USA · Premium China-optimized BGP (9929)

| Plan | Config (vCPU/RAM/SSD) | Traffic/Port | Price | Order |
| --- | --- | --- | --- | --- |
| A | 1 / 512MB / 10G | 500G / 500Mbps | ¥39/mo · ¥239.99/yr | [ Order A](https://cloudsilk.io/store/mei-guo-sheng-he-sai-jing-pin-da-lu-you-hua-bgp9929/jing-pin-da-lu-you-hua-bgp-tao-can-a?aff=1081) |
| B | 1 / 512MB / 10G | 1000G / 500Mbps | ¥79/mo · ¥180/quarter | [ Order B](https://cloudsilk.io/store/mei-guo-sheng-he-sai-jing-pin-da-lu-you-hua-bgp9929/jing-pin-da-lu-you-hua-bgp-tao-can-b?aff=1081) |
| C | 2 / 2GB / 20G | 2000G / 500Mbps | ¥129/mo | [ Order C](https://cloudsilk.io/store/mei-guo-sheng-he-sai-jing-pin-da-lu-you-hua-bgp9929/jing-pin-da-lu-you-hua-bgp-tao-can-c?aff=1081) |
| D | 2 / 4GB / 20G | 4000G / 500Mbps | ¥319/mo | [ Order D](https://cloudsilk.io/store/mei-guo-sheng-he-sai-jing-pin-da-lu-you-hua-bgp9929/jing-pin-da-lu-you-hua-bgp-tao-can-d?aff=1081) |
| E | 4 / 4GB / 40G | 6000G / 500Mbps | ¥449/mo | [ Order E](https://cloudsilk.io/store/mei-guo-sheng-he-sai-jing-pin-da-lu-you-hua-bgp9929/jing-pin-da-lu-you-hua-bgp-tao-can-e?aff=1081) |
| F | 4 / 8GB / 80G | 8000G / 500Mbps | ¥699/mo | [ Order F](https://cloudsilk.io/store/mei-guo-sheng-he-sai-jing-pin-da-lu-you-hua-bgp9929/jing-pin-da-lu-you-hua-bgp-tao-can-f?aff=1081) |
| G | 8 / 16GB / 80G | 10000G / 500Mbps | ¥1099.99/mo | [ Order G](https://cloudsilk.io/store/mei-guo-sheng-he-sai-jing-pin-da-lu-you-hua-bgp9929/jing-pin-da-lu-you-hua-bgp-tao-can-g?aff=1081) |

A note on plan configs: several older reviews list different RAM or traffic numbers for a few tiers (for example, US 4837 Plan B has been quoted as both 512MB and 1GB RAM). The tables above follow the most complete recent listings. Since CloudSilk adjusts plans from time to time, confirm the exact config on the order page before paying.

## What the latest third-party test actually measured

A third-party benchmarking site ran a full test on the Frankfurt 9929 Plan A box on October 28, 2026, on Debian 13 with a valid Geekbench 6 result attached. The numbers below are theirs, not mine; routing and streaming results can shift over time.

**Hardware and raw performance look good for the price:**

- Geekbench 6 single-core: **1353**, which is high for a budget 1-core box (the plan is single-core, so the multi-core figure is not meaningful)
- Disk I/O reported in earlier reviews of the same hardware platform: around **580 MB/s** on SSD RAID10
- Congestion control bbr with fq, KVM virtualization, no NAT
- International speeds (YABS): Amsterdam 889 Mbps down/up, London 746/877 Mbps, and 400–550 Mbps on most transcontinental nodes including Los Angeles and Singapore

**Latency from mainland China (three carriers, average/min/max):**

| Carrier | Avg | Min | Max |
| --- | --- | --- | --- |
| China Telecom | 184.7 ms | 163.0 ms | 213.6 ms |
| China Unicom | 191.4 ms | 126.7 ms | 398.1 ms |
| China Mobile | 166.0 ms | 133.9 ms | 198.4 ms |

For a Germany box, averages in the 166–191 ms range are normal. The Unicom spread (126.7 to 398.1 ms) is the thing to notice: it fluctuates a lot, which is consistent with an unstable return path.

## The route question: what the sales page says vs. what the test traced

This is the part most promotional posts about CloudSilk skip, and it is the single most important fact in this review.

The plan page labels the Frankfurt line as premium AS9929 return routing. In the October 28 test, NextTrace was run against multiple mainland targets, and the results did not fully match the label:

- The Guangzhou Telecom target's return path was clearly identified as **China Telecom 163 (AS4134)**, at hop 22 with 168.89 ms. That is ordinary 163 routing, not CN2 GIA and not 9929.
- The Maoming Unicom, Shanghai Mobile, and Shenzhen Mobile targets did not resolve to any recognizable China backbone keywords, so their return path could not be classified from the trace alone.
- Forward (outbound) paths showed Telecom traffic mixing 163 and CN2, Unicom via China Unicom Global/AS4837, and Mobile via CMIN2.

The tester's own conclusion was that the plan page's route label and the measured per-target return paths are not fully consistent, and buyers should verify with current tests before committing. To be fair: routes change, and a single test day is a snapshot. But when a provider markets a specific premium return line, a test that identifies plain 163 routing on a Telecom target is a legitimate reason to check before paying annually.

The test IP blocks are registered under AS60024 (Hk Cedoc Limited) in RIPE, with two upstreams and five peers, no IX presence. The upstream resource chain traces back to Kirino LLC (AS41378). In plain terms, this is a small operator leasing and announcing transit capacity, not a provider running its own backbone, which is typical at this price level.

## Streaming and IP quality

From the same October 28 test (IPv4):

- **Unlocked, German region:** Netflix, Amazon Prime Video, HBO Max, YouTube Premium, Paramount+, TVBAnywhere+; Netflix CDN located in Amsterdam
- **Accessible:** ChatGPT, Claude
- **Not available:** Disney+ (platform-blocked), Google Gemini; Spotify registration failed
- IP risk score: 0 (low); blacklist check: 423 valid entries, 3 flagged, 0 blacklisted
- Final IP classification: **broadcast IP, not native IP**

One caution: older reviews report different streaming states (one said Disney+ DE unlocked and Netflix limited to Originals). Unlock status genuinely shifts over time as platforms reclassify IP ranges, so treat any streaming list, including this one, as a snapshot.

## Know before you buy: refunds, native IP, and discount codes

These terms come straight from CloudSilk's own service terms, and they change the risk calculation:

- **No native IP guarantee.** The site explicitly does not promise native IPs, and the tested Frankfurt IP was classified as a broadcast IP.
- **No refunds.** The terms do not allow refund requests, including requests based on "the IP is not native." Whatever you pay, plan as if it is final.
- **Discount codes** (reported by a reviewer who tracks this provider): `cloudsilkde9929` gives 10% off the Frankfurt 9929 line; `WK08GMH3OC` gives 10% site-wide but is older and may have expired, so verify it at checkout. Codes do not stack.

Because refunds are off the table, use the test IPs before ordering and ping them from your own connection, at the hours you will actually use the server:

- Frankfurt 9929: `82.115.30.10`
- San Jose 4837: `185.148.13.14`
- San Jose 9929: `185.148.14.47`

## Reviews are not uniform

Honest accounting requires mentioning this. Laoliu Blog, a veteran Chinese VPS review site, originally reviewed the Frankfurt 9929 line with a reasonable verdict (local ping ~178 ms, national average ~163 ms, minimal packet loss, though local speed capped around 10 Mbps and both Unicom and Mobile outbound routes transited London rather than going direct). That review still stands, but the site has since added a notice at the top saying that, based on user feedback, it no longer recommends CloudSilk and instead points readers to ReCloud, another Chinese-market provider with a wider line-up and a Telegram support group.

At the same time, multiple other Chinese-language reviews published through 2026 describe five years of stable operation, positive community reputation, no major incidents, and prices among the better values in the China-optimized niche. Both things are true. A small operator with no refund policy deserves the extra ten minutes of self-testing that the terms make necessary.

## Who each line actually fits

- **US San Jose 4837**: the budget and bandwidth pick. 2.5Gbps ports and generous traffic (800GB to 20TB depending on tier), outbound on CN2 GIA for Telecom/Unicom. Good for US-facing sites, download/backup boxes, and anyone testing the provider with minimal spend. The 800GB on Plan A at ¥159.99/year is hard to beat for a first year.
- **US San Jose 9929**: same location, premium return line, 500Mbps port. Costs a bit more than 4837 at every tier. Choose it if your users are on China Telecom or Unicom and connection stability matters more than raw bandwidth.
- **Frankfurt 9929**: the Europe pick for foreign-trade sites, lightweight WordPress, German-region streaming, cron jobs and backups. Not for latency-sensitive gaming or real-time voice: at 166–191 ms average with Unicom volatility, that is physics, not a defect.

Avoid the entry plans if your workload needs disk or traffic headroom: 10GB SSD and 500GB monthly traffic fill up fast even for a small site.

## FAQ

**Is the return route really 9929?**
The most recent third-party test could only confirm plain China Telecom 163 routing on its Guangzhou Telecom target, and could not classify the Unicom and Mobile return paths. The plan page label and the measured traces did not fully agree. Run your own traceroute from the test IPs before buying an annual plan.

**Can I get a refund?**
No. The terms of service do not allow refunds, and the provider explicitly rejects refund requests filed on the grounds of non-native IPs.

**What latency can I expect?**
Frankfurt: roughly 166–191 ms average from mainland China, with Unicom fluctuating between about 127 and 398 ms in the latest test. San Jose lines will be lower by geography; ping the test IPs above from your own network for real numbers.

**Is 500GB of monthly traffic enough?**
For a small website, a personal blog, or scheduled backups, usually yes. For streaming, file distribution, or anything with steady download traffic, it runs out quickly; step up to Plan B or C, or pick the 4837 line where traffic quotas are much larger.

**Is CloudSilk legit?**
It has operated since 2021 with generally positive coverage in the Chinese VPS community, though one long-standing review blog has withdrawn its recommendation based on user feedback. It is a small shop with no refund policy, so the practical answer is: start with the cheapest annual plan, not a big one.

## Bottom line

If you just need a cheap, well-specced box with a large port and you can tolerate route uncertainty, US 4837 Plan A at ¥159.99/year is a low-cost experiment. If your business is Europe-facing and you need a Germany IP with decent single-core performance, Frankfurt 9929 Plan A is the line to test, ideally for one billing period before scaling up. Skip the annual premium tiers until you have confirmed the return route looks like what you are paying for from your own carriers. Before you pay: ping the test IP for your line at your peak hours, verify the discount code actually applies at checkout, and remember there is no refund either way.

👉 [Browse all CloudSilk plans and current prices](https://cloudsilk.io/store/de-guo-fa-lan-ke-fu-da-lu-jing-pin-you-hua-bgp?aff=1081)
