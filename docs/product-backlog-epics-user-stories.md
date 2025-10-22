# Composable Commerce Engine v2.0 — Epics, User Stories, and Acceptance Criteria

Version: 1.0
Date: 2025-10-22
Owner: Platform PM/Backend Lead
Status: Draft Backlog (derived from PRD v2.0)

How to read this
- Written in plain language for fast onboarding across service teams.
- Each epic groups user stories. Every story has clear, testable acceptance criteria.
- Cross-cutting non-functional requirements (security, performance, DR, observability) have their own epics.
- See “Coverage Map” to confirm all PRD sections are represented.

Quick Coverage Map (PRD → Epics)
- 4.1 IAM → E1
- 4.2 Catalog & Content → E2
- 4.3 Search & Suggestions → E3, plus E17 for “Fastest Live Search” plan
- 4.4 Pricing/Cart/Checkout/Orders → E4, E5, E6
- 4.5 Marketplace & Vendor Ops → E7, E8
- 4.6 Fulfillment & Logistics → E9
- 4.7 Payments & Finance → E10
- 4.8 Notifications & Support Ticketing → E11, E12
- 4.9 Trust, Safety & Compliance + Moderation → E13, E14
- 4.10 i18n, Multi-Tenancy & Analytics → E15
- 5 APIs & Developer Platform + Rate Limiting → E16, E18
- 6 Data Model (High-Level) → embedded across E2–E12; schema tasks per service
- 7 Architecture & Platform (Boundaries, Data, Events, Observability, Deploy) → E19, E20, E21, E22
- 7.6 Local Dev, CI/CD & Environments → E30 (plus E25 for testing)
- 8 Vertical-Specific Requirements (A/B/C) → E27
- 9 Admin & Operator Tools (Portals) → E28
- 10 Rollout & Migration → E23
- 11 Risks & Mitigations → E31
- 14.2 Error Model → E16
- 14.3 Fastest Live Search → E17
- 14.5 Critical Edge Cases → E32
- 14.6 Diagrams → E29
- 2.5.1 DR, 2.5.2 Data Retention → E24
- 15 QA & Testing → E25
- 16 Approval & Governance → E26

Legend
- Roles: Customer, Vendor, Admin, Support Agent, Dispatcher, Delivery Partner, Finance, Platform Engineer, Developer (integrator), System.
- Idempotency: use `Idempotency-Key` header on mutations. Errors follow standard envelope from PRD.

—

E1. Identity & Access Management (IAM)
Why: Secure login, roles, and KYC flows.

Stories
1) As a Customer, I can sign in and keep my session
- Acceptance
  - Given valid credentials or OTP, when I sign in, then I receive a JWT with `tenantId`, scopes/roles, and expiry.
  - When my token expires and I refresh within policy, I receive a new token.
  - When I provide invalid credentials, I get 401 with the standard error envelope.
2) As an Admin, I can assign roles safely
- Acceptance
  - Admin can grant/revoke roles (e.g., Vendor, Support) with audit logs.
  - Role changes take effect on the next token issuance; existing tokens continue until expiry.
3) As a Vendor, I can complete KYC
- Acceptance
  - Vendor submits required docs; status transitions to Pending → Approved/Rejected with reasons.
  - All KYC actions are audit-logged with timestamps and actor.
4) As a Delivery Partner, I can onboard with background checks
- Acceptance
  - Partner can upload license/docs; system records status and expiry reminders.
  - On Failed verification, partner cannot accept tasks.
5) As a Customer, I can manage my profile (Users CRUD)
- Acceptance
  - I can view and update my profile at `/users/me` (name, email, phone, preferences) with validation and audit.
  - I can deactivate my account; subsequent login is blocked until reactivation.
  - All responses include `tenantId` scoping and follow the standard error envelope on validation/auth failures.
6) As a User, I can manage my address book (Address CRUD)
- Acceptance
  - I can create, update, delete, and list addresses at `/users/me/addresses` with validation (required fields, geo checks when enabled).
  - Pagination returns `items`, `nextCursor`, `hasMore` for lists; default address can be set and enforced as single default.
  - Non-serviceable addresses are flagged with a clear reason when validation is enabled.
7) As a User, I can manage my privacy/GDPR consents (Consents CRUD)
- Acceptance
  - I can view/update consents (email/SMS/push, personalization) and export my data; requests follow standard error model and are tenant-scoped.
  - Account deletion (DSAR) is queued and executed with audit; protected fields retained where required by law.

Tasks (tech)
- OIDC/JWT issuance; required claims (`tenantId`, `scope/roles`).
- RBAC checks middleware; centralized policy for services.
- KYC workflow engine with doc storage references and audit.
- Users API (`/users/me`) with audit logs; PII validation; tenant scoping.
- Address Book API (`/users/me/addresses`) with validation, pagination, default address rules, optional geocoding/serviceability checks.
- Consents store and endpoints; DSAR job with audit trail.

