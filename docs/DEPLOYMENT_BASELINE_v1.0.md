# CARMADA — Initial Hosting Baseline

**Document Version:** 1.0  
**Status:** Approved initial target — implementation and deployment not yet activated  
**Effective Date:** 2026-12-27  
**Related Decision:** DEC-048 in `DECISIONS.md`  
**Project Stack:** Laravel / PHP, Blade, Tailwind CSS, JavaScript, PostgreSQL

---

## 1. Purpose and Scope

This document records the initial zero-cost hosting target for Carmada's development and portfolio demonstration environment.

It is not a production deployment approval, production-readiness declaration, or guarantee that provider free plans will remain unchanged.

## 2. Selected Hosting Topology

| Component | Initial target | Purpose |
|---|---|---|
| Application | Render Free Web Service, Docker deployment | Host the Laravel application |
| Database | Neon Free PostgreSQL | Persistent PostgreSQL database for the demo |
| Source control | GitHub | Repository and deployment source |
| Public address | Render-provided `onrender.com` subdomain | Free demo URL; no paid custom domain |

The Laravel application and PostgreSQL database remain separate services. The selected database remains PostgreSQL; no database technology change is introduced.

## 3. Zero-Cost Guardrails

- Keep Render and Neon on their free plans.
- Do not add a payment method to Render for this setup.
- Do not activate paid instances, paid add-ons, paid storage, or paid plan upgrades.
- Do not purchase a custom domain.
- Review current provider quotas and terms immediately before deployment; free-plan limits can change.
- If a limit is reached, accept temporary unavailability or pause the demo. Do not upgrade or incur a charge without a new explicit owner decision.

The target cost is **Rp0**, provided both providers continue to offer the required free tiers and the project stays within their current limits. This is a target, not a provider price guarantee.

## 4. Known Free-Tier Constraints

### 4.1 Render Free

- The web service may spin down after inactivity and take time to wake up (cold start).
- The service filesystem is ephemeral. Files written locally can disappear during restart, spin-down, or redeployment.
- Free instance hours, outbound bandwidth, and build usage are limited.
- Free services do not provide a production availability commitment.
- The free web service must not be treated as durable file storage.

### 4.2 Neon Free

- Free compute, storage, project, and network usage are limited by the current plan.
- Compute can scale to zero after inactivity, so the first database operation may experience wake-up latency.
- The free plan does not provide a production uptime SLA.
- Monitor usage and database storage; do not assume unlimited capacity or backups.

Provider limits are intentionally not duplicated as fixed numeric promises here because they can change. Re-check the official plan pages before deployment:

- Render: https://render.com/docs/free
- Render Laravel hosting: https://render.com/hosting/laravel
- Neon plans: https://neon.com/docs/introduction/plans

## 5. Data and File-Storage Safety

Render's local application filesystem is not persistent storage.

Until a separate private, persistent storage option is selected and reviewed:

- Do not store uploaded payment evidence on the Render local filesystem.
- Do not store customer identity documents, driving-license images, or other sensitive customer uploads in the demo environment.
- Do not use real customer records or real payment evidence for portfolio demonstrations.
- Use synthetic customer, booking, and payment data.
- Disable upload paths that would imply durable storage, or restrict demonstrations to clearly synthetic non-sensitive sample files that are not retained as customer evidence.

A future object-storage provider, access policy, retention policy, malware-scanning flow, and deletion process require separate technical review. This document does not select or authorize one.

## 6. Secrets and Environment Configuration

- Store application secrets and credentials in provider environment-variable settings, never in Git.
- Keep `.env`, database passwords, application keys, HMAC secrets, and API credentials out of repository history.
- Use separate development/demo credentials; never reuse personal or production credentials.
- Configure Laravel production mode and HTTPS-aware secure cookies only after deployment behavior is verified.
- Use the Neon-provided PostgreSQL connection details and supported TLS settings.
- Confirm PHP extensions, Composer dependencies, frontend asset build, Laravel cache/session/queue choices, and migration procedure before deployment. This document does not prescribe unverified implementation settings.

## 7. Trusted Proxy and Public Tracking Gate

Carmada's public-tracking security design depends on obtaining the client network identity only through explicitly trusted proxy infrastructure.

Before enabling public tracking in the hosted environment:

1. Verify the actual Render request/proxy topology for the deployed service.
2. Identify which forwarded headers are set or overwritten by the trusted edge.
3. Configure Laravel to trust only the verified proxy source(s) and required headers.
4. Confirm clients cannot spoof the effective client IP through untrusted forwarded headers.
5. Test IPv4 and IPv6 behavior, shared-network handling, and privacy-safe logging.
6. Keep public tracking disabled until the proxy configuration and relevant security tests have passed review.

Do not copy a generic trusted-proxy wildcard configuration without verifying the provider topology. DEC-044 through DEC-047 remain authoritative for the approved tracking policy and throttles; this hosting document does not change them.

## 8. Deployment Readiness Checklist

Deployment is a later task. Before activation, verify:

- [ ] Repository branch and deploy source are explicitly selected.
- [ ] Docker build and Laravel startup procedure are tested.
- [ ] Required PHP extensions and frontend assets are available.
- [ ] Render and Neon remain on their free plans.
- [ ] No payment method or paid add-on is required or enabled for the chosen setup.
- [ ] Neon connection, TLS, region, and usage limits are checked.
- [ ] Laravel secrets are configured outside source control.
- [ ] Durable uploads are disabled until private persistent storage is approved.
- [ ] Demo data is synthetic and contains no real customer documents or payment evidence.
- [ ] Trusted-proxy behavior is verified before public tracking is enabled.
- [ ] Database migration and rollback plan is reviewed separately before any migration is run.
- [ ] Health checks, logs, and free-tier usage are reviewed without exposing personal data or secrets.

## 9. Explicit Exclusions

This baseline does not authorize:

- Application source-code changes or deployment-specific code.
- Dockerfile, Render Blueprint, or GitHub Actions workflow implementation.
- Database migrations, SQL execution, schema changes, or data migration.
- Production customer data or real payment processing.
- Persistent object-storage selection or upload activation.
- Public tracking activation before trusted-proxy validation.
- Paid hosting, payment-method attachment, paid upgrades, or custom-domain purchases.

Each item requires its own review and, where applicable, explicit Project Owner authorization.

## 10. Revision History

| Version | Date | Description |
|---|---|---|
| 1.0 | 2026-12-27 | Initial approved zero-cost hosting target: Render Free + Neon Free for development/demo, with storage, privacy, proxy, and cost guardrails. |

**End of Document**
