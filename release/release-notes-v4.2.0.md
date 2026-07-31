# SwiftCart API — Release v4.2.0

**Deployed to production:** 2026-07-24 09:42 IST
**Released by:** ci-bot (pipeline #4188)
**Approvals:** @s.kulkarni (tech lead), @d.mehta (release manager)
**Rollback tag:** `v4.1.7` (available, 6 min rollback)

---

## Highlights

- Gift-card partial payments at checkout (SC-2871)
- Faster catalogue search — trigram index on `products.name` (SC-2903)
- Accessibility fixes on the address form (SC-2914)

## Changes

| PR | Title | Author | Area |
|----|-------|--------|------|
| #6621 | feat: gift-card partial payment support | @a.nair | Payments |
| #6634 | perf: trigram index for catalogue search | @r.iyer | Catalogue |
| #6640 | **chore: increase PayNexus client timeout to survive their maintenance window** | @a.nair | Payments |
| #6641 | **chore: bump PayNexus retry attempts 1 → 3 for gift-card double-leg charges** | @a.nair | Payments |
| #6648 | fix: label association on address form fields | @m.pillai | Web |
| #6650 | chore: bump Serilog 3.1.1 → 3.1.3 | dependabot | Infra |
| #6652 | docs: update payments README | @a.nair | Docs |

### PR #6640 — description as written

> PayNexus had a maintenance window last Tuesday and our 5s timeout meant every
> charge failed instantly. Raising to 120s so we ride through short blips instead
> of failing the customer. Low risk — it only affects how long we wait.

### PR #6641 — description as written

> Gift-card payments are two legs (card + card-balance). If the second leg fails
> the first is orphaned. Retrying 3 times makes this much less likely.
> No jitter needed, the calls are cheap.

## Not changed in this release

- `Npgsql` connection string (`Maximum Pool Size=50`) — unchanged since v3.4
- `HttpClient` handler pool size for PayNexus (`MaxConnectionsPerServer=50`) — unchanged since v3.4
- Kubernetes resource limits — unchanged
- Circuit breaker: **still not implemented** (tracked as SC-1902, backlog since Nov 2025)

## Post-deploy checks (from the pipeline)

```
✔ smoke: GET  /health/ready              200
✔ smoke: POST /api/checkout/confirm      200   (1 synthetic order, 612ms)
✔ error rate 15 min after deploy         0.11%
✔ p99 latency 15 min after deploy        740ms
→ release marked SUCCESSFUL at 09:58 IST
```
