# Core

A product for political organizations — community movements, unions, political parties and alliances of parties — built on shared infrastructure: a headless Core that every deployment has, plus a catalogue of modules each client switches on individually. Each client runs its own instance, with its own data and its own accounts. The Core is a per-tenant agent harness, and the chat is its primary interface, acting as the person's hands.

This repository holds **Core**, the standalone specification of that product as it stands today, in twenty-four short documents, one per topic. The sidebar lists them in reading order.

- **[How to read this specification](spec/00-how-to-read.md)** opens it; the rest covers what the product is, the posture every part works under, the Core, the surfaces, the modules, the trust model between organizations, identity, the data model, offline and sync, security, compliance, central services, the content pipeline, connectors, commerce and pricing, the stack, roles, the MVP, the open questions, where the sources disagree, and what is built today.

It states what is decided, what is proposed and what is open, and, in its last section, what is built; nothing else. The history, the reasoning and the records behind each statement live in the [spec corpus](https://onda-corta.github.io/Greengrass-Spec/): eighteen specification documents, twenty-eight architecture decision records, the UX design and the project diary. Read that when you need to know why; read this when you need to know what.

## The site

This documentation is published as a website in English and Spanish, with light and dark mode, full-text search and an on-page outline. The **EN / ES** switch sits in the header of every page.

```bash
npm run dev      # install, build and serve on the first free port from 8000
```

`npm run build` regenerates `docs/` from the Markdown; `npm run serve` serves it. The Markdown files are the source; `docs/` is the rendering. On push to `main`, a GitHub Actions workflow rebuilds the site and deploys it to GitHub Pages.

English sources live at the repository root; Spanish lives under `i18n/es/`, mirroring the English paths. `i18n/GLOSSARY.md` holds the canonical Spanish terminology shared with the corpus. After editing a translation, run `node scripts/fix-es-anchors.mjs`, then `npm run build`; both validate heading parity and every link.