—

E2. Catalog & Content
Why: Customers need to browse accurate products with rich content.

Stories
1) As a Customer, I can view product listings by category
- Acceptance
  - Category pages return products with title, price, availability, media.
  - Pagination returns `items`, `nextCursor`, `hasMore`.
2) As a Vendor, I can manage product data
- Acceptance
  - Vendor can create/update products or offers (if allowed) with validation.
  - Changes reflect in search indexing within SLA.
3) As an Admin, I can configure attributes per category
- Acceptance
  - Admin can define attribute schema per category; SKU forms validate accordingly.
4) As a Customer, I can view high-quality images/videos
- Acceptance
  - Media variants load via CDN; broken links return placeholders and do not break the page.
5) As an Admin/Vendor (per permissions), I can manage products (Products CRUD)
- Acceptance
  - Create/Update product with required fields and category schema validation; delete is soft-delete with audit.
  - GET list supports cursor pagination and filters; GET by ID returns full product with attributes and media refs.
6) As a Vendor, I can manage my offers/listings (Offers CRUD)
- Acceptance
  - Create/Update/Delete listing with price, availability windows, and location; validation enforces min/max qty.
  - List and detail endpoints scoped to vendor and tenant.
7) As an Admin, I can manage categories (Categories CRUD)
- Acceptance
  - Create/Update/Delete categories (hierarchy rules enforced); slugs unique per tenant; changes propagate to search within SLA.
8) As an Admin/Vendor, I can upload and manage media variants
- Acceptance
  - Upload endpoints return signed URLs/keys; metadata stored; variants generated as configured; invalid formats rejected with error envelope.

Tasks (tech)
- Product, SKU, Category, Offer schemas; media references.
- OpenAPI contracts for CRUD where allowed; events: `catalog.product.updated`, `catalog.offer.updated`.
- Media upload endpoints (pre-signed URLs), metadata storage, variant generator hooks.

—

E3. Search & Discovery (Core)
Why: Find products fast and accurately.

Stories
1) As a Customer, I get instant search suggestions while typing
- Acceptance
  - P95 latency ≤ 50ms for `/search/suggest`; returns popular, relevant suggestions.
  - If Redis is degraded, fallback to in-memory suggestions with P95 ≤ 100ms.
2) As a Customer, I can filter and sort search results
- Acceptance
  - Filters for category, price, attributes; sorts by relevance/price/rating.
  - Cursor-based pagination; no deep offset exposure.

Tasks (tech)
- OpenSearch indices with analyzers/synonyms; Redis prefix indices.
- Observability: latency, zero-result-rate, CTR.

—

E4. Pricing & Promotions
Why: Show correct prices and apply promotions.

Stories
1) As a Customer, I see final prices with taxes and applicable promos
- Acceptance
  - Pricing API returns list price, sell price, taxes/fees, and applied promos.
  - Rounding rules per currency are correct.
2) As an Admin, I can set promotions (e.g., BxGy, tiered)
- Acceptance
  - Admin can create time-bound rules; conflicts resolved deterministically.
3) As an Admin, I can manage promotion rules (Promotions CRUD)
- Acceptance
  - Create/Update/Delete promotion rules with schedules and conditions; conflict resolution deterministic; audit logs recorded.
4) As an Admin, I can configure taxes (Tax Config CRUD)
- Acceptance
  - Create/Update GST/VAT rules per tenant/region; tax calculation uses configured rules; changes audited; safe rollout with feature flag.

Tasks (tech)
- Price calc service; rule engine for promotions; audit of changes.
- Promotions CRUD endpoints with validation and audit.
- Tax configuration store and admin endpoints; pricing service reads from config.

—

E5. Cart & Validation
Why: Build and keep a cart that just works.

Stories
1) As a Customer, I can add/remove items to my cart
- Acceptance
  - Adding same SKU increases quantity (respecting min/max).
  - Cart persists per user/guest; cross-device for signed-in users.
2) As a Customer, I get validation in cart
- Acceptance
  - Validation checks serviceability, stock, KYC constraints (if alcohol), and coupon eligibility.
  - Invalid items are clearly flagged with reasons.

Tasks (tech)
- Cart service with TTL; hooks to Inventory, Pricing, Compliance.

—

E6. Checkout, Orders & Returns (OMS)
Why: Place orders reliably; handle returns.

Stories
1) As a Customer, I can place an order and see confirmation
- Acceptance
  - POST `/checkout/place-order` is idempotent; with the same `Idempotency-Key`, returns the original result.
  - On success, I get Order ID and status timeline.
2) As a System, I split orders per vendor/store when needed
- Acceptance
  - Parent order splits into child orders by vendor/store with traceable references.
