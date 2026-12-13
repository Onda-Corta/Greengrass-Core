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
| Radio & TV monitoring | Capture (broadcast, transcribed), actor graph | Gated on the Iteration 0 corpus probe; transcription is a metered cost. What every monitoring module does is in [§ 6.4](#64-monitoring) |
| Social monitoring | Capture (public accounts) | Gated on Iteration 0; public accounts only |
| Press summary | Capture (press), text builder | Gated on Iteration 0 |
| Builder | Builders, content pipeline, brand templates | **Decided** 2026-11-30 as a module. Drafts content from a person's brief and carries each draft through the approval rounds of [§ 14](14-the-content-pipeline.md). It covers every kind of building — ad art, copy, artwork, video — and its scope grows over time. Generated images and video carry the consent and provenance conditions of [§ 13](13-central-services-and-builders.md). It also works inside the document editor ([§ 6.5](#65-content-work)) |
| Advocates | The chat, a persona, Builder, content pipeline, channel transport | **Decided** 2026-12-11 as a module. Works for a principal over the chat: asks for the day's focus, drafts the day's pieces from the knowledge base, and carries each through the approval rounds of [§ 14](14-the-content-pipeline.md). On request, it also asks the Builder for any deliverable the Builder makes and carries each piece through the same rounds; the person invokes the Builder from the chat, inside the Builders' bounds of [§ 13](13-central-services-and-builders.md) (**Decided** 2026-12-12). Its demo is the one [§ 1](01-the-product.md) describes ([§ 23](23-what-is-built.md#235-the-tools)). What it covers beyond the demo, and how it relates to the Campaign Agent persona of [§ 3.8](03-the-agent-harness.md#38-personas-and-coaches), are **Open** ([§ 21](21-open-questions.md)). The corpus still records the Campaign Agent as not a module ([§ 22](22-where-the-sources-disagree.md)) |
| Content distribution | Channel transport, content pipeline, CRM | Outreach, press and social, and the calendar of planned content |
| Crisis management | Claims ledger, talking points, Builder, Tasks; monitoring when enabled | *Proposed here* in [§ 6.3](#63-crisis-management). The corpus names it and does not specify it ([§ 22](22-where-the-sources-disagree.md)) |
| Polls & surveys | CRM, channel transport | Named, not specified; a client's own polling never enters the shared corpus |
| Events & volunteers | CRM | Field check-in |
| Fundraising & payments | CRM, payment adapters | **Decided:** one module with a shared payment layer (the adapters) and donation handling on top: contribution limits, campaign-finance reporting, alliance splits |
| Street operations | Voter File, offline engine | Canvassing, voter registration, GOTV |
| Voter File | Core CRM | **Recommended, not decided** as a module outside the Core, which holds nothing electoral. Until decided the voter data stays on the Person record as [§ 9](09-data-model.md) shows |
| Electoral analysis | Analysis, Voter File, geography | Not scheduled |
| Coalition Trust | CRM, bus, mutual suppression | The MVP ([§ 20](20-the-mvp.md)); alliances of parties |
| Opposition research & vetting | Analysis, compartments | Legal review per country |
| Activism | CRM, text builder | Public pages |
| Tasks | CRM | *Proposed here* in [§ 6.6](#66-tasks); whether tasks are a module or part of the Core is **Open** |

Not modules: connectors. Not part of any module: managing outside content creators — creator rosters, dispatch of briefs to creators, an inbox for their submissions. The corpus specified that program once and withdrew it.

The modules in § 6.3 to § 6.6 are specified generically. Nothing in them is specific to one kind of client: a party running several candidacies and an agency serving several companies use them the same way, each through its principals ([§ 2](02-vocabulary.md)). Their functionality is drawn from working products, a crisis-management platform for public relations agencies chief among them, and the corpus holds no record of it yet. All of it is *Proposed here*: it carries back to the corpus as an ADR before anything is built on it.

## 6.3 Crisis management

*Proposed here.* A **case** is one situation handled for one principal: a rumour about a candidate, a product recall at a company, a water outage at a cooperative. It records the principal, a title and description, the jurisdiction (taken from the principal, editable), the crisis committee and its spokesperson, a status (`draft → active → closed`), and everything produced for it: the intake, drafts, claims, keyword sets, research reports and tasks. The case view gathers all of it. When the case lacks something it needs — an unpublished intake, a module the client has not enabled, a missing spend cap — the view says which, and links to where it is fixed.

**Intake.** Two paths fill the same intake document.

- **The guided interview** is a persona of the harness. It starts from what the case and the principal's profile already hold, so it never asks for what it was told. It proposes each question; the person running the interview edits or approves it before it is asked. After each answer it offers observations, risks and sensitive data, visible to staff only. The interview can be paused and resumed, previewed as the respondent sees it, and closed with open items only with an internal note. Each question declares the field its answer fills, so an answer never stays only in the transcript.
- **The fixed form** asks the same fields in sections, saves as it goes and needs no model. It is the path for a client with no model configured.

How someone on the principal's side answers without an account in the instance is **Open** ([§ 21](21-open-questions.md)).

**Publishing the intake.** A person publishes it. Before it goes, the screen lists the empty fields; the person goes back, or publishes with the gaps recorded on the case. Publishing produces two kinds of output:

- **Drafts** — a management plan, a holding statement, questions and answers, an internal message; the set is configurable per organization. Each draft enters the content pipeline marked generated, with every gap marked ([§ 6.5](#65-content-work)).
- **Proposals** — keyword sets for monitoring, research topics and tasks. They are writes, so they arrive on a card and a person confirms them. Whether one tap may confirm the whole set is **Open** ([§ 21](21-open-questions.md)).

Drafts regenerate when a person asks, for example after new material reaches the knowledge base. A regeneration opens a new round and never overwrites an approved piece.

**Claims.** A monitoring match on a case's keywords can become a claim in the claims ledger ([§ 4](04-the-core.md)). It is sourced, given a verification status and answered with an approved response, which becomes a talking point. The intake and the claims ledger share the case: the first starts from what the principal says happened, the second from what is being said about it.

**Research.** A person asks for a report on a topic. The report cites a source for every factual claim, opens with what it could not determine, and lands in the case as a document. Where research runs is **Open** ([§ 21](21-open-questions.md)): it is not a builder, which reads only what it is handed, nor Capture, which collects without researching.

**An urgent message.** A message from the principal's side that reads as urgent becomes a card for the staff on call: open a draft case, pre-filled from the message? A person's tap opens it. The module never opens a case on its own, because a write without a confirmation is beyond the harness's posture ([§ 3](03-the-agent-harness.md)). The message itself is untrusted content.

**The principal's side.** The principal approver ([§ 19](19-roles.md)) works in the chat on the channel the client enables: reads the principal's cases, approves or sends back its pieces, answers the interview, and may subscribe to a morning briefing of what monitoring found about the principal, prepared under their own scope.

**Surfaces.** The chat carries the interview, the briefings, the approvals and the confirmation cards; the admin UI carries the case view, the fixed form and the committee.

## 6.4 Monitoring

*Proposed here*, for all three monitoring modules; the Iteration 0 gate of [§ 13](13-central-services-and-builders.md) stands.

- **Keyword sets** belong to a case or a principal. They are the client's own queries: never shared with another client, never visible to an alliance or association the client belongs to, never aggregated. The corpus they run over is public and may be shared; the keywords, the matches and the responses may not.
- **Sources** are chosen by a person. None is preselected, in keeping with the rule that nothing is enabled by default.
- **The spend cap** is set where monitoring is set up, beside the sources. When the cap or the entitlement is missing, the screen says so and links to it.
- **A match** reports the outlet, the programme or account, the time, the quotation and a link, and lands in the monitoring inbox and in every case whose keywords it matches.
- **The daily view** shows the day's schedule of captured programmes and the day's summary, and needs no search.

Radio & TV monitoring adds what the Broadcast Monitor of [§ 1](01-the-product.md) does today: scheduled capture, transcription, a summary per programme and per day, and a catalogue of commercial messages by advertiser. The neutral summary is public material and may be shared. A **lens** — the day read for one client — is that client's own, prepared under its keys and metered to it. Matching a case's keywords against broadcast needs a search index over the corpus, which the Broadcast Monitor does not have yet.

## 6.5 Content work

*Proposed here.* What a person does with a piece before it enters review.

- **The Builder in the editor.** A person selects a passage and asks for a rewrite. The proposal appears as before and after, and the person replaces the passage, inserts the proposal below it, or discards it. The editor itself — pages, tables, images, comments — is the admin UI's.
- **Gap markers.** A draft marks what it does not know — a date, a spokesperson, a figure — with a visible marker instead of inventing it. Markers show in review, and approval policy may refuse a piece that still carries one ([§ 14](14-the-content-pipeline.md)).
- **Principal profiles.** A versioned profile of each principal, built by an interview: voice, positions, audiences, words avoided. For a candidacy it is the candidate's; for an agency's client, the brand's. The profiles are listed in one place, and a profile cannot be published with fewer answers than the organization requires. A published profile joins the context layer, designated for that principal's work ([§ 3.2](03-the-agent-harness.md#32-read-scope-per-source)).
- **Knowledge per principal.** Files and style guides per content type, designated for one principal or for the whole organization. Search results show the source by title, never a raw relevance score.
- **The strategy check.** A bounded coach the product supplies ([§ 3.8](03-the-agent-harness.md#38-personas-and-coaches)). A person hands it a document; it reads that document and the strategy documents designated for it, and says where the document departs from the strategy. With no strategy documents designated, it says that instead of failing.
- **Private drafts and the organization's library** live in the content store; export is in [§ 14](14-the-content-pipeline.md).

## 6.6 Tasks

*Proposed here.* Whether tasks are a module or part of the Core is **Open**; a coach's *Add task* and the Volunteer Coordinator's tasks ([§ 19](19-roles.md)) already assume them. A task has a title, an assignee, a due date, a status and comments, and links to a case or to any record. A person creates it, or the harness proposes it and a person confirms it. Views: one's own tasks, the team's, by principal, and a Gantt chart. Assignment sends a notification on the assignee's channel.
