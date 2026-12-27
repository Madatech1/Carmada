# CARMADA — Render Public Ingress and Trusted Client-IP Assessment

**Document Type:** Hosting/security technical assessment  
**Version:** 1.0  
**Status:** Research assessment — deployment verification still required  
**Date:** 2026-12-27  
**Related Decisions:** DEC-045, DEC-046, DEC-047, DEC-048  
**Related Documents:** `DEPLOYMENT_BASELINE_v1.0.md`, `PUBLIC_TRACKING_MVP_READINESS_CLOSURE_v1.0.md`, `PUBLIC_TRACKING_P0_CLOSURE_RECOMMENDATION_v1.0.md`

---

## 1. Purpose

This document records the current research findings relevant to obtaining a trustworthy client IP address for Carmada Public Tracking on the approved Render Free hosting target.

It does not finalize a trusted-proxy configuration. The actual deployed request path, peer addresses, header behavior, and private-network exposure must still be verified before implementation or activation.

## 2. Verified provider/framework facts

### 2.1 Render public web-service ingress

Render's web-service documentation states that inbound HTTPS is terminated at Render's load balancer and traffic is forwarded to the web service over HTTP. Public requests pass through Render's edge infrastructure. The web service must listen on its configured port and is not directly reachable through that service port from the public internet.

Render's security article explains that requests pass through Cloudflare and Render load balancers, so the application sees a proxy address at the socket layer by default. Render recommends using forwarded client-IP information rather than the socket peer for application-level rate limiting.

Render's own proxying guide reports that Render appends visitor-IP information to `X-Forwarded-For` and also forwards `True-Client-Ip` and `CF-Connecting-Ip` in its tested static-rewrite scenario. The guide explicitly warns that an incoming forwarded chain must be treated as untrusted unless the ingress has sanitized it and the trusted proxy chain is resolved correctly.

### 2.2 Cloudflare client-IP header

Render's PocketBase hosting article describes the public Cloudflare ingress path and recommends `CF-Connecting-IP` for that scenario. It states that a caller-supplied `CF-Connecting-IP` on a public request is rejected by Cloudflare rather than forwarded as the caller's value.

The same article identifies an important exception: Render private-network requests bypass Cloudflare. A private-network caller can supply a `CF-Connecting-IP` header itself. Therefore, the header's mere presence does not prove that the request passed through Cloudflare.

### 2.3 Laravel trusted proxies

Laravel 13 provides the `TrustProxies` middleware and explicit configuration for trusted proxy addresses and standard forwarded-header types. Laravel documentation also describes trusting all proxies as an option for some cloud load-balancer deployments.

That generic wildcard option is not automatically approved for Carmada. The project must first establish whether every request reaching the application is guaranteed to have traversed the expected public ingress, and whether private-network callers can reach the same application endpoint.

A custom Cloudflare-specific header such as `CF-Connecting-IP` is not the same thing as the standard `X-Forwarded-For` chain handled by Laravel's normal trusted-header configuration. Any custom resolution path needs its own narrow review and tests; do not treat it as configured merely because Laravel's middleware is enabled.

## 3. Security assessment

| Input/source | Current assessment | Carmada treatment |
|---|---|---|
| Socket peer address | Normally a Render/Cloudflare proxy, not the end customer | Never use as the public customer identity unless deployment testing proves otherwise |
| Raw `X-Forwarded-For` | May contain a chain and may include caller-supplied values before trusted proxies append their information | Do not blindly trust the leftmost or rightmost value |
| `CF-Connecting-IP` on public ingress | Render describes Cloudflare validation for public traffic | Candidate source only after proving all relevant requests use that ingress |
| `CF-Connecting-IP` on private-network ingress | Can be caller-supplied because Cloudflare is bypassed | Untrusted; presence alone is insufficient |
| `True-Client-Ip` | Render documents forwarding it in a tested proxying scenario; deployment guarantees and trust boundary still need confirmation | Do not select as canonical source without provider/deployment verification |

## 4. Recommended deployment constraint

For the initial Carmada demo, prefer a single public web-service ingress and avoid introducing internal services that call Public Tracking through Render's private network.

This is a simplifying constraint, not proof that private-network access is impossible. Before implementation, verify:

1. Whether any other service in the Render workspace can reach the web service over its private network.
2. Whether the app can distinguish the public Cloudflare/Render ingress from private-network traffic using a reliable peer/network property.
3. Whether Render provides a stable, documented guarantee for the selected client-IP header and its spoofing behavior.
4. Whether the same ingress/header semantics apply to the exact Render service type and deployment used by Carmada.

If private-network traffic cannot be excluded or distinguished safely, do not trust `CF-Connecting-IP` based on header presence. Keep Public Tracking disabled until a defensible trust boundary is established.