3) As a Customer, I can request a return/exchange
- Acceptance
  - Return flow enforces policy; statuses tracked (Requested → Approved → Picked → Refunded).
4) As a Customer, I can view my orders and a single order (Orders GET/List)
- Acceptance
  - GET /orders returns cursor-paginated list; GET /orders/{id} returns detail incl. status history; tenant/user-scoped.
5) As a Customer, I can cancel an order when policy allows (Cancel Order)
- Acceptance
  - POST /orders/{id}/cancel validates policy/state; idempotent; returns updated status and reason codes.
6) As a Customer, I receive a tax invoice for my order (Invoicing)
- Acceptance
  - After order capture, a GST/VAT-compliant invoice (PDF) is generated with invoice number and tax breakdown; accessible via order detail.
  - For India pilots, an e-invoicing placeholder is provided (config off by default); validation errors return standard error envelope.

Tasks (tech)
- Order state machine; audit trail; split logic.
- RMA workflows; policy enforcement.
- Orders GET/list endpoints with cursor; cancel endpoint with policy checks and idempotency.
- Invoice generator (PDF); storage/reference; optional e-invoicing stub.

—

E7. Vendor Onboarding & Tools
Why: Vendors manage offers, inventory, and fulfill orders.

Stories
1) As a Vendor, I can onboard and activate my store
- Acceptance
  - Post-KYC approval, vendor can access portal; status shows Ready.
2) As a Vendor, I can update inventory and prices
- Acceptance
  - CSV/UI/API updates apply within SLA; invalid rows report errors.
3) As a Vendor, I can update inventory via API (Inventory CRUD)
- Acceptance
  - Create/Update inventory records by location/sku; list inventory with filters; audit changes; validation for batches/expiry where enabled.
4) As a Vendor, I can edit my store profile (Vendor Profile CRUD)
- Acceptance
  - Update business info, support contacts, branding; audit logs; RBAC enforced.
5) As a Vendor, I can view and act on my orders (Vendor Orders Fulfillment)
- Acceptance
  - Vendor can list their order lines, accept/reject fulfillments, and print/download shipping labels (when integrated); actions audited.

Tasks (tech)
- Vendor portal endpoints and RBAC.
- Inventory endpoints; vendor profile endpoints; validations and audit.
- Vendor orders read endpoints; fulfillment actions; label integration hooks.

—

E8. Settlements & Reconciliation (Marketplace)
Why: Manage marketplace finances and vendor payouts.

Stories
1) As a Finance, I can view settlement reports
- Acceptance
  - Settlement reports show order, commission, and payout details; filters and export available.
2) As System, I reconcile payments with gateway and bank
- Acceptance
  - Reconciliation jobs match payments to orders and bank statements; discrepancies flagged.
3) As Finance, I can configure split payments/escrow settings (Marketplace)
- Acceptance
  - Configure commission and split rules; nodal/escrow settings applied; payouts reflect splits; changes audited.

Tasks (tech)
- Commission engine; payout scheduler; reconciliation jobs.
- Split/escrow configuration; application in payment flows.

—

E9. Fulfillment & Hyperlocal Logistics
Why: Deliver on time with live tracking where relevant.

Stories
1) As a Customer, I can see delivery options and ETA
- Acceptance
  - Serviceability checks and SLA windows control availability; ETA is shown.
2) As a Dispatcher, I see and assign delivery tasks
- Acceptance
  - Auto-assign chooses best driver; manual override allowed with reason.
3) As a Customer, I receive live status updates
- Acceptance
  - Events stream via SSE/Push; statuses match OMS updates.
4) As Ops/Systems, I can manage and view delivery tasks (Delivery Tasks API)
- Acceptance
  - System creates tasks; Ops can reassign, update status (with reasons); GET list/detail; actions audit-logged.
5) As a Customer, I can check if my address is serviceable (Serviceability API)
- Acceptance
  - POST /serviceability returns serviceable flag, ETA/slot options (when enabled), and reason when not serviceable.
6) As a System/Integrator, I can integrate with external WMS/3PL (WMS/3PL Integration)
- Acceptance
  - Standardized webhook/REST adapter for: new orders, cancels, shipments, inventory updates; signatures validated; retries with backoff.
7) As a Delivery Partner, I can capture PoD photos/signature in addition to OTP (PoD Photos/Signature)
- Acceptance
  - PoD capture supports photo/signature where required; media stored and linked to delivery task; access controlled and audited.

Tasks (tech)
- Serviceability engine (polygons, dry days, hours); dispatch; SSE/WebSocket.
- Delivery tasks CRUD-like ops (system create), status transitions; serviceability endpoint.
- WMS/3PL adapter endpoints and webhook client; signature verification; retry policies.
- PoD media capture endpoints/storage and permissions.

—

