# Where the sources disagree

The corpus marks contradictions rather than fixing them silently. These are the ones a reader of this document would otherwise trip on. This document resolves none of them; where it had to pick a reading to stay coherent, it says which and why.

| Topic | One reading | The other | This document |
|---|---|---|---|
| Default chat channel | ADR-023 § Cost and channel: "Decided 2026-11-26" — in-app first, Telegram or Signal per client, WhatsApp never assumed | CLAUDE.md lists it Open, do not settle | Open, following the binding phase record |
| Platform Admin reads | security.md: silent logged read access for support | ADR-017: no read path to contracted data, no support exception; ADR-022: operator access open | Reported as Open in § 11, with the contract rule holding wherever it applies |
| Tenant vs client | ADR-018 and harness.md say tenant | ADR-022 and ADR-026 say client, and ADR-022 declares the two equivalent | Client and instance; tenant only in schema names |
| Who "GreenGrass" is | Earlier ADRs: the operator and the whole platform | ADR-022: the product | "The platform" for the shared layer and its operator; "the project itself" where an ADR says "GreenGrass builds"; "the product" where ADR-022 means the product, which has no name (Dec 8, 2026) |
| Image and video builders | ADR-020 header and § Builders: accepted | Three passages in ADR-020's body still say proposed and gated | Accepted, per the header and the ADR-018 review record |
| Bounded coach | ADR-028 standing table: decided | ADR-028 § The bounded coach opens "Proposed" | Decided, per the standing table and CLAUDE.md |
| Context layer vs designated sources | harness.md: the context layer is one designated source among several | ADR-028: the layer leaves geo data and the CRM out; coaching.md treats it as everything a coach stands on | § 3.2 lists the context layer among designated sources; § 3.8 describes it on its own |
| Pooled alliance data | workflows.md and gotv.md describe merged volunteer pools and deduped alliance universes | mvp.md and ADR-024: a shared view, never a shared master; flags, not records | Not carried; § 7 and § 20 follow ADR-024 |
| Platform identity residue | workflows.md, geography.md and system.md's localization still say "platform identity" | ADR-025 | Not carried; ADR-025 lists the reconciliation pass as owed |
| Mutual suppression's home | mvp.md: "the platform's first central service" | ADR-024: Core Delivery, not a catalogue entry | Core Delivery |
| Audit retention | ADR-004 and compliance.md: a uniform 10 years | ADR-016 §4 and system.md: tiered, audit metadata indefinite | Tiered, per the later decision |
| Auto-merge | ADR-004: no automatic merging | ADR-016 §83: 95% and above auto-merges with rollback | The three-tier rule |
| The 70–80% figure | ADR-023 § Context: of daily staff work | ADR-023 § Three surfaces: of staff and candidate work, not field | Stated without the number |
| Candidate as gate | press.md philosophy: nothing goes public without the candidate's awareness | ADR-021: an Approver may be final; an emergency bypass exists | ADR-021's mechanism |
| Crisis management | ADR-022: named, not specified; described as the claims-ledger workflow, from attack to talking point | This document: a case built from an intake, with the claims ledger inside it | § 6.3 proposes the second as including the first, marked *Proposed here*; the corpus has no record of it yet |
| Earlier AI features | workflows.md, support.md, geography.md, gotv.md specify AI drafting, the concierge, translation and reallocation suggestions without naming the router | ADR-018: every model call goes through the router | The router rule governs; the five features stand as narrow configurations |
