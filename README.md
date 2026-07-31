# SwiftCart — production support demo pack

Everything the session used. Open this folder with Claude and you can reproduce
all seven demos yourself.

## The situation

SwiftCart is an online retailer. On **24 July 2026** the checkout API started
returning 500s. Customers were debited without orders being created. Support took
31 contacts in 45 minutes against a normal 4–6.

You are the engineer who picks it up at 15:00. Nobody has told you the cause.

## What is in here

```
logs/
  swiftcart-api.log             2,111 lines, 13:30–14:52. The main artefact.
  swiftcart-worker.log          305 lines. Queue depth and reconciliation errors.
  nginx-access.log              850 lines. Status codes and response times.

errors/
  stacktrace-checkout-500.txt   The exception plus a runtime snapshot.
  stacktrace-worker-reconcile.txt  47 charges captured upstream, pending locally.

release/
  release-notes-v4.2.0.md       What shipped at 09:42, and what did not change.
  appsettings-diff.txt          The config and code diff for that release.
  deploy-log.txt                Every production change that day, plus vendor status.

support/
  ticket-queue.csv              18 L1 tickets.
  support-emails.md             8 emails, including one from the CEO.
  RUNBOOK-checkout-5xx.md       The runbook L1 followed. It is out of date.

metrics/
  metrics-2026-07-24.csv        Per-minute error rate, latency, pool usage.
```

## Suggested order

1. `logs/swiftcart-api.log` — build a timeline
2. `errors/stacktrace-checkout-500.txt` — find the mechanism
3. `release/` + `metrics/` — find the change that made it possible
4. Everything — write the incident summary
5. `support/` — triage the queue, then fix the runbook

## One hint, and only one

The stack trace names Postgres. The database is not the problem.

## Ground rule

Every finding needs a line in a file behind it. If Claude asserts something you
cannot point at, ask it where it read that.
# prod_support
