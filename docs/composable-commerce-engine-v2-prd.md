# Product Requirements Document: Composable Commerce Engine v2.0

Version: 2.0
Date: 2025-10-22
Owner: Platform PM/Backend Lead
Status: Draft

Revision History
- 2025-10-22 (v2.0): Added Performance Budgets (2.2.1), DR details (2.5.1), Data Retention (2.5.2), India KYC (4.1.1), Vendor Disputes (4.5.1), Support Ticketing (4.8.1), Moderation Automation (4.9.1), i18n Execution (4.10.1), API Rate Limiting (5.1), Deployment & Feature Flags (7.1), Migration & Rollback (10.1), Sprint DoD (10.2), Edge Cases (14.5), Diagrams (14.6), Runbooks (14.7), QA Strategy with templates (15, 15.1, 15.2), Approval & Governance (16), Table of Contents, cross-references; restored detailed Sections 8 and 9.

Table of Contents
- 1. Vision & Scope
  - 1.1 Core Architectural Principles
  - 1.2 Visual Diagrams to Maintain
- 2. Goals & Success Metrics
  - 2.2 Performance & Scale Metrics (SLOs)
  - 2.2.1 Performance Budgets & Monitoring
  - 2.5 Non-Functional Requirements (Consolidated)
  - 2.5.1 Disaster Recovery Execution Details
  - 2.5.2 Data Retention & Archival
- 3. Personas & Portals
- 4. Functional Requirements (By Domain)
  - 4.1 Identity & Access Management (IAM)
    - 4.1.1 India-Specific KYC & Verification
  - 4.2 Product Catalog & Content
  - 4.3 Search, Discovery & Personalization
  - 4.4 Commerce Core (Pricing, Cart, Checkout, Orders)
  - 4.5 Marketplace & Vendor Operations
    - 4.5.1 Vendor Dispute Resolution & Escalation
  - 4.6 Fulfillment & Logistics
  - 4.7 Payments & Financial Operations
  - 4.8 Notifications & Communications
    - 4.8.1 Support Ticketing Integration
  - 4.9 Trust, Safety & Compliance
    - 4.9.1 Content Moderation Automation
  - 4.10 Internationalization, Multi-Tenancy & Analytics
    - 4.10.1 Internationalization Execution Details
- 5. APIs & Developer Platform
  - 5.1 API Rate Limiting & Abuse Prevention
- 6. Data Model (High-Level Entities)
- 7. Architecture & Technology (Guidance)
  - 7.1 Deployment & Release Strategy
- 8. Vertical-Specific Requirements (Summary)
- 9. Admin & Operator Tools (Required Portals)
- 10. Rollout Plan & Phases
  - 10.1 Migration & Rollback Strategy
  - 10.2 Sprint Plan & Definition of Done
- 11. Risks & Mitigations
- 12. Open Questions
- 13. Acceptance Criteria (Key Examples)
- 14. Appendix
  - 14.1 Event Topics (Examples)
  - 14.2 Error Model (Example)
  - 14.3 Delivery of "Fastest Live Search" (Implementation Plan)
  - 14.4 Glossary
  - 14.5 Critical Edge Cases & Handling
  - 14.6 Diagrams (Embedded)
  - 14.7 Runbook Templates
- 15. Quality Assurance & Testing Strategy
  - 15.1 Test Plan Template
  - 15.2 Load/Soak Test Scenarios
- 16. Approval & Governance

1. Vision & Scope
Build a reusable, API-first, composable, and headless ecommerce backend platform that powers:
- App A: Multi-product, multi-category, multi-vendor marketplace (Amazon/Flipkart-like)
- App B: Single-vertical fashion store for sarees (rich attributes, curated catalog)
- App C: Hyperlocal, instant delivery for alcoholic beverages (Blinkit/Zepto-like for booze)

The platform must deliver best-in-class product discovery, blazing-fast live search, robust order/checkout/payments, real-time delivery, and marketplace capabilities, with compliance features for alcohol. It must be multi-tenant, configurable, and connect cleanly to different frontends (web, iOS, Android, admin, vendor, dispatcher, delivery partner apps).

Non-goal: Building the frontends themselves. This PRD defines backend capabilities/APIs and admin/operator portals.

1.1 Core Architectural Principles
- Multi-Tenancy: Multi-tenant from the ground up. Every data entity, API request, cache entry, and asynchronous event is partitioned by tenantId. Hard guarantees on data isolation; cross-tenant access is prohibited at the data and API layers.
- Configurability: Adaptation via configuration over code. Generic engines (pricing, promotions, compliance, dispatch) parameterized per tenant (e.g., centralized warehouse vs hyperlocal dark-store).
- Extensibility: Well-defined extension points via webhooks, event streaming, and policy/rules engines. Tenants/partners implement custom logic without forking core services.

1.2 Visual Diagrams to Maintain (New)
- High-level architecture: services, data stores, event bus, external integrations, and tenant isolation boundaries.
- Tenant isolation model: shared components vs per-tenant components (DB/schema/index/cache) with data flow.
- Order lifecycle: state machine and interactions for each vertical (A, B, C).
- Hyperlocal dispatch flow: from order creation to PoD and settlement.
- Deployment/DR topology: blue/green/canary, multi-region replication and failover paths.

2. Goals & Success Metrics
2.1 Business & Project Goals
- Time-to-market: First vertical ≤ 12 weeks; additional verticals ≤ 4 weeks via config/extension.
- Conversion: Search-to-purchase uplift +10% vs baseline after relevance tuning.

