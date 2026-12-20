# Week 4 — Five ways to cut this bill

Every number below is measured against the ~$265/month estimate in
[cost-estimate.md](cost-estimate.md). Ordered by saving per hour of effort, not by how clever
the idea sounds.

---

## 1. Commit only to the floor, not to the peak — **save ≈ $40/month (15 %)**

The three web instances and the database run 730 hours a month whether or not anyone is shopping.
That is exactly the workload a commitment is for.

- **Compute Savings Plan, 1 year, no upfront** on 3 × t3.small: roughly 28 % off $52.12 → **$37.50**.
- **RDS Reserved Instance, 1 year, no upfront** on db.t4g.medium: roughly 35 % off $71.98 → **$46.79**.

Combined saving ≈ **$39.81/month, ~$478/year**.

The mistake to avoid is committing to the *maximum* capacity (9 instances). Commit to the
minimum you need every hour, let the extra 6 instances stay on-demand, and keep the flexibility
for a bad estimate. Never solve a sizing problem by signing a one-year contract.

---

## 2. Stop paying for something you already own — **save ≈ $42/month**

Two NAT gateways cost **$84.56/month** at 2 × $0.056/hour, and most of the traffic through them
is to S3, which does not need a NAT at all.

- **Add an S3 gateway endpoint** (free): image and backup traffic stops being NAT "data
  processed" at $0.056/GB. Small at 50 GB (~$2.80/month), serious at 500 GB (~$28/month).
- **Then consider one NAT for both AZs**: saves **$42.28/month**. The price is that losing
  ap-south-1a now breaks outbound internet for the whole VPC, not half of it. For a staging
  environment that is a fine trade; for production it is not.

Quick checks in the same spirit, worth a few dollars and ten minutes:

- Unattached Elastic IPs: $3.65/month each, and they are invisible on the bill summary.
- Old snapshots left behind by a manual restore: they bill forever until deleted.
- A load balancer in a test stack that nobody deleted: $17.45/month of pure waste.

---

## 3. Right-size the database before buying a bigger one — **save ≈ $42/month**

The database is 31 % of the bill for a catalogue that fits in a laptop.

- `db.t4g.medium` → `db.t4g.small`: **$71.98 → $35.99**.
- 100 GiB → 50 GiB gp3: **$12.80 → $6.40**.

Saving ≈ **$42.39/month**, and nothing about the architecture changes. Two rules that keep it
honest: gp3 is the right default (provisioned IOPS is $0.132 per IOPS-month and the storefront
will never use it), and storage autoscaling is a convenience that quietly turns a $6 line into a
$60 line when a log table grows unchecked.

Scale it back up the day the monitoring shows CPU above 70 % at weekday peak. Right-sizing is a
measurement, not a permanent decision.

---

## 4. Buy the same compute cheaper — **save ≈ $10–18/month**

Two levers on the web tier, both boring and both real:

- **Graviton (`t4g.small`) instead of `t3.small`**: roughly 20 % cheaper for a PHP or Node
  workload — $52.12 → $41.70, **saving $10.42/month**. It requires one rebuild of the AMI.
- **Spot for anything that is not the live storefront**: CI runners, image-resizing jobs, the
  nightly report. Spot is 60–70 % cheaper; the storefront itself should stay on on-demand.

The bigger version of this idea is architectural: keeping the instances at 60 % CPU costs about
$14/month in idle headroom. That headroom is worth buying *during* a sale and worth removing
afterwards — which is what target tracking already does, as long as the minimum is set to 2
rather than 3 outside peak season.

---

## 5. Turn things off, and put a fence around the account — **save 20–70 % on non-production**

The cheapest server is the one that is not running. For a development or demo stack:

- Schedule stop/start on **weeknights and weekends**: 10 hours × 22 working days = 220 hours
  instead of 730, so compute drops by **70 %** — from $52.12 to $15.66, and the database from
  $71.98 to $21.70.
- Apply the same schedule to the NAT gateways if the environment is only used during the day.
- **NAT/data charges do not stop** — nothing is running, so they mostly disappear with it.

Then the guardrails, which save money by preventing accidents rather than by optimising anything:

- **AWS Budgets** with an 80 % alert on $300/month and a 100 % alert on $350.
- Tag everything `Project=ShopEase` and check Cost Explorer monthly by tag.
- Turn on S3 lifecycle rules: abort incomplete multipart uploads after 7 days (those bytes bill
  as storage), and move assets older than 90 days to Intelligent-Tiering.

---

## Summary

| # | Action | Monthly saving | Effort | Risk if it goes wrong |
|---|---|---|---|---|
| 1 | 1-year Savings Plan / RDS Reserved on the floor | ≈ $40 | 10 min | Locked in if the design changes |
| 2 | S3 gateway endpoint, then one NAT | ≈ $42 | 30 min | Losing an AZ breaks all egress |
| 3 | db.t4g.small + 50 GiB gp3 | ≈ $42 | 20 min (brief downtime) | Throttling at peak |
| 4 | Graviton instances, Spot for batch | ≈ $10–18 | 2 h (rebuild AMI) | ARM compatibility of packages |
| 5 | Off-hours schedule for non-prod, budgets, lifecycle | 20–70 % of dev spend | 1 h | Forgetting to turn it back on |

Acting on 1–3 takes the monthly bill from **≈ $265 to ≈ $141** without removing anything from the
architecture. That is the point worth writing down for the report: **two thirds of a cloud bill
is usually pricing and sizing, not features.**

## The same levers on Azure

None of the five is an AWS trick; the equivalents are one-for-one:

| Measure | Azure equivalent |
|---|---|
| Commit to the floor | Reserved VM instances (1 or 3 year), Azure savings plan for compute |
| Stop paying twice for data paths | Private endpoints for Blob (keeps storage traffic off the NAT gateway) |
| Right-size before upgrading | Burstable B-series before D-series; check the real vCPU/RAM need first |
| Buy the same compute cheaper | Arm-based Dpsv5/ Epsv5 VMs, Spot VMs for batch and CI |
| Turn things off, set guardrails | Auto-shutdown schedules on dev VMs, Azure Cost Management budgets and alerts |

The arithmetic differs, the discipline does not: price the baseline you always need, commit only
to that, and keep everything above it flexible.
