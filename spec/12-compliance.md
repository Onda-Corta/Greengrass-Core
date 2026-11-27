# Compliance

**Decided** unless marked. Design for the strictest jurisdiction first; architectural compliance over policy; local counsel before every launch.

| Constraint | Statement |
|---|---|
| Roles | The platform is processor; the client is controller. A DPA per client; a sub-processor list covering hosting, email, payments and model providers; a DPIA template. |
| Data subject rights | Access by self-service export; correction; deletion through a request flow with compliance holds that the client decides on, with jurisdiction guidance and SLA timers; portability in JSON and CSV; objection; one-click consent withdrawal. The client handles every supporter request; the platform supplies the tooling. |
| Cross-border | Client data stays in-country by default. Alliance sharing that crosses a border needs standard contractual clauses or equivalent and a transfer impact assessment. A model prompt carrying personal data to an external endpoint is a transfer ([§ 3.6](03-the-agent-harness.md#36-compliance)). Compartmented data never crosses. |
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
