# Week 4 — Five ways to cut this bill

Every number below is measured against the **$263.72/month** estimate in
[cost-estimate.md](cost-estimate.md), and only against lines that estimate actually contains.
Ordered by saving per hour of effort, not by how clever the idea sounds.

The five lines the calculator returned, and the split inside them, so the arithmetic below can be
checked:

| Line | Monthly | Inside it |
|---|---|---|
| Compute (3 × t3.small + 60 GiB gp3) | $49.06 | ≈ $43.60 of instance hours + $5.47 of EBS |
| Edge (Application Load Balancer) | $46.65 | 730 h of ALB + capacity units |
| Data (db.t4g.medium + 100 GiB gp3) | $74.42 | ≈ $61.62 of instance hours + $12.80 of storage |
| Storage (S3 Standard, 20 GB) | $0.63 | storage + requests |
| Network (2 NAT gateways + 50 GB out) | $92.96 | ≈ $87.36 of NAT hours + $5.60 of egress |

---

## 1. Commit only to the floor, not to the peak — **save ≈ $34/month (13 %)**

The three web instances and the database run 730 hours a month whether or not anyone is shopping.
That is exactly the workload a commitment is for.

- **Compute Savings Plan, 1 year, no upfront**, on the instance hours only — roughly 28 % off
  $43.60 → save **$12.21**.
- **RDS Reserved Instance, 1 year, no upfront** on db.t4g.medium — roughly 35 % off $61.62 →
  save **$21.57**.

Combined ≈ **$33.78/month, ~$405/year**. Storage is not discounted by either plan; that is why the
saving is a bit under a fifth of the compute and database lines rather than a third of the bill.

The mistake to avoid is committing to the *maximum* capacity (9 instances on a sale day). Commit to
the minimum you need every hour, let the extra six stay on-demand, and keep the flexibility for a
bad estimate. Never solve a sizing problem by signing a one-year contract.

---

## 2. Stop paying for a data path you do not need — **save ≈ $47/month**

Two NAT gateways are **$87.36/month** of the $92.96 Network line, and most of the traffic through
them is to S3, which does not need a NAT at all.

- **Add an S3 gateway endpoint** (free): image and backup traffic stops being NAT "data processed"
  at $0.0598/GB. Small at 50 GB (~$2.99/month), serious at 500 GB (~$30/month).
- **Then run one NAT for both AZs**: saves **$43.68/month**. The price is that losing ap-south-1a
  now breaks outbound internet for the whole VPC, not half of it. For staging that is a fine trade;
  for production it is not.

Quick checks in the same spirit, worth a few dollars and ten minutes:

- Unattached Elastic IPs: $3.65/month each, and they are invisible on the bill summary.
- Old snapshots left behind by a manual restore: they bill forever until deleted.
- A load balancer in a test stack nobody deleted: $46.65/month of pure waste — the single most
  expensive thing to forget in this design.

---

## 3. Right-size the database before buying a bigger one — **save ≈ $37/month**

The database is 28 % of the bill for a catalogue that fits in a laptop.

- `db.t4g.medium` → `db.t4g.small`: instance hours **$61.62 → $30.81**.
- 100 GiB → 50 GiB gp3: **$12.80 → $6.40**.

Saving ≈ **$37.21/month**, and nothing about the architecture changes. Two rules that keep it
honest: gp3 is the right default (provisioned IOPS is $0.132 per IOPS-month and the storefront will
never use it), and storage autoscaling is a convenience that quietly turns a $6 line into a $60 line
when a log table grows unchecked.

Scale it back up the day monitoring shows CPU above 70 % at weekday peak. Right-sizing is a
measurement, not a permanent decision.

---

## 4. Buy the same compute cheaper — **save ≈ $9–18/month**

Two levers on the web tier, both boring and both real:

- **Graviton (`t4g.small`) instead of `t3.small`**: roughly 20 % cheaper for a PHP or Node
  workload — $43.60 → $34.88, **saving $8.72/month**. It requires one rebuild of the AMI.
