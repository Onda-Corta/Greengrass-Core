# What is built

This section records the demos as they run on December 12, 2026. It describes code, not design, and decides nothing: where a demo does something the rest of this document leaves *Proposed* or **Open**, the demo shows one way of doing it, not the answer. The demos run on their own infrastructure — Cloudflare Workers on `ondacorta.net` subdomains, and one Mac for the Broadcast Monitor's capture — and none of it is the stack of [§ 17](17-stack-and-deployment.md). [§ 1](01-the-product.md) says what the demos are for; this section says how they fit together.

## 23.1 The frame

The demo site at [core.ondacorta.net](https://core.ondacorta.net) is the admin UI's navigation shell, working (`Onda-Corta/core-frame`). It is a static page with no build, no server code, no accounts and no stored records. Its settings — the client's name and logo, each tool's address, the colour mode and the language — are saved in the visitor's browser, and it reads in English or Spanish.

The sidebar has the client at the top (logo, name, search), the account menu at the foot, and between them fourteen modules in five sections:

| Section | Module | What loads |
|---|---|---|
| Strategy | Brand DNA | Nothing yet |
| | Visual Identity | The client's Content Strategy site, at its visual-identity view |
| | Voice & Tone | The same site, at its voice-and-tone view |
| | Content Strategy | The same site, at its strategy view |
| Listen | Social Monitor | The Social Monitor |
| | Broadcast Monitor | The Broadcast Monitor |
| | Ads Monitor | The Broadcast Monitor, at its ads tab, until it is a tool of its own |
| Creation | Advocates | Advocates' operator screen |
| | Builder | The Builder |
| Distribution | Press | Nothing yet |
| | Socials | Nothing yet |
| Results | Dashboard | Nothing yet |
| | Client Report | Nothing yet |
| | Coverage | Nothing yet |

Each module loads a tool, at an anchor when several modules share one. A module whose tool has no address is grayed out, and its page says the module isn't built yet and asks for an address, so a tool built later is wired in by giving it one: on screen, in the page's address (`?<id>=https://…`), or as a default in the frame's configuration file. On a phone, the bottom tabs are the first four modules that load a tool's own page and have an address, and **More** lists the rest; the collapsed sidebar shows the five sections, each with its modules in a flyout. **Add more modules**, in the account menu, lists the wireframes' admin sections (overview, people, field, fundraising and the rest), none of them built.

The frame's own home is the **dashboard**, a page of the frame and not the Results section's Dashboard module, which has no tool. It opens when a client pack is put on, from the client's name when the client has one principal, and in place of a module the client doesn't have. For the principal that's on, it shows five cards:

| Card | What it shows | Where it comes from |
|---|---|---|
| **Today** (*Hoy*) | The day in a short read: a headline, what happened under each of the principal's themes, openings and risks, each point with the programmes it came from | Written every morning by the Builder from the Broadcast Monitor's lens ([§ 23.5](#235-the-tools)) |
| **Waiting on you** | The Builder's pieces from today waiting for a decision, and Advocates' pieces waiting on the principal when its client pack is this one | The Builder and Advocates |
| **Ask for something** | One box. Sending it opens the Builder with the brief written in, unsent | The frame, then the Builder |
| **Today's spend** | What the models cost today for this principal: the Builder's briefs, its Today, and Advocates' spend since its last reset, beside the Builder's whole day against its cap | The Builder's ledger and Advocates' |
| **Client name** | The client, with the controls to set a name and logo by hand | The frame |

Everyone who opens the dashboard sees the spend (Pablo, Dec 12, 2026); who should see it is **Open** ([§ 21](21-open-questions.md)). The page reads its sources from the browser, each one failing on its own with a sentence, again every five minutes while it is on screen and the tab is visible, and on **Refresh**, beside the time it last read, as [§ 18](18-non-functional-requirements.md) asks of a campaign dashboard. Today, waiting pieces and the spend come from the Builder, so with no Builder address the cards say so. A client typed by hand has no principal, and those cards say Today is for the clients on the roster.

The sidebar's map is the demo's. It follows neither the catalogue of [§ 6.2](06-modules.md#62-the-catalogue) nor the rule of [§ 5](05-surfaces.md) that navigation is built from the enabled modules, and [§ 22](22-where-the-sources-disagree.md) records where it differs from the catalogue.

Every page in the frame and in the tools is drawn with one design system: three files (`tokens.css`, `wf.css`, `icons.js`) whose originals live in the spec corpus. Each demo repository keeps a byte-identical copy, pinned by a lock file its checks verify, so a change to the system reaches a tool when that tool copies the files again.

## 23.2 The module header

The frame draws the header of every module, above the tool: the module's name, its badges, the tool's address, and three actions — change the address, reload, open in a new tab. A framed tool draws no title of its own. Its own controls, such as the Broadcast Monitor's tabs and day or the visual identity's link to the brand book, go in one untitled toolbar row at its top, and its content titles stay content. Opened on its own, outside the frame, a tool draws the same header with its name and badges and without the frame's address and actions. On a phone the header keeps the name and the badges, hides the address and shows the actions as icons.

The badges are set per tool in the frame's configuration: **Beta** on the Broadcast Monitor, and **Demo** on the Social Monitor, Advocates and the Builder. The **Demo** badge on Advocates and on the Builder opens that tool's control page in a new tab.

The three Strategy modules open as a list and detail: the module's subsections run down a left column, and the chosen one opens in a pane on the right that scrolls on its own. A module not built yet shows only its empty page, with no header.

## 23.3 The frame and its tools

Each tool is its own site and its own repository, and the frame shows it in an iframe. Three things hold them together.

- **The context message.** The frame posts `core:context` to the tool when it loads, whenever one of its values changes, and in answer to the tool's `core:ready`. It carries the colour mode, the brand override, the language, and the client as `{ id, nombre, logo, estrategia }`: `id` is the client pack's id and `estrategia` the address of its site, both empty for a name typed by hand. Every tool follows the colour mode; the client sites and the Social Monitor stay in Spanish whatever the language. What each tool does with the client is in [§ 23.5](#235-the-tools). One more message goes to the Builder alone: `core:brief`, with the brief from the dashboard's **Ask for something**, sent once the Builder answers `core:ready`. The Builder puts it in its box once the client pack has loaded, and sends nothing.
- **The dashboard's reads.** The dashboard reads the Builder's `/api/hoy`, `/api/gasto` and `/api/pendientes` and Advocates' overview from the browser, with the password's cookie. Both tools answer those paths only for the frame's origins. Opening the dashboard puts its principal on the Builder's morning schedule.
- **Who may frame a tool.** Each tool decides. Its `frame-ancestors` header and the origins its message listener accepts both list `core.ondacorta.net` and the frame's local development server, and the Broadcast Monitor and the Social Monitor test that the two lists agree. If the frame moved, every tool would show blank inside it until those lists changed.
- **The password.** Every `*.ondacorta.net` site sits behind one password, `ondacorta-gate`: a Worker that runs before each site and sets one cookie for every subdomain, the frame's iframes included. The tools' own Workers read the client sites with no browser and no cookie, so they send the same password as a bearer token. The paths machines call (webhooks, the Builder's render API, the clients' lens files) are left open.

## 23.4 Client packs

A client pack ([§ 2](02-vocabulary.md)) is a client's content-strategy site, with one repository per client that is the only place that client's material is edited. Five are in the frame's roster: Banco Ausubo, a bank invented for the demo, and four political clients — Juan Dalmau, La Alianza, the PIP and Victoria Ciudadana. Each site publishes, at its root:

| File | What it holds | Who reads it |
|---|---|---|
| `folder.json` and the knowledge base | The principal and the voice it speaks in (`kind`: a person, a committee or a brand), its approver, its themes, its sources, its quotable statements and its standing gaps | Advocates and the Builder |
| `DESIGN.md` | The brand guidelines as tokens and prose, with the **Voice & Tone** section that goes into every prompt | Advocates, the Builder, and the site's own visual-identity and voice views |
| `core.json` | What each module reads of this client: its artwork layout, symbols and font files, its sector, its Broadcast Monitor lens and its Social Monitor case, plus its principals, each with what it is to the client (`self`, `candidacy`, `committee` or `brand`), and the modules it has on. Written by hand as `core.yaml`; the site's build checks every key against what the modules offer, and fails on a missing file | Every tool that draws for the client |
| `social/caso.json` | The client's listening case | The Social Monitor |
| Photos and font files | The photos a piece may use, and the font files its artwork sets, each with its open licence | The Builder |

Choosing a client pack from the menu on the sidebar's logo sets the name, the logo and the Content Strategy address in the visitor's browser. If Advocates has an address, the frame also puts the client pack on there. That resets Advocates' demo, so the frame asks first, and declining changes nothing. Then the frame opens its dashboard.

Advocates, the Builder and the Social Monitor keep no client material of their own. Each reads the client from the context message, or from the client pack the frame put on, and fetches that client's files from its site through its own Worker. The Builder's and the Social Monitor's Workers accept only sites under `ondacorta.net` and refuse a file that names a different client. A client that publishes no file for a module gets a sentence saying so, never a blank page: the Broadcast Monitor's analysis tab says the client has no lens, and the Social Monitor that the client pack publishes no listening case.

## 23.5 The tools

| Module | Tool and repository | Model |
|---|---|---|
| Visual Identity, Voice & Tone, Content Strategy | The client's own site (`banco-ausubo`, `juan-dalmau-demo`, `alianza-demo`, `pip-demo`, `mvc-demo`) | None |
| Social Monitor | `social-monitor-demo` | None |
| Broadcast Monitor, Ads Monitor | `monitor` | DeepSeek by default, switchable at runtime |
| Advocates | `campaign-agent-demo` | GLM-5.3, an open-weight model on Workers AI |
| Builder | `builder-demo` | GLM-5.3 on Workers AI |

**The client's Content Strategy.** A Spanish-only site built from the client's strategy document, `DESIGN.md`, logo, photos and social templates. Its three views fill the three Strategy modules: the strategy document, the visual identity (logo, colour read from the brand tokens, type, photography, social pieces), and the voice and tone. The build stops on a date whose weekday is wrong, a calendar entry that does not quote its source sentence word for word, or a colour whose prose and token disagree.

**The Social Monitor.** A facsimile of one listening case: the terms watched, each collecting or collected; the reported totals by tone; the tone of dated mentions over time; and tables by author, platform and theme. The case is the client's file, and the page computes every share and count from it, so no figure is stated twice. Each client's case is invented to fit that client. Nothing is captured, and the chart has no phone layout yet.

**The Broadcast Monitor.** Working software. Daemons on one Mac capture Puerto Rican radio and TV streams and weekly podcasts on a schedule, transcribe them locally with Whisper, and publish a machine-readable corpus to object storage behind a token-gated API. A model summarizes each programme, provisionally while it airs and finally after, and the day every ten minutes: the neutral record. Lenses read that record for one client each, and the analysis tab shows the lens of the client the frame has on. A second pass catalogues every commercial message in the transcripts by ad and advertiser; that is the ads tab, and the Ads Monitor module. Readers can edit the programme guide and correct names from the page, and those edits return to the repository through the capture machine.

**Advocates.** Working software, run as a demo. A visitor registers through one shared link — a Telegram bot, or a web chat that needs no phone; a WhatsApp channel is built and has no number connected — answers one question, what to call them, and becomes the principal of the client pack that's on. Each morning the principal gives the day's focus, and the agent sends back key messages, a talking-points PDF that cites only public statements and shows its gaps, and four pieces (X, Facebook, an Instagram post and an Instagram story), each a card to approve, request changes on or discard. A change request needs a comment; the team writes the next version on the operator screen, and the principal approves it in the chat. The ledger records every version, every decision against the exact version, and what each model call cost. Nothing is published, because scheduling and publishing are not built. The strategy and the knowledge base go whole into the prompt, with no retrieval. The artwork and the PDF are drawn by the Builder's renderer over a service binding. A cost cap per visitor and for the whole demo, a kill switch and a cap of 25 visitors are set from the control page.

**The Builder.** Working software, run as a demo. A person writes a brief and ticks deliverables from fourteen in five families: four social posts, a press release, a media advisory, a statement, talking points, hard questions, a fact sheet, an op-ed, a speech, page covers and a poster. A first model call agrees the angle, up to three key messages, the facts with their sources, and the gaps; then one call per deliverable writes it. Every reply must match its schema and pass the rules of truth: quotes only word for word from statements the folder marks quotable, figures only from the folder or the brief, sources by their ids, no links, no names in a committee's or a brand's voice, and gaps listed, never filled. A reply that fails goes back to the model with its problems, up to three calls. The artwork and the PDFs are drawn in a headless browser in the client's own brand layout — Viga for Banco Ausubo, Consigna for Juan Dalmau and the PIP, a placeholder layout for La Alianza and Victoria Ciudadana — and never by image generation. Each version is approved, sent back with a comment for the next version, or discarded, and only an approved version can be downloaded. A daily cap of US$3, a cap of US$0.40 per brief and a kill switch bound the cost, and everything generated is deleted each night.

The Builder also writes the dashboard's **Today**, with the same model, ledger, caps and kill switch. Every morning, at an hour set on its control page (7:00 by default), it writes Today for each principal whose dashboard someone opened in the last seven days. It reads the principal's client pack for its themes, which are the areas Today is split into, and the Broadcast Monitor's readings: the principal's lens report for yesterday and for today so far, and the neutral day report. Each reading goes to the model numbered, and every point must cite the numbers it rests on. A reply goes back to the model when it cites a reading it wasn't handed, uses a theme the folder doesn't have, carries a figure or a quote its cited readings don't have, runs over its length, or stops mid-sentence. The length it asks for sits below the length it accepts, because the model overshoots by a few characters and closes in slowly. A principal with no lens gets Today from the neutral report alone, and the card says so. The Social Monitor's case is left out, because its data is invented. The job turns each cited reading back into its programmes, and the card names them under each point. On December 12, Banco Ausubo's Today read 25 readings and took three model calls, two of them sent back for length, for US$0.025. The first run in production that day wrote it for all five principals on the roster, each in two or three calls. The control page can write every principal's Today at once, and the nightly reset keeps each principal's latest.

**Brand DNA, Press, Socials, Dashboard, Client Report and Coverage** have no tool.

## 23.6 Where the demos depart from this specification

The demos show the modules' work, not the product's structure. Under them:

- **One deployment serves every client.** Advocates and the Builder each run as one Worker with one ledger for every client pack. There is no instance per client ([§ 2](02-vocabulary.md)), no client-held keys and no identity service ([§ 8](08-identity.md)).
- **No accounts.** Whoever is at the screen approves. The Builder records each decision under the approver the client's folder names, marked as a demo decision. Everyone who opens the dashboard sees what the models cost, where [§ 19](19-roles.md) gives billing to the Organization Admin.
- **A briefing on a schedule.** The dashboard's Today is a briefing: [§ 3.8](03-the-agent-harness.md#38-personas-and-coaches) lists briefings as permitted under the posture and not yet specified. The demo writes one every morning, on a schedule set on the Builder's control page, over the principal's client pack and the monitor's readings, and it returns text and sends nothing. The team's own comments, which a briefing could also read, are not recorded anywhere yet.
- **No model router.** Each tool calls its model provider directly, with its own caps and kill switch, rather than through the router and provider policy of [§ 3.3](03-the-agent-harness.md#33-the-model-router).
- **No Core.** No CRM, event stream or bus sits under the tools, and Advocates and the Builder each keep their own ledger.
- **Chat channels.** Advocates runs on Telegram and has WhatsApp built, while the default chat channel is **Open** and WhatsApp is never assumed ([§ 5](05-surfaces.md)).
- **Approval.** Advocates and the Builder carry each piece through approve, request changes and discard, with a comment required for changes and every decision tied to one version. That is part of the pipeline of [§ 14](14-the-content-pipeline.md); its other states, its roles and its approval settings are not built.

The demos do follow the bounds that sit closest to their own work. The Builder keeps to the Builders' bounds of [§ 13](13-central-services-and-builders.md) for briefs: a person invokes it, it reads only the brief and the client pack it is handed, it returns drafts and never sends them, and it states no fact or figure that is not in its sources. Today departs from the first of those bounds, since the schedule invokes it rather than a person, and keeps the other three. Both drafting tools mark their gaps visibly, as [§ 6.5](06-modules.md#65-content-work) proposes.