E10. Payments Orchestration
Why: Accept payments reliably; support refunds.

Stories
1) As a Customer, I can pay via supported methods (UPI, cards, wallets, COD)
- Acceptance
  - Payment intent creation is idempotent; 3DS/SCA flows supported when required.
  - On success/failure, order/payment status updates consistently.
2) As a Support Agent, I can issue refunds (full/partial)
- Acceptance
  - Refunds are idempotent; repeated requests with same key do not double-refund.

Tasks (tech)
- Multi-gateway abstraction; webhooks ingestion with signature verification; outbox/inbox.

—

E11. Notifications & Templates
Why: Keep users informed across channels.

Stories
1) As an Admin, I can manage localized templates (email/SMS/push/WhatsApp)
- Acceptance
  - Templates have variables and preview; locale selection supported.
2) As a Customer, I get order/payment updates
- Acceptance
  - Notifications triggered by events; failures are retried with backoff.
3) As a Customer, I can manage my notification preferences (Preferences CRUD)
- Acceptance
  - Update/get preferences per channel; defaults applied; rate limits respected; data is tenant/user-scoped.

Tasks (tech)
- Template store; preferences; provider integrations.
- Preferences endpoints; validation; enforcement in send pipeline.

—

E12. Support Ticketing Integration
Why: Centralize customer support.

Stories
1) As a Support Agent, I see tickets with full order context
- Acceptance
  - Ticket view includes customer history, order and delivery status, payments.
2) As a System, I sync tickets and status
- Acceptance
  - Create/update tickets via API; SLA timers tracked (P1/P2/P3).

Tasks (tech)
- Integrate Zendesk/Freshdesk or custom; webhooks.

—

E13. Trust, Safety & Compliance (Alcohol rules included)
Why: Prevent fraud and ensure legal compliance.

Stories
1) As a System, I check age, restricted hours, and dry days (alcohol)
- Acceptance
  - Orders violating rules are blocked with clear reasons.
2) As a Fraud Engine, I score risky activity
- Acceptance
  - Flags trigger holds or step-up auth; manual review queue available.

Tasks (tech)
- Rules engine; external checks as needed; audit logging.

—

E14. Content Moderation Automation
Why: Keep user-generated content safe.

Stories
1) As a Moderator, I get auto-flagged reviews/images for quick action
- Acceptance
  - ~5% items routed to manual review; reasons shown; approve/reject updates content state.

Tasks (tech)
- NLP/image models integration; human-in-the-loop tooling.

—

E15. Internationalization & Multi-Tenancy & Analytics
Why: Serve multiple regions/brands correctly.

Stories
1) As a Customer, I see content in my language with correct currency
- Acceptance
  - Accept-Language honored with fallbacks; currency conversions and rounding correct.
2) As a Platform Engineer, tenant data is strictly isolated
- Acceptance
  - All APIs and events carry `tenantId`; cross-tenant access blocked at gateway and service layers.
3) As a Business User, I can export analytics/reports
- Acceptance
  - Scheduled CSV/Parquet exports succeed; large jobs run asynchronously with status.
4) As an Admin, I can manage translation keys/strings (Translations CRUD)
- Acceptance
  - CRUD for localized strings with locale codes; missing-key reports; audit logs.
5) As a Data Engineer, I can export data to a data lake (Data Lake Exports)
- Acceptance
  - Periodic exports of events/transactions to object storage (e.g., S3) as CSV/Parquet; schema versioned; recoverable on failure.

Tasks (tech)
- Tenant config service; i18n strategy; reporting jobs.
- Translations store and admin endpoints; batch import/export.
- Data export jobs; schema registry alignment.

—

E16. API Contracts, Developer Portal & Error/Idempotency Standards
Why: Consistent, friendly APIs for integrators.

Stories
1) As a Developer, I can read and try APIs with clear examples
- Acceptance
  - OpenAPI docs published; quickstarts and Postman collection available.
2) As a Developer, I get consistent errors and idempotency behavior
- Acceptance
  - Error envelope matches PRD; idempotent mutations return same result for same key; conflicts return 409.
3) As a Developer, I can subscribe to webhooks/events safely
- Acceptance
  - Webhooks are HMAC-signed; retries use exponential backoff.
4) As a Developer, I can register/list/delete webhook subscriptions (Webhook Subscriptions CRUD)
- Acceptance
  - CRUD endpoints for subscriptions with HMAC secret; test delivery endpoint; rate limits and signature docs provided.

Tasks (tech)
- Developer portal pages; SDK stubs; Integration Contracts Cheat Sheet included.
- Webhook subscriptions service; HMAC signing; retry/backoff settings.

—

E17. “Fastest Live Search” Delivery Plan
Why: Meet the sub-50ms suggestion target reliably.

