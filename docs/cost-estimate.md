# Week 4 — Monthly cost estimate

Budget for the Week 3 design, priced in **Asia Pacific (Mumbai) / ap-south-1** in the AWS Pricing
Calculator. Everything is monthly list price, on-demand, no commitments, USD, 730 hours per month.

**The estimate lives in the calculator, not in this file:**
<https://calculator.aws/#/estimate?id=bba45fbf4c2698ea89fc6391e77386fdfb179efc>

| | |
|---|---|
| Upfront cost | $0.00 |
| **Monthly cost** | **$263.72** |
| Total, 12 months | $3,164.64 |
| Estimate date | 20 December 2026 |
| Region | Asia Pacific (Mumbai), ap-south-1 |
| Services priced | 6, in 5 groups |

The same workload priced on Azure, side by side: [cost-estimate-azure.md](cost-estimate-azure.md).

## Inputs the estimate is built on

| Assumption | Value | Where it comes from |
|---|---|---|
| Region | **ap-south-1 (Mumbai)** — India | latency to Indian shoppers; ap-south-2 (Hyderabad) is the second Indian region and prices within a few percent of Mumbai |
| Hours per month | 730 | 24 × 30.4 |
| Web instances | 3 × t3.small (2 vCPU, 2 GiB), Linux, shared tenancy, on-demand | Auto Scaling group minimum |
| Instance storage | 20 GiB gp3 each (60 GiB total) | launch template |
| Load balancer | 1 Application Load Balancer, 5 GB/hour processed | Week 3 design, light but steady traffic |
| Database | db.t4g.medium, MySQL 8.0, Single-AZ, 100 GiB gp3 | Week 3 decision D-04 |
| Object storage | 20 GB in S3 Standard, 200k GET + 10k PUT per month | image catalogue for ~2,000 products |
| Network egress | 2 NAT gateways, 50 GB processed; 50 GB to the internet | one NAT per AZ, Week 3 design |

## What the calculator returns

The calculator groups services, so the bill reads as five lines rather than a dozen:

| Group | Service and configuration | Monthly |
|---|---|---|
| Compute | Amazon EC2 — 3 × t3.small, Linux, on-demand, 730 h, 20 GB gp3 each | **$49.06** |
| Edge | Elastic Load Balancing — 1 Application Load Balancer, 730 h, 5 GB/h processed | **$46.65** |
| Data | Amazon RDS for MySQL — db.t4g.medium, MySQL 8.0, Single-AZ, 100 GiB gp3, 730 h | **$74.42** |
| Storage | Amazon S3 Standard — 20 GB, 10k PUT + 200k GET | **$0.63** |
| Network | Amazon VPC NAT gateways (2, 50 GB processed) + AWS Data Transfer (50 GB outbound) | **$92.96** |
| **Total** | | **$263.72** |

Annualised: **$3,164.64**. Daily: **$8.68**.

### The screenshots

| | |
|---|---|
| ![Estimate summary: 263.72 USD per month, 3,164.64 USD over 12 months, with the five group subtotals](../assets/week4/aws-01-estimate-summary.png) | ![Amazon EC2 line, Asia Pacific (Mumbai), 49.06 USD per month](../assets/week4/aws-02-ec2.png) |
| **Summary** — the total and the five group subtotals | **Compute** — 3 × t3.small in Mumbai, $49.06 |
| ![Elastic Load Balancing line, Application Load Balancer in Mumbai](../assets/week4/aws-03-load-balancer.png) | ![Amazon RDS for MySQL line, db.t4g.medium in Mumbai, 74.42 USD per month](../assets/week4/aws-04-rds-mysql.png) |
| **Edge** — one Application Load Balancer | **Data** — db.t4g.medium MySQL, $74.42 |
| ![Amazon S3 Standard line, 20 GB in Mumbai](../assets/week4/aws-05-s3.png) | ![NAT gateway and data transfer lines, 92.96 USD for the group](../assets/week4/aws-06-network.png) |
| **Storage** — 20 GB S3 Standard | **Network** — 2 NAT gateways + 50 GB egress, $92.96 |

