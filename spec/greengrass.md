# Greengrass: Specification v2

**Status:** Draft, 2026-11-27.
**What this is:** A standalone description of the product as the corpus specifies it today. It replaces no document and decides nothing. Every statement here traces to a spec or an ADR of the [Greengrass corpus](https://onda-corta.github.io/Greengrass/), where the history and the reasoning live. History, rationale and superseded designs are left out on purpose. Where the corpus contradicts itself, [§ 22](#22-where-the-sources-disagree) names both sides and this document takes neither.

**How to read the standing marks.** The corpus distinguishes four states, and so does this document. **Decided** means an accepted ADR or a review record says so. *Proposed* means an ADR describes it and nobody has accepted it; build nothing on it as settled. **Open** means the corpus names the question and declines to answer it; do not infer an answer. `Verify:` marks a fact about a third party that nobody has checked; `REVISIT:` marks a term the product side uses without a definition. Unmarked statements in a section carry the section's mark.

---

## 1. The product

**Decided.** Greengrass is a product for political organizations — community movements, unions, political parties and alliances of parties — built on shared infrastructure: a headless Core that every deployment has, plus a catalogue of modules that each client switches on individually. Each client runs its own instance, with its own database, application, keys, identity service and accounts.

| | Greengrass |
|---|---|
| Run by | Blimp.io and Onda Corta |
| For | Community movements, unions, political parties, alliances of parties |
| First clients | PIP, MVC, the Alianza de País |
| Price | Cost, plus a commission that covers the cost of selling |

Greengrass is a **lane** on the Core: configuration over one codebase, never a fork — brand, vocabulary, which modules the catalogue shows, price rules, policy defaults. The Core itself is lane-neutral, nothing electoral lives in it, and it has no name of its own yet; "Greengrass" names the product, not the infrastructure.

**The Core is a per-tenant agent harness, and the chat is its primary interface.** Every instance carries one harness. It acts only as a person's hands, inside that person's own permissions, and every write it makes is confirmed by that person at the moment it happens. Every model call in the product passes through the instance's own model router, under a provider policy the client sets — including a model the client hosts itself. [§ 3](#3-the-agent-harness) specifies this. It is the single most consequential decision in the corpus and it binds the whole Core.

**Target markets.** Puerto Rico first (Spanish and English), then pilots in Brazil (Portuguese), Thailand (Thai), India (Hindi, English and regional languages) and Lebanon (Arabic, French, English; right-to-left). Every first client is Puerto Rican.

**The demonstrations.** Two things exist today as working demonstrations, and neither is specified capability. The first is the pre-MVP pitch: a campaign assistant on Telegram drafts the day's posts and a real candidate approves each one from their phone. Its code lives in a separate private repository; it holds no voter, donor or member records and publishes nothing. Its assistant is what the corpus calls the Campaign Agent: the chat with the content modules enabled, a persona and a module set, not a module. The second is the **Media Monitor**, the same kind of thing: a working demonstration, not specified capability. It monitors broadcast media in Puerto Rico — radio and TV streams and weekly podcasts — captures them on a schedule, transcribes them locally with Whisper, publishes a machine-readable corpus, and summarizes each programme and the day with a language model, chosen in configuration and switchable at runtime. On top of the neutral summary it applies lenses, one per client's reading of the day, the Alianza's first, and it catalogues every commercial message in the transcripts by ad and advertiser. Readers see a Spanish-language page; the corpus is behind a token-gated API. Its code lives in a second private repository, `Onda-Corta/monitor`. What the corpus specifies as monitoring is the Capture service and the three modules on it ([§ 6](#6-modules), [§ 13](#13-central-services-and-builders)), and that build stays gated on the Iteration 0 corpus probe; the demonstration is the standing proof that the capture and transcription part works for one country.


---

## 2. Vocabulary

The vocabulary is *Proposed* in ADR-022 except where a term's referent is itself decided. This document uses it throughout, and uses **client** for the organization and **instance** for its deployment; the older documents say *tenant* for both, and entity names in [§ 9](#9-data-model) keep that word where the schema does.

| Term | Meaning |
|---|---|
| **Core** | What every instance always has. Headless, lane-neutral, never dependent on a module. |
| **Lane** | A product and brand built on the Core; Greengrass is one. Configuration, not a fork. |
| **Client** | An organization that buys the product. An alliance of parties is a client like any other; "lightweight" means few modules enabled. |
| **Instance** | A client's own deployment: database, application, keys, identity service, event stream, harness. |
| **Module** | The unit a client enables and the catalogue lists. Described by a manifest. Made of in-tenant components, central-service calls, or both. |
| **In-tenant component** | Code that runs inside the instance. (Older documents say "internal module".) |
| **Central service** | Code that runs platform-side for one client per call and keeps nothing between calls: Capture, Analysis, Builders, channel transport. |
| **Surface** | Where a person does the work: the chat, the admin UI, or the field app. |
| **Connector** | A link to an outside tool such as NationBuilder. Lives in the integration hub; not a module. |
| **Agent harness** | The per-instance mechanism every AI capability runs inside. One per instance, never cross-instance. |
| **Declared operation** | An operation a module's manifest names, marked read or write. The model chooses only among these. |
| **Persona** | The harness with a name, instructions, designated context and a declared operation set. One harness, many personas. |
| **Coach** | A persona that advises, explains and drafts for a role. *Coach* and *Coaching* in English and Spanish alike; never "eCoach", *asistente*, *agente* or *concierge*. |
| **Designation** | An Org Admin's act of naming a corpus the harness may ground in regardless of who is asking. Logged; listed in one auditable place. |
| **Model router** | The one path from an instance to any model. Holds the client's provider policy; meters every call. |
| **Sharing contract** | The single mechanism for data flow across any boundary between parties. Field by field, deny by default. |
| **Compartment** | A sharing contract whose parties are named individuals. |
| **Event stream** | The per-instance stream of domain and usage events; the integration spine. |
| **The bus** | Contract-filtered exports of one instance's stream to the instances it has contracts with. |
| **Entitlement** | One record per client per central service, created when an Org Admin enables it; carries one scoped credential and a spend cap. |


---

## 3. The agent harness

**Decided** throughout unless marked. This section is the posture every other section works under.

### 3.1 The thesis

The Core is a per-tenant agent harness. One harness per instance, inside the client's own encryption boundary. It reads what it is allowed to read, holds only the credentials the client has entitlements for, and reaches action only through operations declared in module manifests. The chat is its primary interface and acts as the person's hands: under the invoking person's own role, scopes and sharing contracts. Reads need no confirmation; writes always do. It never acts in the background. The audit log records the person as the actor and the chat as the channel. The model chooses among declared operations and cannot invent one.

*Machine proposes, human disposes* is a stated cross-cutting principle with three forms:

1. **No agent dispatches.** Nothing reaches a recipient except through a person's send, or a schedule a person set. The harness holds no credential to channel transport.
2. **Every write is confirmed** by the person at the moment it happens, by a tap on a card that shows the operation and its target in plain language.
3. **Exceptions are enumerated,** never implicit. The enumeration is the human gates of the five earlier AI features (activism drafting, translation, the onboarding concierge, BYOM, text builders), which stand as narrow harness configurations with their bounds unchanged.

A capability that stays inside this posture — the person's scope, declared operations, confirmed writes, entitled credentials, the router — needs no further review. Anything beyond it (an agent that dispatches, an unconfirmed write, a read scope of the harness's own) is a new ADR.

