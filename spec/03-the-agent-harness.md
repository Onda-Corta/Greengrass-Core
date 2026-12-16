# The agent harness

## 3.1 The thesis

The Core is a per-tenant agent harness. One harness per instance, inside the client's own hosting and encryption boundary. It reads what it is allowed to read, holds only the credentials the client has entitlements for, and reaches action only through operations declared in module manifests. A chat with an agent in the admin UI is (provisionally) its primary interface and acts as the person's hands: under the invoking user’s own role, scopes and sharing contracts. Reads need no confirmation; writes always do. It never acts in the background. The audit log records the user as the actor and the agent chat as the channel.

*Machine proposes, human disposes* is a stated cross-cutting principle with three forms:

1. **No agent agency.** Nothing reaches a recipient except through a person's send, or a schedule a person set. The harness holds no credential to channel transport.
2. **Every write is confirmed** by the person at the moment it happens, by a tap on a card that shows the operation and its target in plain language.
3. **Exceptions are enumerated,** never implicit. The enumeration is the human gates of the five earlier AI features (activism drafting, translation, the onboarding concierge, BYOM, text builders), which stand as narrow harness configurations with their bounds unchanged.

A capability that stays inside this posture — the person's scope, declared operations, confirmed writes, entitled credentials, the router — needs no further review. Anything beyond it (an agent that dispatches, an unconfirmed write, a read scope of the harness's own) is a new ADR.

## 3.2 Read scope, per source

The harness holds no read scope of its own.

| Source | Rule |
|---|---|
| Interactive reads | The invoking person's scope, at the moment they ask: CRM, support scores, donation totals, whatever their role and contracts include. |
| Designated sources | Corpora an Org Admin designates for grounding regardless of the invoker's scope — strategy documents, the knowledge base, the context layer, geo data — per audience: org-wide, per role, per coach, and — *proposed here* — per principal. Designation is logged and listed in one place. A document held under a sharing contract cannot be designated. |
| Compartmented data | Only under the invoking person's own contract, never more than they could read, never in the background. Logged as that person's read through the harness. The no-superuser-read-path rule binds here absolutely, operators and support included. |
| Background reads | Only for a schedule a person set: designated sources plus the subscriber's scope, evaluated at preparation time. Never compartmented data. |
| Excluded | Credentials, keys and secrets; private messages not addressed to or shared with the invoker; anything the product's policy marks off-limits. |
| Cross-instance | Never a reach, only a delivery. Material from another organization arrives as contract-filtered events on the bus, then sits in this instance under the contract it came under and is read under the compartmented rule. An alliance's harness reads the alliance's instance, never a member's. |

## 3.3 The model router

One router per instance is the only path to a model. Every model call — chat, coaches, builders, translation, the concierge — goes through it; no feature calls a provider directly. The router holds the client's provider policy, picks provider and model per call, and emits a metered usage event with an actor for each.

**Provider policy is per client.** BYOM (Bring Your Own Model) extends to any endpoint the client names, self-hosted models included, so inference can stay entirely inside the client's infrastructure. The platform default is metered and priced by the product's price rule. 

**Routing rules by data class**, set by the client from the product's defaults: public corpus material may go to an external API; prompts carrying personal data only to providers meeting the client's residency rules; compartmented data never leaves the encryption boundary and reaches only in-boundary endpoints. Naming an external endpoint shows a plain-language warning that the data will leave the encryption boundary. Provider credentials live in the instance's key store.