2.2 Performance & Scale Metrics (SLOs)
- Performance (P95 from API gateway):
  - Live search suggestions ≤ 50 ms.
  - Catalog search results ≤ 150 ms.
  - PDP fetch ≤ 120 ms.
  - Add-to-cart ≤ 100 ms.
  - Checkout API ≤ 300 ms.
  - Real-time delivery fan-out ≤ 1s end-to-end.
- Availability:
  - Core Commerce (Catalog, Search, Checkout): 99.95% monthly.
  - Hyperlocal Dispatch: 99.9% monthly.
- Scale (initial targets): 1M MAU; 50k DAU peak; 2k RPS read; 200 RPS write; 10k concurrent carts; 100k SKUs (marketplace), 10k (sarees), 5k (alcohol); 5k concurrent deliveries.

2.2.1 Performance Budgets & Monitoring (Enhancement)
- Per-API budgets (P95, server-side time): /search/suggest ≤ 40ms (Redis ≤ 10ms), /search ≤ 120ms (OpenSearch ≤ 80ms), /product/{id} ≤ 90ms (DB ≤ 50ms), /checkout/validate ≤ 250ms, /orders/{id} ≤ 100ms.
- Dependency budgets: Redis ops ≤ 10ms; DB single query ≤ 50ms; external gateway API ≤ 200ms; search queries ≤ 80ms.
- Monitoring layers:
  - Synthetic: uptime and key flows probes per tenant/region.
  - RUM: real-user latency and error capture for storefronts and portals.
  - APM/Tracing: end-to-end traces with span-level budgets and anomaly detection.
- Alerting & runbooks:
  - Alert tiers: P1 (<5 min response), P2 (<30 min), P3 (<4 hours).
  - SLO burn-rate alerts (multi-window) to detect fast/slow burns.
  - On-call escalation with rotation, playbooks attached to alerts.
- See also: 14.7.3 On-call Escalation Runbook.

2.3 Platform Resilience by Design (Chaos Engineering)
- Chaos as standard practice in staging and selectively in production with guardrails: inject network latency, dependency termination, cache evictions, partial search outages.
- Validate: timeouts, retries, backpressure, circuit breakers, and graceful degradation (e.g., fall back to basic suggestions when Redis is impaired).

2.4 Unified Observability Framework
- Structured Logging: JSON logs with service_name, tenantId, traceId, spanId, userId, correlationId.
- Distributed Tracing: OpenTelemetry end-to-end for all APIs and async jobs.
- Metrics: Golden signals (RPS, error rate, P50/P95/P99 latencies) and business KPIs (search CTR, conversion, payment success, dispatch SLA) exported to Prometheus with SLO-based alerts and runbooks.

2.5 Non-Functional Requirements (Consolidated)
- Availability & Reliability: Meet SLOs; idempotency on mutations (orders, payments); outbox/inbox patterns for exactly-once effects in payments/settlements. DR: RPO ≤ 5 min, RTO ≤ 30 min.
- Scalability & Performance: Horizontal scale of stateless services; DB read replicas; search sharding; aggressive caching (edge, app, data). Tail latency budgets enforced via timeouts and bulkheads.
- Security & Privacy: TLS everywhere; mTLS optional intra-cluster; secrets vault; least-privilege RBAC; audit logs; PCI scope minimization (vaulted tokens); GDPR/CCPA tooling (consents, export/delete); PII minimization and encryption at rest.
- Accessibility & Localization: i18n metadata support; locale-aware collation and sorting.

2.5.1 Disaster Recovery Execution Details (Enhancement)
- Backups & retention: automated continuous backups for transactions (WAL archiving); daily full backups for catalog; hourly for inventory; retention—30 days hot, 90 days warm, 1 year cold.
- Replication & regions: choose pilot light/warm standby/active-active per tenant tier; cross-region replication for DB, Redis (replica), and object storage; DNS failover with health checks.
- DR drills: quarterly DR exercises with documented RPO/RTO results; corrective actions tracked.
- Rollback playbooks: blue/green rollback steps including DB schema rollback (Liquibase/Flyway), cache invalidation strategy, DNS/load balancer cutover.
- Failover tests: scheduled game-days validating read-only mode, degraded features, and recovery.
- See also: 14.7.1 DR Drill Runbook Template and 14.7.2 Deployment Rollback Playbook Template.

2.5.2 Data Retention & Archival (Enhancement)
- Retention policies: define per-entity retention (orders, payments, logs, analytics) with regulatory compliance; configurable per tenant/region.
- Archival: move cold data (orders/logs/analytics) to object storage after N months; maintain queryable indexes via external analytics if needed.
- Right-to-erasure: GDPR workflows with deletion/anonymization while preserving financial/audit integrity.
- Backfill & purge jobs: scheduled tasks with safety checks and observability; rehydrate on demand for investigations.

3. Personas & Portals
- Customer/Guest: browse, search, buy, track, return.
- Vendor/Seller: onboard, manage catalog, inventory, pricing, offers, orders, payouts.
- Store Manager/Warehouse: inbound/outbound, pick-pack-ship, slot/capacity.
- Dispatcher/Ops: assign delivery, track fleet, monitor SLAs, handle exceptions.
- Delivery Partner: accept jobs, navigate, deliver, collect proof/age-verify.
- Customer Support: view orders, refunds, cancellations, override.
- Admin/Compliance/Finance: audit, tax, settlements, risk, content moderation.

