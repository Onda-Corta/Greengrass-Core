# Vocabulary

The vocabulary is *Proposed* in ADR-022 except where a term's referent is itself decided. This document uses it throughout, and uses **client** for the organization and **instance** for its deployment; the older documents say *tenant* for both, and entity names in [§ 9](09-data-model.md) keep that word where the schema does.

| Term | Meaning |
|---|---|
| **Core** | What every instance always has. Headless; nothing electoral lives in it; never dependent on a module. |
| **Client** | An organization that buys the product. An alliance of parties is a client like any other; "lightweight" means few modules enabled. |
| **Instance** | A client's own deployment: database, application, keys, identity service, event stream, harness. |
| **Module** | The unit a client enables and the catalogue lists. Described by a manifest. Made of in-tenant components, central-service calls, or both. |
| **In-tenant component** | Code that runs inside the instance. (Older documents say "internal module".) |
| **Central service** | Code that runs platform-side for one client per call and keeps nothing between calls: Capture, Analysis, Builders, channel transport. |
| **Builder** | The module that drafts content from a person's brief: ad art, copy, artwork, video. Distinct from *Builders*, the central service it calls. |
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
