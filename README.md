# ColoCrossing Dedicated Server Deals: Is $25/mo Enough, What Does $49.99 Buy, and Which Plans Have No IPMI? (Full Price Table)

The cheapest dedicated server ColoCrossing currently sells is **$25/month**: an Intel Xeon E3-1240v3 with 32GB DDR3, a 1TB SSD, 40TB of transfer and a 1Gbps port, available in Los Angeles or Buffalo. If you need 100TB of monthly bandwidth, the entry point is **$49.99/month** in Los Angeles. If you don't need a whole physical chassis, Cloud Metal starts at **$20/month** in Buffalo.

The rest of this page is the part that decides the purchase: the full current price list, what the extra $10 and $25 per month actually buy, the three machines sold without IPMI, the order caps hiding behind the coupon codes, and one old promo page whose numbers no longer match the live price list.

> **Most readers should take the $25 E3-1240v3.** A site, an API backend, a game server or a backup target that stays under 40TB doesn't need anything above it, and it's the only configuration offered in two locations. If your workload pushes several hundred gigabytes a day, go straight to the $49.99 100TB box in Los Angeles. 👉 [Check the $25 E3-1240v3 plan and what's currently in stock](https://cloud.colocrossing.com/aff.php?aff=2350)

## The full current price list

Every dedicated server below is billed monthly in USD, on a 1Gbps port with a /30 IPv4 block. The two Los Angeles 100TB machines have been listed at the same price on offer pages roughly 20 months apart, which makes them standing stock rather than a short flash sale.

| CPU | RAM / Storage | Bandwidth | Location | Price (mo) | Order |
| --- | --- | --- | --- | --- | --- |
| Intel Xeon E3-1240v3 | 32GB DDR3 / 1TB SSD | 40TB | Los Angeles, Buffalo | **$25.00** | [See the $25 plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Intel Xeon E3-1270v3 | 32GB DDR3 / 1TB SSD | 40TB | Buffalo | **$29.00** | [See the $29 plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Intel Xeon E3-1230v5 (40TB version) | 16GB DDR4 / 1TB NVMe | 40TB | Los Angeles | **$35.00** ($29 with FLASHLAE3) | [See the $35 NVMe plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Intel Xeon E3-1230v5 (100TB version) | 32GB DDR4 / 960GB SSD | 100TB | Los Angeles | **$49.99** | [See the 100TB plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Intel Xeon E3-1270v5 | 32GB DDR4 / 2TB SSD | 100TB | Los Angeles | **$59.99** | [See the $59.99 plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Intel i9-11900K | 64GB DDR4 / 1TB NVMe | 40TB | Buffalo | **$79.00** ($59 with SUMMER20OFF) | [See the i9-11900K plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| 2 x Intel Xeon E5-2699v4 | 128GB DDR4 / 1TB SSD | 40TB | Buffalo | **$79.00** | [See the dual E5-2699v4 plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| AMD Ryzen 9 7950X | 32GB DDR5 / 1TB NVMe | 40TB | Buffalo | **$79.00** | [See the Ryzen 9 7950X plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Intel i9-14900K | 64GB DDR4 / 1TB NVMe | 40TB | Buffalo | **$99.00** ($79 with FLASH20OFF) | [See the i9-14900K plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| 2 x Intel Gold 6152 | 128GB DDR4 / 1TB SSD | 40TB | Los Angeles | **$99.00** | [See the dual Gold 6152 plan](https://cloud.colocrossing.com/aff.php?aff=2350) |

Cloud Metal is a separate product line: cloud-style bare metal in Buffalo, with dedicated CPU cores, full root access and instant deployment on host nodes that use 10Gbps ports and SSD storage.

| RAM | CPU | Storage | Bandwidth / Port | Price (mo) | Order |
| --- | --- | --- | --- | --- | --- |
| 8 GB | 4 cores | 120GB SSD | 20TB / 1Gbps | **$20.00** | [See the 8GB Cloud Metal plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| 16 GB | 8 cores | 250GB SSD | 20TB / 1Gbps | **$38.00** | [See the 16GB Cloud Metal plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| 32 GB | 8 cores | 500GB SSD | 20TB / 1Gbps | **$78.00** | [See the 32GB Cloud Metal plan](https://cloud.colocrossing.com/aff.php?aff=2350) |

Prices are monthly, in USD, before any taxes or add-ons. ColoCrossing's offer terms state that coupons apply to new orders only and cannot be applied to existing services.

Two rows share the E3-1230v5 name and they are not one plan at two prices. The $35 configuration has 16GB of DDR4, an NVMe drive and 40TB of transfer. The $49.99 configuration doubles the RAM to 32GB, swaps in a 960GB SATA SSD and raises the transfer allowance to 100TB. Different machines.

## $25, $35 and $49.99: what actually changes

The $25 E3-1240v3 runs on DDR3. That's the compromise behind the lowest price on the list. Ten dollars a month more buys the E3-1230v5 with DDR4 memory and an NVMe system drive, which matters if you're running a database, a busy WordPress install or anything that does a lot of small random reads. On a 5,000-request-a-day static site you will not feel the difference. On MySQL you probably will.

The annual arithmetic is simple: $300/year for the $25 box, $420/year for the $35 box. The $25 machine is also the only one offered in both Los Angeles and Buffalo, which is worth something if you care about latency to a specific region or want a second box in a different facility later without learning a new platform.

The jump to $49.99 is $14.99 more per month, or $599.88 a year against $420. For that you get 32GB of RAM, 2.5 times the transfer allowance, and a SATA SSD instead of NVMe. You are buying bandwidth and memory, not storage speed.

How much bandwidth is 40TB, practically? Spread evenly across a month it works out to roughly 124Mbps sustained around the clock. The 100TB allowance is about 309Mbps. A 1Gbps port can physically push far more than either figure, so both caps are billing limits rather than hardware limits. Most personal projects, small e-commerce sites and application backends never come close to 40TB. Download mirrors, backup targets, media nodes and anything serving large files to many users hit it fast, and that's the workload the $49.99 Los Angeles box is built for.

## Three machines are sold without IPMI

The i9-11900K at $79, the Ryzen 9 7950X at $79 and the i9-14900K at $99 are all listed in Buffalo with the same line in the specs: **No IPMI available**.

If you're used to out-of-band management, this is the detail that decides whether those three machines are usable for you. Without IPMI there's no remote KVM console, which means no BIOS access, no reinstalling an operating system through a virtual media mount, and no getting into a kernel that hangs before SSH comes up. Recovery depends on the provider's control panel, remote reboots and support tickets. That's workable for a server you set up once and leave alone, and painful if you break bootloaders regularly or run experiments that occasionally wedge the machine.

The other seven dedicated servers don't state their IPMI status either way in the offer listings, so don't read silence as a yes. If out-of-band access is a requirement, confirm it for the specific model before paying.

👉 [See the current server list and confirm what each model includes](https://cloud.colocrossing.com/aff.php?aff=2350)

## The coupon codes and their order caps

Three codes appear on the current offers, and all three are limited by order count:

- **FLASHLAE3** drops the $35 E3-1230v5 in Los Angeles to $29/month for the first 20 orders.
- **SUMMER20OFF** drops the $79 i9-11900K to $59/month for the first 10 orders.
- **FLASH20OFF** drops the $99 i9-14900K to $79/month for the first 10 orders.

The caps are small. Ten orders on the two i9 machines is a number that disappears quickly once a deal gets posted publicly, so treat those prices as something to check at checkout rather than something to plan a budget around. SUMMER20OFF carries a name that points at a summer campaign, so verify it still applies before you count on the discount.

With FLASHLAE3 applied, the Los Angeles E3-1230v5 at 16GB DDR4 and NVMe comes to $29, which is $20.99 a month below the 100TB version. For a workload that fits in 40TB, that's the best hardware-per-dollar on the page.

All three codes are for new purchases. ColoCrossing's terms are explicit that coupons cannot be applied to services you already have, so there's no path to retroactively discount an existing server.

## When Cloud Metal is the better buy

Cloud Metal starts at $20/month and is cheaper than every dedicated server here. You get four dedicated cores, 8GB of RAM, 120GB of SSD and 20TB of transfer on a 1Gbps port, with full root access and instant deployment. It's suited to staging environments, small applications, side projects and anything where you want root on real hardware without committing to an entire chassis.

The trade-offs are real: half the transfer allowance of the $25 dedicated box, less storage, and a single location in Buffalo. The $38 and $78 tiers step up to 8 cores with 250GB and 500GB of SSD.

One caution about pricing. Older offer pages still advertise a half-price Cloud Metal promotion, and those discounted figures conflict with the current product page, which lists $20, $38 and $78. Treat the product page as the live price and check the cart total before paying rather than assuming a legacy coupon still works.

## Four things to check before you order

**Inventory is rolling.** The offer pages say "available while inventory lasts," and configurations do drop off. What's listed today may not be orderable next week, and the reverse is also true.

**The VPS line is not a substitute right now.** ColoCrossing says it is actively restocking VPS offers, and the yearly VPS plans all show as out of stock. If you need something small and cheap this week, Cloud Metal is the available option, not the annual VPS specials.

**Location determines what you can buy.** The $25 E3-1240v3 is the only model offered in both Los Angeles and Buffalo. The two 100TB boxes are Los Angeles only. The i9 and Ryzen machines are Buffalo only. Pick the machine and the city together.

**Read the uptime claim precisely.** Offer posts describe a "100% network uptime SLA," while product pages shorten it to "100% uptime SLA." The network wording is the safer one to rely on, and the offer pages don't publish credit terms, so ask before you build a redundancy plan around it.

👉 [Start from the live ColoCrossing offer page and check today's stock](https://cloud.colocrossing.com/aff.php?aff=2350)

## Who shouldn't buy one of these

You need IPMI on a high-clock machine. The three i9 and Ryzen servers are sold without it, and the rest of the range doesn't confirm it in the listings.

You want a managed server. These are unmanaged. Managed hosting, disaster recovery, migrations and DDoS mitigation are separate services, not part of the monthly price here.

You need Windows licensing or a control panel bundled in. None of the listed specs include either. Ask sales what's available before ordering.

You need elastic scaling up and down by the hour. A dedicated server is a fixed box on a monthly term. Cloud Metal is closer to what you want, and a VPS closer still if you can wait for restock.

## Pick by workload

Light sites, APIs, game servers, anything under 40TB: **$25 E3-1240v3**, and choose Los Angeles or Buffalo based on where your users are.

You want NVMe and a newer platform without paying much more: **$35 E3-1230v5**, or **$29** if FLASHLAE3 is still live and you're inside the first 20 orders.

Large file serving, mirrors, backup targets, media nodes: **$49.99 E3-1230v5 with 100TB** in Los Angeles. Step up to **$59.99** if you want 2TB of SSD instead of 960GB.

Single-thread performance for compile jobs or game servers that care about clock speed: **i9-11900K at $79** or **i9-14900K at $99**, both Buffalo, both without IPMI. The Ryzen 9 7950X at $79 is the DDR5 option in the same bracket.

Many cores and lots of RAM: **2 x Xeon E5-2699v4 at $79** for 128GB in Buffalo, or **2 x Gold 6152 at $99** for 128GB in Los Angeles.

You don't want to manage hardware at all, or you need something live in minutes: **Cloud Metal at $20** is the cheapest way onto ColoCrossing's infrastructure, with $240 for a full year at the entry tier.

Before you pay, confirm two things: that the configuration you want is still in stock in the city you want, and that any coupon you're entering actually applies to that specific plan at checkout.

👉 [See all current ColoCrossing dedicated server deals and pricing](https://cloud.colocrossing.com/aff.php?aff=2350)
