# Week 4 — The same shop priced on Azure

A second estimate, so the AWS number can be read against something rather than on its own. Same
workload, same month (730 hours), same on-demand, no commitments, list prices for
**Central India**, USD.

**Total: $534.03/month, $6,408.36 over 12 months** — built line by line in the Azure Pricing
Calculator, which is what the screenshots below are.

## Service mapping

| Job in the design | AWS (Week 3) | Azure equivalent used here |
|---|---|---|
| 3 web servers, self-healing | EC2 + Auto Scaling group, 3 × t3.small | Virtual machines, 3 × B2s (2 vCPU, 4 GiB), Linux |
| L7 load balancer with health checks | Application Load Balancer | Application Gateway, Standard v2, 1 capacity unit |
| Managed MySQL with snapshots | RDS for MySQL, db.t4g.medium | Azure Database for MySQL, Flexible Server, D2ds v4 |
| Object storage for images | Amazon S3 Standard, 20 GB | Storage account, Block Blob, Hot, LRS, 20 GB |
| Outbound internet for private VMs | NAT Gateway ×2 | Azure NAT Gateway, 1 × 730 h, 50 GB processed |

## What the calculator says

| Line | Configuration | Monthly |
|---|---|---|
| Virtual machines | 3 × B2s (2 Cores, 4 GB) × 730 h, Linux, Central India, pay as you go | **$98.11** |
| Application Gateway | Standard v2, 730 fixed gateway hours ($204.40) + 1 capacity unit ($5.84) | **$210.24** |
| Azure Database for MySQL | Flexible Server, General Purpose, D2ds v4 (2 vCore, $0.2410/h), 1 × 730 h, 100 GiB storage | **$189.03** |
| Storage account | Block Blob, General Purpose v2, Standard, Hot, LRS, 20 GB | **$1.55** |
| Azure NAT Gateway | Standard, 730 h × $0.045 ($32.85) + 50 GB × $0.045 ($2.25) | **$35.10** |
| **Total** | | **$534.03** |

Unit prices read straight off the calculator, so the lines can be re-derived:

- `B2s` (2 vCPU, 4 GiB): **$0.045/hour** → 3 × 730 h = $98.11.
- `D2ds v4` (2 vCPU, 8 GiB): **$0.2410/hour** → 730 h = $175.93, plus 100 GiB of managed storage = $189.03.
- Application Gateway Standards v2: **$0.28/hour** fixed = $204.40, plus capacity units = $5.84.
- NAT Gateway: **$0.045/hour** and **$0.045/GB** processed.
- Blob Hot LRS: **$0.0184/GB-month** storage plus per-10,000-operation charges.

## The screenshots

| | |
|---|---|
| ![Azure estimate summary: five lines totalling 534.03 USD per month](../assets/week4/azure-01-estimate-summary.png) | ![Virtual Machines panel: Central India, Linux, B2s, 3 x 730 hours, 98.11 USD](../assets/week4/azure-02-virtual-machines.png) |
| **Summary** — five lines, $534.03/month | **Virtual machines** — 3 × B2s in Central India, $98.11 |
| ![Application Gateway panel: Central India, Standard V2, 730 fixed gateway hours, 210.24 USD](../assets/week4/azure-03-app-gateway.png) | ![Azure Database for MySQL panel: Central India, Flexible Server, General Purpose, D2ds v4, 189.03 USD](../assets/week4/azure-04-mysql.png) |
| **Application Gateway** — Standard v2, $210.24 | **MySQL** — Flexible Server D2ds v4 + 100 GiB, $189.03 |
| ![Storage account panel: Central India, Block Blob, Hot, LRS, 20 GB, 1.55 USD](../assets/week4/azure-05-blob-storage.png) | ![NAT Gateway panel: Central India, Standard, 730 hours and 50 GB processed, 35.10 USD](../assets/week4/azure-06-nat-gateway.png) |
| **Storage** — 20 GB Block Blob Hot LRS, $1.55 | **NAT Gateway** — 730 h + 50 GB, $35.10 |

## Side by side