Portals (backend-managed auth + APIs): Admin Console, Vendor Portal, Dispatcher Console, Support Console, Delivery App APIs.

4. Functional Requirements (By Domain)
4.1 Domain: Identity & Access Management (IAM)
- Authentication: OAuth2/OIDC, JWT for APIs, refresh tokens; secure credential mgmt; email/password, phone (OTP), optional social sign-in.
- RBAC: Fine-grained roles (Customer, Vendor, Admin, Support, Dispatcher, DeliveryPartner, Finance, ContentModerator) with least privilege.
- KYC & Verification Workflows: Stateful workflows with audit.
  - Vendors: KYC (business docs, bank, GSTIN, PAN), approval process.
  - Delivery Partners: background checks, license upload, onboarding workflow.
  - Customers: optional KYC; alcohol: mandatory age verification (document, liveness, DB lookup, or DigiLocker) and delivery OTP; persistent verifiable attestation.
- Profile & Address Book: name, email, phone, preferences, tokenized instruments, GDPR consents; addresses with geocoded lat/long, validation, nicknames, serviceability checks (coverage, pincode, dry days, restricted zones).

4.1.1 India-Specific KYC & Verification (Addendum)
- Vendor KYC checklist: GSTIN, PAN, TAN, business registration certificate, bank account proof, authorized signatory KYC.
- Automated validations: GSTIN via GST APIs; PAN via ITD APIs; bank account via penny-drop; DigiLocker for document fetch (vendors and delivery partners).
- Video KYC: for high-risk vendors/alcohol licensees; store recordings with consent and retention policy.
- Continuous monitoring: annual re-verification; negative list screening; license expiry reminders.

4.2 Domain: Product Catalog & Content
- PIM as source of truth; dynamic category-specific schemas.
- Entities: Product (abstract), SKU/Variant (sellable), Offer/Listing (per vendor), Category (hierarchy), Collections, Attributes (typed), Specifications, Badges, SEO, Tags.
- Dynamic Attributes: e.g., Sarees (fabric, weave, pattern, border, pallu, region, work, occasion); Alcohol (type, ABV, volume, brand, age, vintage, state compliance).
- DAM: image sets (hero, thumb, swatches), video, 360/AR; transforms (resize/webp/compress); CDN; moderation (nudity, alcohol label visibility).
- CMS: landing pages, banners, lookbooks, blog, static pages; scheduled publishing; A/B slots.
- Reviews & Q&A: verified purchase, moderation queue (automated + manual), helpful votes, seller responses.

4.3 Domain: Search, Discovery & Personalization
- Architecture for sub-50ms suggestions and rich search.
- Indexing Pipeline: Async events to build two stores:
  - Full-Text Index (OpenSearch/Elasticsearch) for complex queries, faceting, relevance.
  - Suggestions In-Memory Store (Redis/KeyDB) with precomputed prefix-based structures.
- Query Path:
  - /search/suggest -> Redis for instant suggestions.
  - /search -> OpenSearch for full results.
- Suggest/Typeahead: products, categories, brands, collections; trending and personalized; warm-up on deploy.
- Full-Text: analyzers (edge n-grams), synonyms (brand/local languages), typo tolerance; facets; sorts (relevance, price, rating, delivery ETA); pagination with search_after.
- Merchandising & Relevance: boosts/pins, bury rules, rewrites, redirects; tunable ranking (sales velocity, seller rating, local availability).
- Personalization Hooks: event streams (product_viewed, add_to_cart) to Kafka for ML; optional re-ranking by external service before response.
- Observability: per-query latency, zero-result rate, CTR, add-to-cart rate, abandoned search.

4.4 Domain: Commerce Core (Pricing, Cart, Checkout, Orders)
- Pricing & Promotions Engine: dynamic/regional pricing (demand, competitor, inventory-driven); list/MRP, sell price, taxes/fees; promotions (BxGy, tiered, bundles, time-bound, segments); stacking/conflict resolution.
- Cart & Checkout Orchestrator: user/guest carts, cross-device; store-bound cart for hyperlocal; validation saga calls Inventory (reserve), Fulfillment (serviceability), Compliance (regulatory checks), Pricing (final calc). Checkout supports shipping/billing addresses, slots (hyperlocal), instructions, gift options, invoices (GST/VAT), dynamic fees.
- OMS: canonical order record; split parent order by vendor/store; state machine: Created -> Confirmed -> Packed -> Shipped -> OutForDelivery -> Delivered; Cancelled/Failed; idempotency + full audit.
- Returns & Exchanges (RMA): policy-driven; pickup, inspection, refund orchestration; restocking; instant refunds when supported.
- Support Tooling Hooks: APIs for full order view, timeline, actions (cancel, partial refund, goodwill coupon).

4.5 Domain: Marketplace & Vendor Operations
- Vendor Onboarding: application, docs, approval; catalog mapping; commission/penalties/settlement cycle.
- Vendor Tools: offers, pricing, inventory (UI/CSV/API); fulfillment (accept/reject, labels); disputes; performance dashboards; ratings.
- Settlement: commission engine; fees (platform, payment, shipping); tax withholdings (TCS/TDS); payouts; statements; reconciliation.

