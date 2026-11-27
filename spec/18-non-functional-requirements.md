# Non-functional requirements

| Area | Requirement |
|---|---|
| Performance on 3G | Initial JavaScript under 150 KB gzipped; CSS under 30 KB; first contentful paint under 2 s; interactive under 4 s; per-route chunks under 50 KB; no web fonts |
| Devices | Mobile-first; low-end Android; desktop is the enhanced experience; touch targets 44 px, 56 px in field mode |
| Dashboards | Polling, not WebSockets: 30 s operational, 5 min campaign, 15 min admin and candidate; a mandatory freshness indicator and manual refresh; paused when the tab is hidden |
| Election day | Ten times normal load; dashboards within 30 s; sync lag under 2 min; 30 s sync when connected; status-only payloads; recency wins |
| Event volume | Thousands of events per day per instance, not millions per second |
| Languages | Spanish, English, Portuguese, Thai, Hindi and regional languages, Arabic, French; three scripts; LTR and RTL by CSS logical properties; ICU MessageFormat; AI-assisted translation with human review, mandatory for security, legal, consent and donation text; locale negotiated from account preference, then the client's default, then the browser, then English |
| Accessibility | WCAG 2.1 AA; public profiles server-rendered |
| Retention of election-day data | 10 years |
| Scale | India's electorate (900M+) is named as a storage and performance challenge, not yet specified |
