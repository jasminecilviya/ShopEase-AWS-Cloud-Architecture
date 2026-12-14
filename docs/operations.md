# Operations

What it takes to build this, what watches it, what it costs and how to take it down again.
Written for a person with console access and no prior knowledge of this repository.

## Build order

The order matters: security groups refer to each other by ID, and the RDS instance needs its
subnet group before it will start.

1. **VPC** `10.20.0.0/16` with the five subnets from
   [architecture.md](architecture.md#network-layout), an internet gateway and the two NAT
   gateways.
2. **Security groups** `sg-alb`, `sg-app`, `sg-db` — rules in the matrix below. Create all three
   empty first, then add rules, so the circular reference between `sg-alb` and `sg-app` resolves.
3. **S3 bucket** with Block Public Access, versioning and the lifecycle rule. Note the bucket
   name; it goes into the application parameters.
4. **RDS** subnet group, parameter group, instance. Wait for `available` before continuing.
5. **IAM** instance role and profile: S3 object access on the assets prefix, `ssm:GetParameter`,
   and the SSM core policy for session access without SSH.
6. **Launch template** with the AMI, `t3.small`, the instance profile, the user-data script and
   `sg-app`.
7. **Target group** and health check, then the **ALB** with both public subnets, `sg-alb`, the
   443 listener (ACM certificate) and the 80 redirect.
8. **Auto Scaling group** attached to the target group, in the two private app subnets, min 3 /
   desired 3 / max 9, with the two target-tracking policies.
9. **AWS Backup** vault, plan and the resource selection for the RDS instance ARN and the bucket
   ARN.

Certificate issuance needs the domain to point at the ALB first. On a fresh account without a
domain, run the listener on 80 only while building, then add 443 at the end.

## Security groups

| Group | Inbound | Source | Outbound |
|---|---|---|---|
| sg-alb | 443, 80 | 0.0.0.0/0 | 80 → sg-app |
| sg-app | 80 | sg-alb | 3306 → sg-db; 443 → 0.0.0.0/0 (S3, SSM, NAT); 53 → VPC resolver |
| sg-db | 3306 | sg-app | none |

No group allows SSH from the internet. Administrative access to an instance goes through
SSM Session Manager, which is why the instance role carries the SSM core policy.

## Alarms

Every alarm below sends to one SNS topic with an email subscription. Names are what the console
shows, so they can be created by hand without translating anything.

| Alarm | Metric | Threshold | Periods |
|---|---|---|---|
| alb-latency-p90 | `TargetResponseTime` p90 | > 1 s | 2 × 5 min |
| alb-5xx-rate | `HTTPCode_Target_5XX_Count` | > 1 % of requests | 2 × 5 min |
| alb-unhealthy-hosts | `UnHealthyHostCount` | ≥ 1 | 2 × 2 min |
| asg-below-minimum | `GroupInServiceInstances` | < 3 | 2 × 2 min |
| asg-at-maximum | `GroupDesiredCapacity` | ≥ 9 | 1 × 5 min |
| rds-cpu | `CPUUtilization` | > 80 % | 2 × 5 min |
| rds-storage | `FreeStorageSpace` | < 15 GB | 1 × 10 min |
| rds-connections | `DatabaseConnections` | > 80 % of `max_connections` | 1 × 5 min |
| backup-job-failed | `NumberOfBackupJobsFailed` | ≥ 1 | 1 × 1 h |
| s3-4xx-spike | `4xxErrors` on the bucket | > 1000 / 5 min | 1 × 5 min |

`asg-at-maximum` is the quiet one that matters: if it fires, the next traffic increase has no
headroom left and someone has to decide whether the ceiling should move.

## Restore drill

Run this once a term, not only when something breaks.

1. Find the newest recovery point for the RDS resource in the backup vault.
2. Restore it to a new instance named `shopease-restore-test`, same parameter group, no public
   access.
3. Connect from a bastion or a Session Manager shell and run a row count on two tables and a
   `SELECT MAX(created_at)` on `orders`.
4. Compare the timestamp with the backup window: the difference is the real RPO.
5. Delete `shopease-restore-test`. Note the elapsed time in the run log — that is the RTO you
   can honestly quote.

## Cost estimate

List prices for `ap-south-1` (Mumbai), December 2026, in USD per month, assuming 730 hours.
The AWS Pricing Calculator is the authority; this table exists to show which line items dominate.

| Item | Configuration | Approx. monthly |
|---|---|---|
| Application Load Balancer | 1 ALB + ~2 LCU | 25 – 30 |
| EC2 | 3 × t3.small, on-demand | 45 – 55 |
| NAT Gateway | 2 × NAT + ~50 GB processed | 90 – 100 |
| RDS | db.t4g.medium, Single-AZ, 100 GiB gp3 | 70 – 80 |
| S3 | 20 GB + requests | 1 – 2 |
| AWS Backup | ~50 GB warm, 30 days | 2 – 3 |
| CloudWatch | 10 alarms, 5 GB logs | 3 – 5 |
| Route 53 | 1 hosted zone + queries | 1 |
| Data transfer out | ~50 GB to the internet | 4 – 5 |
| **Total** | | **≈ 240 – 280** |

Two lines carry most of the bill: the NAT gateways and the database. A classroom deployment can
run the same design for roughly $150 by keeping one NAT gateway (accepting that a zone failure
breaks egress for half the fleet) and dropping to `db.t4g.small` with 50 GiB.

## Risks

| Risk | Impact | Mitigation in place | What to change |
|---|---|---|---|
| Database is Single-AZ | ~25 min of downtime while a restore runs | Daily snapshot, documented restore drill | Multi-AZ once orders are real |
| No point-in-time restore | Up to 24 h of data loss on a corrupt write | Nightly snapshot only | Turn on RDS automated backups with a 7-day window; AWS Backup keeps the long-term copies |
| One NAT per AZ, no failover route | Losing an AZ breaks egress for its private subnet | Instances reseed their NAT via DHCP lease renewal | Add a route-table failover or one NAT in a third AZ |
| Single Region | A regional outage takes the store down | None | Out of scope for this assignment |
| Images depend on S3 signing | A signing failure leaves the page imageless | Page renders without images | Add CloudFront with an origin access control |
| No WAF | Form abuse and scraping go unthrottled | None | AWS WAF on the ALB, rate rule first |

## Teardown

Reverse the build order; three dependencies bite if they are skipped.

1. Delete the Auto Scaling group first, otherwise it replaces the instances you just terminated.
2. Empty the S3 bucket (all versions, including delete markers) before deleting it.
3. Delete the RDS instance **without** a final snapshot only if the vault copy has been verified.
4. Delete the backup vault only after confirming retention is not needed — with vault lock off,
   the recovery points must be deleted before the vault.
5. Delete the NAT gateways before the VPC; an elastic IP left attached keeps billing.
