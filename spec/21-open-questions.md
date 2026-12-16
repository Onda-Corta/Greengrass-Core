# Open questions

Grouped by where the answer would land. None has a recommendation attached here, including where an ADR offers one.

**Product**
1. The voter file as a module outside the Core (ADR-022 recommends it; not decided).
2. What happens to a disabled module's data.
3. Operator access, including Onda Corta's, and what clients are told about who operates the shared infrastructure.
4. The default chat channel. *Answered for Advocates only (Pablo, 2026-12-15): web chat and Telegram for every client, WhatsApp switchable per client only where Meta's terms allow it, which excludes political organizations. Open for every other surface.*
5. Polls & surveys: named in the catalogue, specified nowhere. Crisis management is specified only in this document ([§ 6.3](06-modules.md#63-crisis-management)), as *Proposed here*.

**Pricing**
6. What "cost" includes; how the commission is calculated; whether a free tier survives and with what allowance.

**Coaching**
7. Who may write a coach — Org Admin only, staff, team leads, or an alliance for its members over the bus. Also a security question, since written instructions are trusted by designation.
8. Who writes and maintains the organizing knowledge coaches draw on, and in which languages.
9. Who pays when a volunteer talks to a coach; what the default tier includes.

**Identity and the bus**
10. A donor's own record across organizations; account portability when an organization closes; a person-level sharing opt-out binding every organization.
11. Matching people across instances beyond the suppression blind index.
12. ~~`Verify:` NATS stream export and import across accounts, leaf nodes, clusters and clouds.~~ *Dropped 2026-12-15: the bus runs over HTTPS with no NATS ([§ 7](07-between-organizations.md), ADR-029).*
13. The proving spike (MVC CSV round trip, then suppression between two instances), unscheduled.

**Connectors**
14. Parsons as the connector layer; `Verify:` its NationBuilder connector and coverage, its licence, NationBuilder's API limits and webhooks.
15. Whether Phase A's outbound sync joins the pilot.

**Content**
16. Approving from WhatsApp with no agent in the loop.

**Owed artifacts**
17. The provider settings screen; the audit viewer's channel facet; their screen-inventory and wireframe entries; re-tagging every wireframe by surface.
18. A reconciliation pass over documents that still assume a shared platform identity.
19. ~~The backend framework.~~ *Answered 2026-12-15: Hono for the APIs and SvelteKit for the screens, in one Node server ([§ 17](17-stack-and-deployment.md), ADR-029).*

**Security and legal**
20. The Moderate metadata tier's retention schedule; the duress decoy view; the full incident response plan; per-tier pricing and any mandatory minimum tier.
21. For counsel: incorporation and corporate structure, FCRA, TSE registration, BYOK defensibility, platform liability for content, DPO obligations, warrant canary legality, end-to-end encryption legality, insurance; the CEE's reporting fields.

**Functionality proposed here** ([§ 6.3 to § 6.6](06-modules.md#63-crisis-management))
22. Whether tasks are a module or part of the Core.
23. Whether one confirmation card may confirm a set of writes, such as the proposals an intake produces.
24. Where on-demand research runs: a declared read operation over untrusted web content, an extension of the Analysis service, or something else.
25. How someone on the principal's side answers an interview, or approves, without an account in the instance.
26. Whether the Iteration 0 gate binds monitoring in a market where capture already runs, such as Puerto Rico.
27. Recording and redistribution rights for captured radio and TV.
28. The defaults for each approval setting of [§ 14](14-the-content-pipeline.md).

**Advocates** ([§ 6.2](06-modules.md#62-the-catalogue))
29. What the Advocates module covers beyond its demo, and whether the Campaign Agent persona of [§ 3.8](03-the-agent-harness.md#38-personas-and-coaches) is the persona it contributes.

**The dashboard** ([§ 23.1](23-what-is-built.md#231-the-frame))
30. Who sees what the models cost. The demo shows it to the client's administration, scoped by the client and principal in the picker ([§ 23.1](23-what-is-built.md#231-the-frame)). Whether model spend is billing, which [§ 19](19-roles.md) gives to the Organization Admin alone, or an operational figure each principal's staff see, is open.

**Settings** ([§ 23.1](23-what-is-built.md#231-the-frame))
31. How much of the Broadcast Monitor's shared cost, one neutral summary for every client, each client should carry. The demo shows it whole in every client's view.

**Domain specs** carry their own open lists (ballot tracking, exit polling, voice and video calls, paid social, clipping services, oppo-research legal basis, and others); they are not repeated here.