Stories
1) As a Customer, I get sub-50ms suggestions even under load
- Acceptance
  - P95 ≤ 50ms at target QPS; fallbacks keep P95 ≤ 100ms during Redis impairment.
2) As an Engineer, I can see per-span budgets and alerts
- Acceptance
  - Dashboards show Redis/OpenSearch budgets; alerts fire on violations with runbooks.

Tasks (tech)
- Cache warm-ups on deploy; co-located Redis; prefix indices; chaos drills for partial outages.

—

E18. API Rate Limiting & Abuse Prevention
Why: Protect the platform and ensure fairness.

Stories
1) As a Tenant, my APIs are rate-limited by plan
- Acceptance
  - Limits per tier apply; headers `RateLimit-Limit/Remaining/Reset` returned.
2) As a Security Engineer, I can block bad traffic patterns
- Acceptance
  - WAF/DDOS rules applied; anomalies auto-throttled; allow-lists supported.

Tasks (tech)
- Gateway policies; per-endpoint budgets; analytics for abuse.

—

E19. Service Boundaries & Data Ownership
Why: Decouple services and prevent tight coupling.

Stories
1) As a Developer, I know which service owns which data
- Acceptance
  - Ownership docs published; no cross-service DB access allowed.
2) As a System, I communicate via events primarily
- Acceptance
  - Domain events emitted on changes; consumers tolerate unknown fields.

Tasks (tech)
- Ownership matrix; outbox/inbox pattern templates; schema registry.

—

E20. Data, Transactions, Idempotency & Events
Why: Reliable distributed operations.

Stories
1) As an Engineer, I have idempotency on all write APIs
- Acceptance
  - Replays with same key return same response; conflicting payload returns 409.
2) As a System, I process events exactly-once where needed (payments/settlements)
- Acceptance
  - Outbox/inbox implements dedupe; retries safe; no double-capture/refund.

Tasks (tech)
- Idempotency store; event envelopes (CloudEvents style); partitioning by tenant.

—

E21. Observability (Tracing, Logs, Metrics)
Why: See issues before customers do.

Stories
1) As an Engineer, I can trace a request across services
- Acceptance
  - Traces include `tenantId`, correlation IDs; spans for gateway and services.
2) As an SRE, I see SLO dashboards and burn alerts
- Acceptance
  - Golden signals per service; multi-window burn-rate alerts configured.

Tasks (tech)
- OpenTelemetry; Prometheus; Grafana dashboards; log schema.

—

E22. Deployment, Feature Flags & Rollback
Why: Safe, progressive delivery.

Stories
1) As a Release Manager, I can canary a change by tenant/percentage
- Acceptance
  - Feature flags support tenant scoping; blue/green or canary with rollback.
2) As an Engineer, I can roll back quickly on errors
- Acceptance
  - Runbook exists; DB rollback scripts ready; caches invalidated safely.

Tasks (tech)
- Feature flag service wiring; rollout playbooks; CI/CD hooks.

—

E23. Rollout & Migration Strategy
Why: Move fast without breaking things.

Stories
1) As a Team, we can roll out phases safely
- Acceptance
  - Each phase has acceptance tests; contract tests green; load tests meet budgets.
2) As a Team, we can roll back cross-service changes
- Acceptance
  - Sequence ensures readers before writers; outbox prevents partial publishes.

Tasks (tech)
- Phase plan; migration scripts; data backfills.

—

E24. Disaster Recovery & Data Retention
Why: Be prepared for failures and compliance.

Stories
1) As an SRE, I can execute DR within targets
- Acceptance
  - RPO ≤ 5m, RTO ≤ 30m validated in quarterly drills; evidence recorded.
2) As Compliance, data is retained and purged per policy
- Acceptance
  - Retention schedules enforced; archival to object storage; DSAR workflows in place.

Tasks (tech)
- Backups, replication, failover tests; retention/archival jobs; anonymization/deletion tooling.

—

E25. Quality Assurance & Testing Strategy
Why: Ship with confidence.

Stories
1) As QA, I have clear test plans linked to acceptance criteria
- Acceptance
  - Mapping from stories → test cases; exit gates defined (pass rates, severity).
2) As an Engineer, I run perf, chaos, and security tests in CI
- Acceptance
  - Load tests hit target mixes; chaos scenarios with abort thresholds; SAST/DAST clean.

Tasks (tech)
- CI pipelines; test data management; nightly E2E runs.

—

E26. Approval & Governance
Why: Ensure stakeholders sign off and changes are controlled.

Stories
1) As Leadership, I approve releases per matrix
- Acceptance
  - Sign-off recorded from Engineering, Product, Legal (alcohol), Finance (settlements).
2) As PM, I track PRD changes with semantic versioning
- Acceptance
  - Changelog maintained; major changes trigger re-approval.

Tasks (tech)
- Changelog workflow; approval checklist automation.

—

