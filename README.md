# Frantech VPS Pricing: What $3 a Month Buys, Which Plan Fits Your Site, and How to Tell This Frantech From the Other Six (Full Plan Table)

Frantech runs the my.frantech.ca client portal, and that portal is the store and billing system behind BuyVM's unmanaged KVM virtual servers. Prices in the cart start at **$3.00/month** for a 512MB Ryzen slice in Las Vegas and reach **$145.00/month** for 32GB with 8 cores. Every plan includes a 1 Gbps port, one IPv4 address and a /48 IPv6 block.

One thing worth clearing up before the numbers: at least six unrelated companies use the Frantech or FranTech name, and none of them sell servers. If the page you landed on is about construction, welding, IT consulting or electronic components, you're on the wrong site. The hosting business lives at my.frantech.ca, and that's what the rest of this page covers.

## The short version

> **Most people should buy the 1GB plan at $5.00/month.** It doubles both RAM and NVMe over the $3.00 entry slice for $2 more, and it's the cheapest plan that can run the included Windows Server templates. If all you need is a DNS server, a VPN endpoint, a monitoring node or a Tor relay, the 512MB at $3.00 is enough and the extra $2 buys you nothing you'll use.

👉 [See the full Ryzen KVM plan list and current cart prices](https://my.frantech.ca/aff.php?aff=7343)

## First, confirm you're in the right place

The portal at my.frantech.ca handles the store, the invoices and the support tickets. BuyVM is the brand on the product pages; Frantech is the company name on the billing side, and billing questions go to billing@frantech.ca. If a site calling itself Frantech asks you for a quote on masonry or welding work, it's a different business entirely.

That overlap matters more than it sounds. A brand-name search for "frantech" returns several companies with near-identical names in completely different industries, and only one of them rents servers by the month. The giveaway is the portal: plan names like "LV RYZEN KVM 512MB", prices in USD per month, and a cart at my.frantech.ca.

## Every Ryzen KVM plan in the store

These are the plans listed under the Las Vegas AMD Ryzen KVM heading in the cart, with the price the store actually charges.

| Plan | RAM | vCPU | NVMe | Price (USD/mo) | Order |
| --- | --- | --- | --- | --- | --- |
| LV RYZEN KVM 512MB | 512 MB | 1 core @ 3.9GHz+ | 10 GB | $3.00 | [Order 512MB](https://my.frantech.ca/aff.php?aff=7343) |
| LV RYZEN KVM 1GB | 1 GB | 1 core @ 3.9GHz+ | 20 GB | $5.00 | [Order 1GB](https://my.frantech.ca/aff.php?aff=7343) |
| LV RYZEN KVM 2GB | 2 GB | 1 core @ 3.9GHz+ | 40 GB | $10.00 | [Order 2GB](https://my.frantech.ca/aff.php?aff=7343) |
| LV RYZEN KVM 4GB | 4 GB | 1 core @ 3.9GHz+ | 80 GB | $20.00 | [Order 4GB](https://my.frantech.ca/aff.php?aff=7343) |
| LV RYZEN KVM 8GB | 8 GB | 2 cores @ 3.9GHz+ | 160 GB | $38.00 | [Order 8GB](https://my.frantech.ca/aff.php?aff=7343) |
| LV RYZEN KVM 12GB | 12 GB | 3 cores @ 3.9GHz+ | 240 GB | $56.00 | [Order 12GB](https://my.frantech.ca/aff.php?aff=7343) |
| LV RYZEN KVM 16GB | 16 GB | 4 cores @ 3.9GHz+ | 320 GB | $75.00 | [Order 16GB](https://my.frantech.ca/aff.php?aff=7343) |
| LV RYZEN KVM 20GB | 20 GB | 5 cores @ 3.9GHz+ | 400 GB | $95.00 | [Order 20GB](https://my.frantech.ca/aff.php?aff=7343) |
| LV RYZEN KVM 24GB | 24 GB | 6 cores @ 3.9GHz+ | 480 GB | $115.00 | [Order 24GB](https://my.frantech.ca/aff.php?aff=7343) |
| LV RYZEN KVM 28GB | 28 GB | 7 cores @ 3.9GHz+ | 560 GB | $130.00 | [Order 28GB](https://my.frantech.ca/aff.php?aff=7343) |
| LV RYZEN KVM 32GB | 32 GB | 8 cores @ 3.9GHz+ | 640 GB | $145.00 | [Order 32GB](https://my.frantech.ca/aff.php?aff=7343) |

Every entry in that table includes 1 IPv4 address, a /48 IPv6 block, a 1000 Mbit unmetered port, and BGP sessions on request. All plans from 1GB up also list DDoS protection as available. The 512MB listing doesn't carry that line, so if a filtered IP is part of your plan, ask support before you pick the entry slice.

Two patterns in the pricing are worth knowing. Storage scales at exactly 20GB of NVMe per GB of RAM, with no exceptions across all eleven plans. CPU cores stay at one until you hit 8GB, which means the $20 4GB plan still has a single core; anything CPU-bound needs the 8GB tier or higher.

## The price on the homepage is not the price in the cart

The marketing pages advertise SSD VPS "starting at $2.00 per month" and list a 1GB dedicated KVM slice at $3.50/month. The cart prices the Ryzen KVM line at $3.00 for 512MB and $5.00 for 1GB. A 2026 review flagged the same gap, quoting $5.00 in the store against $3.50 on the plan page, and noted the marketing copy still reflects older Intel-era pricing.

Treat the cart as the real number. The $2.00 banner refers to a product line that isn't the Ryzen list above, and the $3.50 slice is a different, older dedicated-resource product rather than the 1GB Ryzen plan. If you budget from the homepage and check out through the store, you'll be $1.50 to $2.00 per month off.

👉 [Check what the cart charges for the 1GB Ryzen plan](https://my.frantech.ca/aff.php?aff=7343)

## Add-ons, and what they do to the bill

| Add-on | Price | What it covers |
| --- | --- | --- |
| Block Storage Slab | $1.25/mo per 256 GB | Separate HDD-backed storage, useful for backups, media or an S3-style store |
| Nightly backups | 10% of plan price, $0.50/mo on 512MB and 1GB | Backups taken nightly, 7 days retained, self-restored from the panel |
| DDoS-protected IPv4 | $3.00/mo per IP | Filtered IP from a shared pool in each location |
| Snapshots | 5 free per location | Included with the plan |
| DirectAdmin licence | Free with every service, as advertised on the site | Control panel |

The DDoS IP is where the maths gets awkward. At $3.00/month it costs the same as the entire 512MB plan, so protecting the cheapest slice doubles its price from $36 to $72 a year. On a $145 plan the same $3 is a rounding error. If filtering is a hard requirement, the entry plan stops being the cheap option.

Running the annual numbers on base plans alone: $36/year for 512MB, $60 for 1GB, $120 for 2GB, $240 for 4GB, $456 for 8GB. Prices are quoted per month and the plan listings don't show an annual term or a discount for paying ahead, so budget on twelve monthly charges.

## Which plan fits which job

**A single low-traffic site, a VPN endpoint, a monitoring box.** The 512MB slice at $3.00 handles a static site, a WireGuard tunnel or an uptime checker without strain. Tor exit, relay and bridge nodes are explicitly allowed here if you open a ticket and block SMTP ports.

**Anything Windows.** Windows Server templates are included at no licence charge on slices of 1GB RAM or more. That makes the $5.00 plan the cheapest Windows-capable option in the store, and it's the single strongest reason to skip the 512MB tier.

**Two or three sites, Docker, a small database.** The 2GB at $10.00 gives 40GB of NVMe and room for a handful of containers. The 4GB at $20.00 doubles that again but keeps the same single core, so it makes sense for memory-hungry workloads rather than busy ones.

**Real CPU work.** Start at the 8GB plan, which is the first tier with a second core. Past that, each step adds a core and 80GB of storage: 16GB gets 4 cores at $75, 32GB gets 8 at $145.

Per gigabyte of RAM, the 512MB plan is the worst value in the lineup at $6.00/GB. The 1GB through 4GB plans all sit at exactly $5.00/GB, and the 32GB plan drops to about $4.53/GB. The entry slice is cheap in absolute terms, not in relative ones.

## What you're not getting

Frantech's servers are unmanaged. Support runs through tickets in the my.frantech.ca portal, with no live chat or phone line, and the pages don't fully agree on hours: the terms describe 24-hour weekday coverage with weekend tickets typically answered within about two hours, while the FAQ lists narrower business hours. There's no published uptime SLA.

The refund window is three days. Backups are a paid add-on that you restore yourself from the panel, there's no download option for a backup or snapshot, and the terms put backup responsibility on you.

"Unmetered" bandwidth comes with no published number, and the acceptable use policy may set limits. Email is opt-in only: port 25 is closed by default, and unsolicited email is grounds for termination.

Small plans go out of stock regularly. The FAQ says stock is restocked daily, and several product pages show an out-of-stock notice that points to Cloudzy instead.

## FAQ

**Is Frantech the same company as BuyVM?** The store, invoices and ticket system all run at my.frantech.ca, and the VPS products carry the BuyVM brand. You buy through the Frantech portal either way.

**Can I run Windows?** Yes, on any slice with 1GB of RAM or more, with no extra licence fee. The cheapest option is the 1GB at $5.00/month.

**What payment methods are accepted?** Card, PayPal, cryptocurrency and Alipay, per a 2026 third-party review.

**Which locations can I order in?** BuyVM lists four data centres: Bern, Las Vegas, Miami and New York. The plan table above covers the Las Vegas Ryzen line, which is what the cart shows in detail.

**How is it rated?** Trustpilot sits at 3.8 out of 5 across 948 reviews at the time of writing.

**What happens if my plan is out of stock?** Small slices sell out and are restocked daily according to the FAQ, so check back rather than assuming the plan is discontinued.

## Before you order

Pick the plan by workload, then confirm two things at checkout: the cart price for that specific slice, and whether it's in stock. The $2.00 headline on the marketing pages won't appear on your invoice, and a $3.00 DDoS-protected IP will change what a $3.00 plan actually costs you.

If you want a single recommendation: 1GB at $5.00 for almost everyone, 512MB at $3.00 only if you're certain a single core and 512MB cover the job.

👉 [Compare all Frantech Ryzen KVM plans and start your order](https://my.frantech.ca/aff.php?aff=7343)