4.5.1 Vendor Dispute Resolution & Escalation (Enhancement)
- Process tiers: Direct Vendor-Customer Communication → Platform Mediation → Arbitration.
- Categorization: automated tagging (delivery issues, product quality, refunds, payment) with routing to correct queue.
- Evidence preservation: immutable audit logs linking chat transcripts, delivery photos, timestamps, PoD/ID checks.
- SLAs: first response ≤ 24 hours; resolution ≤ 5 business days (configurable per tier/tenant).
- Escalation matrix: auto-escalate on SLA breach; criteria for platform intervention (high-value orders, regulated goods, repeated offenders).
- Integration: disputes synced with support ticketing for unified case management.
- See also: 4.8.1 Support Ticketing Integration.

4.6 Domain: Fulfillment & Logistics
- Multi-Modal Inventory Management: location types—Centralized Warehouse (CW), Vendor Warehouse (VW), Dark Store (DS), Partner Store (PS). Stock reservations, adjustments, batch/lot, expiry (alcohol), FEFO, safety stock; backorders/preorders (toggle).
- WMS & 3PL Integration Framework: abstract external WMS/3PL via webhooks/REST/queues: new orders, cancels, shipments, inventory updates.
- Hyperlocal Logistics Engine (App C):
  - Serviceability: polygon-based geospatial coverage; checks operational status, restricted items/areas, dry days, curfew hours.
  - Slot/ASAP: real-time ETA, capacity-aware slots; ASAP default.
  - Dispatch: auto-assign (nearest/best), manual override, batch/stacking, route optimization (traffic-aware), reassign, SOS.
  - Live Tracking: 1–5s driver location ingest; fan-out via WebSocket/SSE; geofencing events (arrived, near destination).
  - PoD: OTP, signature, photo; alcohol: mandatory ID re-check and refusal workflows.

4.7 Domain: Payments & Financial Operations
- Payment Orchestration: abstract multiple gateways (UPI, cards, wallets, COD, BNPL); smart routing; unified tokenization vault; idempotent payments; partial captures/refunds; centralized webhook ingestion.
- Marketplace Financials (App A): split payments or escrow/nodal account; commission engine (percentage/fixed/segment-based); payout service with withholdings (TCS/TDS); idempotent, auditable reconciliation and settlement.
- Taxation: configurable GST/VAT; alcohol excise/tax rules and compliance docs.

4.8 Domain: Notifications & Communications
- Channels: email, SMS, Push, WhatsApp; templating with localization; event-driven triggers; preference center; rate limits; unsubscribe/compliance.
- Support Integrations: live chat; bot-to-agent handoff; order context injection.

4.8.1 Support Ticketing Integration (New)
- Centralized ticketing: integrate with Zendesk/Freshdesk or custom; unified case management across channels.
- Omnichannel ingestion: email, chat, phone, social; auto-ticket creation with priority and SLA.
- Context injection: embed 360° customer and order context (history, delivery status, payments, past tickets).
- SLAs: P1 1h, P2 4h, P3 24h first response; configurable per tenant and channel.
- Agent routing: skills-based (alcohol compliance, vendor disputes, payments); workload balancing.
- Self-service: knowledge base with AI suggestions; deflection metrics tracked.

4.9 Domain: Trust, Safety & Compliance
- Fraud & Abuse (ML + rules): velocity checks, IP/geo anomalies, device fingerprint, proxy/VPN, disposable emails; supervised + unsupervised models; actions: allow, step-up (3DS), hold/manual review.
- Abuse Moderation: reviews/Q&A workflows.
- Regulatory Compliance Engine (App C): tenant/region-aware rules enforced as orchestration checks—USER_AGE_CHECK, DELIVERY_HOURS_CHECK, DRY_DAY_CHECK, QUANTITY_LIMIT_CHECK, POD_ID_VERIFY.
- Privacy & Security: OWASP Top 10; rate limiting; WAF; secrets management; encryption in transit/at rest; key rotation; mTLS optional; GDPR/CCPA consents and DSARs.

4.9.1 Content Moderation Automation (Enhancement)
- AI pre-moderation: NLP for reviews/Q&A (toxicity, hate/abuse); image models for product photos (explicit content, counterfeit logos, text-in-image checks for labels).
- Human-in-the-loop: flagged ~5% routed to moderators; tooling to approve/reject with reasons; feedback loop to retrain models.
- Real-time SLAs: auto-scan within seconds; moderator SLA targets and dashboards.
- Vendor appeals: appeals workflow with 48-hour SLA; audit trail preserved.

4.10 Domain: Internationalization, Multi-Tenancy & Analytics
- Internationalization (i18n): languages, currencies, units, date/number formats; region-aware pricing/tax/shipping.
- Multi-Tenancy Operations: tenant/brand configuration (logos, themes, feature flags, fulfillment modes), per-tenant catalogs or scoped shared catalogs; per-tenant caches and search indices; tenant-aware routing and rate limits.
- Analytics & Reporting: real-time traffic, search, conversion, funnel, AOV, revenue, cancellations, returns; ops dashboards (dispatch SLA, driver utilization); finance (settlements, payouts, reconciliation, tax/GST, e-invoicing); exports (CSV/Parquet); scheduled reports; data lake hooks.

4.10.1 Internationalization Execution Details (Enhancement)
- Locale negotiation: Accept-Language header with fallback (geo-IP or tenant default); user preference overrides; persist per profile.
- Translation strategy: database-driven translations; support RTL where needed; avoid hardcoding; batch jobs for missing keys.
- Currency handling: store monetary values in base currency; convert at display time with cached exchange rates (hourly refresh) and rounding rules per currency.
- Timezone management: all timestamps in UTC; render in user timezone; ensure cart expiry, delivery slots, and SLA windows are timezone-aware.

