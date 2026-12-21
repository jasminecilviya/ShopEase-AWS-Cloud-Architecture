# ShopEase — AWS Cloud Architecture

Proposed cloud architecture for ShopEase, a small e-commerce storefront, prepared across the
Week 3 and Week 4 submissions of a cloud computing internship: architecture in Week 3, costing in Week 4.

View the diagram: **https://tinyurl.com/shopease-aws**
(draw.io viewer, no account, read-only)

![ShopEase AWS architecture](assets/diagram/shopease-aws-architecture.png)

## Week 4 — what it costs

| Estimate | Monthly | 12 months |
|---|---|---|
| **AWS**, Asia Pacific (Mumbai), ap-south-1 | **$263.72** | $3,164.64 |
| **Azure**, Central India | **$534.03** | $6,408.36 |
| **AWS after the three largest savings** | **$146.06** | $1,752.72 |

List prices, on-demand, no commitments, 730 hours a month, priced 20 December 2026 in the AWS and
Azure Pricing Calculators. The saved AWS estimate is read-only:
<https://calculator.aws/#/estimate?id=bba45fbf4c2698ea89fc6391e77386fdfb179efc>

- **The submission write-up:** [`Week4_Cost_Estimation.docx`](Week4_Cost_Estimation.docx) — the AWS estimate, five cost measures, the owner's benefits-and-risks note, the Azure comparison and all twelve calculator screenshots.
- **AWS, line by line:** [docs/cost-estimate.md](docs/cost-estimate.md)
- **The same shop on Azure:** [docs/cost-estimate-azure.md](docs/cost-estimate-azure.md)
- **Five ways to cut the bill:** [docs/cost-optimisation.md](docs/cost-optimisation.md) — $263.72 down to $146.06, with the arithmetic
- **One page for the shop owner:** [docs/cloud-for-a-small-business.md](docs/cloud-for-a-small-business.md)

![AWS estimate summary: 263.72 USD per month](assets/week4/aws-01-estimate-summary.png)

Where the money goes: two NAT gateways and internet egress are 35% of the bill, the database 28%,
the three web servers 19% and the load balancer 18% — so the cheapest wins are in the egress path
and the database, not in squeezing the web tier.

## Scope

This is a design deliverable, not a running deployment. It fixes the service set given in the
assignment brief — Application Load Balancer, EC2 instances in an Auto Scaling group,
EC2 Auto Scaling, Amazon RDS (MySQL), Amazon S3, AWS Backup — and shows how a customer request
travels through them. Everything else (VPC layout, security groups, sizing, backup schedules,
alarms) is described in [docs/](docs/) so the design can be built and reviewed, but nothing here
has been provisioned in an AWS account.

## Services and their role

| Service | Role in this design |
|---|---|
| Application Load Balancer | Single HTTPS entry point, terminates TLS, spreads traffic over the instance fleet, health checks |
| EC2 + Auto Scaling group | Runs the ShopEase application; 3 instances across 2 Availability Zones, scaled on CPU and request count |
| EC2 Auto Scaling | Holds the group at 3 instances minimum and adds capacity up to 9 under load |
| Amazon RDS for MySQL | Orders, customers, catalogue — the only stateful component that needs transactional writes |
| Amazon S3 | Product images and invoice PDFs; versioned, private, served to the browser by pre-signed URL |
| AWS Backup | Central backup plan for RDS and S3, with a retention policy and a documented restore test |

## Request path

1. Customer resolves `shopease.example.com` and opens `https://` — TLS ends at the ALB.
2. The ALB picks a healthy target from the target group and forwards the request over HTTP to an EC2 instance.
3. The instance serves the page; images are fetched by the browser straight from S3 using a short-lived pre-signed URL.
4. Request data that needs a transaction (cart, order, payment state) is read from and written to RDS over port 3306.
5. CloudWatch alarms watch latency, 5xx rate and CPU; Auto Scaling reacts to them.
6. AWS Backup copies RDS snapshots and the asset bucket into a backup vault every night.

Full detail: [docs/architecture.md](docs/architecture.md).

## Repository layout

```
README.md                     this file
Week4_Cost_Estimation.docx   week 4 submission: cost estimate, savings, risks, Azure comparison
docs/architecture.md          tiers, configuration values, request lifecycle, failure analysis
docs/decisions.md             design decisions with the alternatives that were rejected
docs/operations.md            build order, security groups, alarms, restore drill, teardown
docs/cost-estimate.md         week 4: the monthly bill, line by line, and how it was priced
docs/cost-estimate-azure.md   week 4: the same shop priced on Azure, side by side with AWS
docs/cost-optimisation.md     week 4: five ways to cut that bill, with the saving for each
docs/cloud-for-a-small-business.md   week 4: a one-page note for the owner, benefits and risks
assets/diagram/               the diagram in four formats (see assets/diagram/README.md)
assets/week4/                 pricing-calculator screenshots (6 AWS, 6 Azure)
```

## Weekly plan

| Week | Task | Where it lives |
|---|---|---|
| 3 | Design the AWS architecture for the storefront | `README.md`, `docs/architecture.md`, `docs/decisions.md`, `docs/operations.md`, `assets/diagram/` |
| 4 | Estimate the cost and plan the budget | `Week4_Cost_Estimation.docx`, `docs/cost-estimate.md`, `docs/cost-estimate-azure.md`, `docs/cost-optimisation.md`, `docs/cloud-for-a-small-business.md`, `assets/week4/` |

## Diagram files

| File | Use |
|---|---|
| `shopease-aws-architecture.png` | drop into the report or a slide |
| `shopease-aws-architecture.pdf` | printing, keeps vector quality |
| `shopease-aws-architecture.svg` | vector, scales to any size |
| `shopease-aws-architecture.drawio` | editable source, open at app.diagrams.net |

The diagram is drawn with the official AWS Architecture Icons inside a single editable draw.io
page, so a reviewer can open it, move a box and see the connectors follow.

## Assumptions the design rests on

- One AWS Region. The assignment does not ask for multi-Region, and a second Region roughly
  doubles the bill for a project of this size.
- The storefront is a conventional web application on EC2 (PHP/Laravel or Node), not a
  container workload. The brief's service list rules out ECS/EKS.
- Traffic is bursty and modest: a few hundred concurrent users at peak, mostly on weekdays.
- Prices in [docs/operations.md](docs/operations.md) are list prices for `ap-south-1` at the
  time of writing, kept for scale, not a quotation.
