# The Core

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
| Product configuration | Brand, vocabulary, catalogue visibility, price rules, policy defaults | *Proposed* |
| Plumbing | Integration hub and connectors; AI abstraction (BYOM); localization; the offline sync engine; the public API and webhooks | *Proposed* grouping; components **Decided** |

The CRM is in the Core because one person record, consent and dedup underlie nearly every module, and keeping them in one place is what makes a person's opt-out hold everywhere inside an instance. A module that does not use the CRM still runs with it empty. Two comms-intelligence primitives are *Proposed* as Core: the actor graph (outlets, ownership, journalists, analysts) as CRM entities and relationships, and the claims ledger (claim, sources, verification status, approved response) as a content item. The compartmented dossier stays module-specific. *Proposed here*, for the modules of [§ 6.3 to § 6.6](06-modules.md#63-crisis-management): principals as CRM records, each with a jurisdiction, so that designation, usage and cases can be scoped to one of them; gap markers in the content store; the approval settings of [§ 14](14-the-content-pipeline.md). Whether tasks belong in the Core is **Open**. Nothing electoral lives in the Core; the voter file's placement is **Open** ([§ 6](06-modules.md)).
