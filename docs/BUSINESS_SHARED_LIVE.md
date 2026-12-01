# Business on the existing live billing service

The owner approved the live Business rollout on November 21, 2026. Use the existing `profitharbor-ai-live-api` Worker and its configured `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET_LIVE`, and `SUPABASE_SERVICE_ROLE_KEY`. The integration references those values inside the same Worker; it never reveals, copies, rotates or transmits a secret to another service. No new keys or account login are required.

Build the approved artifact:

```
node tools/build-business-shared-live.cjs <output-path> --production-approved
```

The builder retains the inspected Pro service and verified Business-to-Pro access change. It embeds the reviewed Ironcrest webhook bundle from Ironcrest main `0c95f2c` with the ProfitHarbor sandbox add-on price added. The bundle has SHA-256 `3127fd3bc9754cf0f21359e933d6c61e7fd11d86be055f45bbc785c529022f62`. The vendored module is deliberately pinned; re-review an upstream update before changing the hash.

Business status, checkout and portal routes use the existing live credentials. Authenticated status verifies the correct live account, monthly price and annual price without a purchase. Checkout still requires its independent source approval, webhook readiness, reservation readiness and open-checkout settings.

The existing Stripe endpoint `profitharbor-ai-live-api/.../api/stripe-webhook` retains its URL and signing secret. The original Pro handler runs first, preserving its authentication, storage and retry behavior. Only an explicitly ignored event reaches the Business handler. A Business failure returns a retryable response; a processed Pro event is never written to Business storage. Add the Business event types to the existing endpoint's event list, preserving its existing events and API version.

`profitharbor-business-api` becomes a compatibility proxy. Its `BUSINESS_BACKEND` HTTP service binding targets `profitharbor-ai-live-api`, whose existing handler still verifies authentication and ownership. The proxy has no credential dependency and forwards only the existing Business routes to the fixed live-service hostname. It forwards authorization, origin and content type, and drops cookies and caller-supplied Host headers. Existing frontend URLs remain unchanged. The binding avoids Cloudflare error 1042 for same-account public Worker fetches; no compatibility flag or new credential is required.

The separately prepared `profitharbor-business-billing` Worker and new endpoint remain closed/disabled and are unused by this integration. Do not request keys for them.

Settings on `profitharbor-ai-live-api`: `ENABLE_BUSINESS_INTEGRATION=true`, `BUSINESS_PRO_ACCESS_READY=true`, `ENABLE_BUSINESS_BILLING=true`, `BUSINESS_CHECKOUT_ATTEMPTS_READY=true`. Keep `ENABLE_BUSINESS_CHECKOUT=false` until live status, catalog and signed delivery checks pass; then set `BUSINESS_WEBHOOK_READY=true` and open checkout under the existing owner approval.

Existing paid monthly and annual Stripe test invoices and committed webhook/cancellation records were verified. The owner declined another login and accepted that previous purchase evidence. New regression checks exercise the built shared runtime, checkout, signed Pro/Business isolation, duplicates, signature rejection, retry behavior, source gates, fixed-host proxying and header filtering. Existing memberships and billing records are preserved.

### Optional Unlimited Employees add-on

The monthly Business checkout can include one $49.99/month Unlimited Employees add-on on the same subscription. Annual Business checkout stays available by itself. The existing webhook already recognizes the combined monthly subscription.

Before opening add-on checkout, apply the updated `docs/business-checkout-attempts.sql` to persist the add-on selection, deploy the rebuilt billing Worker with `ENABLE_BUSINESS_UNLIMITED_ADDON` unset, and confirm the combined monthly price and paid-invoice-to-entitlement flow in an approved test environment. Set `ENABLE_BUSINESS_UNLIMITED_ADDON=true` on the billing Worker only after sign-off. If disabling the offer, turn off that flag on the updated Worker so pending add-on reservations still cannot be reused for base-only checkout.

Rollback: close `ENABLE_BUSINESS_CHECKOUT` and disable `ENABLE_BUSINESS_INTEGRATION` to restore original Pro routing. Retain all billing mappings, journals and snapshots.
