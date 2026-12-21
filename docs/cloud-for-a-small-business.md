# Moving ShopEase to the cloud — a note for the owner

You run two outlets and an online store that does most of its business in the evening. Right now
the website lives on one rented server in a data centre in another city. Somebody has to keep it
patched, back it up, and drive into the office if it falls over at 9 pm on a Saturday. This note
explains what changes if we move the shop to AWS, what it costs, and the two risks I want you to
keep an eye on.

## What actually changes

The website stops living on one machine. It runs on three small servers that sit behind a load
balancer, which is the doorman: it sends each visitor to a server that is healthy. If one server
fails, the doorman stops sending people to it and a fresh one takes its place, usually within
three minutes and without anyone being called. The database — orders, customers, stock — lives on
a managed AWS service that handles the patching for us, and product photos live in object storage
that is backed up nightly.

Two things are true at once: **you stop owning hardware, and you start paying for usage.** The
second one is where the discipline has to come in, and I will come back to it.

## Four reasons it is worth doing

**You buy capacity by the hour, not by the year.** Today a busy evening is limited by whichever
server you bought eighteen months ago. On AWS, the three servers become six during a sale and go
back to three on Monday. The bill for that spike is cents, not a new server.

**Nothing is a single point of failure.** The servers sit in two separate data centres (AWS calls
them Availability Zones). Losing one of them does not take the shop down — the load balancer moves
traffic to the other.

**Backups stop being a thing somebody remembers to do.** A backup plan takes a database snapshot
and copies the photo library every night at 2 am, keeps thirty days, and complains loudly if a job
fails. We also restore one of those backups into a throwaway environment once a month, because a
backup nobody has restored is not a backup, it is a hope.

**You stop paying for the quiet hours in hardware.** A shop leased for peak capacity sits idle all
night. Cloud capacity costs nothing when it is not running, and the non-production copy of the
site can be switched off at 8 pm and on at 9 am.

## What it costs

For a shop this size — three web servers, a load balancer, one database, about 20 GB of product
images, nightly backups, and roughly 50 GB of images served to customers each month — the estimate
lands around **$264 a month, about ₹23,000**, in the Mumbai region. Two thirds of that is the
database and the network plumbing, not the web servers. There is a second page with five concrete
ways to bring it to about **$146 a month** without removing anything from the design, mainly by
committing to the baseline we need every hour and shrinking the database to its real size.

That number is an estimate from the AWS pricing calculator, not a quote: prices move with the
region and the exchange rate, and the calculator link is the authority.

## Two risks to watch

**1. The bill can creep, and it creeps quietly.** Cloud pricing is per unit — per hour, per gigabyte
stored, per gigabyte leaving the building. Nothing sends you a letter when a forgotten test server
keeps billing, or when a log table grows to 400 GB. The fix is not discipline alone, it is
plumbing: a budget in AWS set to warn at 80 % of $300, tags on every resource so the monthly bill
can be read by project, and one thirty-minute review a month looking at the top five lines. Do that
and the bill becomes predictable. Skip it and the first sign of trouble is a debit in the account.

**2. You are dependent on one supplier.** AWS is reliable but not perfect; a regional failure is
rare and still happens, and when it does, your shop is closed until it is fixed. There is a second,
slower version of the same risk: the longer we stay, the more our data and habits fit AWS shapes,
and the more expensive leaving becomes — data transfer out is billed, and some conveniences do not
have an easy equivalent elsewhere.

Two defences, both cheap. Keep the boring portability guarantees: the database stays plain MySQL
that we can dump and load anywhere, the photos stay in standard object storage we can copy out,
and the site stays a normal web application with nothing exotic. And keep a written recovery
plan — what we do, in what order, and how long it takes — that we have actually rehearsed once.
Multi-region duplication costs more than this shop should spend; knowing exactly how to rebuild in
a day is worth more than a promise of never having to.

## What I would ask you to approve

The architecture as drawn, the roughly $264 monthly budget with a $300 alert, and the first three
cost measures on the following page, which bring it to about $146. Everything else can wait until
the traffic numbers tell us they are needed.
