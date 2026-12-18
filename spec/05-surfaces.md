# Surfaces

*Proposed* as a split; the chat's position is **Decided**. Three surfaces call the same operations the public API exposes, under the same access rules and the same audit; none is privileged, and no surface has an API of its own. The product's own screens reach those operations on the server, as calls into each module's code rather than HTTP requests to `/api/v1`, so a screen and an outside tool run the same code (**Decided**, 2026-12-18). A chat user can do nothing the admin UI would refuse them. Manifests declare what a module puts on each surface, and navigation is built from the enabled modules.

| Surface | For |
|---|---|
| **The chat** | Most of a staff member's or candidate's daily work: approving content; asking questions; drafting with a builder; notifications and daily briefings; simple record updates; the media digest; fundraising totals and RSVP counts. Not field work. |
| **The admin UI** | Work that needs a screen: imports and column mapping; sharing contracts and coalition setup; key ceremonies, BYOK and security settings; turf cutting and maps; segments; dedup at scale; compliance reports; the GOTV war room; module and connector settings. Most of the 240 wireframed screens live here. |
| **The field app** | Canvassing, voter registration, event check-in, poll-watcher results. The offline surface. |

**Open:** the default chat channel — in-app, Telegram, Signal, or decided per client. WhatsApp's business terms bar political parties, so it is never assumed. See [§ 22](22-where-the-sources-disagree.md) for the two readings in the corpus. Also owed: re-tagging each wireframed screen by surface.
