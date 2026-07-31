# RUNBOOK — Checkout returning 5xx

**Owner:** Payments squad · **Last reviewed:** 2025-11-08 (8 months ago)
**Severity guidance:** P1 if error rate > 5% for 5 minutes

> This is the runbook L1 currently follows. It is deliberately imperfect —
> it is one of the demo inputs.

## 1. Confirm the symptom

- Open Grafana → `SwiftCart / API Overview`
- Check `checkout_error_rate_pct`
- If > 5%, declare P1 in `#incident-bridge`

## 2. Standard mitigations (in order)

1. **Restart the API pods**
   ```
   kubectl -n prod rollout restart deploy/swiftcart-api
   ```
   Wait 3 minutes. Re-check error rate.

2. **Scale out**
   ```
   kubectl -n prod scale deploy/swiftcart-api --replicas=8
   ```

3. **Clear the Redis session cache** if you see `RedisTimeoutException`
   ```
   redis-cli -h redis-prod FLUSHDB
   ```

4. If none of the above helps, page the Payments squad on-call.

## 3. Customer messaging

Use macro `CHK-5XX-GENERIC`:

> We are aware of an issue affecting order placement and our team is working on it.
> Please try again in a few minutes. If your account was debited without an order
> being created, the amount will be reversed automatically within 5–7 working days.

## 4. Known gaps in this runbook

*(added by @s.kulkarni, never actioned)*

- No step covers "money debited but order not created" — L1 has no way to check this
- No guidance on whether to roll back a recent release
- Nothing about upstream (PayNexus) degradation
- "Restart the pods" is the first step for every payments alert regardless of cause