E27. Vertical-Specific Readiness (Apps A, B, C)
Why: Tailor capabilities to each vertical without forks.

Stories
1) App A Marketplace: As a Customer, I see the best offer (buy box) per product
- Acceptance
  - Product pages show a single default offer (buy box) chosen by rules (price, rating, SLA).
  - Alternate offers list is accessible; switching updates price/availability.
2) App B Sarees: As a Customer, I can filter sarees by rich attributes
- Acceptance
  - Filters for fabric, weave, pattern, region, occasion work and return accurate results.
  - PDP shows rich media and attribute details; missing attributes display gracefully.
3) App C Alcohol: As a Customer, I can only order when legally allowed
- Acceptance
  - Age gate enforced; restricted hours/dry days blocked with clear messages.
  - Delivery requires OTP + ID re-check at the door; refusal flow recorded.

Tasks (tech)
- Buy box rules; category-specific attribute schemas; compliance policy configs per tenant.
- Feature flags per vertical; test datasets for A/B/C.

—

E28. Admin & Operator Tools (Portals)
Why: Give operators the right tools with least privilege.

Stories
1) Admin Console: As an Admin, I can manage feature flags safely
- Acceptance
  - Flags can be toggled per tenant/segment; changes audit-logged; rollbacks possible.
2) Dispatcher Console: As a Ops user, I manage delivery tasks
- Acceptance
  - I can search/assign/reassign tasks; view live map and SLAs; actions are audit-logged.
3) Support Console: As a Support Agent, I solve customer issues
- Acceptance
  - I see 360° context (orders, payments, deliveries); can trigger safe actions (refund/cancel) per permissions.
4) Finance Console: As Finance, I review settlements and payouts
- Acceptance
  - Settlement views with filters/export; payout statuses visible with error reasons.
5) As an Admin, I can query audit logs (Audit Logs Read API)
- Acceptance
  - Filter/search audit events by actor, resource, time; results paginated; export available.
6) As an Admin, I can manage feature flags via API (Feature Flags CRUD)
- Acceptance
  - CRUD endpoints for flags with scope (tenant/segment); changes audit-logged; safe rollout protections.
7) As Support, I can use live chat integrated with ticketing (Live Chat Integration)
- Acceptance
  - Live chat integration (provider or custom) creates/links tickets; transcripts attached; permissions enforced.

Tasks (tech)
- RBAC-permission map; portal endpoints; audit logs; UX guardrails for destructive actions.
- Audit logs read endpoints with filters; feature flags API.
- Chat provider integration; transcript storage; ticket linkage.

—

E29. Architecture Docs & Diagrams
Why: Keep system understanding accurate over time.

Stories
1) As an Engineer, I see current system diagrams in the repo
- Acceptance
  - High-level, tenant isolation, order lifecycle, dispatch, and DR diagrams are updated per release.
2) As On-call, I find linked runbooks from diagrams
- Acceptance
  - Each diagram section links to a relevant runbook; links validated in CI.

Tasks (tech)
- Mermaid sources under docs/; CI check to ensure diagram files exist and links are valid.

—

E30. Local Dev, Sandbox & Environments
Why: Speed up developer onboarding and safe partner integration.

Stories
1) As a Developer, I can run a thin slice locally
- Acceptance
  - With one command, services (gateway + a subset) start via Docker Compose; health checks pass; seed data loads.
2) As a Partner Developer, I use a sandbox with API keys
- Acceptance
  - Sandbox environment issues scoped API keys; rate limits apply; webhooks are signed; sample events provided.

Tasks (tech)
- docker-compose.yml for gateway, Postgres, Redis, Kafka, OpenSearch, and a few services; seed scripts.
- Sandbox tenant bootstrap; API key issuance/rotation; webhook signature samples.

—

E31. Risks & Mitigations
Why: Address known risks proactively (performance, payments, compliance, real-time delivery).

Stories
1) As an Engineer, I can see risk registers and mitigations per domain
- Acceptance
  - Risks are documented with owners, impact, likelihood, and mitigation steps.
  - High risks have monitoring and runbooks linked; review cadence monthly.
2) As a Team, we run targeted drills for top risks
- Acceptance
  - At least one drill per quarter for search latency, payment failures, and dispatch outages; outcomes recorded with actions.

Tasks (tech)
- Risk register in repo; link to dashboards and runbooks; track actions to closure.

—

E32. Critical Edge Cases & Chaos Coverage
Why: Catch tricky failures before they hit customers.

Stories
1) As QA, I have test cases for edge scenarios listed in the PRD
- Acceptance
  - Test cases cover: cart expiration/offers expiry, last-item concurrency, partial refunds, dry day/hour blocks, driver offline, geofence drift, etc.
  - Tests are automated where feasible and run in nightly suites.