### 3.2 Read scope, per source

The harness holds no read scope of its own.

| Source | Rule |
|---|---|
| Interactive reads | The invoking person's scope, at the moment they ask: CRM, support scores, donation totals, whatever their role and contracts include. |
| Designated sources | Corpora an Org Admin designates for grounding regardless of the invoker's scope — strategy documents, the knowledge base, the context layer, geo data — per audience: org-wide, per role, per coach. Designation is logged and listed in one place. A document held under a sharing contract cannot be designated. |
| Compartmented data | Only under the invoking person's own contract, never more than they could read, never in the background. Logged as that person's read through the harness. The no-superuser-read-path rule binds here absolutely, operators and support included. |
| Background reads | Only for a schedule a person set: designated sources plus the subscriber's scope, evaluated at preparation time. Never compartmented data. |
| Excluded | Credentials, keys and secrets; private messages not addressed to or shared with the invoker; anything a lane's policy marks off-limits. |
| Cross-instance | Never a reach, only a delivery. Material from another organization arrives as contract-filtered events on the bus, then sits in this instance under the contract it came under and is read under the compartmented rule. An alliance's harness reads the alliance's instance, never a member's. |

### 3.3 The model router

One router per instance is the only path to a model. Every model call — chat, coaches, builders, translation, the concierge — goes through it; no feature calls a provider directly. The router holds the client's provider policy, picks provider and model per call, and emits a metered usage event with an actor for each.

**Provider policy is per client.** BYOM extends to any endpoint the client names, a self-hosted model included, so inference can stay entirely inside the client's infrastructure. The platform default is metered and priced by the lane's rule. **Routing rules by data class**, set by the client from lane-supplied defaults: public corpus material may go to an external API; prompts carrying personal data only to providers meeting the client's residency rules; compartmented data never leaves the encryption boundary and reaches only in-boundary endpoints. Standing requirements for any provider: no training on client prompts or data; declared retention limits; disclosed as a sub-processor where the law requires. Naming an external endpoint shows a plain-language warning that the data will leave the encryption boundary. Provider credentials live in the instance's key store. An admin settings screen for all of this is owed and not yet drawn.

### 3.4 Audit and retention

Person = actor, harness = channel. Every harness-mediated read or write logs the person, the harness component (the chat, a named coach, a builder), the manifest operation, and for writes the confirmation reference. A **trigger** field records what the harness responded to: a request, a confirmation tap, or a schedule a person set. No non-human actor type exists and none will be added. Prompt and response bodies go to the Operational retention tier (90 days to 5 years, default 2); call metadata (who, channel, provider, model, router policy version, tokens and cost, operation, confirmation reference) goes to the audit tier indefinitely. Model output shows **provenance** — the sources and context it drew on, the operation, the model and provider, citations for factual claims — rather than a chain of reasoning. Rule-based suggestions still show their rule and inputs. The audit viewer gains a channel facet (owed).

### 3.5 Security

The harness enters the threat model as an attack surface, not a principal: the confused deputy. Prompt injection is a named threat; its vectors are monitored articles and posts, inbound messages and email, CSV imports, web pages, and bus events from counterparties. Countermeasures are architectural: untrusted content is data, never instructions, and is marked so at ingestion; injection can propose but never dispose, because a steered harness still has only declared operations and every write needs a tap; exfiltration is bounded by routing, since compartmented data cannot reach an external endpoint; attempts are logged. The harness holds no credential, key, read scope or dispatch path of its own, so it cannot become a concentration point.

### 3.6 Compliance

The platform makes no solely automated decision with legal or similarly significant effect, and the harness keeps it so: persons decide, every action traces to a person, provenance is inspectable, deletion and export extend to prompt and response bodies. Support scores are rule-computed profiling read under the invoker's scope; the lawful-basis analysis rests with the client as controller. A prompt carrying personal data to an external endpoint is a cross-border transfer; the routing rules are the client's transfer decisions as configuration, and the per-call audit record is the transfer log. Platform-default providers are on the platform's DPA and sub-processor list; a BYOM provider is the client's own sub-processor. Each client receives a standing document of the harness's data handling for its compliance officers and electoral authorities.

### 3.7 Offline and cost

No harness step sits on any offline-required path: canvassing, voter registration, event check-in, poll-watcher results, sync. A manifest may not declare a field capability that depends on a model call. Without a connection the harness surfaces show a "needs a connection" state and keep cached conversations readable; the admin UI and field app are unaffected. No queued writes exist, because every write is confirmed live. A missed scheduled briefing is visibly absent. Inference is a metered usage event priced by the lane's rule; under BYOM the provider bills the client directly. With the chat as a main surface, inference is a cost of ordinary daily work.

### 3.8 Personas and coaches

| Persona | Instructions | Context | Operations |
|---|---|---|---|
| The chat | — | the client's designations | every enabled module's |
| Bounded coach | a role's, or written by the organization | documents designated for it | none |
| Coach with operations | as above | as above | declared; "the chat by another name" |
| Campaign Agent | — | — | the content modules' |

**Coaching is part of the Core (Decided).** A coach is a persona with a role's instructions and context documents: a conversation with a model that advises, explains and drafts. Role coaches exist for every role template except Supporter; a lane supplies their starting instructions (*Proposed*). An organization may write its own coaches (*Proposed*). All coaches draw on the organization's **context layer** (*Proposed*): mission and voice, guardrails (topics declined, positions never taken, words avoided — a coach that hits one says so and points to a person), and context documents from the content store, each coach using only those designated for it.

**The bounded coach is outside the gate and may ship (Decided).** A person opens it. It reads only the conversation, its attachments and the documents designated for it. It never speaks first, never acts, never reads records, holds one credential. It states no fact about the organization that is not in the conversation or its context; it cites — the organization's own statements by document, published ideas by author and work. It never decides anything about a person: no scoring, ranking or labelling. It needs a connection. A draft leaves it only by copy, and then enters that content's approval. Conversations are private to the person: an Org Admin sees counts and cost, never content; a person may share a conversation as a logged read-only copy inside the instance. The onboarding concierge keeps its stricter knowledge-base-only rule; coaches route election-law questions to it or to staff.

**Permitted under the posture, not yet specified.** Each of these needs its own spec before it ships, and none is described here as capability: briefings (a schedule a person set, over designated sources and the subscriber's scope); recommended actions; acting from a coach (*Add task*, *Reach out*, as declared writes with a card); record reads (declared read operations within the person's scope); coaches on Telegram or Signal.


---

## 4. The Core

Every instance gets all of this, always, whatever modules the client enables. The Core is headless: each item is an API with events and has no screens of its own beyond what the admin UI needs to configure it. The grouping is *Proposed*; the standing of each row is its own.

