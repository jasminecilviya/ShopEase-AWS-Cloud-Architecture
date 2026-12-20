# Week 4 — The same shop priced on Azure

A second estimate, so the AWS number can be read against something rather than on its own. Same
workload, same month (730 hours), same on-demand, no commitments, list prices for
**Central India**, USD.

Pricing this in the Azure calculator works the same way as the AWS one: Azure Pricing Calculator,
a new estimate, services added one at a time, region fixed to **Central India** in each service
panel. The build sheet is at the bottom.

## Service mapping

| Job in the design | AWS (week 3) | Azure equivalent used here |
|---|---|---|
| L7 load balancer with health checks | Application Load Balancer | Application Gateway v2 (1 fixed unit, auto-scale off) |
| Cheaper L4 alternative | — | Azure Load Balancer, Standard |
| 3 web servers, self-healing | EC2 + Auto Scaling group | Virtual Machine Scale Set, 3 × B2s (2 vCPU, 4 GiB) |
| Managed MySQL with snapshots | RDS for MySQL, db.t4g.medium | Azure Database for MySQL, Flexible Server, Standard_D2ds_v4 |
| Object storage for images | Amazon S3 Standard | Storage account, Blob Storage, Hot, LRS |
| Central backup with retention | AWS Backup | Backup vault (Azure Backup) for MySQL + storage |
| Outbound internet for private VMs | NAT Gateway | NAT Gateway |

## What the calculator confirmed

Two unit prices were read straight off the Azure Pricing Calculator (Central India, Linux), and
they replace the catalogue figures I had first assumed:

- `B2s` (2 vCPU, 4 GiB): **3 VMs × 730 h = $98.11/month** as priced by the calculator.
- `D2ds v4` (2 vCPU, 8 GiB): **$0.205/hour** → $149.65/month for the database instance.

![Azure Pricing Calculator, Virtual Machines configured for Central India](../../assets/week4/azure-calculator-vms.png)

## The estimate

| Line | Configuration | Unit price | Monthly |
|---|---|---|---|
| VMs | 3 × B2s × 730 h, Linux | calculator figure | $98.11 |
| VM disks | 3 × 32 GiB Standard SSD | $0.0480 / GiB-month | $4.61 |
| Application Gateway v2 | 1 fixed unit × 730 h | $0.2460 / h | $179.58 |
| MySQL Flexible Server | Standard_D2ds_v4 × 730 h | $0.2050 / h | $149.65 |
| MySQL storage | 100 GiB | $0.1150 / GiB-month | $11.50 |
| NAT Gateway | 2 × 730 h | $0.0450 / h | $65.70 |
| NAT data processed | 50 GB | $0.0450 / GB | $2.25 |
| Blob Storage Hot LRS | 20 GB + transactions | ~$0.0184 / GB | $0.85 |
| Azure Backup | 50 GB | ~$0.0250 / GB-month | $1.25 |
| Azure Monitor | 10 alerts + 5 GB logs | per-signal + ingestion | $4.00 |
| Bandwidth out | 50 GB (first 100 GB free) | $0.00 | $0.00 |
| **Total** | | | **≈ $518 / month** |

With **Azure Load Balancer Standard** (~$18.25/month) instead of Application Gateway, the total
drops to **≈ $357 / month** — but that is an L4 balancer, so it can do health checks on a TCP port
and cannot route on a URL path, which an e-commerce storefront will want eventually.

## Side by side

| | AWS ap-south-1 | Azure Central India |
|---|---|---|
| Compute (3 web servers) | $57.59 | $102.72 |
| Load balancing (L7) | $25.18 | $179.58 |
| Database | $84.78 | $161.15 |
| Egress path (NAT) | $84.56 | $67.95 |
| Storage, backup, monitoring | $8.50 | $6.10 |
| **Total** | **$265** | **$518 (or $357 with a basic balancer)** |

AWS comes out **around 49 % cheaper** for this exact shape. The gap is not spread evenly; it sits
in two lines:

1. **The managed load balancer.** Application Gateway v2 bills a fixed hourly unit plus capacity
   units, and that fixed unit is an order of magnitude over the ALB hourly charge at low traffic.
   Below roughly 10 LCU of steady traffic the AWS ALB is much cheaper; the Azure gateway starts
   to make sense when you need WAF, TLS re-encryption, or multi-site routing in the same box.
2. **The managed MySQL tier.** `db.t4g.medium` (2 vCPU, 4 GiB, Graviton) is about $0.0986/h;
   `Standard_D2ds_v4` (2 vCPU, 8 GiB) is $0.2050/h on the calculator. Some of that is real — twice the RAM —
   and a smaller Azure tier (Burstable B1s, $0.014/h) would land near $10/month if 4 GiB is not
   needed. An honest comparison has to say which tier is being bought.

Azure claws back on the egress path: NAT Gateway at $0.045/h is cheaper than AWS NAT at $0.056/h,
and the first 100 GB of internet egress is free, which kills the AWS $4.30 data-transfer line
outright.

## When Azure would win instead

- **An existing Microsoft estate.** If the shop already pays for Microsoft 365 and Entra ID, the
  identity integration, single sign-on and Azure Hybrid Benefit licensing are free savings AWS
  cannot match — Windows Server licences become a discount rather than a $0.046/h surcharge.
- **A committed three-year plan.** Both clouds discount 40–60 % for reserved capacity; Azure's
  savings plans apply more flexibly across VM families than EC2 Reserved Instances do.
- **Windows or SQL Server workloads.** This design does not have one; if the store ran on SQL
  Server, the AWS bill would grow by the licence and the comparison changes.

## What this comparison is not

- Not a benchmark. Both numbers are list prices and neither includes support plans (AWS Business:
  from $100/month or 10 % of usage; Azure: from $100/month), tax, or a domain.
- Not settled on region-specific discounts, spot pricing or enterprise agreements, any of which
  would move either column by tens of percent.
- Not a reason to run two clouds. Running both adds a network, an identity model and a second
  set of skills for a shop with two outlets.

## Build sheet for the Azure calculator

1. https://azure.microsoft.com/pricing/calculator → **Create estimate**.
2. Region **Central India** in each service panel (the calculator remembers the last region, so
   set it on the first service and check it on the rest).
3. Add, one at a time:
   **Virtual Machines** (Central India, Linux, B2s, 3 instances, 730 h) — the calculator shows
   $98.11 for this line alone, which is the screenshot above;
   **Application Gateway** (v2, 1 instance, 730 h, 1 CU);
   **Azure Database for MySQL** (Flexible Server,
   Standard_D2ds_v4, 100 GiB, 730 h), **Storage Accounts** (Blob Hot LRS, 20 GB, 200k reads,
   10k writes), **NAT Gateway** (2 gateways, 730 h, 50 GB processed), **Azure Backup** (50 GB),
   **Azure Monitor** (5 GB ingestion, 10 alert rules), **Bandwidth** (50 GB outbound).
4. **Export** the estimate and copy the share link.