| | AWS ap-south-1 | Azure Central India | Difference |
|---|---|---|---|
| Compute (3 web servers) | $49.06 | $98.11 | Azure +$49.05 |
| Load balancing (L7) | $46.65 | $210.24 | Azure +$163.59 |
| Database | $74.42 | $189.03 | Azure +$114.61 |
| Egress path (NAT + data out) | $92.96 | $35.10 | AWS +$57.86 |
| Object storage | $0.63 | $1.55 | Azure +$0.92 |
| **Total** | **$263.72** | **$534.03** | **Azure ≈ 2.0×** |

AWS comes out **about 51 % cheaper** for this exact shape. The gap is not spread evenly; it sits in
two lines:

1. **The managed load balancer.** Application Gateway Standard v2 bills a fixed hourly unit —
   $0.28/hour, $204.40/month before a single byte is routed — against the ALB's $0.0239/hour plus
   capacity units. At low traffic that fixed unit is an order of magnitude over the AWS charge. It
   starts to pay for itself when you need WAF, TLS re-encryption or multi-site routing in the same
   box; a storefront this size does not.
2. **The managed MySQL tier.** `db.t4g.medium` (2 vCPU, 4 GiB, Graviton) is about $0.0844/h;
   `D2ds v4` (2 vCPU, 8 GiB) is $0.2410/h — nearly three times the hourly rate for twice the RAM. A
   Burstable B-series server or a smaller D-series SKU would close most of that gap; the honest
   comparison has to say which tier is being bought, not just which logo.

Azure claws one line back: NAT Gateway at $0.045/h plus $0.045/GB is cheaper than AWS NAT at
$0.0598/h, and the first 100 GB of internet egress is free, which deletes the AWS $5.60
data-transfer line outright — worth $57.86/month in this shape.

### Two levers worth pricing before choosing

| Change | New Azure total | What you give up |
|---|---|---|
| Azure Load Balancer **Standard** (~$18.25/month) instead of Application Gateway | **≈ $342** | L4 only: TCP health checks, no URL-path routing, no WAF, no TLS termination |
| MySQL on **Burstable B2s** (~$0.036/h) instead of D2ds v4 | **≈ $384** | Burstable CPU credits; fine for a demo, risky for a checkout path under load |
| Both of the above | **≈ $192** | L4 only, and a database that can run out of CPU credits mid-checkout |

Each lever brings Azure from double the AWS figure to within ~30–45 % of it, and using both lands
below AWS — which is the useful conclusion: **the architecture is portable; the managed-service
tier is what you are actually choosing between, and it is worth more than the cloud's logo.**

## What the Azure estimate leaves out

- **Managed OS disks** — 3 × 32 GiB Standard SSD at ~$0.048/GiB-month ≈ **$4.61/month**. The
  calculator's VM line prices compute hours only.
- **Azure Backup** for MySQL + storage, ~50 GB ≈ **$1.25/month**.
- **Azure Monitor** — 10 alert rules and 5 GB of log ingestion ≈ **$4.00/month**.
- **Bandwidth out** — the first 100 GB/month is free, so 50 GB costs **$0.00**; it is already free
  inside the NAT gateway line.
- **Support plan** — a Basic plan is included; Standard is $100/month and up, and would change the
  comparison more than any line above.

Adding those three small lines gives a working budget of **≈ $544/month**.

## How the estimate was built

1. Azure Pricing Calculator → new estimate, locale **en-US**, currency USD.
2. Each service added from the product list, then its **Region** set to **Central India** — the
   panel defaults to East US and will happily price the wrong continent.
3. Sizes and quantities set per the mapping table above: 3 × B2s × 730 h, Standard v2 gateway at
   730 fixed hours with 1 capacity unit, D2ds v4 × 730 h with 100 GiB, 20 GB Hot LRS blob, one NAT
   gateway with 50 GB processed.
4. The five lines were collapsed into the summary view for the first screenshot; each line's panel
   was captured in turn for the other five.

Prices move. The screenshots are the record of what the calculator returned on the day this was
written (20 December 2026); the arithmetic in the tables is written out so it can be checked line
by line.