| Group | Contents | Standing |
|---|---|---|
| Trust | Isolation tiers; identity and passkeys, one identity service per client; keys and BYOK; sharing contracts; the audit log | **Decided** |
| Data: the CRM | People and the omni-list; record types; consent per channel and per purpose; dedup by suggest-and-confirm; segments; import and export; third-party sync | **Decided** |
| Content | Content store; versioned assets; approval pipeline in rounds | *Proposed* grouping; the pipeline is **Decided** |
| Delivery | Channel transport with consent checks, frequency caps, the quiet window and mutual suppression | *Proposed* grouping; each layer **Decided** |
| Commerce | Catalogue, entitlements, metering | **Decided** |
| Events | The per-instance event stream; the bus, with its export filter and import landing | **Decided** |
| Coaching | Role coaches; coaches the organization writes; the context layer | **Decided** in the Core |
| The agent harness | The harness, its model router and personas; declared operations; the human gate | **Decided** |
| Lane configuration | Brand, vocabulary, catalogue visibility, price rules, policy defaults | *Proposed* |
| Plumbing | Integration hub and connectors; AI abstraction (BYOM); localization; the offline sync engine; the public API and webhooks | *Proposed* grouping; components **Decided** |

The CRM is in the Core because one person record, consent and dedup underlie nearly every module, and keeping them in one place is what makes a person's opt-out hold everywhere inside an instance. A module that does not use the CRM still runs with it empty. Two comms-intelligence primitives are *Proposed* as Core: the actor graph (outlets, ownership, journalists, analysts) as CRM entities and relationships, and the claims ledger (claim, sources, verification status, approved response) as a content item. The compartmented dossier stays module-specific. Nothing electoral lives in the Core; the voter file's placement is **Open** ([§ 6](#6-modules)).


---

## 5. Surfaces

*Proposed* as a split; the chat's position is **Decided**. Three surfaces call the same public API; none is privileged, and there is no internal-only API. A chat user can do nothing the admin UI would refuse them. Manifests declare what a module puts on each surface, and navigation is built from the enabled modules.

| Surface | For |
|---|---|
| **The chat** | Most of a staff member's or candidate's daily work: approving content; asking questions; drafting with a builder; notifications and daily briefings; simple record updates; the media digest; fundraising totals and RSVP counts. Not field work. |
| **The admin UI** | Work that needs a screen: imports and column mapping; sharing contracts and coalition setup; key ceremonies, BYOK and security settings; turf cutting and maps; segments; dedup at scale; compliance reports; the GOTV war room; module and connector settings. Most of the 240 wireframed screens live here. |
| **The field app** | Canvassing, voter registration, event check-in, poll-watcher results. The offline surface. |

**Open:** the default chat channel — in-app, Telegram, Signal, or decided per client. WhatsApp's business terms bar political parties, so it is never assumed. See [§ 22](#22-where-the-sources-disagree) for the two readings in the corpus. Also owed: re-tagging each wireframed screen by surface.


---

## 6. Modules

### 6.1 The contract

*Proposed*, except where marked. Every module ships a manifest declaring:

- **Data** — schema extensions to Core entities, its own tables, retention classes.
- **Dependencies** — the modules it requires, and what happens to its data when it is disabled (**Open**: kept read-only, exported, or purged on the operational schedule).
- **Events** — what it publishes and consumes on the bus.
- **Access** — the role templates and permissions it contributes.
- **Surfaces** — its chat operations, each marked read or write, with the confirmation card for writes; its admin screens and navigation entries; its field capabilities and offline behaviour.
- **Services** — the central services it calls, and so the entitlements it needs.
- **Perimeter** — what data leaves the encryption boundary; which isolation tiers and jurisdictions it supports.
- **Harness** — the personas it contributes, the context sources it offers for designation, the data classes its operations touch.
- **Posture standing** — read scope, tool authority, autonomy and credential breadth, declared against [§ 3](#3-the-agent-harness). Inside the posture: no review. Beyond it: a new ADR.

First-party modules ship in the deployment image and are switched on by entitlement; there are no per-module deployments, and nothing is enabled by default. **Decided:** modules are built by the project itself first, and the contract is designed so that vetted partners can build later — which requires API parity, the manifest, signed packages and no internal-only API from the start.

### 6.2 The catalogue

*Proposed*; the names are the product side's.

| Module | Builds on | Note |
|---|---|---|
| Radio & TV monitoring | Capture (broadcast, transcribed), actor graph | Gated on the Iteration 0 corpus probe; transcription is a metered cost |
| Social monitoring | Capture (public accounts) | Gated on Iteration 0; public accounts only |
| Press summary | Capture (press), text builder | Gated on Iteration 0 |
| Ad-art builder | Builders, content pipeline, brand templates | Generated images carry the consent and provenance conditions of [§ 13](#13-central-services-and-builders) |
| Content distribution | Channel transport, content pipeline, CRM | Outreach, press and social |
| Crisis management | Monitoring, claims ledger, talking points | Named, not specified |
| Polls & surveys | CRM, channel transport | Named, not specified; a client's own polling never enters the shared corpus |
| Events & volunteers | CRM | Field check-in |
| Fundraising & payments | CRM, payment adapters | **Decided:** one module with a shared payment layer (the adapters) and donation handling on top: contribution limits, campaign-finance reporting, alliance splits |
| Street operations | Voter File, offline engine | Canvassing, voter registration, GOTV |
| Voter File | Core CRM | **Recommended, not decided** as a Greengrass module outside the lane-neutral Core. Until decided the voter data stays on the Person record as [§ 9](#9-data-model) shows |
| Electoral analysis | Analysis, Voter File, geography | Not scheduled |
| Coalition Trust | CRM, bus, mutual suppression | The MVP ([§ 20](#20-the-mvp)); alliances of parties |
| Opposition research & vetting | Analysis, compartments | Legal review per country |
| Activism | CRM, text builder | Public pages |

Not modules: the Campaign Agent (a persona plus a module set) and connectors.


---

## 7. Between organizations

**Decided.** Cross-organization flow is contract-filtered event exports between instances. No central component holds or mediates another organization's data.

**The sharing contract** is the one mechanism for data flow across any drawn boundary; roles govern only inside a boundary. Parties are an alliance, a party or organization, a candidate, a campaign, or a compartment, through a polymorphic party reference. A contract grants field by field, deny by default. Terms are uniform at every rung: unanimous to expand a grant, unilateral to contract it; revocation is never silent and cuts ongoing access without clawing back what was delivered; deadlock is the status quo. The platform is never a party and never a tiebreaker. Keys scope to contracts: a contract's keys are generated and held by its members, never by the platform, and rotate on every membership change. Person-level consent overrides contract terms.

**Compartments** are contracts whose parties are named individuals. Creation is unilateral, growth by unanimity of the current members, departure unilateral; a member leaving the organization loses standing. Reads on compartmented records are logged at both metadata tiers. The platform has no read path, with no exception for support or debugging.

**The bus.** Each instance's event stream carries domain events (`person.created`, `consent.changed`, `interaction.recorded`, `donation.received`, `content.approved`) and usage events. The **export filter**, a Core component, compiles each contract into a source-side filter applied before publication, so nothing raw crosses; a contract change recompiles the filter, revocation stops the export there. Schema versions are declared per export, and an export never emits a version the receiver has not declared. The **import landing**, a Core component, writes delivered events into the receiver's store, tagged with their contract and marked untrusted — data, never instructions. `consent.changed` crosses every contract covering the person ahead of other events. Payloads travel encrypted under the contract's keys; any relay the platform operates sees routing metadata only. Durable consumers absorb intermittent connectivity. An alliance is a third instance that subscribes to its members' exports and publishes back joint campaigns, suppression requests and shared talking points. `Verify:` NATS JetStream's export and import of streams across accounts, leaf nodes, separate clusters and clouds is unconfirmed.

**Mutual suppression** is Core Delivery, not a catalogue entry: a request and reply over the bus on a blind index keyed per alliance contract, run before every send as the third send-time layer after consent and frequency caps. A member that does not answer is not a veto. Cross-organization dedup beyond that blind index has no mechanism and is **Open**.

**`alliance_pays`.** An affiliation carries `billing_mode`: `member_pays` (default) or `alliance_pays`, in which the alliance pays its members' metered costs. Results land in the member's instance under the member's keys; the payer sees service, units and cost, never content. Set at onboarding and shown on each affiliation request; changing it on a live affiliation needs both Org Admins.


---

## 8. Identity

**Decided.** Each instance runs its own identity service — credential store, session manager, recovery service — and holds its own accounts. An account (credentials, name, contact details, language preference) exists in one instance only. A person who works in two organizations has two accounts, with no tenant selector and no single sign-on; SSO, if ever added, is an opt-in trust between instances, never a shared service. Consent and communication preferences live in the Core CRM of each instance; an opt-out holds across its instance and reaches another organization only under a contract, over the bus. Identity data lives with the client's data, in the same country, tier and keys. Locked-out Org Admin recovery is a per-instance operator procedure: verification through the registration channel, a 72-hour cooling-off, notification of all organization contacts.

Three things the earlier shared identity provided now have no replacement and are **Open**: a donor's own record across organizations; account portability when an organization closes; a single person-level sharing opt-out binding every organization at once.


---

## 9. Data model

**Decided** unless marked. Entity names below are the schema's and keep *tenant*.

### 9.1 Platform level (metadata only; no record of any person)

| Entity | Key fields |
|---|---|
| `TenantRegistration` | entity_type (alliance / party_org / candidate), country, hosting_tier, encryption_model (byok / managed), key reference, affiliations[], billing_info, entitlements[], status |
| `Affiliation` | parent, child, affiliation_type (alliance_member / party_candidate), sharing_contract, billing_mode (member_pays / alliance_pays), status |
| `ServiceCatalogueEntry` | service, countries[], hosting_tiers[], supplier, unit, pass-through unit price, allocation_method, data_leaves_perimeter |
| `Entitlement` | tenant, catalogue_entry, scoped credential reference, acknowledged_perimeter_exit, spend_cap, billed_to, status, enabled_by |
| `UsageEvent` | tenant, entitlement, actor (always a person; channel and trigger record harness mediation), contract_reference, units, supplier_cost, billed_to, occurred_at. Audit tier; no content |

### 9.2 Instance level

| Entity | Notes |
|---|---|
| `Account` | One per person who logs in to this instance: encrypted phone and email, name, language_preference, communication_preferences per channel and purpose, passkey credentials, trusted contacts |
| `Person` (the omni-list record) | account_id nullable; record_types[] (voter / donor / volunteer / supporter / contact / candidate / staff); voter_data (precinct, registration_status, voting_history as participation only, support_score, demographics); donor_data (history, recurring, compliance_info encrypted); volunteer_data (role_templates, scopes, team, shifts, hours, training_completion with `required_before_field`); tags, segments, communication_history, household, notes (encrypted), merged_from[], external-ID crosswalk |
| `Campaign` | type (electoral / advocacy / voter_registration / fundraising / gotv), status, geographic_scope, parent |
| `GeographicArea` | Hierarchical, levels configurable per country, GeoJSON boundary in WGS 84; pre-loaded for the five target countries, importable elsewhere |
| `Turf` | Ordered walk list → Person, assignee, status, stats; campaign-defined, not administrative |
| `CanvassingInteraction` | person, canvasser, turf, contact_result, script_responses, notes (encrypted), recorded_at on device, synced_at on server, device_id, location |
| `CanvassingScript` | Versioned; active shifts are version-locked; templates are copies |
| `Donation` | amount, currency, type, method (card / pix / upi / promptpay / cash …), covers_fees, event and ticket fields (tickets are donations), compliance_data (encrypted), audit trail |
| `Event` | type, rsvp_settings, rsvps[], attendance[] |
| `Communication` | channel (email / sms / whatsapp), purpose (transactional / event / fundraising / gotv / activism / newsletter), segment, stats |
| `ContentItem` | content_type, variants[] {language BCP 47, body, status (draft / ai_generated / human_reviewed / published), reviewed_by}, source_language; rounds and versioned assets per [§ 14](#14-the-content-pipeline) |
| `AuditEntry` | actor (a person, or a Platform Admin on the separate platform trail), action, entity, encrypted diff, ip, device, timestamp; channel and trigger for harness-mediated actions |

### 9.3 Integrity rules

- **Full audit trail.** Every mutation logged; immutable, undeletable by anyone including a Platform Admin, who has a separate immutable trail of their own. Reads are not logged, except on compartmented records.
- **Dedup by composite matching.** Mobile phone (E.164) primary, email secondary, national or voter ID definitive, name plus address fuzzy; weights per deployment. Three tiers: 95% and above auto-merges with an audit entry and a 30-day rollback window; 70–94% goes to a review queue; below 70% is ignored. Thresholds are configurable per organization. Suggest-and-confirm is the rule everywhere else; sync never merges on its own.
- **Merge-and-flag on conflict.** Conflicting records from different devices are both kept and flagged for the Data Manager. Automatic rules for the uncontentious: last write wins on simple fields, additive merge on interactions, server wins on assignments, client wins on in-progress field work.
- **Full export.** All data with relationships, in open formats with a documented schema, as a contractual portability guarantee. An export over 100 records requires a reason from a fixed list, logged.
- **Dynamic segments** refresh on access and daily; the screen shows when.

### 9.4 Data classes

The router's three classes — public, personal, compartmented — and where each may go are in [§ 3.3](#33-the-model-router). Two further rules apply to storage: high-sensitivity fields get application-level encryption (a blind index for phone, email and national ID; decrypt-on-read for notes, compliance data and support scores), and all political data is treated as sensitive everywhere, at the LGPD/GDPR level.

### 9.5 Retention tiers

| Tier | Holds | Default | Bounds |
|---|---|---|---|
| Operational | Message bodies, attachments, canvass responses, GOTV data, shift logs, prompt and response bodies | 2 years | 90 days to 5 years, Org Admin sets |
| Compliance | Donations, receipts, tax documents, filings | Per local law | 5 to 10 years; not deletable before the legal minimum |
| Audit trail | Action metadata only, model-call metadata included | Indefinite | Not deletable |
| Import rollback | Undo for imports | 30 days | 7 to 90 days; expires on its own |

A deletion request purges operational content and keeps the metadata skeleton; a compliance hold blocks purge until the legal minimum passes. Dossiers from opposition research expire at the end of the election cycle.


---

## 10. Offline and sync

**Decided.** Canvassing, voter registration, event check-in, GOTV door-knocking and poll-watcher results work fully offline. Everything else needs a connection and degrades visibly — greyed out with an offline badge, never hidden. Phone banking, outbound sends, dashboards, onboarding and activism do not work offline, and neither does any harness surface.

The model is event sourcing: every mutation is an immutable event (who, what, when, which device); state is a materialized view; events replay to the server in order with idempotency; the event log is the audit trail. On the device: SQLite with SQLCipher, the key derived from the field session token and destroyed at session end or revocation. Only operational data goes to a device — name, address, age, prior contact result, script — never notes, scores, donations, IDs or communication history. A walk list is 50 to 200 addresses; map tiles are pre-cached for the turf plus a 500 m buffer.

The protocol: pre-shift download (walk list, script, roster, checkpoint) → local queue during the shift, pushing and pulling when connected → end-of-shift final sync, shift event, wipe. Walk lists refresh by server push to connected devices (voters who have voted drop off) with pull-to-refresh as fallback. Five connectivity states — Connected, Stale, Syncing, Offline, Error — with the sync timestamp always shown in field mode, amber after 12 minutes offline, and record staleness tiers at one hour, one day and one week. Sync is battery-aware. Offline check-in duplicates resolve to the earliest timestamp, with the duplicate logged. On the bus, durable consumers let an instance that was offline catch up.


---

## 11. Security

**Decided** unless marked.

**Threat model.** Five tiers of actor: state actors (interception, ISP compulsion, cloud access, Pegasus-class spyware, device seizure) as the defining threat; non-state geopolitical actors; political opponents, through social engineering, insiders and leaks; criminal actors; insiders among staff, volunteers and affiliated organizations. The harness is an attack surface, not a tier ([§ 3.5](#35-security)). Principles: assume breach, minimize blast radius, minimize collection, encrypt everything, audit everything, default to private, sovereign data and infrastructure, no single point of compromise.

**Isolation tiers**, chosen at provisioning, upgradable without migration downtime:

| Tier | Implementation |
|---|---|
| Standard | Dedicated containers and namespace on a shared Kubernetes cluster; separate database instance |
| Enhanced | Dedicated node pool or separate cluster; separate database |
| Maximum | Separate cloud account; device-bound passkeys may be required; perimeter-exit acknowledgement for every central service |
| Self-hosted | The client's own infrastructure; remote central-service calls disabled by default |

Metadata protection is a separate axis: Moderate by default (detailed access logs purged on a schedule, aggregated analytics, metadata stored apart from content) and Aggressive by opt-in (traffic padding, timing obfuscation, minimal logging, Tor access, domain fronting, duress mode — a secondary passkey opens a sanitized decoy view and silently alerts trusted contacts and the Org Admin).

**Keys.** A platform master key, HSM-backed, sits above per-instance keys. BYOK is the default: the client generates its master key on an Org Admin's device, backs it up by Shamir's secret sharing (N shares, K threshold, as QR or printable cards), and it never touches the platform's infrastructure. Managed keys, held in Vault, are the opt-in. Envelope encryption: data encryption keys per table or field, encrypted under the client's master key and stored beside the data; messaging keys for end-to-end messaging. Contract keys ([§ 7](#7-between-organizations)) are held by members only. Rotation is the client's decision, with prompts on security events and a reminder at twelve months; it re-encrypts the DEKs only. Loss of a BYOK key means unrecoverable data, by design. There is no identity-service key and no federation key.

**Transport and storage.** TLS 1.2 or later with 1.3 preferred, HSTS, certificate pinning in mobile, mutual TLS between servers. Storage-level encryption everywhere plus application-level encryption on high-sensitivity fields.

**Authentication.** Passkeys by default, cloud-synced below the Maximum tier and device-bound at it; TOTP as an opt-in at Enhanced and Maximum; a magic link as automatic fallback below Android 9, iOS 16 or Chrome 109; password with argon2id for legacy only; no social login. Short-lived access tokens carrying account, instance, role templates and scopes, validated against the instance's own identity service on every request; session length by role; immediate remote revocation; a shift-length token validated locally for field mode. Recovery through trusted contacts within 24 hours. Destructive operations (deleting the organization, revoking all API keys, lowering the tier, removing the last critical integration) need a second Org Admin, or a 48-hour cooling-off with email confirmation for single-admin organizations.

**Authorization.** Stackable role templates (additive, explicit revocations win) crossed with scopes — geographic, team, campaign — enforced server-side at the query layer on every request, with decisions logged.

**End-to-end messaging.** Internal direct messages and groups are end-to-end encrypted by default (Signal Protocol or equivalent); device key pairs are generated at onboarding, public keys registered with the identity service, private keys never leave the device, and a new device is authorized by an existing one. Organization-level key escrow is an opt-in, disclosed in the UI, and is the only way to get full-text search; without it, search is metadata-only plus a local cache. Broadcasts are server-side encrypted under the instance's envelope key, disclosed as such, with no replies. No read receipts; no disappearing messages.

**Operations and disclosure.** Incident response notifies affected clients within hours, an incomplete first notice being acceptable, through several channels, with a pre-arranged external forensics firm. Responsible disclosure from day one, a bug bounty after the pilot. Volunteer devices get warn-but-don't-block on compromise indicators; staff device attestation is an opt-in per organization or role. Application code, data models, APIs, cryptography, clients and authorization are open source; monitoring configuration, anti-surveillance details, provisioning automation and runbooks are not. Incorporation in a privacy-strong jurisdiction (Estonia or Switzerland are the candidates), with architectural inability to comply as the first line (BYOK), a warrant canary and an annual transparency report.

**Operator access** is **Open**. The security spec decided silent, logged read access to client data for the platform team's support and debugging. The sharing-contract decision overrides that for any contracted or compartmented data, where the platform has no read path at all. ADR-022 proposes that operators be scoped to the lane they run, and leaves Onda Corta's access, and what clients are told about who operates the shared infrastructure, undecided. Until that is settled, the no-read-path rule holds wherever a contract exists and the rest stands as written.


---

## 12. Compliance

**Decided** unless marked. Design for the strictest jurisdiction first; architectural compliance over policy; local counsel before every launch.

| Constraint | Statement |
|---|---|
| Roles | The platform is processor; the client is controller. A DPA per client; a sub-processor list covering hosting, email, payments and model providers; a DPIA template. |
| Data subject rights | Access by self-service export; correction; deletion through a request flow with compliance holds that the client decides on, with jurisdiction guidance and SLA timers; portability in JSON and CSV; objection; one-click consent withdrawal. The client handles every supporter request; the platform supplies the tooling. |
| Cross-border | Client data stays in-country by default. Alliance sharing that crosses a border needs standard contractual clauses or equivalent and a transfer impact assessment. A model prompt carrying personal data to an external endpoint is a transfer ([§ 3.6](#36-compliance)). Compartmented data never crosses. |
| Automated decisions | None with legal or similarly significant effect. No automated content filtering. |
| Consent | Per channel and per purpose, with smart defaults by opt-in context; checked at send time; one-click unsubscribe takes effect immediately; a consent audit trail. TCPA prior express written consent in the US and Puerto Rico; CAN-SPAM; LGPD with no pre-checked boxes; PDPA separate explicit consent and parental consent for minors; DPDPA notices in English or an Eighth Schedule language. |
| Campaign period | Per-client start and end dates; per-jurisdiction channel restrictions; hard enforcement by default, warnings selectable. |
| Disclaimers | Jurisdiction "Paid for by" text auto-appended, configurable, presence-checked on outbound public content, with records kept. |
| Foreign contributions | Two tiers: the obviously ineligible blocked at payment in real time; edge cases (diaspora, dual citizens, incomplete information) held in escrow for manual approval. Nationality and residency are collected. |
| Contribution limits | Real-time checks; anonymous thresholds; employer and occupation where required; alliance donations reported as split donations. |
| Reporting | Built-in generators for priority jurisdictions, FEC first; structured export everywhere from day one; per-jurisdiction reporting modules behind an adapter. |
| Lawful access | Answer that the platform does not possess the keys; direct the authority to the client; challenge the legal basis anyway; notify the client unless gagged; count it in the transparency report. |
| Corporate | A single entity in the incorporation jurisdiction, with subsidiaries where a market demands one (India under FCRA likely; Brazil under the TSE possibly). |

Per market, the binding decisions are: **Puerto Rico** — FEC and CEE regimes, the foreign-national ban, itemization above $200 with employer and occupation, TCPA and CAN-SPAM, Act 111-2005 breach notice; **Brazil** — TSE-aware channel management that enforces TSE rules (volume limits, content restrictions, no bulk WhatsApp) only during the configured campaign period, LGPD with political opinion as sensitive data, real-time DivulgaCandContas reporting, no corporate donations, PIX; **Thailand** — prominent lèse-majesté warnings with the client responsible and no automated filtering, PDPA, and BYOK plus the aggressive metadata tier because the Computer Crime Act can compel keys, PromptPay; **India** — technology-vendor positioning under FCRA that requires a formal Indian legal opinion before any pilot, DPDPA, Model Code of Conduct enforcement in the campaign period, data localized in India, BYOK against IT Act §69 decryption demands, UPI; **Lebanon** — GDPR as a contractual baseline, Law 44/2017 spending caps and 60-day post-election disclosure, cash and OMT, and the self-hosted option and aggressive tier as essentials.


---

## 13. Central services and builders

**Decided.** Four central services run platform-side for one client per call, under that client's credentials, keys and contracts, and retain nothing between calls — shared code, never shared state. Output lands where the client's contracts say. A client's own commissioned polls are the client's data and never enter any shared corpus. Public data is the one thing that may be shared, within a country, and only the data: queries stay scoped to the client and are never aggregated.

| Service | Does | Reads | Output | Schedule |
|---|---|---|---|---|
| Capture | Collects published press, broadcast (TV, radio, podcasts; transcribed), public social accounts, published polls | Public sources only; never closed messaging | The client's monitoring inbox | Gated on the Iteration 0 corpus probe; under 30% reachable coverage in Brazil drops it |
| Analysis | Electoral analysis over published results; delivery of opposition research and self-vetting findings | Published results; research findings, never shared | The client; research into the compartment its contract names | Research in Iterations 4–6; electoral analysis unscheduled |
| Builders | Drafts text, images or video from a person's brief | Only the brief, the selected talking points and the attached assets — no path into contacts, voter records, messages, donations or compartments | A draft in the client's instance, marked generated, entering the approval workflow for its kind | Text in Iteration 7; image and video accepted on the same terms |
| Channel transport | Email, SMS and WhatsApp sends; distribution to social accounts | The client's own messages | The recipient, after the three send-time layers | Specified |

**Builders** have none of the harness's gated properties: a person invokes one, it reads what it is handed, it returns a draft and never a send, it holds no channel-transport credential, it states no fact or figure not in its source material, and every call is metered. Two conditions apply to image and video: a real, identifiable person may be depicted only with that person's documented consent, recorded and attached to the asset; published generated media carries provenance metadata (generated, model, date) and a visible disclosure wherever it shows a real person or the law requires — a lane may require more. Video *editing* stays external; a generated video is a finished file that enters the composer as an upload.

Metered costs: transcription per minute, gateway per-message charges, inference and generation. Self-hosted email is flat. Availability by tier: Standard and Enhanced get everything; Maximum gets perimeter-crossing services only with an explicit acknowledgement; Self-hosted has them disabled by default.


---

## 14. The content pipeline

**Decided.** Every content item — post, release, advisory, statement, email — moves through `pending → draft → under review → revision requested → approved → published`. A revision request sends the piece back and requires a comment; it opens a round, and every round's asset is kept as a version and shown beside the previous one with the differences marked. Two default staff templates: an **Editor** reviews, requests revisions and may escalate to an Approver without moving the piece to approval; an **Approver** gives final approval, or revises or rejects. Where the organization routes it, the candidate is the final approver. Batch approval works as for scheduled posts. Approval is required by default; an Org Admin may relax it, and an emergency bypass exists and is logged. Publishing is a person's action or a person's schedule; a new version voids an earlier approval, and a piece unapproved by its time does not go. Builder drafts enter like any other piece. Versioned assets are the core of a shared content library and are in the first build. **Open:** whether a person can approve from WhatsApp with no agent in the loop.


---

## 15. Connectors and third-party sync

**Decided:** the Core CRM syncs both ways with third-party tools; NationBuilder first; by CSV first, to bring MVC in; the rules and the connectors live in the Core. Sync is not a module; a connector sits in the integration hub, is enabled per organization, holds only its own credential from Vault and never touches the database directly.

*Proposed:* **Phase A**, the CSV round trip — import NationBuilder's people export through the existing import pipeline with a mapping saved once; export changes as a NationBuilder-importable CSV keyed by `nationbuilder_id`; no API, OAuth app or stored credentials. **Phase B**, API sync — the same mapping run continuously by webhooks or polling with incremental cursors. *Proposed* rules, living in the Core CRM: an external-ID crosswalk per person; suggest-and-confirm on inbound records, never an automatic merge; a system of record chosen per field at connect time; conflicts kept on both sides and flagged; consent asymmetric — an opt-out or `do_not_contact` crosses both ways, the most restrictive value wins, an opt-in never overrides a newer opt-out; field scope deny by default (`support_level`, `tags` and encrypted fields stay out unless switched on); a synced field never enters a shared view by arriving; outbound data leaves the BYOK boundary and needs the same acknowledgement as BYOM; each batch is an audit entry with the connector as actor.

**Open:** Parsons as the connector layer, pending three checks — `Verify:` that Parsons has a NationBuilder connector and what it covers (people only, or donations and events too); `Verify:` Parsons' licence; `Verify:` NationBuilder's API rate limits and webhook coverage. Parsons' reach is US-centric and the other four markets would need connectors it lacks. Also open: whether Phase A's outbound half joins the ingest-only pilot, and an unscheduled proving spike (a real MVC export round trip, then mutual suppression between two instances over the bus).


---

## 16. Commerce and pricing

**Decided.** The platform layer holds a **service catalogue** (service, countries, isolation tiers, supplier, pass-through unit price, whether data leaves the perimeter). Enabling a service creates an **entitlement** for that client, with one credential scoped to the client and the service and a **spend cap** (soft warning, hard stop). Before enabling, the client sees the unit price, the supplier and a worked estimate; nothing is enabled by default. Every call emits a **usage event** — client, service, unit, quantity, supplier cost, actor, contract — metadata only. A monthly **statement** itemizes per service by units and cost, and shows cost, margin and commission as separate lines.

**Pricing is a lane rule, not a Core rule.** The Core meters supplier cost per call and nothing else; the lane applies its rule as configuration. Greengrass charges cost plus a commission that covers the cost of selling. Under BYOM the client's provider bills the client directly and nothing passes through. The zero platform fee on donations stands; a percentage commission must state its base, and a base that included donation volume would reverse that decision and must say so.

**Open, and not to be assumed in any quote, contract or implementation:** what "cost" includes (supplier charges only, or a share of hosting and of building and running the Core and the modules); how the commission is calculated (fixed or percentage, and of what); whether a free tier survives, and whether it carries any metered allowance.


---

## 17. Stack and deployment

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

A Kubernetes cluster per country holds that country's instances plus local platform services (provisioning agent, monitoring). A central platform in the incorporation jurisdiction holds the relay (routing metadata only), platform administration, billing and the provisioning orchestrator. Provisioning is fully automated and self-serve, with no human in the loop. Self-hosted clients get container images and Helm charts with auto-update and rollback; security patches apply immediately and cannot be deferred, other updates can be deferred up to about two weeks; no telemetry by default. Default URL `orgname.greengrass.app`, custom domains by CNAME with Let's Encrypt.

The **public API** is REST, documented, versioned, OAuth2, with full CRUD scoped by the caller's role and scopes — the same API the frontends use, with no private backdoor. Per-instance, per-key rate limits with Org Admin overrides and `X-RateLimit-*` headers. **Webhooks** on client-configured endpoints for domain events. The **integration hub** gives every external system a per-instance adapter (auth, rate limits, mapping) with audit logging and health states (Connected, Degraded, Failed; in-app alert, then email after three failures, then a banner for critical integrations); central services are consumed through the same hub. **Payments** go through an adapter interface (create intent, process, refund, status, list, compliance report) with Stripe globally plus ATH Móvil, PIX, PromptPay, UPI, OMT and cash; the client is the merchant of record and contracts its own processor; multi-currency acceptance settles in one currency with the rate logged. **Communications** adapters cover self-hosted email per country (SPF, DKIM and DMARC per client, IP warm-up), provider-agnostic SMS and WhatsApp (Twilio, Vonage, local providers), and social publishing, scheduling and analytics with copy-paste as a mandatory fallback. **Electoral data** follows a standard schema (polling places, candidates, boundaries, results) with per-jurisdiction connectors where feeds exist and CSV import everywhere.


---

## 18. Non-functional requirements

| Area | Requirement |
|---|---|
| Performance on 3G | Initial JavaScript under 150 KB gzipped; CSS under 30 KB; first contentful paint under 2 s; interactive under 4 s; per-route chunks under 50 KB; no web fonts |
| Devices | Mobile-first; low-end Android; desktop is the enhanced experience; touch targets 44 px, 56 px in field mode |
| Dashboards | Polling, not WebSockets: 30 s operational, 5 min campaign, 15 min admin and candidate; a mandatory freshness indicator and manual refresh; paused when the tab is hidden |
| Election day | Ten times normal load; dashboards within 30 s; sync lag under 2 min; 30 s sync when connected; status-only payloads; recency wins |
| Event volume | Thousands of events per day per instance, not millions per second |
| Languages | Spanish, English, Portuguese, Thai, Hindi and regional languages, Arabic, French; three scripts; LTR and RTL by CSS logical properties; ICU MessageFormat; AI-assisted translation with human review, mandatory for security, legal, consent and donation text; locale negotiated from account preference, then the client's default, then the browser, then English |
| Accessibility | WCAG 2.1 AA; public profiles server-rendered |
| Retention of election-day data | 10 years |
| Scale | India's electorate (900M+) is named as a storage and performance challenge, not yet specified |


---

## 19. Roles

**Decided.** Permissions are role templates (what actions) crossed with per-user scopes (geographic, team, campaign, or unscoped); templates stack additively and explicit revocations win; organizations may define custom templates. Modules contribute templates through their manifests.

| Code | Role | Scope | May |
|---|---|---|---|
| OA | Organization Admin | Whole instance | Everything: staff and roles, organization settings, all data, billing, time-bound delegation, spokesperson designation, emergency publish bypass, designations for the harness, provider policy |
| — | Deputy | Near-admin | Manage staff, run operations, see all data; not billing, admin revocation or deleting the organization |
| CD | Communications Director | Staff | Email, SMS and WhatsApp campaigns; social scheduling; engagement analytics; templates and lists; press operations |
| FiD | Finance Director | Staff | Donation forms and processors; financial reports and export; refunds and recurring; cash; compliance reports; fraud review |
| FD | Field Director | Staff | Canvassing and turf; registration drives; phone banks and scripts; field analytics |
| VC | Volunteer Coordinator | Staff | Recruit, approve and onboard volunteers; shifts, events, tasks; message volunteers; hours |
| DM | Data Manager | Staff | Import, export and cleaning; the voter file; segmentation; queries; the dedup review queue |
| — | Editor / Approver | Content | Editor: review, request revision with a comment, escalate. Approver: final approval, revise or reject |
| V | Volunteer | Own assignments | Shifts, tasks and events; offline canvassing and phone-bank tools; own activity and profile. Cannot see others' personal data or financials, send mass communications, export, or edit the CRM beyond their own canvass data |
| TL | Volunteer Team Lead | Own team, one operation | Roster, check-in, team turf progress, in-operation reassignment, flagging issues, a team dashboard. Cannot create shifts or turfs |
| C | Candidate | Curated | Dashboards, public profile, fundraising totals, schedule, internal messaging, approval of public content |
| S | Supporter | Self | Profile, donation history, consent preferences, public RSVPs, donating |
| — | Platform Admin | Outside any instance | Provision, suspend and decommission; billing across clients; monitoring; deployments. No impersonation. Read access is **Open** ([§ 11](#11-security)) |

Every role template except Supporter has a role coach ([§ 3.8](#38-personas-and-coaches)). The corpus records one gap and leaves it: there is no role for a standing local-group leader.


---

## 20. The MVP

**Decided.** The MVP is the Core plus the Coalition Trust module, and it tests one thesis: that sovereign political organizations will pool data under the right rules. Two parties — MVC, on NationBuilder, and PIP, whose tooling is unknown — upload their existing contact data. The platform shows each what they collectively know and where they overlap, with no member seeing another's non-overlapping records. The single feature is mutual suppression: a yes-or-no "contacted in the last N days" per record, asked before each party's own send. MVC's `support_level` and `tags` never enter the shared view.

The build is about twelve screens: authentication, a trimmed setup with BYOK, import, the sharing contract, members, the shared universe, a multilateral audit log and a contribution ledger. No migration, no field app, no offline mode. Kept from the full design: BYOK, the immutable audit trail, event sourcing, and the general contract schema behind a narrow UI. Governance: no lead organization; a steward per member; unanimous to expand, unilateral to contract; deadlock is a feature; the platform never tiebreaks; a shared view, never a shared master; a rehearsed exit with a full export. Phases run from a manual Wizard-of-Oz stage (November 2026 to January 2027) through build (February to June 2027), a live pilot (July 2027 to January 2028) and a withdrawal test (February 2028), with a gate in March 2028 — never during the 2028 campaign. Kill criteria are predefined. Comms intelligence waits on that gate, except Iteration 0, the corpus probe in Brazil and one of India or Lebanon, which runs now.

The capabilities the other modules carry — canvassing with turf cutting and branching scripts, voter registration drives, phone banking on volunteers' own phones, GOTV with staging locations, chase calls, rides to polls and poll watching, fundraising with recurring gifts, pledges, cash chain of custody and alliance splits, events with offline check-in, press operations with releases, media lists, spokespersons and coverage logging, activism actions and petitions, internal end-to-end messaging with a war room — are specified in the domain specs and are all post-MVP.


---

## 21. Open questions

Grouped by where the answer would land. None has a recommendation attached here, including where an ADR offers one.

**Product and lanes**
1. A name for the Core, and where its spec lives.
2. The voter file as a Greengrass module outside the Core (ADR-022 recommends it; not decided).
3. What happens to a disabled module's data.
4. Operator access, including Onda Corta's, and what clients are told about who operates the shared infrastructure.
5. The default chat channel.
6. Crisis management and Polls & surveys: named in the catalogue, specified nowhere.

**Pricing**
7. What "cost" includes; how the commission is calculated; whether a free tier survives and with what allowance.

**Coaching**
8. Who may write a coach — Org Admin only, staff, team leads, or an alliance for its members over the bus. Also a security question, since written instructions are trusted by designation.
9. Who writes and maintains the organizing knowledge coaches draw on, and in which languages.
10. Who pays when a volunteer talks to a coach; what the default tier includes.

**Identity and the bus**
11. A donor's own record across organizations; account portability when an organization closes; a person-level sharing opt-out binding every organization.
12. Matching people across instances beyond the suppression blind index.
13. `Verify:` NATS stream export and import across accounts, leaf nodes, clusters and clouds.
14. The proving spike (MVC CSV round trip, then suppression between two instances), unscheduled.

**Connectors**
15. Parsons as the connector layer; `Verify:` its NationBuilder connector and coverage, its licence, NationBuilder's API limits and webhooks.
16. Whether Phase A's outbound sync joins the pilot.

**Content**
17. Approving from WhatsApp with no agent in the loop.

**Owed artifacts**
18. The provider settings screen; the audit viewer's channel facet; their screen-inventory and wireframe entries; re-tagging every wireframe by surface.
19. A reconciliation pass over documents that still assume a shared platform identity.
20. The backend framework.

**Security and legal**
21. The Moderate metadata tier's retention schedule; the duress decoy view; the full incident response plan; per-tier pricing and any mandatory minimum tier.
22. For counsel: incorporation and corporate structure, FCRA, TSE registration, BYOK defensibility, platform liability for content, DPO obligations, warrant canary legality, end-to-end encryption legality, insurance; the CEE's reporting fields.

**Domain specs** carry their own open lists (ballot tracking, exit polling, voice and video calls, paid social, clipping services, oppo-research legal basis, and others); they are not repeated here.

---

## 22. Where the sources disagree

The corpus marks contradictions rather than fixing them silently. These are the ones a reader of this document would otherwise trip on. This document resolves none of them; where it had to pick a reading to stay coherent, it says which and why.

| Topic | One reading | The other | This document |
|---|---|---|---|
| Default chat channel | ADR-023 § Cost and channel: "Decided 2026-11-26" — in-app first, Telegram or Signal per client, WhatsApp never assumed | CLAUDE.md lists it Open, do not settle | Open, following the binding phase record |
| Platform Admin reads | security.md: silent logged read access for support | ADR-017: no read path to contracted data, no support exception; ADR-022: operators by lane, open | Reported as Open in § 11, with the contract rule holding wherever it applies |
| Tenant vs client | ADR-018 and harness.md say tenant | ADR-022 and ADR-026 say client, and ADR-022 declares the two equivalent | Client and instance; tenant only in schema names |
| Who "GreenGrass" is | Earlier ADRs: the operator and the whole platform | ADR-022: the product; the Core has no name | "The platform" for the shared layer and its operator; "the project itself" where an ADR says "GreenGrass builds" |
| Image and video builders | ADR-020 header and § Builders: accepted | Three passages in ADR-020's body still say proposed and gated | Accepted, per the header and the ADR-018 review record |
| Bounded coach | ADR-028 standing table: decided | ADR-028 § The bounded coach opens "Proposed" | Decided, per the standing table and CLAUDE.md |
| Context layer vs designated sources | harness.md: the context layer is one designated source among several | ADR-028: the layer leaves geo data and the CRM out; coaching.md treats it as everything a coach stands on | § 3.2 lists the context layer among designated sources; § 3.8 describes it on its own |
| Pooled alliance data | workflows.md and gotv.md describe merged volunteer pools and deduped alliance universes | mvp.md and ADR-024: a shared view, never a shared master; flags, not records | Not carried; § 7 and § 20 follow ADR-024 |
| Platform identity residue | workflows.md, geography.md and system.md's localization still say "platform identity" | ADR-025 | Not carried; ADR-025 lists the reconciliation pass as owed |
| Mutual suppression's home | mvp.md: "the platform's first central service" | ADR-024: Core Delivery, not a catalogue entry | Core Delivery |
| Audit retention | ADR-004 and compliance.md: a uniform 10 years | ADR-016 §4 and system.md: tiered, audit metadata indefinite | Tiered, per the later decision |
| Auto-merge | ADR-004: no automatic merging | ADR-016 §83: 95% and above auto-merges with rollback | The three-tier rule |
| "AI gate" as a lane policy | ADR-022 lists it among lane-set policies | The posture binds the whole Core after the review | Not listed as lane configuration |
| The 70–80% figure | ADR-023 § Context: of daily staff work | ADR-023 § Three surfaces: of staff and candidate work, not field | Stated without the number |
| Candidate as gate | press.md philosophy: nothing goes public without the candidate's awareness | ADR-021: an Approver may be final; an emergency bypass exists | ADR-021's mechanism |
| Earlier AI features | workflows.md, support.md, geography.md, gotv.md specify AI drafting, the concierge, translation and reallocation suggestions without naming the router | ADR-018: every model call goes through the router | The router rule governs; the five features stand as narrow configurations |

