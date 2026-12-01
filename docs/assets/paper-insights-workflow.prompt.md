# Paper Insights workflow image

## Generation and delivery

- Created: 2026-12-01. Language: English, matching the main README.
- Source version: public `main`, commit [`a1c69af354e10848f26b0d8d0abf20e6ec34e321`](https://github.com/FlorianBruniaux/paper-insights/commit/a1c69af354e10848f26b0d8d0abf20e6ec34e321).
- Generator: existing `gemini-image` CLI, requesting `gemini-3-pro-image`, standard synchronous API, `--aspect 3:2`. The CLI does not expose a returned model revision, request ID, or billed usage.
- Calls in this session: **1**; successful final image responses: **1**; rejected renders: **0**. Automatic ceiling: **2**; no retry made.
- Estimated image-output cost: **USD 0.134**, using the [official 1K/2K standard rate](https://aistudio.google.com/docs/pricing#gemini-3-pro-image), checked 2026-12-01. This excludes input, text/thinking, and taxes. Verified billing: **UNKNOWN**.
- Active self-contained public brief: [paper-insights-workflow.en.txt](prompts/paper-insights-workflow.en.txt). Only this public brief was sent to Gemini; no local reference image or private data was uploaded.
- Native response preserved byte-for-byte as [paper-insights-workflow.gemini.jpg](originals/paper-insights-workflow.gemini.jpg): JPEG, **1264 × 848**. The CLI initially used a PNG extension for these JPEG bytes. Provider C2PA/JUMBF content credentials remain intact in the native JPEG.
- Delivered [paper-insights-workflow.png](paper-insights-workflow.png): real PNG, **1264 × 848**, converted locally with `sips`, then stripped of its ancillary EXIF chunk without changing pixel data. No cropping, padding, distortion, or upscaling. The returned aspect ratio is approximate rather than exact 3:2.
- Integrated at the original image location in the README. The [technical Mermaid source](paper-insights-workflow.mmd) is unchanged.

## Facts retained from the public source version

The links below pin the evidence to the source version used for the brief. They describe implemented behavior, not a fresh runtime certification from this documentation change.

| Visible fact | Evidence at the source version | Scope or limit |
| --- | --- | --- |
| arXiv metadata preview without corpus writes | [PrepareDiscovery](https://github.com/FlorianBruniaux/paper-insights/blob/a1c69af354e10848f26b0d8d0abf20e6ec34e321/src/paper_insights/application/ingestion/prepare.py), [preparation tests](https://github.com/FlorianBruniaux/paper-insights/blob/a1c69af354e10848f26b0d8d0abf20e6ec34e321/tests/ingestion/test_prepare.py) | Preview performs a network fetch; it does not persist the corpus. |
| Human approval of the exact prepared manifest; refusal stops without corpus changes | [CLI approval branch](https://github.com/FlorianBruniaux/paper-insights/blob/a1c69af354e10848f26b0d8d0abf20e6ec34e321/src/paper_insights/interfaces/cli/app.py#L193), [ingestion contract](https://github.com/FlorianBruniaux/paper-insights/blob/a1c69af354e10848f26b0d8d0abf20e6ec34e321/docs/specs/INGESTION.md) | Interactive approval or an explicit `--yes` applies to the prepared batch in that invocation. |
| SQLite catalog, source snapshots, versioned bibliographic observations | [ExecutePreparedIngestion](https://github.com/FlorianBruniaux/paper-insights/blob/a1c69af354e10848f26b0d8d0abf20e6ec34e321/src/paper_insights/application/ingestion/execute.py), [catalog implementation](https://github.com/FlorianBruniaux/paper-insights/blob/a1c69af354e10848f26b0d8d0abf20e6ec34e321/src/paper_insights/adapters/catalog/sqlite/uow.py), [fixture execution test](https://github.com/FlorianBruniaux/paper-insights/blob/a1c69af354e10848f26b0d8d0abf20e6ec34e321/tests/ingestion/test_execute.py) | Metadata ingestion; no PDF acquisition is implied. |
| Source IDs, retrieval dates, SHA-256, retained snapshots and metadata | [ingestion provenance contract](https://github.com/FlorianBruniaux/paper-insights/blob/a1c69af354e10848f26b0d8d0abf20e6ec34e321/docs/specs/INGESTION.md), [blob store](https://github.com/FlorianBruniaux/paper-insights/blob/a1c69af354e10848f26b0d8d0abf20e6ec34e321/src/paper_insights/adapters/artifacts/filesystem/store.py) | Source evidence records what was retrieved, not scientific validity. |
| Explicit index rebuild, titles and abstracts in SQLite FTS5 | [RebuildSearchIndex](https://github.com/FlorianBruniaux/paper-insights/blob/a1c69af354e10848f26b0d8d0abf20e6ec34e321/src/paper_insights/application/research/index.py), [FTS5 builder](https://github.com/FlorianBruniaux/paper-insights/blob/a1c69af354e10848f26b0d8d0abf20e6ec34e321/src/paper_insights/adapters/search/sqlite_fts/builder.py), [CLI dispatch](https://github.com/FlorianBruniaux/paper-insights/blob/a1c69af354e10848f26b0d8d0abf20e6ec34e321/src/paper_insights/interfaces/cli/app.py) | A separate CLI operation, not an automatic post-ingestion effect. |
| Local paper and passage search with collection filters, without LLM calls | [LocalSearch](https://github.com/FlorianBruniaux/paper-insights/blob/a1c69af354e10848f26b0d8d0abf20e6ec34e321/src/paper_insights/application/research/search.py), [read-only FTS reader](https://github.com/FlorianBruniaux/paper-insights/blob/a1c69af354e10848f26b0d8d0abf20e6ec34e321/src/paper_insights/adapters/search/sqlite_fts/reader.py) | Search is over the indexed corpus; no hit does not establish absence from the literature. |
| BibTeX, Markdown, CSL-JSON from a stored observation; missing fields reported | [citation service and renderers](https://github.com/FlorianBruniaux/paper-insights/blob/a1c69af354e10848f26b0d8d0abf20e6ec34e321/src/paper_insights/application/research/citations.py), [missing-field test](https://github.com/FlorianBruniaux/paper-insights/blob/a1c69af354e10848f26b0d8d0abf20e6ec34e321/tests/citations/test_bibtex.py) | Search-to-citation means a user selects a paper for a separate command. Citations are not generated from an LLM summary. |
| Experimental status; human relevance review pending | [README](https://github.com/FlorianBruniaux/paper-insights/blob/a1c69af354e10848f26b0d8d0abf20e6ec34e321/README.md#project-status), [capability matrix](https://github.com/FlorianBruniaux/paper-insights/blob/a1c69af354e10848f26b0d8d0abf20e6ec34e321/docs/evidence/capability-matrix.json) | No relevance percentage, release approval, performance claim, or scientific-quality guarantee is shown. |
| MCP, watchlists, full text, LLM analysis, author enrichment, federation, critical source review are not implemented | [capability matrix](https://github.com/FlorianBruniaux/paper-insights/blob/a1c69af354e10848f26b0d8d0abf20e6ec34e321/docs/evidence/capability-matrix.json), [critical-review specification](https://github.com/FlorianBruniaux/paper-insights/blob/a1c69af354e10848f26b0d8d0abf20e6ec34e321/docs/specs/CRITICAL-REVIEW.md) | These appear only in a separate dashed panel with no workflow connector. |

## Visual direction, previous asset, and review

- Art direction follows the supplied DPR overview references and briefs: ivory paper, graphite, orange, condensed headings, legible body type, paper cards, hard shadows, useful pencil sketches, and small orange bricks. DPR functional content was not reused.
- The previous English infographic was opened before replacement: dark background, blue/cyan icons, six linear stages, experimental status, and a separate planned row. It did not draw the refusal branch or label rebuilding as a separate operation.
- The [previous image](https://github.com/FlorianBruniaux/paper-insights/blob/a1c69af354e10848f26b0d8d0abf20e6ec34e321/docs/assets/paper-insights-workflow.png) and [previous generation brief](https://github.com/FlorianBruniaux/paper-insights/blob/a1c69af354e10848f26b0d8d0abf20e6ec34e321/docs/assets/paper-insights-workflow.prompt.md) remain available in Git history. Their source version and hashes are preserved there.
- Inventory: one main README image, one English prompt, and one Mermaid technical source existed. No translated README infographic variant was found; no language variant was regenerated.
- Same-agent visual review: opened the native response and the converted PNG at native size, plus a 1000-pixel-wide preview. Checked all primary copy, punctuation, six workflow connectors, Yes/No destinations, step order, output formats, and limitations against the brief and evidence. No loop, crossed connector, invented metric, or implemented claim for the dashed panel.
- The renderer placed the lower information panels side by side rather than using a full-width final strip. Accepted as a cosmetic variation: the dashed unavailable panel remains distinct. Small sketches contain incidental document/interface marks; they are illustrative, not literal application screenshots or additional capability claims.
- Review is the generating agent's visual check, not a separate human or independent review. Human relevance acceptance for the product remains pending.

## Publication checks

- `python3 scripts/validate_project.py`: passed. `git diff --check`: passed.
- Asset checks: 50 relative or version-pinned file references resolve; PNG signature, dimensions, CRCs and decompression pass; delivered PNG has no text/EXIF chunks; native JPEG bytes and provider content credentials are retained; all four hashes match. New text and image metadata were checked for private path and credential markers.
- The original checkout, its staging index, and its target files were verified unchanged. No business runtime changed, no corpus was ingested, and runtime tests were not rerun for this documentary replacement.

## SHA-256

| Asset | SHA-256 |
| --- | --- |
| Active prompt | `e478248ebdbe9773d9c2fe1feb59349da1475fabd6ff160c0e735a0387125f07` |
| Native JPEG | `2a289b0d620995ea16eee479ca8dce8270561ad99ec5f82ed2881e4eed978f38` |
| Delivered PNG | `1e54e330b2789c9e6b6807ec74137f29f05d86e66047aa2f51c6d670dec8f473` |
| Unchanged Mermaid | `2eee90fe9ed21f6d95764d122b909b1c838affda2eb478e13fd44580b07e6ea6` |
