# How to read this specification

**Status:** Draft, 2026-11-27.

**What this is:** A standalone description of the product as the corpus specifies it today. It replaces no document and decides nothing. Every statement here traces to a spec or an ADR of the [spec corpus](https://onda-corta.github.io/Greengrass/), where the history and the reasoning live. History, rationale and superseded designs are left out on purpose. Where the corpus contradicts itself, [§ 22](22-where-the-sources-disagree.md) names both sides and this document takes neither.

**How to read the standing marks.** The corpus distinguishes four states, and so does this document. **Decided** means an accepted ADR or a review record says so. *Proposed* means an ADR describes it and nobody has accepted it; build nothing on it as settled. **Open** means the corpus names the question and declines to answer it; do not infer an answer. `Verify:` marks a fact about a third party that nobody has checked; `REVISIT:` marks a term the product side uses without a definition. Unmarked statements in a section carry the section's mark. One more mark, *Proposed here*, covers functionality this document proposes that the corpus does not record yet: the generic modules of [§ 6.3 to § 6.6](06-modules.md#63-crisis-management) and the Core changes they need. It carries back to the corpus as an ADR before anything is built on it.