5. APIs & Developer Platform
- API Gateway: single entry; auth, rate limiting, routing.
- API Styles: REST for core resources; GraphQL optional for composable storefront; Webhooks for integrations; WebSocket/SSE for real-time delivery and optionally streaming suggestions.
- Versioning & Standards: URI versioning (v1); pagination (cursor preferred), filtering, sorting; idempotency keys for mutations; consistent error model.
- Developer Portal: self-serve with OpenAPI-derived docs; tutorials; quickstarts; SDKs; sandbox environment.
- Event Bus & Webhook Subscriptions: partners subscribe to business events via signed webhooks with retries (exponential backoff).
- Example Resources (illustrative):
  - Auth: /auth/login, /auth/token, /auth/refresh, /auth/otp
  - Users: /users/me, /users/me/addresses
  - Catalog: /categories, /products, /products/{id}, /skus, /offers, /media
  - Search: /search/suggest?q=, /search?q=, /search/facets
  - Cart: /carts/me, /carts/me/items, /carts/me/apply-coupon
  - Checkout: /checkout/validate, /checkout/place-order
  - Payments: /payments/intent, /payments/webhook, /refunds
  - Orders: /orders, /orders/{id}, /orders/{id}/status, /rma
  - Vendors: /vendors/me, /vendors/me/offers, /vendors/me/inventory
  - Delivery: /delivery/dispatch, /delivery/tasks, /delivery/tasks/{id}/events, /delivery/locations/stream (WS/SSE)
  - Notifications: /notifications/templates, /notifications/send
  - Admin: /admin/feature-flags, /admin/audit-logs
  - Webhooks: /webhooks/subscriptions (register), outbound events to partner endpoints

5.1 API Rate Limiting & Abuse Prevention (Enhancement)
- Per-tenant limits: tiered quotas (e.g., Free: 100 req/min; Standard: 1,000 req/min; Enterprise: custom) with burst tokens and SLA overrides.
- Per-endpoint budgets: stricter limits on sensitive endpoints (/auth, /payments, /search) and write paths.
- DDoS/WAF: edge protections with IP reputation, geo-throttling, bot detection; request validation and schema enforcement.
- API keys & rotation: key issuance with scopes; rotation policies; HMAC-signed webhooks; short-lived JWTs for clients.
- Abuse detection: anomaly detection on request patterns; automated temporary blocks; allow-lists for trusted integrations.

6. Data Model (High-Level Entities)
- User(id, tenantId, roles, status, contact, KYCRefs)
- Address(id, userId, tenantId, lat, lon, geohash, pincode, serviceableFlags)
- Vendor(id, tenantId, KYC, bank, commission, ratings)
- Category(id, tenantId, parentId, path, attributesSchema)
- Product(id, tenantId, categoryId, title, brand, attributes, seo, content)
- SKU(id, productId, options, barcode, dimensions)
- Offer/Listing(id, skuId, vendorId, price, tax, availability, minQty, maxQty, locationId)
- Inventory(id, skuId, vendorId, locationId, onHand, reserved, batch, expiry)
- Media(id, tenantId, resourceRef, type, variants)
- Cart(id, userId/anonId, tenantId, items[], coupon, pricing)
- Order(id, userId, tenantId, items[], vendorSplits[], taxes, payments[], shipping, statusHistory[], deliveryTaskRef)
- Payment(id, orderId, tenantId, intentId, status, method, amount, refunds[])
- RMA(id, orderId, tenantId, items[], reason, status)
- DeliveryTask(id, orderSplitId, tenantId, storeId, driverId, route, status, events[], otp, proofs)
- Event(id, tenantId, type, resourceRef, payload, timestamp) (event-sourcing/audit)

Note: Alcohol-specific fields (age checks, compliance flags) on Order/DeliveryTask; Sarees-specific attributes via category template.

7. Architecture & Technology (Guidance)
- Approach: Modular monolith with clear bounded contexts and internal event bus; evolve hotspots to services (Search, Payments, Dispatch, Catalog) as scale demands.
- Stack: Java/Spring Boot (or Go); PostgreSQL (OLTP); Redis (cache + suggestions); OpenSearch (search); Kafka (events); S3-compatible object store (media) + CDN; OIDC (e.g., Keycloak); API Gateway + WAF; optional GraphQL gateway; optional gRPC internal calls.
- Caching: CDN for media; API edge cache for reads; Redis for sessions/carts/config and suggestions; per-tenant caches; cache busting via events.
- Observability: OpenTelemetry tracing; structured JSON logs; Prometheus metrics; Grafana dashboards; SLO-based alerts.

7.1 Deployment & Release Strategy (New)
- Feature flags: centralized system (LaunchDarkly/Unleash/custom); SDKs in services; metadata includes tenantId/userId/context.
- Progressive rollout: Internal → 5% → 25% → 50% → 100%; automated guardrails and rollback on error/latency spikes.
- Per-tenant toggles: enable features by tenant/segment for A/B tests and staged releases.
- Kill switches: real-time disablement with <1-minute propagation; safe defaults and degradations.
- Lifecycle: creation → experiment → rollout → cleanup; audits for stale flags; CI checks prevent long-lived flags.
- Deployment: blue/green or canary via gateway/mesh; database migrations with backward compatibility and rollback scripts.
- See also: 10.2 Sprint Plan & Definition of Done and 14.7.2 Deployment Rollback Playbook Template.

