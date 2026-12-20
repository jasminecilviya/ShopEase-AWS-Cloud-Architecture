# Week 4 — Monthly cost estimate

Budget for the Week 3 design, priced in **Asia Pacific (Mumbai) / ap-south-1** with the AWS
Pricing Calculator. Everything is monthly list price, on-demand, no commitments, USD, 730 hours
per month.

Priced in the AWS Pricing Calculator with the sheet at the bottom of this page. The share link
and the screenshot belong in `assets/week4/` once the estimate is saved — the steps below produce
both in about ten minutes.

The same workload priced on Azure, side by side: [cost-estimate-azure.md](cost-estimate-azure.md).

## Inputs the estimate is built on

| Assumption | Value | Where it comes from |
|---|---|---|
| Region | **ap-south-1 (Mumbai)** — India | latency to Indian shoppers; ap-south-2 (Hyderabad) is the second Indian region and prices within a few percent of Mumbai |
| Hours per month | 730 | 24 × 30.4 |
| Web instances | 3 × t3.small (2 vCPU, 2 GiB) | Auto Scaling group minimum |
| Instance storage | 20 GiB gp3 each | launch template |
| Load balancer | 1 Application Load Balancer, ~2 LCU | week 3 design, light but steady traffic |
| Database | db.t4g.medium, MySQL 8.0, Single-AZ, 100 GiB gp3 | week 3 decision D-04 |
| Object storage | 20 GB in S3 Standard, ~200k GET + 10k PUT per month | image catalogue for ~2,000 products |
| Backups | ~50 GB in the AWS Backup vault, 30-day retention | RDS snapshot + asset bucket copy |
| Network egress | 2 NAT gateways, ~50 GB processed; ~50 GB to the internet | one NAT per AZ, week 3 design |
| Monitoring | 10 CloudWatch alarms, 5 GB logs ingested | operations doc, alarm table |

## The estimate

| Line | Configuration | Unit price | Monthly |
|---|---|---|---|
| EC2 instances | 3 × t3.small × 730 h | $0.0238 / h | $52.12 |
| EC2 storage | 3 × 20 GiB gp3 | $0.0912 / GiB-month | $5.47 |
| Application Load Balancer | 1 × 730 h | $0.0239 / h | $17.45 |
| ALB capacity units | ~2 LCU × 730 h | $0.0053 / LCU-h | $7.74 |
| RDS instance | db.t4g.medium × 730 h | $0.0986 / h | $71.98 |
| RDS storage | 100 GiB gp3 | $0.1280 / GiB-month | $12.80 |
| NAT gateways | 2 × 730 h | $0.0560 / h | $81.76 |
| NAT data processing | 50 GB | $0.0560 / GB | $2.80 |
| S3 Standard | 20 GB + requests | ~$0.025 / GB + request charges | $1.10 |
| AWS Backup | 50 GB warm storage | $0.0500 / GB-month | $2.50 |
| CloudWatch | 10 alarms + 5 GB logs | $0.10 / alarm, ~$0.63 / GB | $4.15 |
| Route 53 | 1 hosted zone + queries | $0.50 / zone | $0.75 |
| Data transfer out | ~50 GB to the internet | ~$0.086 / GB | $4.30 |
| **Total** | | | **≈ $265 / month** |

Annualised: **≈ $3,180 / year**. Daily: ≈ $8.83.

## Where the money actually goes

```
NAT gateways      31.9%   $84.56
RDS               32.0%   $84.78
EC2               21.7%   $57.59
ALB                9.5%   $25.18
Everything else     4.8%   $12.80
```

Two things dominate the bill and neither is the thing a first design worries about: the database
and the NAT gateways are ~64 % of the total, while the web tier — the part that scales — is a
fifth. That shapes the next document: the cheapest wins are in the database, the egress path and
commitments, not in squeezing instance count.

## What the estimate leaves out

- **Domain name** (~$12/year at a registrar, not an AWS charge).
- **Support plan** — a Business plan is $100/month minimum or 10 % of usage, which would nearly
  double this bill. Not needed for a project.
- **CloudFront, WAF, EFS, ElastiCache** — not part of the Week 3 service set.
- **Load test traffic** — a 500-user Locust run adds pennies here, but it also proves where the
  real ceiling is. The number above is for steady demo traffic.

## Sensitivity

| Scenario | Change | New monthly |
|---|---|---|
| Steady state (the table above) | — | $269 |
| Sale day: fleet scales to 9 instances for 8 h | +6 instances + LCU | +$2.10 (only the hours used) |
| Database becomes Multi-AZ | second instance + standby storage | +$85 |
| Egress doubles to 100 GB | +50 GB data transfer | +$4.30 |

The last two lines are the lesson: **scaling EC2 is cheap and reversible; duplicating the
database is expensive and permanent.** That is why the Week 3 design keeps the database
Single-AZ until something real depends on it.

## How the estimate was built in the calculator

1. calculator.aws → **Create estimate**, name `ShopEase — Week 3 architecture`.
2. Region set to **Asia Pacific (Mumbai)** on every service — the calculator defaults to
   N. Virginia and quietly prices the wrong region otherwise.
3. Services added in this order: EC2, Elastic Load Balancing, RDS, S3, NAT Gateway, AWS Backup,
   CloudWatch, Data Transfer.
4. For each service the values in the *Inputs* table above were entered; quantities use
   "730 hours" or "per month" as the calculator labels them.
5. **Share** → agree to the public-server notice → copy the public link (paste it above).

Prices move. The link is the authority; this table is the arithmetic behind it, written out so
the numbers can be checked line by line.
