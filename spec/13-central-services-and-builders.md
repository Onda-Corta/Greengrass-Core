# Central services and builders

**Decided.** Four central services run platform-side for one client per call, under that client's credentials, keys and contracts, and retain nothing between calls — shared code, never shared state. Output lands where the client's contracts say. A client's own commissioned polls are the client's data and never enter any shared corpus. Public data is the one thing that may be shared, within a country, and only the data: queries stay scoped to the client and are never aggregated.

| Service | Does | Reads | Output | Schedule |
|---|---|---|---|---|
| Capture | Collects published press, broadcast (TV, radio, podcasts; transcribed), public social accounts, published polls | Public sources only; never closed messaging | The client's monitoring inbox | Gated on the Iteration 0 corpus probe; under 30% reachable coverage in Brazil drops it |
| Analysis | Electoral analysis over published results; delivery of opposition research and self-vetting findings | Published results; research findings, never shared | The client; research into the compartment its contract names | Research in Iterations 4–6; electoral analysis unscheduled |
| Builders | Drafts text, images or video from a person's brief | Only the brief, the selected talking points and the attached assets — no path into contacts, voter records, messages, donations or compartments | A draft in the client's instance, marked generated, entering the approval workflow for its kind | Text in Iteration 7; image and video accepted on the same terms |
| Channel transport | Email, SMS and WhatsApp sends; distribution to social accounts | The client's own messages | The recipient, after the three send-time layers | Specified |

**Builders** have none of the harness's gated properties: a person invokes one, it reads what it is handed, it returns a draft and never a send, it holds no channel-transport credential, it states no fact or figure not in its source material, and every call is metered. Two conditions apply to image and video: a real, identifiable person may be depicted only with that person's documented consent, recorded and attached to the asset; published generated media carries provenance metadata (generated, model, date) and a visible disclosure wherever it shows a real person or the law requires — the product may require more. Video *editing* stays external; a generated video is a finished file that enters the composer as an upload.

Metered costs: transcription per minute, gateway per-message charges, inference and generation. Self-hosted email is flat. Availability by tier: Standard and Enhanced get everything; Maximum gets perimeter-crossing services only with an explicit acknowledgement; Self-hosted has them disabled by default.