- **Spot for anything that is not the live storefront**: CI runners, image-resizing jobs, the nightly
  report. Spot is 60–70 % cheaper; the storefront itself stays on on-demand.

The bigger version of this idea is architectural: keeping the instances at 60 % CPU costs about
$14/month in idle headroom. That headroom is worth buying *during* a sale and worth removing
afterwards — which is what target tracking already does, as long as the minimum is set to 2 rather
than 3 outside peak season.

---

## 5. Turn things off, and put a fence around the account — **save 20–70 % on non-production**

The cheapest server is the one that is not running. For a development or demo stack:

- Schedule stop/start on **weeknights and weekends**: 10 hours × 22 working days = 220 hours
  instead of 730, so compute drops by **70 %** — from $43.60 to $13.08 — and the database from
  $61.62 to $18.49.
- Apply the same schedule to the NAT gateways if the environment is only used during the day.
- **Storage keeps billing** while everything is off, but gp3 and S3 are $18/month of the total, so
  the saving is still about **$74/month** on the two big lines.

Then the guardrails, which save money by preventing accidents rather than by optimising anything:

- **AWS Budgets** with an 80 % alert on $300/month and a 100 % alert on $350.
- Tag everything `Project=ShopEase` and check Cost Explorer monthly by tag.
- Turn on S3 lifecycle rules: abort incomplete multipart uploads after 7 days (those bytes bill as
  storage), and move assets older than 90 days to Intelligent-Tiering.

---

## Summary

| # | Action | Monthly saving | Effort | Risk if it goes wrong |
|---|---|---|---|---|
| 1 | 1-year Savings Plan / RDS Reserved on the floor | ≈ $34 | 10 min | Locked in if the design changes |
| 2 | S3 gateway endpoint, then one NAT | ≈ $47 | 30 min | Losing an AZ breaks all egress |
| 3 | db.t4g.small + 50 GiB gp3 | ≈ $37 | 20 min (brief downtime) | Throttling at peak |
| 4 | Graviton instances, Spot for batch | ≈ $9–18 | 2 h (rebuild AMI) | ARM compatibility of packages |
| 5 | Off-hours schedule for non-prod, budgets, lifecycle | 20–70 % of dev spend | 1 h | Forgetting to turn it back on |

Acting on 1–3 takes the bill from **$263.72 to ≈ $146/month** — a 45 % cut — without removing
anything from the architecture:

```
$263.72
− $33.78   commitments on the floor
− $46.67   one NAT gateway + S3 gateway endpoint
− $37.21   db.t4g.small, 50 GiB
= $146.06
```

That is the point worth writing down for the report: **two thirds of a cloud bill is usually
pricing and sizing, not features.**

## The same levers on Azure

None of the five is an AWS trick; the equivalents are one-for-one:

| Measure | Azure equivalent |
|---|---|
| Commit to the floor | Reserved VM instances (1 or 3 year), Azure savings plan for compute |
| Stop paying twice for data paths | Private endpoints for Blob (keeps storage traffic off the NAT gateway) |
| Right-size before upgrading | Burstable B-series before D-series; check the real vCPU/RAM need first |
| Buy the same compute cheaper | Arm-based Dpsv5/Epsv5 VMs, Spot VMs for batch and CI |
| Turn things off, set guardrails | Auto-shutdown schedules on dev VMs, Azure Cost Management budgets and alerts |

On the Azure estimate the same discipline is worth more, because the two lines that make it
expensive are exactly the ones with cheaper tiers: dropping Application Gateway Standard v2 for
Azure Load Balancer Standard removes **$192/month** in one move, and moving MySQL from D2ds v4 to a
Burstable B-series server removes another **$150/month**. See
[cost-estimate-azure.md](cost-estimate-azure.md) for the arithmetic.

The discipline does not change: price the baseline you always need, commit only to that, and keep
everything above it flexible.
