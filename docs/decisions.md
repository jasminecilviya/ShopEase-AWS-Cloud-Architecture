# Decisions

Each entry records what was chosen, what was rejected and what the choice costs. The rejected
options are here on purpose: a design is only understandable next to the alternatives it beat.

---

## D-01 — Application Load Balancer as the only entry point

**Context.** The storefront needs one hostname, TLS, and a way to spread traffic over a fleet
that changes size.

**Decision.** An internet-facing ALB terminating TLS on 443, with 80 redirected.

**Rejected.** (a) Network Load Balancer — passes TCP through, so TLS would run on each instance,
and connection-level routing gives no health check on `/health`. (b) A public IP on each instance
with round-robin DNS — no health checking, and a terminated instance keeps receiving traffic
until the TTL expires.

**Consequence.** One more component to pay for (roughly $20–30 a month) and one more hop of
latency, in exchange for health-checked routing and a single certificate to manage.

---

## D-02 — Auto Scaling group of EC2 instances, not a container service

**Context.** The assignment fixes EC2 + Auto Scaling as the compute layer.

**Decision.** A launch template plus an Auto Scaling group across two private subnets, min 3,
max 9, driven by CPU and request-count target tracking.

**Rejected.** ECS on Fargate (no instances to patch, but it is outside the stated service set and
adds a control plane to explain) and Elastic Beanstalk (it would hide the group the assignment
asks to show).

**Consequence.** The team owns the AMI: patching, the user-data script and the health endpoint are
our problem. In exchange the architecture matches the brief and scaling behaviour is visible.

---

## D-03 — Scale on two metrics, not one

**Context.** Target tracking on CPU alone reacts after the queue has already formed.

**Decision.** Keep CPU at 60 % *and* add `ALBRequestCountPerTarget` at 800/min per instance.

**Consequence.** Two policies can both fire; the group takes the larger result, so the ceiling is
reached a little earlier. That is the intended behaviour — during a sale, latency matters more
than the bill for ten extra minutes.

---

## D-04 — RDS MySQL, Single-AZ, in its own subnet

**Context.** Orders and payment state need transactions and a schema.

**Decision.** `db.t4g.medium`, MySQL 8.0, Single-AZ, private subnet, access limited to the
application security group on 3306.

**Rejected.** Multi-AZ (failover in ~60 s at roughly double the cost — worth it once the store
takes real money, not for demo data); Aurora MySQL (better failover and storage, but about three
times the cost at this size and not in the brief's service list).

**Consequence.** A database failure means a restore, not a failover. RPO is the last nightly
snapshot. This is the largest accepted risk in the design and it is repeated in
[operations.md](operations.md#risks).

---

## D-05 — AWS Backup instead of RDS automated backups

**Context.** The brief asks for AWS Backup; RDS can also take its own automated backups.

**Decision.** One backup plan for both RDS and S3, retention 30 days, one vault.

**Rejected.** RDS automated backups with a 7-day window, and hand-rolled `mysqldump` to S3 on a
cron. The dump approach is cheapest to read but has no schedule guarantee, no vault and no job
history.

**Consequence.** Recovery granularity is the daily snapshot rather than 5-minute point-in-time.
Both mechanisms can run together; see the risk note in [operations.md](operations.md#risks).

---

## D-06 — Private S3 with pre-signed URLs, not a public bucket

**Context.** Product images have to reach the browser.

**Decision.** Block Public Access on, versioning on, and short-lived pre-signed GET URLs signed by
the application.

**Rejected.** A public-read bucket policy — simple, but it lets anyone enumerate and hotlink
assets, and it cannot be undone quietly once a catalogue is scraped.

**Consequence.** Image URLs expire after 15 minutes, so cached HTML with old URLs returns 403.
The application re-signs on every render, and the browser caches the image itself for 24 hours.

---

## D-07 — Two Availability Zones, not three

**Context.** Zone count trades cost against blast radius.

**Decision.** Two AZs for the ALB, the app subnet pair and the DB subnet group.

**Consequence.** Survives the loss of one zone. Two rather than three keeps the NAT gateway bill
at two instead of three; a third AZ would leave the same single-AZ database as the real
bottleneck, so the extra money would not buy much.

---

## D-08 — Backup vault without vault lock

**Context.** Vault lock makes backups immutable, which is the right default for production.

**Decision.** Vault lock off for this project.

**Consequence.** Backups can be deleted by anyone with `backup:DeleteBackupVault`, which also
makes the teardown step in [operations.md](operations.md) possible. A production version of this
design should lock the vault after the first successful restore test.