8. Vertical-Specific Requirements (Summary)
- Capability mapping across verticals:
  - Identity: App A adds VendorAdmin/VendorStaff; App B PlatformAdmin; App C Dispatcher, DeliveryPartner, PartnerStoreManager.
  - Inventory: App A uses VendorWarehouse, CentralizedWarehouse; App B CentralizedWarehouse; App C DarkStore, PartnerStore.
  - Fulfillment: App A OrderSplitting + WMS/SelfShip; App B StandardOrder + WMS; App C StandardOrder + HyperlocalDispatchEngine.
  - Product Schema: App A standard ecommerce attributes; App B deep saree attributes (weave, fabric, artisan, occasion); App C compliance attributes (ABV, volume, state_excise_id).
  - Search Rank: App A boosts by sales velocity/seller rating; App B by attribute richness/visuals; App C by stock in nearest store.
  - Compliance: App A vendor_kyc_check; App B none; App C age_verification, delivery_hours, dry_days, quantity_limits.
  - Payment Model: App A split payments + commissions; App B direct capture; App C marketplace capture and payout to partner.

9. Admin & Operator Tools (Required Portals)
- Admin Console: feature flags, catalog oversight, promotions, user management, fraud rules, content, tax config, system health, audit logs.
- Vendor Portal: offers, inventory, orders, payouts, performance, returns.
- Dispatcher Console: live map, assignment, SLA, exceptions, messaging to driver/customer.
- Support Console: unified customer/order view, actions, refunds, notes, templates.
- Finance Console: settlements, reconciliation, payouts, invoices, tax exports.

10. Rollout Plan & Phases
- Phase 0 (Weeks 0–2): Foundations — IAM, tenants, config, catalog skeleton, media, search MVP (OpenSearch), carts, basic orders, payments intent.
- Phase 1 (Weeks 3–8): Marketplace (App A) — vendors, offers, inventory, promotions, full checkout, order mgmt (splitting), returns, admin/vendor portals MVP.
- Phase 2 (Weeks 6–10): Sarees (App B) — deep attributes, CMS lookbooks, reviews, personalization hooks.
- Phase 3 (Weeks 8–12): Alcohol (App C) — serviceability (geo-fencing), KYC/age verification, hyperlocal dispatch, real-time tracking, PoD.
- Phase 4 (Weeks 10–14): Scale/Hardening — sub-50ms suggestions with Redis, advanced caching, full observability, SLOs, security audits.
- Phase 5+: Internationalization, recommendations, ML ranking, experimentation platform.

Milestones must pass acceptance tests and load tests meeting SLOs.

10.1 Migration & Rollback Strategy (Enhancement)
- Architecture evolution: plan for modular monolith → microservices; identify seams (Search, Payments, Dispatch, Catalog) with strangler patterns.
- Deployment patterns: blue/green and rolling updates with instant traffic switch via DNS/LB; canary by tenant/region.
- Database migrations: Flyway/Liquibase with forward- and backward-compatible changes; zero-downtime with dual-write/dual-read when necessary; rollback scripts prepared.
- Cutover approach: by tenant or geography during off-peak windows (e.g., 2–6 AM IST); progressive ramp; verify metrics before proceeding.
- Rollback triggers: >5% error-rate spike, >20% latency increase, critical payment failures; automated rollback plus alerting.

10.2 Sprint Plan & Definition of Done (Enhancement)
- Sprint cadence: break phases into 2-week sprints with specific deliverables and acceptance gates.
- Definition of Done (DoD):
  - Functional: all acceptance criteria pass; API contracts documented; feature flags wired; permissions enforced.
  - Quality: unit/integration tests added; coverage on critical paths ≥80%; static/security scans clean.
  - Performance: load tests at target scale; P95 meets budgets; no SLO burn alerts in soak.
  - Ops: dashboards/alerts updated; runbooks (including rollback) written; feature toggles and config documented.
  - Docs: PRD, API docs, and changelog updated; stakeholder sign-off recorded.

11. Risks & Mitigations
- Risk: Delayed vendor onboarding due to manual KYC checks.
  - Mitigation: Parallelize document verification and system onboarding; provide clear guidelines and support.
- Risk: Performance bottlenecks in search or checkout under high load.
  - Mitigation: Optimize queries, add indexes, and cache results; scale horizontally; set up synthetic monitoring.
- Risk: Data breaches or compliance violations.
  - Mitigation: Regular security audits, penetration testing, and compliance checks; automated monitoring and alerts.

12. Open Questions
- What are the exact tax calculation rules for different regions and products?
- How will we handle returns and refunds for cross-border transactions?
- What are the performance expectations for the first 3 months post-launch?

13. Acceptance Criteria (Key Examples)
- Live Search: P95 latency ≤ 50ms at 500 QPS; zero-result rate < 5% after synonyms.
- Checkout: P95 latency ≤ 300ms for validation; payment success rate ≥ 95%.
- Dispatch: auto-assign success ≥ 90%; ETA error ≤ 20% median; location update latency ≤ 1s P95.
- Compliance: age verification recorded for 100% alcohol deliveries; restricted hours enforced 100% of the time.

