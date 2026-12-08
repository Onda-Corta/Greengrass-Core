# Stack and deployment

**Decided** where the architecture says so; the backend framework is still to be chosen.

| Layer | Technology |
|---|---|
| Backend | TypeScript on Node.js; framework TBD |
| Frontend | SvelteKit with server-side rendering |
| Mobile | Capacitor wrapping SvelteKit; a native Swift path kept open by API-first design and a client-agnostic sync protocol |
| Database | PostgreSQL per instance, with PostGIS |
| On-device | SQLite with SQLCipher |
| Cache | Redis, per instance or namespace |
| Jobs | BullMQ on Redis or Graphile Worker on PostgreSQL |
| Events | NATS JetStream, one stream per instance; `Verify:` cross-cluster stream export and import |
| Search | Meilisearch or PostgreSQL full-text search |
| Objects | S3-compatible; MinIO when self-hosted |
| Secrets | HashiCorp Vault |
| Orchestration | Kubernetes, cloud-agnostic (Rancher or Crossplane); managed clusters where available, k3s where not; no GKE |
| Infrastructure as code | Terraform or OpenTofu |
| Email | Self-hosted Haraka or Postfix per country (`REVISIT:` a managed sender may serve the Puerto Rico alpha) |
| Maps | Self-hosted OpenStreetMap tiles, Pelias or Nominatim geocoding, OSRM, Valhalla or GraphHopper routing; commercial fallback |
| Monitoring | Prometheus, Grafana, Loki; a self-hosted status page |
| Connector worker | *Proposed:* Python with Parsons in a sandboxed container per instance, talking only to the event stream |

A Kubernetes cluster per country holds that country's instances plus local platform services (provisioning agent, monitoring). A central platform in the incorporation jurisdiction holds the relay (routing metadata only), platform administration, billing and the provisioning orchestrator. Provisioning is fully automated and self-serve, with no human in the loop. Self-hosted clients get container images and Helm charts with auto-update and rollback; security patches apply immediately and cannot be deferred, other updates can be deferred up to about two weeks; no telemetry by default. Default URL `orgname.<product-domain>` (no domain is chosen), custom domains by CNAME with Let's Encrypt.

The **public API** is REST, documented, versioned, OAuth2, with full CRUD scoped by the caller's role and scopes — the same API the frontends use, with no private backdoor. Per-instance, per-key rate limits with Org Admin overrides and `X-RateLimit-*` headers. **Webhooks** on client-configured endpoints for domain events. The **integration hub** gives every external system a per-instance adapter (auth, rate limits, mapping) with audit logging and health states (Connected, Degraded, Failed; in-app alert, then email after three failures, then a banner for critical integrations); central services are consumed through the same hub. **Payments** go through an adapter interface (create intent, process, refund, status, list, compliance report) with Stripe globally plus ATH Móvil, PIX, PromptPay, UPI, OMT and cash; the client is the merchant of record and contracts its own processor; multi-currency acceptance settles in one currency with the rate logged. **Communications** adapters cover self-hosted email per country (SPF, DKIM and DMARC per client, IP warm-up), provider-agnostic SMS and WhatsApp (Twilio, Vonage, local providers), and social publishing, scheduling and analytics with copy-paste as a mandatory fallback. **Electoral data** follows a standard schema (polling places, candidates, boundaries, results) with per-jurisdiction connectors where feeds exist and CSV import everywhere.
