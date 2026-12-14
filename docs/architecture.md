# Architecture

The diagram is one page: customers outside AWS, everything else inside the AWS Cloud boundary,
three load-balanced instances in an Auto Scaling group, a relational database, an object bucket
and a backup vault. This document explains what each part is configured to do and why the parts
are arranged in this order.

## Network layout

| Subnet | AZ | CIDR | Contents | Route out |
|---|---|---|---|---|
| public-a | ap-south-1a | 10.20.0.0/24 | ALB node | Internet Gateway |
| public-b | ap-south-1b | 10.20.1.0/24 | ALB node | Internet Gateway |
| private-app-a | ap-south-1a | 10.20.10.0/24 | EC2 instances | NAT Gateway in public-a |
| private-app-b | ap-south-1b | 10.20.11.0/24 | EC2 instances | NAT Gateway in public-b |
| private-db-a | ap-south-1a | 10.20.20.0/24 | RDS primary | none |

Two Availability Zones are enough to survive the loss of one and keep the assignment inside a
sane budget. Nothing in the private subnets has a public IP; the instances reach the package
mirrors and the AWS APIs through the NAT gateways, and the database subnet has no route to the
internet at all. S3 and AWS Backup are regional services, so they have no subnet of their own.

## Tier configuration

### Edge — Application Load Balancer

- Internet-facing, both public subnets, one security group allowing 443 and 80 from `0.0.0.0/0`.
- Listener 443 with an ACM certificate for `shopease.example.com`; listener 80 answers with a
  permanent redirect to 443. No plaintext application traffic.
- Target group `shopease-app-tg`, protocol HTTP, port 80, health check `GET /health` expecting
  200, interval 15 s, timeout 5 s, healthy threshold 2, unhealthy threshold 3.
- Deregistration delay 30 s so a terminating instance finishes its in-flight requests.
- Idle timeout 60 s, cross-zone load balancing left on (the default).
- Access logs to S3, one file per hour, kept 30 days. Without them an incident review has
  nothing to read.

### Compute — EC2 in an Auto Scaling group

- Launch template from the latest Amazon Linux 2023 AMI, `t3.small` (2 vCPU, 2 GiB), 20 GiB gp3.
- User data installs the web server and the application package and pulls configuration from
  SSM Parameter Store; no credentials are baked into the image.
- Instance role: `s3:GetObject` and `s3:PutObject` on the assets bucket prefix only, plus
  `ssm:GetParameter` on the application parameters. No long-lived access keys anywhere.
- Group: min 3, desired 3, max 9, spread over both private app subnets. Instances are replaced,
  not repaired — a failing instance is terminated and a new one is built from the template.
- Scaling policies:
  - Target tracking on average CPU at 60 %, warmup 300 s. 60 % leaves room for a traffic spike
    between two scaling actions.
  - Target tracking on `ALBRequestCountPerTarget` at 800 requests per minute per instance. CPU
    alone lags behind a request flood; request count leads it.
- Cooldown 300 s on scale-in to avoid flapping. Scale-out has no cooldown.

### Data — Amazon RDS for MySQL

- MySQL 8.0, `db.t4g.medium`, 100 GiB gp3, Single-AZ.

  Multi-AZ would give a 60–120 s failover, at roughly double the instance cost. For a project
  where the database holds demo data, the cheaper single-AZ instance plus tested restores is the
  better trade. The production note in [decisions.md](decisions.md) records what to change if
  the store starts taking real orders.
- Private DB subnet group across the two DB subnets, public access disabled.
- Parameter group: `utf8mb4` charset, `slow_query_log` on, threshold 2 s.
- Automatic minor version upgrades deferred to the maintenance window (Sunday 02:00–03:00 IST).
- Automated backups disabled in favour of the AWS Backup plan below, so one place owns retention
  and there is no second copy quietly expiring.

### Storage — Amazon S3

- Bucket `shopease-assets-<account-id>-ap-south-1`, private, Block Public Access fully on.
- Versioning on, default encryption SSE-S3.
- Layout: `products/<product-id>/<image>`, `invoices/<year>/<order-id>.pdf`.
- Lifecycle: incomplete multipart uploads aborted after 7 days; invoice objects move to
  Intelligent-Tiering after 90 days.