14. Appendix
14.1 Event Topics (Examples)
- catalog.product.updated, catalog.offer.updated, inventory.stock.changed
- cart.updated, coupon.applied
- order.created, order.confirmed, order.split, order.shipped, order.delivered, order.cancelled
- payment.intent.created, payment.succeeded, payment.failed, refund.processed
- delivery.task.created, delivery.task.assigned, delivery.location.update, delivery.status.changed, delivery.pod.captured
- user.created, user.verified, user.deleted

14.2 Error Model (Example)
{
  "code": "validation_error",
  "message": "Item quantity exceeds limit.",
  "details": {
    "sku": "ALC-BEER-001",
    "limit": 6
  },
  "correlationId": "a1b2c3d4-e5f6-7890-g1h2-i3j4k5l6m7n8",
  "retryable": false
}

Standard HTTP semantics; idempotency conflicts return 409.

14.3 Delivery of "Fastest Live Search" (Implementation Plan)
- Data pipeline: build suggestion dictionaries per tenant/category/brand daily + incremental updates via events.
- Redis-based prefix indices with edge n-grams and popularity scores; co-located instances for low RTT; warm-up cache on deploy.
- API: /search/suggest streaming (SSE) with early partials; 50ms P95 budget including cache hit; fallback to local in-memory cache if Redis unavailable.
- A/B testing hooks for ranking; telemetry stitched to outcomes.

14.4 Glossary
- ABV: Alcohol By Volume
- BNPL: Buy Now, Pay Later
- FEFO: First Expiry, First Out
- GDPR: General Data Protection Regulation
- GST: Goods and Services Tax
- IAM: Identity & Access Management
- KYC: Know Your Customer
- OIDC: OpenID Connect
- OMS: Order Management System
- PIM: Product Information Management
- PoD: Proof of Delivery
- RMA: Return Merchandise Authorization
- RPO/RTO: Recovery Point/Time Objective
- SKU: Stock Keeping Unit
- SLA/SLO: Service Level Agreement/Objective
- TCS/TDS: Tax Collected/Deducted at Source

14.5 Critical Edge Cases & Handling (New)
- Cart & Checkout: empty cart checkout attempt; expired offers in cart; cross-vendor cart with different delivery windows; address outside serviceability after cart creation.
- Alcohol Compliance: order placed before dry day with delivery into dry window; restricted hours; age verification failure at door and refusal workflow; limits by quantity/ABV.
- Payments: partial failures in split orders; refund race conditions; idempotent retries; negative quantity exploits prevented via validation.
- Inventory: last-item concurrency (optimistic locking/reservation timeouts); preorder with regular item combos; reserved inventory expiry and release.
- Hyperlocal: driver app offline; GPS drift causing geofence misfires; storm/protest rerouting; reassign mid-route.

14.6 Diagrams (Embedded)
14.6.1 High-Level Architecture
```mermaid
graph TD
  subgraph Clients
    Web[Web]
    iOS[iOS]
    Android[Android]
    Admin[Admin/Vendor/Support]
  end
  Web & iOS & Android & Admin --> GW[API Gateway/WAF]
  GW --> Auth[Auth/IAM]
  GW --> Catalog[Catalog Service]
  GW --> Search[Search Service]
  GW --> Cart[Cart/Checkout Service]
  GW --> Orders[Orders/OMS]
  GW --> Payments[Payments Orchestrator]
  GW --> Dispatch[Dispatch/Hyperlocal]
  GW --> Notify[Notifications]

  Catalog -->|events| Kafka[(Kafka/Event Bus)]
  Orders -->|events| Kafka
  Payments -->|events| Kafka
  Dispatch -->|events| Kafka

  Catalog --> PG[(PostgreSQL)]
  Orders --> PG
  Payments --> PG
  Dispatch --> PG
  Cart --> Redis[(Redis Cache)]
  Search --> OS[(OpenSearch)]
  Notify --> ESP[Email/SMS/Push]
  Payments --> PGW[Payment Gateways]
  Catalog --> S3[(Object Store/CDN)]

  subgraph Observability
    OTEL[OpenTelemetry]
    Prom[Prometheus]
    Graf[Grafana]
  end
  GW --> OTEL
  Catalog --> OTEL
  Orders --> OTEL
  Payments --> OTEL
  Dispatch --> OTEL
  OTEL --> Prom --> Graf

  classDef tenant fill:#eef,stroke:#55f;
  class GW,Catalog,Search,Cart,Orders,Payments,Dispatch,Notify tenant;
```

14.6.2 Tenant Isolation Models
```mermaid
graph LR
  subgraph Shared DB / Shared Schema
    T1[(tenant_id)] --> RowA[Orders rows]
    T2[(tenant_id)] --> RowB[Orders rows]
  end
  subgraph Shared DB / Separate Schemas
    SchemaA[(schema_tenant_a)] --> TA[Tables A]
    SchemaB[(schema_tenant_b)] --> TB[Tables B]
  end
  subgraph Separate DB per Tenant
    DBA[(DB A)]
    DBB[(DB B)]
  end
```

14.6.3 Order Lifecycle State Machine
```mermaid
stateDiagram-v2
  [*] --> Created
  Created --> Confirmed
  Confirmed --> Packed
  Packed --> Shipped
  Shipped --> OutForDelivery
  OutForDelivery --> Delivered
  Created --> Cancelled
  Confirmed --> Cancelled
  Packed --> ReturnInitiated: RMA
  Delivered --> ReturnInitiated: RMA window
  ReturnInitiated --> Refunded
```