## 5. Candidate resolution policy for review

The following is a candidate, not an approved implementation:

- For requests proven to arrive only through Render's public Cloudflare ingress, evaluate `CF-Connecting-IP` as the preferred canonical client address.
- Validate the value as exactly one IPv4 or IPv6 address; reject malformed, empty, comma-separated, or ambiguous values for the Public Tracking identity.
- Do not fall back to a caller-controlled `X-Forwarded-For` value when the preferred header is absent or invalid.
- Do not persist the raw address. Canonicalize it and use it only as input to the DEC-045/DEC-046 privacy-preserving HMAC identity derivation.
- If the trust preconditions are not met, fail closed for Public Tracking verification with generic temporary-unavailable behavior; do not silently substitute the socket peer or an untrusted header.
- Keep ordinary non-tracking pages available where possible; the fail-closed requirement applies to the protected verification operation.

This candidate requires a final review of the exact Render ingress and Laravel integration before it can be accepted.

## 6. Required staging verification

Use only controlled test requests and synthetic IP/header values. Do not collect real customer IP telemetry for this validation.

| Test | Procedure | Expected result |
|---|---|---|
| NET-RENDER-01 | Send a request through the public Render URL without custom forwarding headers | App's resolved client IP matches the test client's observed public address |
| NET-RENDER-02 | Send a request with a deliberately false `X-Forwarded-For` value | The false value cannot become the resolved client identity |
| NET-RENDER-03 | Send a request with a caller-supplied false `CF-Connecting-IP` through public ingress | Request is rejected by the edge or the false value is not accepted |
| NET-RENDER-04 | Send requests with IPv4 and IPv6 clients where available | Both are parsed and canonicalized consistently |
| NET-RENDER-05 | Omit or corrupt the selected client-IP header in a controlled test | Public Tracking fails closed; no fallback to untrusted values |
| NET-RENDER-06 | Attempt access through any available private-network path | Request is either excluded from the public tracking trust path or rejected unless its peer is independently verified |
| NET-RENDER-07 | Inspect logs and database test fixtures | No raw IP or prefix is persisted or logged by Public Tracking |

Record the deployed image/commit, service type, date, sanitized test result, and reviewer. Never include raw customer IP addresses, secrets, booking codes, or WhatsApp values in the report.

## 7. Laravel integration review requirements

Before code is authorized:

- Confirm the Laravel 13 application bootstrap and middleware configuration in the actual repository.
- Identify the exact trusted proxy/header strategy and whether the standard `TrustProxies` middleware is sufficient.
- If a dedicated resolver is needed, define its position in the middleware/request lifecycle and ensure no earlier middleware makes security decisions using an untrusted IP.
- Ensure the resolved address used by DEC-045/DEC-046 is identical across all application workers.
- Test malformed headers, multiple values, IPv4, IPv6, public ingress, private-network paths, and persistence failure.
- Do not configure `trustProxies(at: '*')` merely by copying a generic Laravel example.

## 8. Current conclusion

**MVP-01 remains BLOCKED.**

Research identifies `CF-Connecting-IP` as a promising candidate for public Render ingress, but it does not yet prove that every request to Carmada's application has passed through that ingress. The private-network bypass is the critical unresolved boundary.

No exact trusted-proxy range, wildcard setting, custom middleware, environment variable, or client-IP extraction implementation is approved by this document.

Public Tracking must remain disabled until the actual deployment path is verified and the owner-approved trust configuration has reproducible anti-spoofing test evidence.

## 9. Sources reviewed

1. Render — Web Services: https://render.com/docs/web-services
2. Render — How Render handles DDoS attacks: https://render.com/articles/how-render-handles-ddos-attacks
3. Render — How to proxy analytics through your own domain: https://render.com/articles/how-to-proxy-analytics-through-your-own-domain
4. Render — Host PocketBase on Render (public Cloudflare ingress and private-network caveat): https://render.com/articles/host-pocketbase-on-render
5. Laravel 13 — HTTP Requests / Configuring Trusted Proxies: https://laravel.com/php/docs/13.x/requests
6. Laravel 13 API — `Illuminate\\Http\\Middleware\\TrustProxies`: https://api.laravel.com/docs/13.x/Illuminate/Http/Middleware/TrustProxies.html

Provider behavior and documentation can change. Re-check these sources and repeat the staging tests immediately before deployment.

---

## Revision history

| Version | Date | Description |
|---|---|---|
| 1.0 | 2026-12-27 | Initial Render public-ingress assessment. Identifies CF-Connecting-IP as a candidate but leaves trusted-proxy approval blocked pending private-network and anti-spoofing verification. |

**End of Document**
