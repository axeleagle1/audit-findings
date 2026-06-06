# Medium: Duplicated getClientIp Missing Fallback

**Protocol:** Percolator (Solana)
**Severity:** Medium
**Filed:** [percolator-launch#2195](https://github.com/dcccrypto/percolator-launch/issues/2195)

---

## Summary

A duplicated `getClientIp` function in the `devnet-mirror-mint` route is missing the `x-real-ip` header fallback that exists in the canonical version. This causes all requests from proxies that rely on `x-real-ip` to share the same rate-limit bucket, while attackers using `x-forwarded-for` get individual per-IP buckets.

---

## Root Cause

The route `app/api/devnet-mirror-mint/route.ts` contains its own copy of `getClientIp` instead of importing the shared utility from `@/lib/get-client-ip`. The duplicate skips the `x-real-ip` check:

```typescript
// DUPLICATE (vulnerable)
function getClientIp(headers: Headers): string {
    const forwarded = headers.get("x-forwarded-for");
    if (forwarded) return forwarded.split(",")[0].trim();
    return "unknown"; // Missing x-real-ip fallback
}

// CANONICAL (correct)
function getClientIp(headers: Headers): string {
    const forwarded = headers.get("x-forwarded-for");
    if (forwarded) return forwarded.split(",")[0].trim();
    const realIp = headers.get("x-real-ip");
    if (realIp) return realIp;
    return "unknown";
}
```

---

## Impact

- **Rate limit bypass** — Attackers get per-IP buckets; legitimate proxy users share one bucket
- **Denial of service** — Legitimate users behind proxies are collectively rate-limited to 10 req/min
- **Inconsistent security posture** — Two code paths with different behavior for the same logic

---

## Recommended Fix

Delete the local duplicate and import the canonical function:

```typescript
import { getClientIp } from "@/lib/get-client-ip";
```

---

## Key Takeaway

Code duplication is a security risk. When security-critical logic (rate limiting, authentication, input validation) is duplicated across files, divergences are inevitable. Centralize security utilities and import them everywhere.