- The browser never gets direct bucket access. The application signs a GET URL valid for
  15 minutes for each image it renders; the bucket policy has no public statement at all.
- CORS allows `GET` from the storefront origin only.

### Protection — AWS Backup

- Backup vault `shopease-vault` in the same Region; vault lock not enabled for the project
  (it would block the teardown step in the operations doc).
- Backup plan `shopease-daily`:
  - Rule "daily-db": RDS, 02:00 IST, retention 30 days, cold storage after 7.
  - Rule "daily-assets": S3, 02:30 IST, retention 30 days.
- Restore test once per term: restore the RDS snapshot into a temporary instance, run a row
  count, delete the instance. A backup nobody has restored is a guess, not a backup.

## Request lifecycle

| Step | What happens | Failure behaviour |
|---|---|---|
| 1 | DNS resolves `shopease.example.com` to the ALB | DNS TTL 60 s; a dead ALB IP is replaced by Route 53 health check if a second ALB exists — out of scope here |
| 2 | TLS handshake terminates on the ALB | Certificate renewal is ACM-automatic |
| 3 | ALB chooses a target from the healthy set | An instance that fails two health checks leaves rotation in ~30 s |
| 4 | Instance serves HTML/CSS/JS and signs image URLs | If S3 signing fails, the page still renders without images |
| 5 | Browser fetches images from S3 over HTTPS | Images are cached by the browser for 24 h |
| 6 | Cart, order and payment state go to RDS over 3306 | Connection pool with retry; a failed transaction returns a 503 page, not a 500 |
| 7 | Nightly, AWS Backup reads RDS and S3 into the vault | The morning alarm on `BackupJobStatus` turns red |

## Failure analysis

| Event | Effect | Recovery |
|---|---|---|
| One EC2 instance dies | ALB removes it after 2 failed checks; group launches a replacement | Self-healing, no operator action, ~3 min |
| One Availability Zone fails | Instances in the other AZ carry the traffic; ALB nodes drop out of DNS | Target tracking adds instances up to 9 |
| Traffic spike (sale) | CPU and request count rise together | Scale-out to 9 instances within ~5 min |
| Database instance fails (Single-AZ) | Writes and reads fail | Restore last snapshot: RPO up to 24 h, RTO ~25 min |
| Corrupt write / bad migration | Bad data in the database | Point-in-time restore is not configured — this is the known cost of dropping automated backups in favour of AWS Backup. Recorded as a risk below |
| Asset deleted by mistake | Image 404 | S3 versioning: restore the previous version |
| Region-wide outage | Everything down | Accepted; multi-Region is out of scope |

Known risk carried on purpose: with automated backups off, recovery granularity is the daily
snapshot. If point-in-time restore matters, turn on automated backups with a 7-day window and
let AWS Backup keep the long-term copies. Both can coexist safely.

## Capacity arithmetic

Model: a page render costs about 30 ms of CPU on one `t3.small` vCPU, the application uses one
worker per request, and we keep the fleet under 60 % average CPU.

```
per instance : 1 vCPU usable * 1000 ms/s / 30 ms per request = ~33 req/s at 100 %
at 60 % CPU  : ~20 req/s per instance
fleet of 3   : ~60 req/s steady
fleet of 9   : ~180 req/s at the ceiling
```

60 req/s is roughly 3,600 requests per minute — a comfortable ceiling for a few hundred
concurrent shoppers, with the sale-day burst absorbed by scaling to 9. These are arithmetic
estimates, not benchmark numbers; the first real load test should replace this table.

## What is deliberately absent

- **CloudFront.** The brief fixes the service set, and S3 pre-signed URLs are enough at this
  scale. A CDN is the first thing to add when image latency matters.
- **WAF.** No public input beyond the storefront forms; bot protection is a later stage.
- **Multi-Region.** Doubles cost and operational surface for a single-Region assignment.
- **A read replica.** The catalogue is small and read-heavy in bursts; caching in the app beats a
  replica at this size.