14.6.4 Hyperlocal Dispatch Flow
```mermaid
sequenceDiagram
  participant C as Customer
  participant CO as Checkout
  participant INV as Inventory
  participant CMP as Compliance
  participant OMS as Orders
  participant DSP as Dispatch
  participant D as Driver App
  participant NOT as Notifications

  C->>CO: Place Order
  CO->>INV: Reserve Stock
  CO->>CMP: Serviceability + Compliance (age, dry day)
  CO->>OMS: Create Order
  OMS->>DSP: Create Delivery Task
  DSP->>D: Offer Task (auto-assign)
  D-->>DSP: Accept
  DSP-->>C: ETA
  DSP->>NOT: Send updates (SSE/Push)
  D->>DSP: Arrived / Start / Complete
  DSP->>OMS: Delivered (with PoD/OTP)
```

14.6.5 Deployment & DR Topology
```mermaid
graph LR
  subgraph Region A
    ABlue[Blue Env]
    AGreen[Green Env]
    ADB[(DB Primary)]
    ACache[(Redis Primary)]
  end
  subgraph Region B
    BBlue[Blue Env]
    BGreen[Green Env]
    BDB[(DB Replica)]
    BCache[(Redis Replica)]
  end
  DNS[DNS/Traffic Manager] --> ABlue
  DNS --> AGreen
  ADB --- BDB
  ACache --- BCache
  classDef active fill:#cfc,stroke:#090;
  class AGreen,BBlue active;
```

14.7 Runbook Templates
14.7.1 DR Drill Runbook Template
- Objective: validate RPO/RTO targets (RPO ≤ 5m, RTO ≤ 30m).
- Scope: services, data stores, regions, tenants.
- Preconditions: backups/replication healthy; recent restore test; owners on-call.
- Steps:
  1) Trigger simulated failure (DB or region).
  2) Promote replicas / switch traffic via DNS/LB.
  3) Validate health checks, read/write paths, data consistency.
  4) Post-restore verification and business KPIs.
- Rollback: revert traffic; re-seed replicas; incident report.
- Evidence: timestamps, dashboards, trace links, data diffs.

14.7.2 Deployment Rollback Playbook Template
- Triggers: error rate spike >5%, latency >20%, payment failures.
- Preconditions: previous build healthy; DB rollback scripts ready; feature flags as kill switches.
- Steps:
  1) Flip traffic Blue→Green or Green→Blue.
  2) Apply DB rollback if required; clear/invalidate caches safely.
  3) Monitor SLOs; confirm recovery.
- Communication: incident channel, stakeholder updates.
- Postmortem: root cause, actions, timeline.

14.7.3 On-call Escalation Runbook
- Severity tiers: P1, P2, P3 with SLAs.
- First response checklist: identify blast radius, tenant impact, recent changes.
- Mitigations: rate limit, feature kill switches, degrade non-critical features.
- Escalation matrix: owners for Search, Payments, Dispatch, DB, Infra.
- Handover: shift notes, pending risks, follow-ups.

15. Quality Assurance & Testing Strategy (New)
- Test pyramid & coverage: unit, contract, integration, E2E, load/perf, security; target ≥80% coverage on critical paths.
- Automation: CI executes unit/integration; nightly E2E suites; contract tests for external integrations; smoke tests post-deploy.
- Performance & scale: load tests for peak (e.g., Black Friday/flash sale) with realistic ramp and mix; soak tests; latency/error SLO validation.
- Chaos engineering: staged experiments with guardrails; failure injection at DB, cache, message bus, search; abort thresholds and dashboards.
- Test data mgmt: anonymized/provisioned datasets; synthetic data generators; masking for PII in lower envs.
- Security testing: SAST, DAST, dependency scanning; periodic pentests; secrets scanning in CI.
- UAT: defined acceptance criteria; stakeholder sign-off; traceability from PRD to test cases.

15.1 Test Plan Template
- Mapping: each Acceptance Criteria → Test Cases (IDs), Owner, Priority.
- Environments: Dev, Staging, Pre-Prod; data sources and masking strategy.
- Test types per feature: Unit, Integration, Contract, E2E, Perf, Security.
- Exit gates: pass rate thresholds, defect severity limits, SLO checks.
- Reporting: dashboards, trend lines, flakiness tracking, bug SLA.

15.2 Load/Soak Test Scenarios
- Flash sale: 10x traffic for 15 minutes; ramp-up/ramp-down patterns; cache warm/cold runs.
- Search surge: 2k QPS read with 90/10 read/write; synonyms and typo tolerance enabled.
- Checkout spike: 300 RPS write with payment gateway latency variance.
- Dispatch: 5k concurrent deliveries; 1–5s location updates; geofence events.
- Soak: 6–12 hours steady load; memory/FD leaks; SLO burn monitoring.

16. Approval & Governance (New)
- Approval matrix: Engineering Lead, Product Director, CTO/VP Engineering, Legal (alcohol compliance), Finance (settlements).
- Sign-off criteria: acceptance criteria met; rollout plan validated; risks documented; security and performance checks passed; docs updated.
- Change control: major changes require re-approval; minor updates tracked via changelog with owner/date; semantic versioning for PRD (v2.x additions, v3.x scope changes).
- RACI & versioning: clear decision ownership; PRD repository with version tags and review workflows.