One reading note, visible in the screenshots: the shared read-only view renders the *per-service*
monthly column as `0.00 USD` for the two grouped services (Elastic Load Balancing and the VPC/NAT
gateway) while still counting their cost in the group subtotal. The Edge group totals $46.65 and
the Network group $92.96; those are the numbers to add up.

## Where the money actually goes

```
Network  (2 NAT gateways + egress)   35.2%   $92.96
Data     (RDS MySQL)                 28.2%   $74.42
Compute  (3 × t3.small + disks)      18.6%   $49.06
Edge     (Application Load Balancer) 17.7%   $46.65
Storage  (S3 Standard)                0.2%   $ 0.63
```

Two things dominate the bill and neither is the thing a first design worries about: the egress
path and the database are ~63 % of the total, while the web tier — the part that scales — is under
a fifth. That shapes the next document: the cheapest wins are in the egress path, the database and
commitments, not in squeezing instance count.

## What the estimate leaves out

- **AWS Backup** (≈ 50 GB of snapshots, 30-day retention) — the calculator's field set for the
  Backup service no longer resolves through the API used to build this estimate, so it is not one
  of the six services. Using the list price for warm storage (≈ $0.05/GB-month) that is
  **≈ $2.50/month**, which would take the total to ≈ $266.
- **CloudWatch** — 10 alarms and 5 GB of logs ≈ **$4.15/month**, likewise not in the estimate.
  Alarms are $0.10 each after the first ten free; ingestion is ~$0.63/GB.
- **Route 53** — 1 hosted zone, $0.50/month plus pennies of queries.
- **Domain name** — ~$12/year at a registrar, not an AWS charge.
- **Support plan** — a Business plan is $100/month minimum or 10 % of usage, which would nearly
  double this bill. Not needed for a project.
- **CloudFront, WAF, EFS, ElastiCache** — not part of the Week 3 service set.
- **Load test traffic** — a 500-user Locust run adds pennies here, but it also proves where the
  real ceiling is. The number above is for steady demo traffic.

Add the three small lines above and the honest working budget is **≈ $271/month**; the calculator
total is the part that has been checked against AWS's own pricer.

## Sensitivity

| Scenario | Change | New monthly |
|---|---|---|
| Steady state (the estimate above) | — | $263.72 |
| Sale day: fleet scales to 9 instances for 8 h | +6 t3.small for ~10 h | +$1.50 |
| Database becomes Multi-AZ | second db.t4g.medium + standby storage | +$74 |
| Egress doubles to 100 GB | +50 GB data transfer | +$5.60 |
| One NAT gateway instead of two | −1 × 730 h | −$43.68 |

The middle lines are the lesson: **scaling EC2 is cheap and reversible; duplicating the database is
expensive and permanent; and the NAT gateways cost more than the servers they serve.** That is why
the Week 3 design keeps the database Single-AZ until something real depends on it.

## How the estimate was built

1. calculator.aws → **Create estimate**, named `ShopEase — Week 4 (Mumbai, ap-south-1)`.
2. Region set to **Asia Pacific (Mumbai)** on every service — the calculator defaults to N. Virginia
   and quietly prices the wrong region otherwise.
3. Six services added, each in its own group so the bill reads by role: EC2, Elastic Load
   Balancing, RDS for MySQL, S3, VPC NAT gateway, AWS Data Transfer.
4. Values from the *Inputs* table entered; quantities use "730 hours" or "per month" as the
   calculator labels them.
5. **Export / Share** → the link at the top of this page. It opens read-only, which is why the
   screenshots show a banner saying so.

Prices move; the link is the authority. The tables here are the arithmetic behind it, written out
so the numbers can be checked line by line.
