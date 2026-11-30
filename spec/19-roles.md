# Roles

**Decided.** Permissions are role templates (what actions) crossed with per-user scopes (geographic, team, campaign, or unscoped); templates stack additively and explicit revocations win; organizations may define custom templates. Modules contribute templates through their manifests.

| Code | Role | Scope | May |
|---|---|---|---|
| OA | Organization Admin | Whole instance | Everything: staff and roles, organization settings, all data, billing, time-bound delegation, spokesperson designation, emergency publish bypass, designations for the harness, provider policy |
| — | Deputy | Near-admin | Manage staff, run operations, see all data; not billing, admin revocation or deleting the organization |
| CD | Communications Director | Staff | Email, SMS and WhatsApp campaigns; social scheduling; engagement analytics; templates and lists; press operations |
| FiD | Finance Director | Staff | Donation forms and processors; financial reports and export; refunds and recurring; cash; compliance reports; fraud review |
| FD | Field Director | Staff | Canvassing and turf; registration drives; phone banks and scripts; field analytics |
| VC | Volunteer Coordinator | Staff | Recruit, approve and onboard volunteers; shifts, events, tasks; message volunteers; hours |
| DM | Data Manager | Staff | Import, export and cleaning; the voter file; segmentation; queries; the dedup review queue |
| — | Editor / Approver | Content | Editor: review, request revision with a comment, escalate. Approver: final approval, revise or reject |
| V | Volunteer | Own assignments | Shifts, tasks and events; offline canvassing and phone-bank tools; own activity and profile. Cannot see others' personal data or financials, send mass communications, export, or edit the CRM beyond their own canvass data |
| TL | Volunteer Team Lead | Own team, one operation | Roster, check-in, team turf progress, in-operation reassignment, flagging issues, a team dashboard. Cannot create shifts or turfs |
| C | Candidate | Curated | Dashboards, public profile, fundraising totals, schedule, internal messaging, approval of public content |
| — | Principal approver | One principal | *Proposed here.* The principal's cases and pieces; approval or revision of its pieces; answering an intake interview; briefings about the principal. A candidate who approves their own campaign's content is one case of it |
| S | Supporter | Self | Profile, donation history, consent preferences, public RSVPs, donating |
| — | Platform Admin | Outside any instance | Provision, suspend and decommission; billing across clients; monitoring; deployments. No impersonation. Read access is **Open** ([§ 11](11-security.md)) |

Every role template except Supporter has a role coach ([§ 3.8](03-the-agent-harness.md#38-personas-and-coaches)). The corpus records one gap and leaves it: there is no role for a standing local-group leader.