2) As SRE, I run chaos experiments for key dependencies
- Acceptance
  - Experiments inject DB/cache/search/gateway faults; abort thresholds and recovery verified; results documented.

Tasks (tech)
- Edge case test suite; chaos experiments in staging; reports archived with metrics.

—

Non-Functional Success Criteria (applies across epics)
- Security: TLS everywhere; secrets in vault; RBAC least privilege; audit trails for sensitive actions.
- Performance: Meet P95 budgets per API (see PRD 2.2.1). Tail latency managed with timeouts/circuit breakers.
- Reliability: Idempotency on mutations; outbox/inbox where needed; safe retries.
- Multi-Tenancy: `tenantId` enforced at gateway and service layers; no cross-tenant leakage.
- Observability: traces, logs, metrics with correlation; dashboards and alerts in place.

Dependencies & Sequencing (high level)
- Phase 0–1: E19, E21, E22 foundations; E1, E2, E3 minimal slices.
- Phase 2: E4, E5 with validations; tie-ins to E13 compliance checks.
- Phase 3: E6, E10 with idempotency and outbox; E11 notifications.
- Phase 4: E9 hyperlocal; live tracking.
- Phase 5: E8 settlements; E12 support; hardening E17/E18/E24/E25.

Definition of Ready (per story)
- Clear user, goal, and acceptance criteria; API/schema stubs drafted; dependencies identified.

Definition of Done (per story)
- Acceptance criteria pass; contracts documented; tests added; observability and runbooks updated; feature flags wired (if used).

## Sprints Plan (for import to PM tools)

Notes
- Plan A targets 4 weeks (1 month) for a launchable MVP; Plan B is a safer 8-week alternative. Both cover the same PRD scope; Plan A narrows depth (one region, minimal SKUs, essential flows) while keeping compliance for alcohol.
- Parallel swimlanes recommended: Platform (E19/E21/E22/E30), Catalog/Search (E2/E3/E17), Commerce (E4/E5/E6), Payments/Finance (E10/E8), Logistics (E9), Integrations/Comms (E11/E12/E16/E18), Compliance (E13/E24), QA/Gov (E25/E26/E31/E32).
- Story references use the format Epic-StoryNumber (e.g., E1-1). Use the story text in this file as the canonical definition and acceptance criteria.

### Plan A — 4 Weeks (Aggressive MVP)

Sprint 1 (Week 1): Foundations, IAM, Minimal Catalog/Search, Local Dev
- Goal: Bring up the platform skeleton with auth, tenant isolation, basic catalog, and instant suggestions skeleton.
- Scope
  - Platform: E19 (ownership docs), E21 (baseline tracing/logging), E22 (feature flags wiring), E30-1 (local thin slice), E16-1 (publish initial OpenAPI/docs)
  - IAM: E1-1 (login/refresh), E1-2 (role assignment), token with tenantId/scopes
  - Catalog: E2-1 (category listings GET), E2-4 (media via CDN placeholder)
  - Search: E3-1 (suggest endpoint stub with Redis/IN-MEM fallback), E17-1 (cache warm-up hooks)
  - Rate limiting: E18-1 (per-tenant default limits at gateway)
- Deliverables
  - One-command local stack up; gateway routing; tracing visible across gateway+one service.
  - JWTs include tenantId/scopes; RBAC guard on one admin-only endpoint.
  - Categories/products sample dataset; suggest endpoint returns top prefixes within budget (stub acceptable).
- Acceptance Gate
  - P95 suggest ≤ 80ms (temporary target), JWT claims correct, tenant scoping enforced on at least one GET.
- Dependencies
  - None (bootstrap sprint).
- Risks/Mitigations
  - Risk: env drift → Mitigate with docker-compose and seed scripts.

Sprint 2 (Week 2): Catalog/Search Real, Cart/Validation, Pricing Hooks, Compliance Hooks
- Goal: Deliver discoverability and cart with core validations.
- Scope
  - Catalog: E2-2 (vendor updates), E2-3 (category attribute schemas), E2-5 (Products CRUD minimal), E2-6 (Offers CRUD minimal)
  - Search: E3-2 (filters/sorts + cursor), E17-1 fully budgeted (≤50ms P95)
  - Pricing/Promos: E4-1 (final price calc endpoint), E4-4 (Tax Config CRUD minimal)
  - Cart: E5-1 (add/remove/qty), E5-2 (cart validations: serviceability, stock, coupon)
  - IAM: E1-5 (Users CRUD `/users/me`), E1-6 (Address Book CRUD `/users/me/addresses`), E1-7 (GDPR Consents CRUD minimal)
  - Vendor/Inventory: E7-3 (Inventory CRUD minimal)
  - Notifications: E11-3 (Preferences CRUD)
  - Dev Platform: E16-4 (Webhook Subscriptions CRUD)
  - Compliance: E13-1 (age/hours/dry-day checks in validation path)
  - Multi-tenancy: E15-2 (tenant isolation across APIs/events)
