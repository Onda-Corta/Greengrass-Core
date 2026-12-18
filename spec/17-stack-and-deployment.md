# Stack and deployment

**Decided** 2026-12-15 where [ADR-029](https://onda-corta.github.io/Greengrass-Spec/decisions/029-modular-monolith.html) or the architecture says so. The host is **Open**.

| Layer | Technology |
|---|---|
| Shape | One codebase in one repository with one pipeline, served by a single web server; each tool is a module inside it |
| Backend | TypeScript on Node.js. Hono for the public API (`/api/v1`), the internal API (JSON-RPC 2.0 at `/rpc`) and channel webhooks, in the same Node server as the frontend |
| Frontend | SvelteKit with server-side rendering and progressive enhancement |
| Mobile | Capacitor wrapping SvelteKit; a native Swift path kept open by API-first design and a client-agnostic sync protocol |
| Database | One PostgreSQL per deployment, with PostGIS. Every record is tied to a tenant. One persistence module is the only code that writes SQL, and the one place for tenant scoping, access rules and the audit log |
| On-device | SQLite with SQLCipher |
| Jobs | A job-queue module on PostgreSQL |
| Cache | PostgreSQL; no Redis |
| Search | PostgreSQL full-text search; no Meilisearch |
| Events | An outbox table in each deployment's PostgreSQL; the bus runs over HTTPS by cursor ([§ 7](07-between-organizations.md)); no NATS |
| Objects | S3-compatible, the one store kept outside PostgreSQL; MinIO when self-hosted |
| Secrets | HashiCorp Vault |
| Processes | The web server, the workers and the database run as three processes that scale separately. No Kubernetes until a self-host package needs it |
| Infrastructure as code | OpenTofu where the host has an API, plus Ansible, in the same repository |
| Host | **Open.** EU hosting is allowed (**Decided** by Pablo 2026-12-16). Green Mini, dedicated Apple Silicon Macs in the Netherlands, is under evaluation, on native macOS or on Linux virtual machines; if it doesn't pass, the host goes back to Pablo |
| Email | Self-hosted Haraka or Postfix per country (`REVISIT:` a managed sender may serve the Puerto Rico alpha) |
| Maps | Self-hosted OpenStreetMap tiles, Pelias or Nominatim geocoding, OSRM, Valhalla or GraphHopper routing; commercial fallback |
| Monitoring | Prometheus, Grafana, Loki; a self-hosted status page |
| Connector worker | *Proposed:* Python with Parsons in a sandboxed container per instance, talking only to the event stream |

Each beta client gets its own deployment: a web server, workers, its own PostgreSQL, its own bucket and its secrets, created by one infrastructure module that takes the client as its input; staging is built the same way. A scoping bug therefore can't cross clients, at the cost of running every deploy, migration, backup and alert once per deployment. The same code also runs as one deployment shared by several tenants, or on a client's own servers with the same Ansible roles. A central platform in the incorporation jurisdiction holds the relay (routing metadata only), platform administration, billing and the provisioning orchestrator. Provisioning is fully automated and self-serve, with no human in the loop. Self-hosted clients get the same deployment with auto-update and rollback; security patches apply immediately and cannot be deferred, other updates can be deferred up to about two weeks; no telemetry by default. Default URL `orgname.<product-domain>` (no domain is chosen), custom domains by CNAME with Let's Encrypt.

The **public API** is REST, documented (OpenAPI generated from the Zod schemas), versioned, OAuth2, with full CRUD scoped by the caller's role and scopes — the same operations the product's own screens call, under the same access rules and audit, with no private backdoor ([§ 5](05-surfaces.md)). Per-instance, per-key rate limits with Org Admin overrides and `X-RateLimit-*` headers. **Webhooks** on client-configured endpoints for domain events. The **integration hub** gives every external system a per-instance adapter (auth, rate limits, mapping) with audit logging and health states (Connected, Degraded, Failed; in-app alert, then email after three failures, then a banner for critical integrations); central services are consumed through the same hub. **Payments** go through an adapter interface (create intent, process, refund, status, list, compliance report) with Stripe globally plus ATH Móvil, PIX, PromptPay, UPI, OMT and cash; the client is the merchant of record and contracts its own processor; multi-currency acceptance settles in one currency with the rate logged. **Communications** adapters cover self-hosted email per country (SPF, DKIM and DMARC per client, IP warm-up), provider-agnostic SMS and WhatsApp (Twilio, Vonage, local providers), and social publishing, scheduling and analytics with copy-paste as a mandatory fallback. **Electoral data** follows a standard schema (polling places, candidates, boundaries, results) with per-jurisdiction connectors where feeds exist and CSV import everywhere.
