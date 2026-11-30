# Modules

## 6.1 The contract

*Proposed*, except where marked. Every module ships a manifest declaring:

- **Data** — schema extensions to Core entities, its own tables, retention classes.
- **Dependencies** — the modules it requires, and what happens to its data when it is disabled (**Open**: kept read-only, exported, or purged on the operational schedule).
- **Events** — what it publishes and consumes on the bus.
- **Access** — the role templates and permissions it contributes.
- **Surfaces** — its chat operations, each marked read or write, with the confirmation card for writes; its admin screens and navigation entries; its field capabilities and offline behaviour.
- **Services** — the central services it calls, and so the entitlements it needs.
- **Perimeter** — what data leaves the encryption boundary; which isolation tiers and jurisdictions it supports.
- **Harness** — the personas it contributes, the context sources it offers for designation, the data classes its operations touch.
- **Posture standing** — read scope, tool authority, autonomy and credential breadth, declared against [§ 3](03-the-agent-harness.md). Inside the posture: no review. Beyond it: a new ADR.

First-party modules ship in the deployment image and are switched on by entitlement; there are no per-module deployments, and nothing is enabled by default. **Decided:** modules are built by the project itself first, and the contract is designed so that vetted partners can build later — which requires API parity, the manifest, signed packages and no internal-only API from the start.

## 6.2 The catalogue

*Proposed*; the names are the product side's.

| Module | Builds on | Note |
|---|---|---|
| Radio & TV monitoring | Capture (broadcast, transcribed), actor graph | Gated on the Iteration 0 corpus probe; transcription is a metered cost |
| Social monitoring | Capture (public accounts) | Gated on Iteration 0; public accounts only |
| Press summary | Capture (press), text builder | Gated on Iteration 0 |
| Builder | Builders, content pipeline, brand templates | **Decided** 2026-11-30 as a module. Drafts content from a person's brief and carries each draft through the approval rounds of [§ 14](14-the-content-pipeline.md). It covers every kind of building — ad art, copy, artwork, video — and its scope grows over time. Generated images and video carry the consent and provenance conditions of [§ 13](13-central-services-and-builders.md) |
| Content distribution | Channel transport, content pipeline, CRM | Outreach, press and social |
| Crisis management | Monitoring, claims ledger, talking points | Named, not specified |
| Polls & surveys | CRM, channel transport | Named, not specified; a client's own polling never enters the shared corpus |
| Events & volunteers | CRM | Field check-in |
| Fundraising & payments | CRM, payment adapters | **Decided:** one module with a shared payment layer (the adapters) and donation handling on top: contribution limits, campaign-finance reporting, alliance splits |
| Street operations | Voter File, offline engine | Canvassing, voter registration, GOTV |
| Voter File | Core CRM | **Recommended, not decided** as a Greengrass module outside the Core, which holds nothing electoral. Until decided the voter data stays on the Person record as [§ 9](09-data-model.md) shows |
| Electoral analysis | Analysis, Voter File, geography | Not scheduled |
| Coalition Trust | CRM, bus, mutual suppression | The MVP ([§ 20](20-the-mvp.md)); alliances of parties |
| Opposition research & vetting | Analysis, compartments | Legal review per country |
| Activism | CRM, text builder | Public pages |

Not modules: the Campaign Agent (a persona plus a module set, the Builder among them) and connectors.