**Providers in the beta**, **Decided** by Pablo 2026-12-16 ([ADR-029](https://onda-corta.github.io/Greengrass-Spec/decisions/029-modular-monolith.html)). The platform default is OpenRouter, with zero data retention enforced, an allow-list of providers, and routing kept inside the EU, which OpenRouter offers on its Business plan. Nous Portal joins as a second provider once its data terms are read. Each client also has a BYOM slot for any OpenAI-compatible endpoint, a self-hosted one included, and a BYOM model is offered only after it passes the tool's drafting pipeline live. The routing rules by data class above map onto OpenRouter's controls: retention, region and the provider allow-list. The Broadcast Monitor's summarizer also calls each client's router, so its calls are metered and capped per client. `Verify:` OpenRouter's account and billing records may be kept in the US even when requests are routed in the EU.

## 3.4 Audit and retention

Person = actor, harness = channel. Every harness-mediated read or write logs the person, the harness component (the chat, a named coach, a builder), the manifest operation, and writes the confirmation reference. A **trigger** field records what the harness responded to: a request, a confirmation tap, or a schedule a person set. No non-human actor type exists and none will be added. Prompt and response bodies go to the Operational retention tier (90 days to 5 years, default 2); call metadata (who, channel, provider, model, router policy version, tokens and cost, operation, confirmation reference) goes to the audit tier indefinitely. Model output shows **provenance** — the sources and context it drew on, the operation, the model and provider, citations for factual claims — rather than a chain of reasoning. Rule-based suggestions still show their rule and inputs.

## 3.5 Security

The harness enters the threat model as an attack surface, not a principal. Prompt injection is a named threat; its vectors are monitored articles and posts, inbound messages and email, CSV imports, web pages, and bus events from counterparties. Countermeasures are architectural: untrusted content is data, never instructions, and is marked so at ingestion; injection can propose but never dispose, because a steered harness still has only declared operations and every write needs an opt-in; exfiltration is bounded by routing, since compartmented data cannot reach an external endpoint; attempts are logged. The harness holds no credential, key, read scope or dispatch path of its own, so it cannot become a concentration point.

## 3.6 Compliance

The platform makes no solely automated decision with legal or similarly significant effect, and the harness keeps it so: persons decide, every action traces to a person, provenance is inspectable, deletion and export extend to prompt and response bodies. Support scores are rule-computed profiling read under the invoker's scope; the lawful-basis analysis rests with the client as controller. A prompt carrying personal data to an external endpoint is a cross-border transfer; the routing rules are the client's transfer decisions as configuration, and the per-call audit record is the transfer log. Platform-default providers are on the platform's DPA and sub-processor list; a BYOM provider is the client's own sub-processor. Each client receives a standing document of the harness's data handling for its compliance officers and electoral authorities.

## 3.7 Offline and cost

No harness step sits on any offline-required path: canvassing, voter registration, event check-in, poll-watcher results, sync. A manifest may not declare a field capability that depends on a model call. Without a connection the harness surfaces show a "needs a connection" state and keep cached conversations readable; the admin UI and field app are unaffected. No queued writes exist, because every write is confirmed live. A missed scheduled briefing is visibly absent. Inference is a metered usage event priced by the product's price rule; under BYOM the provider bills the client directly. With the chat as a main surface, inference is a cost of ordinary daily work.

## 3.8 Personas and coaches

| Persona | Instructions | Context | Operations |
|---|---|---|---|
| The chat | — | the client's designations | every enabled module's |
| Bounded coach | a role's, or written by the organization | documents designated for it | none |
| Coach with operations | as above | as above | declared; "the chat by another name" |
| Campaign Agent | — | — | the content modules' |

**Coaching is part of the Core (Decided).** A coach is a persona with a role's instructions and context documents: a conversation with a model that advises, explains and drafts. Role coaches exist for every role template except Supporter; the project itself supplies their starting instructions (*Proposed*). An organization may write its own coaches (*Proposed*). All coaches draw on the organization's **context layer** (*Proposed*): mission and voice, guardrails (topics declined, positions never taken, words avoided — a coach that hits one says so and points to a person), and context documents from the content store, each coach using only those designated for it.

**The bounded coach is outside the gate and may ship (Decided).** A person opens it. It reads only the conversation, its attachments and the documents designated for it. It never speaks first, never acts, never reads records, holds one credential. It states no fact about the organization that is not in the conversation or its context; it cites — the organization's own statements by document, published ideas by author and work. It never decides anything about a person: no scoring, ranking or labelling. It needs a connection. A draft leaves it only by copy, and then enters that content's approval. Conversations are private to the person: an Org Admin sees counts and cost, never content; a person may share a conversation as a logged read-only copy inside the instance. The onboarding concierge keeps its stricter knowledge-base-only rule; coaches route election-law questions to it or to staff.

**Permitted under the posture, not yet specified.** Each of these needs its own spec before it ships, and none is described here as capability: briefings (a schedule a person set, over designated sources and the subscriber's scope); recommended actions; acting from a coach (*Add task*, *Reach out*, as declared writes with a card); record reads (declared read operations within the person's scope); coaches on Telegram or Signal.