- Deliverables
  - Category pages and search with filters; cart persists and validates; pricing returns correct totals; compliance blocks illegal carts.
- Acceptance Gate
  - P95 suggest ≤ 50ms; search ≤ 150ms; cart validations produce standard error envelopes.
- Dependencies
  - Sprint 1 platform/IAM.
- Risks/Mitigations
  - Risk: index lag → enable event-driven indexing and backfill job.

Sprint 3 (Week 3): Checkout, Orders, Payments, Notifications, Outbox/Inbox
- Goal: End-to-end purchase flow for non-alcohol and alcohol with compliance.
- Scope
  - Checkout/OMS: E6-1 (idempotent place-order), E6-2 (order split), audit trail
  - Payments: E10-1 (intents, 3DS/SCA), E10-2 (refunds basic), webhook ingestion with signature verify
  - Notifications: E11-2 (order/payment updates), E11-1 (template basics)
  - Reliability: E20-1 (idempotency store), E20-2 (outbox/inbox), E16-3 (webhooks docs)
  - Rate limiting: E18-2 (endpoint-specific budgets for auth/search/write)
  - Orders APIs: E6-4 (Orders GET/List), E6-5 (Cancel Order), E6-6 (Invoicing minimal)
  - Delivery: E9-4 (Delivery Tasks API read/status), E9-5 (Serviceability API)
  - Admin: E28-5 (Audit Logs Read API)
- Deliverables
  - Place order with idempotency; successful payment updates order; confirmation notification delivered; refunds supported via API.
- Acceptance Gate
  - Repeated requests with same Idempotency-Key return identical results; payment webhook retries are safe (no double-capture); error envelope consistent.
- Dependencies
  - Sprint 2 catalog/search/pricing/cart.
- Risks/Mitigations
  - Risk: gateway latency spikes → set timeouts/circuit breakers; add synthetic monitors.

Sprint 4 (Week 4): Hyperlocal Dispatch, PoD, Settlements MVP, Support, DR/QA/Go-Live
- Goal: Deliver last-mile and finance basics, and harden for launch.
- Scope
  - Logistics: E9-1 (serviceability result/ETA), E9-2 (auto-assign/manual override), E9-3 (SSE live updates), PoD with OTP
  - Finance: E8-1 (settlement statements), E8-2 (reconciliation job MVP), E8-3 (Split Payments/Escrow settings)
  - Support: E12-1 (ticket with context), E12-2 (sync basic)
  - Catalog/Admin: E2-7 (Categories CRUD), E2-8 (Media upload mgmt)
  - Promotions/Admin: E4-3 (Promotions CRUD)
  - Admin: E28-6 (Feature Flags CRUD)
  - i18n: E15-4 (Translations CRUD)
  - Vendor: E7-5 (Vendor Orders Fulfillment)

### Plan B — 8 Weeks (Conservative)

Sprint 1: Foundations & IAM (same as Plan A Sprint 1, plus deeper RBAC and audit)
- Add: E1-3 (KYC workflow states, audit); E22 canary toggles; E21 dashboards skeletons.

Sprint 2: Catalog/Search + Pricing/Cart (same as Plan A Sprint 2, plus media/transforms and synonyms)
- Add: E2-4 richer media; E3 synonyms/typos; E4 promo conflict resolution; E5 more validation edge cases; E1-5 Users CRUD; E1-6 Address Book CRUD; E1-7 GDPR Consents; E2-5 Products CRUD; E2-6 Offers CRUD; E7-3 Inventory CRUD; E11-3 Preferences CRUD; E16-4 Webhook Subscriptions; E4-4 Tax Config CRUD.

Sprint 3: Checkout/Orders/Payments (same as Plan A Sprint 3, plus RMA skeleton)
- Add: E6-4 Orders GET/List; E6-5 Cancel; E6-6 Invoicing; E28-5 Audit Logs Read; E9-4 Delivery Tasks read/status; E9-5 Serviceability API.

Sprint 4: Logistics/Compliance Hardening
- Add: E2-7 Categories CRUD; E2-8 Media upload mgmt; E4-3 Promotions CRUD; E28-6 Feature Flags CRUD; E15-4 Translations CRUD; E9-6 WMS/3PL Integration; E9-7 PoD Photos/Signature.

Sprint 5: Settlements/Finance + Support Portals
- E8 payouts scheduler; E8-3 Split Payments/Escrow settings; E28 Finance/Support portal stories; E28-7 Live Chat Integration; E16 SDK stubs for partners.

Sprint 7: i18n/Multi-Tenancy & Analytics
- E15-1 locale negotiation; E15 reporting exports; E15-5 Data Lake Exports; multi-tenant caches/indices validations.
