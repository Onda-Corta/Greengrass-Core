# Vocabulary

The vocabulary is *Proposed* in ADR-022 except where a term's referent is itself decided. This document uses it throughout, and uses **client** for the organization and **instance** for the client's own share of the product: its data, keys, accounts and harness. Since [ADR-029](https://onda-corta.github.io/Greengrass-Spec/decisions/029-modular-monolith.html) (**Decided** 2026-12-15) two more words have separate meanings: a **deployment** is one running copy of the code, and a **tenant** is the client as a record. In the beta a deployment holds one client, so an instance and a deployment coincide. The older documents say *tenant* for the client and the instance alike, and entity names in [§ 9](09-data-model.md) keep that word where the schema does.

| Term | Meaning |
|---|---|
| **Core** | What every instance always has. Headless; nothing electoral lives in it; never dependent on a module. |
| **Client** | An organization that buys the product. An alliance of parties is a client like any other; "lightweight" means few modules enabled. |
| **Instance** | A client's own share of the product: its data, keys, accounts, outbox and harness, wherever its deployment runs. In the beta, one deployment per client. |
| **Deployment** | **Decided** 2026-12-15 (ADR-029). One running copy of the codebase: the web server, the workers, one PostgreSQL and one bucket, with its secrets. The same code has three targets: one deployment per client (the beta's), one deployment shared by several clients, and a client's own infrastructure. |
| **Tenant** | **Decided** 2026-12-15 (ADR-029). The client as a record. Every record is tied to one tenant, and the server scopes every read and write to the signed-in user's tenant, so a shared deployment stays possible even while each client has its own. |
| **Client pack** | **Decided** 2026-12-08 as a demo term. How the demo site loads a client ([§ 1](01-the-product.md)): the client's own website, which publishes its brand guidelines and voice (`DESIGN.md`), its knowledge base, its photos, and what each module reads of it (`core.json`). The menu on the sidebar's logo switches between client packs; Advocates and the Builder draft from the one that is loaded, and the two monitors show its case and its lens ([§ 23](23-what-is-built.md#234-client-packs)). A presentation device, not a product mechanism; *client* still names the organization. *Client pack* in English and Spanish alike. |
| **Module** | The unit a client enables and the catalogue lists. Described by a manifest. Made of in-tenant components, central-service calls, or both. |
| **In-tenant component** | Code that runs inside the instance. (Older documents say "internal module".) |
| **Central service** | Code that runs platform-side for one client per call and keeps nothing between calls: Capture, Analysis, Builders, channel transport. |
| **Builder** | The module that drafts content from a person's brief: ad art, copy, artwork, video. Distinct from *Builders*, the central service it calls. |
| **Advocates** | **Decided** 2026-12-11 as a module. The module that works for a principal over the chat: it asks for the day's focus, drafts the day's pieces from the knowledge base, and carries each through approval ([§ 6](06-modules.md)). On request, it also asks the Builder for any deliverable the Builder makes and carries each piece through approval the same way (**Decided** 2026-12-12). *Advocates* in Spanish too: **Decided** 2026-12-12, untranslated and with no article. |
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
| **Event stream** | The per-instance stream of domain and usage events, kept in an outbox table written in the same transaction as each change; the integration spine. |
| **The bus** | Contract-filtered exports of one instance's stream, which the instances it has contracts with pull over HTTPS by cursor. |
| **Principal** | *Proposed here.* The organization or person the work is done for: by default the client itself; also a candidacy, a regional committee or a spokesperson in a party, or a client or brand of an agency. Held in the CRM; designation, usage and cases can be scoped to it. |
| **Case** | *Proposed here.* One situation handled for one principal, in Crisis management ([§ 6.3](06-modules.md#63-crisis-management)). |
| **Spokesperson** | *Proposed here* as a principal kind; **Decided** 2026-12-12 that one person can hold both uses below. As a principal of kind `spokesperson`: a person who speaks for the client in public, in their own name and voice, and for whom the client's team drafts and approves pieces, as it does for a candidacy. As a designation: the person the Org Admin names to speak for the client on a case ([§ 6.3](06-modules.md#63-crisis-management), [§ 19](19-roles.md)). Designating a spokesperson principal on a case gives that person a role on the case and creates no second principal. *Portavoz* in Spanish (**Decided** 2026-12-12), *el portavoz* or *la portavoz*. |
| **Gap marker** | *Proposed here.* A visible mark a draft leaves where it lacks a fact, instead of inventing one ([§ 6.5](06-modules.md#65-content-work)). |
| **Entitlement** | One record per client per central service, created when an Org Admin enables it; carries one scoped credential and a spend cap. |
