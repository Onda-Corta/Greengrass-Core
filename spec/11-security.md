# Security

**Decided** unless marked.

**Threat model.** Five tiers of actor: state actors (interception, ISP compulsion, cloud access, Pegasus-class spyware, device seizure) as the defining threat; non-state geopolitical actors; political opponents, through social engineering, insiders and leaks; criminal actors; insiders among staff, volunteers and affiliated organizations. The harness is an attack surface, not a tier ([§ 3.5](03-the-agent-harness.md#35-security)). Principles: assume breach, minimize blast radius, minimize collection, encrypt everything, audit everything, default to private, sovereign data and infrastructure, no single point of compromise.

**Isolation tiers**, chosen at provisioning, upgradable without migration downtime:

| Tier | Implementation |
|---|---|
| Standard | Dedicated containers and namespace on a shared Kubernetes cluster; separate database instance |
| Enhanced | Dedicated node pool or separate cluster; separate database |
| Maximum | Separate cloud account; device-bound passkeys may be required; perimeter-exit acknowledgement for every central service |
| Self-hosted | The client's own infrastructure; remote central-service calls disabled by default |

Metadata protection is a separate axis: Moderate by default (detailed access logs purged on a schedule, aggregated analytics, metadata stored apart from content) and Aggressive by opt-in (traffic padding, timing obfuscation, minimal logging, Tor access, domain fronting, duress mode — a secondary passkey opens a sanitized decoy view and silently alerts trusted contacts and the Org Admin).

**Keys.** A platform master key, HSM-backed, sits above per-instance keys. BYOK is the default: the client generates its master key on an Org Admin's device, backs it up by Shamir's secret sharing (N shares, K threshold, as QR or printable cards), and it never touches the platform's infrastructure. Managed keys, held in Vault, are the opt-in. Envelope encryption: data encryption keys per table or field, encrypted under the client's master key and stored beside the data; messaging keys for end-to-end messaging. Contract keys ([§ 7](07-between-organizations.md)) are held by members only. Rotation is the client's decision, with prompts on security events and a reminder at twelve months; it re-encrypts the DEKs only. Loss of a BYOK key means unrecoverable data, by design. There is no identity-service key and no federation key.

**Transport and storage.** TLS 1.2 or later with 1.3 preferred, HSTS, certificate pinning in mobile, mutual TLS between servers. Storage-level encryption everywhere plus application-level encryption on high-sensitivity fields.

**Authentication.** Passkeys by default, cloud-synced below the Maximum tier and device-bound at it; TOTP as an opt-in at Enhanced and Maximum; a magic link as automatic fallback below Android 9, iOS 16 or Chrome 109; password with argon2id for legacy only; no social login. Short-lived access tokens carrying account, instance, role templates and scopes, validated against the instance's own identity service on every request; session length by role; immediate remote revocation; a shift-length token validated locally for field mode. Recovery through trusted contacts within 24 hours. Destructive operations (deleting the organization, revoking all API keys, lowering the tier, removing the last critical integration) need a second Org Admin, or a 48-hour cooling-off with email confirmation for single-admin organizations.

**Authorization.** Stackable role templates (additive, explicit revocations win) crossed with scopes — geographic, team, campaign — enforced server-side at the query layer on every request, with decisions logged.

**End-to-end messaging.** Internal direct messages and groups are end-to-end encrypted by default (Signal Protocol or equivalent); device key pairs are generated at onboarding, public keys registered with the identity service, private keys never leave the device, and a new device is authorized by an existing one. Organization-level key escrow is an opt-in, disclosed in the UI, and is the only way to get full-text search; without it, search is metadata-only plus a local cache. Broadcasts are server-side encrypted under the instance's envelope key, disclosed as such, with no replies. No read receipts; no disappearing messages.

**Operations and disclosure.** Incident response notifies affected clients within hours, an incomplete first notice being acceptable, through several channels, with a pre-arranged external forensics firm. Responsible disclosure from day one, a bug bounty after the pilot. Volunteer devices get warn-but-don't-block on compromise indicators; staff device attestation is an opt-in per organization or role. Application code, data models, APIs, cryptography, clients and authorization are open source; monitoring configuration, anti-surveillance details, provisioning automation and runbooks are not. Incorporation in a privacy-strong jurisdiction (Estonia or Switzerland are the candidates), with architectural inability to comply as the first line (BYOK), a warrant canary and an annual transparency report.

**Operator access** is **Open**. The security spec decided silent, logged read access to client data for the platform team's support and debugging. The sharing-contract decision overrides that for any contracted or compartmented data, where the platform has no read path at all. ADR-022 leaves Onda Corta's access, and what clients are told about who operates the shared infrastructure, undecided. Until that is settled, the no-read-path rule holds wherever a contract exists and the rest stands as written.
