# Data model

**Decided** unless marked. Entity names below are the schema's and keep *tenant*.

## 9.1 Platform level (metadata only; no record of any person)

| Entity | Key fields |
|---|---|
| `TenantRegistration` | entity_type (alliance / party_org / candidate), country, hosting_tier, encryption_model (byok / managed), key reference, affiliations[], billing_info, entitlements[], status |
| `Affiliation` | parent, child, affiliation_type (alliance_member / party_candidate), sharing_contract, billing_mode (member_pays / alliance_pays), status |
| `ServiceCatalogueEntry` | service, countries[], hosting_tiers[], supplier, unit, pass-through unit price, allocation_method, data_leaves_perimeter |
| `Entitlement` | tenant, catalogue_entry, scoped credential reference, acknowledged_perimeter_exit, spend_cap, billed_to, status, enabled_by |
| `UsageEvent` | tenant, entitlement, actor (always a person; channel and trigger record harness mediation), contract_reference, units, supplier_cost, billed_to, occurred_at. Audit tier; no content |

## 9.2 Instance level

| Entity | Notes |
|---|---|
| `Account` | One per person who logs in to this instance: encrypted phone and email, name, language_preference, communication_preferences per channel and purpose, passkey credentials, trusted contacts |
| `Person` (the omni-list record) | account_id nullable; record_types[] (voter / donor / volunteer / supporter / contact / candidate / staff); voter_data (precinct, registration_status, voting_history as participation only, support_score, demographics); donor_data (history, recurring, compliance_info encrypted); volunteer_data (role_templates, scopes, team, shifts, hours, training_completion with `required_before_field`); tags, segments, communication_history, household, notes (encrypted), merged_from[], external-ID crosswalk |
| `Campaign` | type (electoral / advocacy / voter_registration / fundraising / gotv), status, geographic_scope, parent |
| `GeographicArea` | Hierarchical, levels configurable per country, GeoJSON boundary in WGS 84; pre-loaded for the five target countries, importable elsewhere |
| `Turf` | Ordered walk list → Person, assignee, status, stats; campaign-defined, not administrative |
| `CanvassingInteraction` | person, canvasser, turf, contact_result, script_responses, notes (encrypted), recorded_at on device, synced_at on server, device_id, location |
| `CanvassingScript` | Versioned; active shifts are version-locked; templates are copies |
| `Donation` | amount, currency, type, method (card / pix / upi / promptpay / cash …), covers_fees, event and ticket fields (tickets are donations), compliance_data (encrypted), audit trail |
| `Event` | type, rsvp_settings, rsvps[], attendance[] |
| `Communication` | channel (email / sms / whatsapp), purpose (transactional / event / fundraising / gotv / activism / newsletter), segment, stats |
| `ContentItem` | content_type, variants[] {language BCP 47, body, status (draft / ai_generated / human_reviewed / published), reviewed_by}, source_language; rounds and versioned assets per [§ 14](14-the-content-pipeline.md) |
| `Principal` | *Proposed here.* kind (self / candidacy / committee / spokesperson / client / brand …), CRM record (organization or Person), jurisdiction, profile versions, parent principal |
| `Case` | *Proposed here.* principal, title, description, jurisdiction, committee and spokesperson (a designation, which may name a principal of kind spokesperson; [§ 2](02-vocabulary.md)), status (draft / active / closed), intake (fields, answers, gaps recorded at publication), links to content items, claims, keyword sets, research reports and tasks |
| `Task` | *Proposed here*; placement **Open**. title, assignee, due date, status, comments, linked record, origin (person / confirmed proposal) |
| `AuditEntry` | actor (a person, or a Platform Admin on the separate platform trail), action, entity, encrypted diff, ip, device, timestamp; channel and trigger for harness-mediated actions |

## 9.3 Integrity rules

- **Full audit trail.** Every mutation logged; immutable, undeletable by anyone including a Platform Admin, who has a separate immutable trail of their own. Reads are not logged, except on compartmented records.
- **Dedup by composite matching.** Mobile phone (E.164) primary, email secondary, national or voter ID definitive, name plus address fuzzy; weights per deployment. Three tiers: 95% and above auto-merges with an audit entry and a 30-day rollback window; 70–94% goes to a review queue; below 70% is ignored. Thresholds are configurable per organization. Suggest-and-confirm is the rule everywhere else; sync never merges on its own.
- **Merge-and-flag on conflict.** Conflicting records from different devices are both kept and flagged for the Data Manager. Automatic rules for the uncontentious: last write wins on simple fields, additive merge on interactions, server wins on assignments, client wins on in-progress field work.
- **Full export.** All data with relationships, in open formats with a documented schema, as a contractual portability guarantee. An export over 100 records requires a reason from a fixed list, logged.
- **Dynamic segments** refresh on access and daily; the screen shows when.

## 9.4 Data classes

The router's three classes — public, personal, compartmented — and where each may go are in [§ 3.3](03-the-agent-harness.md#33-the-model-router). Two further rules apply to storage: high-sensitivity fields get application-level encryption (a blind index for phone, email and national ID; decrypt-on-read for notes, compliance data and support scores), and all political data is treated as sensitive everywhere, at the LGPD/GDPR level.

## 9.5 Retention tiers

| Tier | Holds | Default | Bounds |
|---|---|---|---|
| Operational | Message bodies, attachments, canvass responses, GOTV data, shift logs, prompt and response bodies | 2 years | 90 days to 5 years, Org Admin sets |
| Compliance | Donations, receipts, tax documents, filings | Per local law | 5 to 10 years; not deletable before the legal minimum |
| Audit trail | Action metadata only, model-call metadata included | Indefinite | Not deletable |
| Import rollback | Undo for imports | 30 days | 7 to 90 days; expires on its own |

A deletion request purges operational content and keeps the metadata skeleton; a compliance hold blocks purge until the legal minimum passes. Dossiers from opposition research expire at the end of the election cycle.
