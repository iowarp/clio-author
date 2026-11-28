# Changelog

All notable changes to clio-author are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/), and this project adheres to
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Removed
- **Clio Coder integration.** Clio Coder is archived, so `integration/clio-coder/` (skill,
  extension, `/author-demo` prompt, `author` agent recipe, reference verifiers), the tracked
  `.clio-coder/` agent recipe and verifier catalog, and their `.gitignore` rules are gone. The
  README, `integration/README.md`, `docs/LIFECYCLE.md`, and `docs/USAGE.md` no longer describe
  it as a host. Claude Code, Codex, MCP, A2A, the in-process subagent, and the CLI are
  unchanged.

### Added
- **`--force` / `overwrite`: opt-in overwriting for `out_dir` artifacts.** `SafeFiles.write_new`
  gained an `overwrite` flag (`O_EXCL` → `O_TRUNC`); the symlink refusal is **not** relaxed, so an
  overwrite can never be redirected outside the sandbox root. Exposed as `--force` on every
  subcommand and as the `overwrite` payload key (alias `force`), honoured by `kg`, `export`,
  `compose`, `plan`, `experiment`, `orchestrate`, `cite_support` and `ground`.
- **`metadata.write_skipped`: refused writes are reported, not swallowed.** New shared
  `write_artifacts()` helper returns `(wrote, skipped)` and replaces eight hand-rolled
  `except FileToolError: continue` loops. Previously a re-run into a populated `out_dir` returned
  `"wrote": []` with exit `0` while `content` still reported success — indistinguishable from a
  real write, and it left stale artifacts in place (an `export` re-run kept the old `paper.tex`
  while printing the new LaTeX).
- **Two stderr warnings for failures that exit `0`.** (1) A model-backed command running on the
  default offline `echo` stub now warns; the 10 genuinely deterministic commands
  (`capabilities`, `lifecycle`, `ingest`, `gather`, `discover`, `cite`, `check-refs`, `audit`,
  `plan_check`, `export`) are exempt. Previously `kg` on the stub printed
  `"Extracted knowledge graph with 0 nodes"`, wrote empty `kg.json`/`kg.mmd`/`kg.html`, buried
  `parse_error` in metadata and exited `0`. (2) `write_skipped` and `parse_error` are surfaced on
  stderr after any run.
- **Clio Coder integration (`integration/clio-coder/`).** Clio Coder has no MCP client — its
  MCP proxy is marked design-reserved and unimplemented — so the Claude Code plugin and the
  Codex `[mcp_servers]` config do not reach it. It drives the **CLI over `bash`** instead,
  made discoverable through Clio-native project resources. Three delivery units, because a
  Clio Coder extension carries prompts and skills only:
  - a **skill** (`skills/clio-author/SKILL.md`) — the smallest useful unit, installable on
    its own with `clio-coder skills install <github tree URL> --user`, giving any session
    `/skill clio-author …` without a checkout;
  - an **extension** (`clio-coder-extension.yaml`) bundling that skill plus an
    `/author-demo` prompt template, installed with
    `clio-coder extensions install integration/clio-coder --project`;
  - an **`author` agent recipe** (`agents/author.md`) copied to `.clio-coder/agents/`, and a
    reference `verifiers.yaml` turning the deterministic demo acts into declared `verify`
    checks. Neither is carried by the extension format.

### Fixed
- **One entity no longer becomes two knowledge-graph nodes sharing an id.** `merge_node`
  de-duplicated on `(type, normalised label)`, so the same entity extracted in a later batch
  with a drifted type or label (`self_attention` as `concept`, then as `method`) produced two
  nodes under one id. Node ids are the edge-reference key, so this left 43% of edges pointing
  at an ambiguous endpoint on a real paper, over-counted `num_nodes`, and made `kg.html`
  render a blank page — `vis.DataSet` rejects the whole node set on the first id collision,
  and because vis-network is cross-origin the exception surfaced only as a bare
  `"Script error."`. Identity now resolves on `id` first, then `(type, label)`; a differing
  label is kept as an alias. The viewer also guards its own initialisation, naming the
  duplicate ids (or a missing vis-network) in the page instead of rendering nothing.
- **`kg` now asks for the grounding fields its schema already had.** `KG_PROMPT` never
  requested `evidence` or `confidence`, so every node carried an empty evidence string and a
  constant `1.0`, leaving `prune_below` with no signal to act on. Both prompts now request a
  verbatim evidence span and a real confidence, and share one contract so they cannot drift.
  On a real paper this moved evidence from 0/173 to 158/158 nodes, 97.5% of which are
  verbatim spans found in the source text.
- **`ask --all` now injects the whole paper it promises.** `render_scored` defaulted to
  `detail="summary"`, truncating every block to 280 characters, so `--all` reported
  `whole_paper: true` while the model saw roughly a fifth of the text. Added a `detail`
  option (`ref`/`summary`/`full`); `--all` implies `full` (7,990 -> 41,798 characters on a
  real paper), and the result now reports `detail` and `truncated`. `structured` gained the
  accurately-named `injected_block_ids`, with `cited_block_ids` kept as an alias — neither is
  parsed from the answer, so neither is per-answer provenance.
- **Citation verification no longer reports a year it never checked.** Ties between backends
  were broken by cascade order, so a record carrying a refreshed 2025 date outranked the real
  2017 one for the same title; `severity: "exact"` was then reported although no year had been
  supplied to check against. Selection is now deterministic (highest score, then earliest
  year — the original publication year is the one a citation wants), and `GradedCitation`
  carries `year_verified`, `year_conflict`, and `warnings`. `cite` surfaces
  `citation_warnings` and states that `citation_integrity` measures whether a record is real,
  not whether its metadata is correct.
- **BibTeX entries match the record they describe.** An arXiv preprint rendered as
  `@inproceedings` with `booktitle = {arXiv}`, and a record with no venue produced an
  `@inproceedings` with no `booktitle` at all, which does not compile cleanly. Entry type now
  follows the record: `@article`, `@misc` with `eprint`/`archivePrefix` for arXiv,
  `@inproceedings` for a real venue, `@misc` with an explanatory note when the venue is
  unknown.
- **15 payload keys the experts honour are now declared in the manifest.** Keys such as
  `ingest.out_dir`, `kg.max_sections`, and `research.limit`/`cutoff_date`/`discover` were read
  from the payload but absent from `payload_keys`, so a host routing off the manifest could
  not discover them. A contract test now re-derives every routed expert's payload reads and
  fails on any undeclared key.
- **`discover` distinguishes a backend that found nothing from one that never ran.**
  `backends_tried` listed what was *configured*; the new `backend_outcomes` reports what each
  backend actually did (`ok: 3`, `unavailable: ...`, `network error: ReadTimeout`, `http 401`).
- **A scholar backend that cannot run now says so instead of failing silently.** Setting
  `SEMANTIC_SCHOLAR_API_KEY` without the `scholar` extra made the key a silent no-op: the
  cascade absorbed `RetrievalDependencyError` exactly like a rate limit, results still arrived
  from OpenAlex, and nothing indicated the configured credential was never used. The cascade
  now separates a *permanent* missing-dependency failure from the transient ones it should
  keep swallowing, and warns once per process with the install command. `resolve_scholar_client`
  also warns at resolution time when a key is set but the extra is absent, and when
  `CLIO_SCHOLAR=semantic` pins a backend that has no fallback to degrade into. New
  `ScholarConfigWarning` category makes the diagnostic filterable; the cascade still never
  raises.
- **The A2A server now configures its subagent instead of running bare.** `serve()` built a
  plain `ClioAuthorSubagent()`, so over A2A every scholar action failed with
  `no scholar client configured` (`cite`, `discover`, `research`, grounded `review`) and every
  text action returned an `[echo]` placeholder — while the identical CLI call succeeded. The
  new `build_subagent()` resolves `CLIO_LLM`, `CLIO_SCHOLAR`, `CLIO_VISION`, and `CLIO_RAG`
  exactly as `cli.py` does, and loads the env file first so a server process picks up
  `SEMANTIC_SCHOLAR_API_KEY` without the operator's shell. `handle_jsonrpc` keeps its bare
  default and stays hermetic for embedding and tests. Verified live: `cite` over JSON-RPC now
  returns `completed`, 1/2 verified, `citation_integrity: 0.5`, matching the CLI.
- **The MCP bridge now loads the env file and passes a retriever.** It already resolved the
  llm, scholar, and vision clients, but never called the env loader — so a key in
  `.env.local` was invisible to a bridge the host launched — and never passed
  `resolve_rag_retriever(CLIO_RAG)` the way `cli.py` does. Wiring moved into
  `build_subagent()` so it is testable without `fastmcp` installed.
- **Env-file loading moved to `clio_author/env_file.py`.** It was private to `cli.py`, so the
  A2A server and MCP bridge — separate processes that never see the operator's shell — could
  not read `.env.local` or `CLIO_ENV_FILE`. `cli.py` re-exports the historical private names.
- **`integration/README.md` no longer claims CLIO can consume MCP or the in-process subagent.**
  The host map listed `CLIO → subagent (or MCP / A2A)`; neither is reachable from Clio Coder.
  Replaced with a Clio Coder row pointing at the CLI-backed extension.
- **README counts corrected against the running code.** The badge and quickstart said 27
  actions (`capabilities` reports **24**) and 635 passing tests (`uv run pytest -q` reports
  **683 passed, 12 deselected**). Added a roles badge.
- **`docs/USAGE.md`** no longer implies the `mcp` extra is how Clio Coder invokes AUTHOR;
  **`docs/LIFECYCLE.md`** names Clio Coder instead of a generic "CLIO" host.
- **`cite_support` — claim-to-source faithfulness (new action, 28 total).** `cite` proves a citation
  *exists* and `check_refs` proves the `\cite{key}` *resolves*, but neither checks that the cited paper
  actually *says* what the sentence claims. `cite_support` closes that gap: for each `claim … \cite{key}`
  pair it classifies the link as **supported / partial / unsupported / contradicted**. Two tiers via
  `--deep`: **abstract** (default — judges against the cited abstract `cite` already fetched) and **deep**
  (ingests the cited paper's full text by arXiv id and judges against that). Feed it `cite`'s saved output
  directly (it carries titles + abstracts + ids). Hermetic: the echo client returns `unknown`, never a
  fabricated `supported`.
- **`ground` gains a third component: support integrity.** When verified `citations` (with abstracts) are
  supplied, `ground` now folds `cite_support` into the headline `grounding_integrity` alongside citation
  integrity and claim integrity — the number no single-slice tool can produce. Both `ground` and
  `cite_support` are now documented in the RUNBOOK (the `ground` action previously had no runbook entry).
- **Interactive `kg.html` viewer.** `kg --out-dir` now also writes a **self-contained interactive
  graph** (`KnowledgeGraph.to_html`): the whole graph with a force-directed layout you can zoom/pan/drag,
  a node search box, per-type show/hide legend chips, and click-to-highlight-neighbors. No edge cap — it
  handles 500+-edge papers that Mermaid can't. Node/edge data is embedded inline; the `vis-network`
  renderer loads from a CDN.
- **Readable `kg` Mermaid graphs.** `to_mermaid` now **color-codes nodes by type** (method / concept /
  dataset / metric / claim / result / task via `classDef`) and **caps edges** (default 500, the
  Mermaid live-editor limit) so a large `kg.mmd` renders instead of erroring "Maximum number of edges
  exceeded". `kg --max-edges N` sets the cap (`0` = full graph; smaller = a more readable overview);
  the full graph is always in `kg.json`.
- **`ask` answer provenance — which section + line each answer came from.** `ask` now reports
  `metadata.sources` (per retrieved block: `block_id`, `section` path, `start_line`, retrieval
  `score`) and a compact `metadata.grounded_in` string (e.g. `Methods:L42; Results:L88`) that also
  flows into the `--append` trace line. Section blocks now carry `start_line` (the header's 1-based
  source line), populated by `build_section_blocks`.
- **`--append` for `--out` (running logs + trace).** Saving with `--out FILE --append` now adds the
  result *after* existing content instead of overwriting — so repeated `ask`s build a Q&A log. Each
  entry gets a `## <question>` header and a `_trace:` line (action · scalar metadata · ISO timestamp);
  a `.json` target appends JSON Lines. Works on every action's `--out`.
- **`ask` takes a paper in any form + better retrieval.** No more hand-building `blocks.json`: `ask`
  now accepts a `paper.md` (`--markdown-file`/`--text`, split into blocks on the fly) or a **PDF/arXiv
  id via `--sources`** (auto-ingested). New `--k` widens the injected context and `--all` injects the
  **whole paper** (fixes "the blocks don't contain the contributions/experiments" on broad questions —
  that was top-5 retrieval, working as designed). `CLIO_RAG=semantic` (with `--extra rag`) swaps the
  default deterministic hashing retriever for sentence-transformer ranking; threaded through the
  agent/adapter/CLI.
- **Grounding-integrity benchmark** (`scripts/benchmark_grounding.py` + `eval/grounding/`) — runs
  the `ground` action over a case set and shows the headline finding: single-slice tools
  (citation-only, claim-only) are *wrong per paper* about end-to-end grounding (mean-absolute-error +
  "false-confidence" count) because each is blind to the other half; AUTHOR's unified score is the
  honest figure none of them can compute. Runs offline on a bundled sample.
- **Novelty stack — grounding-integrity metric + cross-stage verification** (positions AUTHOR beyond
  the single-slice prior work; each piece maps to a 2024–2026 paper):
  - **`ground` action (27th)** — the flagship *grounding-integrity* number: fraction of in-text
    `\cite{}` keys that resolve to a real bibliography entry (deterministic) + fraction of intended
    claims actually made & supported (via `verify_work`). Writes `grounding.{json,md}`. No
    single-slice tool can compute this because none owns both halves of the same paper.
  - **Graded citation severity** (CiteCheck) — `cite` now labels each candidate **Exact / Minor /
    Major** instead of binary verified/unverified, and reports a `citation_integrity` ratio.
  - **Alternative-valid citations** (CiteGuard) — `cite` surfaces other real titles the search found,
    so a weak/fabricated citation can be replaced, not just flagged.
  - **`compose --verify`** — the "check while writing" gate: after drafting, scores the manuscript's
    grounding integrity and attaches it to the result.
  - **Review robustness** (AgentReview) — `meta_review` now reports a `robustness` verdict
    (solid / borderline / split) from reviewer agreement + score spread, flagging shaky decisions.
- **Three OpenAI-compatible LLM providers** — `CLIO_LLM=lmstudio` (local LM Studio server),
  `openrouter` (hosted gateway, `OPENROUTER_API_KEY`), and `litellm` (a LiteLLM proxy), all via a new
  stdlib `OpenAICompatLLMClient` (`/chat/completions`). Per-provider URLs/keys via
  `CLIO_LMSTUDIO_URL` / `CLIO_OPENROUTER_URL` / `CLIO_LITELLM_URL` and the matching key vars.

### Changed
- Scrubbed personal-repository references ahead of an org transfer (clone URL, scholar User-Agent,
  OpenRouter referer, changelog release links); removed the internal conversation-handoff note.

## [0.4.0] — 2026-06-23

### Added
- **Host integration docs + Claude command.** New `integration/claude/author.md` (`/author` slash
  command for Claude Code) alongside the existing `integration/codex/author.md`, plus
  `integration/README.md` documenting all four invocation modes (in-process subagent · CLI tool ·
  slash command · MCP) and the host nesting-deadlock rule. README gains an "Invoke it from a host —
  Codex · Claude · CLIO" section.
- **Author-lifecycle framing.** Every manifest action now carries author-lifecycle metadata —
  a `phase` list (Frame · Gather · Plan · Draft · Strengthen · Referee · Respond · Ship · Drive) and
  a `needs_source` flag — surfaced in `capabilities()` alongside a new `lifecycle` phase catalog, so
  a host (or CLIO) can route by *what the author needs to do* rather than by action name. New
  `clio-author lifecycle` command prints the phase → actions map; new
  [`docs/LIFECYCLE.md`](docs/LIFECYCLE.md) tells the author's story with copy-paste recipes per phase;
  README §2 is reframed around the lifecycle. No behavior change to any action (metadata + docs only).

### Changed
- **Consolidated `edit` + `polish` into one `revise` action** (`mode: feedback|style`) to remove the
  near-duplicate prose-revision surface. `revise --mode feedback` (default) addresses reviewer
  critique (the old `edit`); `revise --mode style` polishes voice while preserving meaning/citations
  (the old `polish`). **`edit` and `polish` are retained as fully working back-compat aliases** (and
  `polish` keeps its CLI subcommand) but no longer appear in the capability manifest — the advertised
  surface drops from 27 to 26 actions with zero breakage. Added docs clarifying when to use each
  quality check (`review` / `section_review` / `verify_work` / `check_refs` / `audit` / `coherence`).

### Added
- **`experiment` action (27th) — design extraction + evaluation recreation.** New
  `clio_author/experts/experiment.py` + `experiment_models.py`: reads the design / architecture /
  experiments of one or more reference papers (multi-paper recovered from `gather`'s `[label]`
  section prefixes; or raw Markdown/text) and extracts each `PaperDesign` (research questions,
  architecture, datasets, baselines, metrics, ablations, protocol, compute, limitations). With a new
  paper `idea` it recreates a grounded `EvaluationPlan` — datasets/baselines/metrics/ablations (each
  tagged with the reference paper it came from), protocol, and threats to validity — and renders a
  drop-in `evaluation_plan.md`. Accepts `--sources` (auto-ingest), persists `experiment_designs.*` +
  `evaluation_plan.*`. Never-raise; offline-safe.
- **`gather` action (26th) + multi-source context.** New `clio_author/ingest/gather.py`
  (`gather_context`) ingests a heterogeneous source set — files, folders, globs, **git repo URLs**,
  PDFs/arXiv ids — and merges them into one `MemoryBlocks` (`context.json`, a drop-in `--blocks-file`,
  plus `context.md`). Deterministic, never-raise (per-source failures land in `skipped`); heavy PDF /
  `git` work stays lazy so the module is hermetic. Directories/repos contribute their docs
  (`.md`/`.rst`/`.txt`/`.tex` + `README`); explicit file paths ingest as given.
- **`--sources` auto-chaining.** Grounding actions (`ask`, `plan`, `write`, `compose`, `research`,
  `kg`, `review`) accept `--sources`/`--sources-file`: the agent auto-gathers them into `blocks`
  before dispatch (explicit `blocks` still wins), so the writing path can be pointed straight at a
  repo/folder/PDFs with no separate ingest step. Manifest payload keys updated accordingly.
- **`discover` action (25th)** — find real candidate papers for a topic via scholarly search
  (Semantic Scholar → OpenAlex → Crossref → arXiv `search_query` + cascade merge/dedupe); writes
  `discovered.json`/`.bib`; `research` gains a `discover` flag to seed its brief from real results.
  Pure API, no LLM, no new deps.
- **PDF compilation** — `export --pdf` and `compose --pdf` compile `paper.tex` → `paper.pdf`
  (tectonic/latexmk/pdflatex; best-effort, `metadata.pdf_error` when no engine, never fails export).
- **README reorganized by workflow** — capabilities grouped (read · understand · discover/verify ·
  review · write/compose · illustrate · export · orchestrate), each with arguments + examples.
- **Full multi-stage knowledge-graph pipeline** (`kg --full`) — re-implements protoneo/knowledge's
  6 stages (metadata → ontology → extraction → coref → verification → summary) clean-room (AGPL-3.0;
  no code copied), with checkpoint/resume (`--stages`, `--resume`). Simple single-shot `kg` stays default.
- **wtf-p writing workflows** as 5 new actions (now 24 total) — `research` (grounded literature brief),
  `verify_work` (goal-backward claim coverage), `check_refs` (deterministic BibTeX + in-text \cite audit),
  `section_review` (3-layer single-section review), `audit` (deterministic pre-submission checks);
  `plan`/`SectionOutline` gain `research_needed`/`research_topics`. Re-implemented from concepts (MIT).
- **MCP-over-HTTP transport + `/author` slash command** — `CLIO_MCP_TRANSPORT=http` runs one long-lived
  bridge; a Claude Code `/author` command (and Codex prompt) drives the CLI.
- **MCP bridge (`mcp` extra) + host-integration proof.** `clio_author/integration/mcp_bridge.py` exposes the subagent over MCP (FastMCP, stdio) so MCP-only hosts can invoke it; the harness itself stays non-MCP. Verified end-to-end that **Claude (CLI), Codex (CLI), and CLIO (its tool gateway)** each invoke clio-author and get the identical result.
- **Multimodal review.** `review` now *looks at* figures when a vision client is enabled (`CLIO_VISION=gemini` + `--figures-json`/`--figures-file` or `blocks`): each figure is described and folded into the reviewed text, so the critique is vision-grounded. Backward compatible (no vision / no figures -> unchanged); records `vision_review` / `figures_seen`.
- **`rebuttal` action** (19th) + `RebuttalExpert` — draft an author response addressing a review point by point (concede/clarify/propose revisions), grounded in the paper, inventing no new claims or citations. CLI: `clio-author rebuttal --paper-file P --review-json '{...}'`.
- **`plan` action + `PlannerExpert`** (17th action) — turn an idea or a `PaperOutline` into per-section
  **writing plans**: ordered `tasks`, `claims`, `sources`, word budgets, and citation hints (the
  `SectionPlan` schema the `writer` already consumes). Writes `plan.json` to `out_dir`; `write` follows
  a plan via `section_plan`, and `compose --plan` runs the planner per section before drafting.
- **`--out FILE` on every CLI action** — save the result directly (prose `content` for `.md`/`.txt`,
  full JSON for `.json`) instead of redirecting stdout; works for the print-only actions too
  (ask/review/edit/polish/coherence/meta_review).

## [0.3.0]

### Added
- **Retrieval-grounded review.** `review --ground` (when a `CLIO_SCHOLAR` backend is configured) makes
  the reviewer first retrieve related prior work for the paper and inject it into the review prompt,
  so weaknesses/questions can be grounded in real references ("overlaps prior work [Title, Year]").
  Returns the retrieved set in `metadata["related_work"]`/`structured`; off by default and fully
  backward compatible (no scholar client → unchanged single-pass review). Adopts DeepReview's idea.
- **Parallel knowledge-graph extraction.** KG section batches now run concurrently
  (`max_workers`, default 4) with a deterministic order-preserving merge — large papers extract far
  faster while staying reproducible.
- **Section-batched knowledge-graph extraction.** `build_kg_from_llm` now splits a paper's sections
  into batches (`batch_size`, default 6), extracts each with one LLM call, and merges the sub-graphs
  (dedupe nodes by type+label, remap/collapse edges). Long papers that previously overflowed a single
  prompt now extract a full graph (e.g. a 125-section paper → ~347 nodes / 529 edges). Partial batch
  parse failures are tolerated.
- **Content knowledge graph.** New `kg` action and `clio-author kg` subcommand extract a semantic
  graph of a paper's *content* (claims/methods/datasets/results/metrics/concepts/tasks and the
  relations between them) from its memory blocks — distinct from any citation graph. Returns
  `{nodes, edges}` (edges with unknown endpoints dropped), a Mermaid `graph TD` rendering under
  `--format prose`, and writes `kg.json` + `kg.mmd` when `out_dir` is set. Re-implements protoneo's
  knowledge-graph concept from scratch (no AGPL code copied); hermetic on `EchoLLMClient`.
- **`RoundRobin` pattern.** Implemented the round-robin deliberation pattern in
  `clio_author/harness/patterns.py`: agents take turns across `payload["rounds"]`, each turn
  threaded into the shared session so later agents see prior turns.

### Removed
- **Literature graph feature.** Removed the `literature_graph` action, the `clio-author graph`
  subcommand, the `CLIO_GRAPH` backends, and the literature-graph clients/expert. The new `kg`
  action covers content-level graphs; citation-level paper graphs are out of scope.

### Added (earlier in this cycle)
- **`polish` and `coherence` experts** (wtf-p-style writing roles). `polish` improves prose for
  clarity, flow, and academic voice (optional `voice`) while preserving citations/claims;
  `coherence` checks a manuscript's sections for terminology drift, contradictions, undefined terms,
  duplication, and broken flow, returning structured issues. Both are reachable as actions (now 16)
  via the CLI (`polish`/`coherence` subcommands), `run`, and the adapter.
- **LaTeX export** (completes PaperOrchestra parity — a `.tex` manuscript). New `clio_author/export/`:
  pure-stdlib `escape_latex`, `markdown_to_latex` (headings/bold/italic/code/lists/links/citations),
  and `to_latex_document` (standalone `\documentclass` … `\end{document}` with `\section` per section
  and `\bibliography{references}` when a bib is present). New **`export`** action (13th) takes
  compose-style `sections`/`markdown` + optional `bibtex` and writes `paper.tex` (+ `references.bib`).
  `compose --latex` also emits `paper.tex` alongside the Markdown. No new dependencies.
- **`compose` action** (PaperOrchestra's whole-paper orchestration). Takes an `idea` (+ optional
  `experimental_log`, `outline`, `candidates`, `blocks`, `review`, `out_dir`) and drafts a
  multi-section manuscript by chaining the existing experts: outline (provided or LLM-generated) →
  optional citation verification → per-section writing (each in a fresh session, optionally through
  the writer↔reviewer refine loop) → deterministic Markdown assembly (with a `## References` block
  when a bib is produced). Persists `paper.md` + `sections/NN-slug.md` when `out_dir` is set. Never
  raises; a failed section degrades to a placeholder rather than aborting. Reachable as the 12th
  action via `clio-author compose` / `run compose` and the adapter. LaTeX export and the parallel
  plotting branch remain follow-ups.
- **Gemini vision path** (PaperBanana's true-image route), optional and off by default.
  `clio_author/llm/vision.py`: `VisionClient` protocol + `GeminiVisionClient` (stdlib `urllib` REST,
  lazy; reads `GEMINI_API_KEY`/`GOOGLE_API_KEY`) with `describe_image` (vision → text) and
  `generate_image` (text → image PNG), plus `resolve_vision_client`. `figure_agent` uses it when
  enabled: `describe_figures` *looks at* real figure images (metadata reports `vision_described` vs
  `text_described`); `plot` with `spec.kind="diagram"` generates a real image. Falls back to the
  text/code path otherwise; never raises. Wired via `CLIO_VISION` (`gemini`|`off`, default `off`),
  `CLIO_VISION_MODEL` (default `gemini-2.5-flash`), `CLIO_IMAGE_MODEL` (default `gemini-2.5-flash-image`).
- **No-key citation backends.** `CLIO_SCHOLAR=auto` now cascades Semantic Scholar, OpenAlex,
  Crossref, and arXiv. Users can force one backend with `semantic`/`s2`, `openalex`, `crossref`,
  or `arxiv`, or disable lookup with `off`/`none`.
- **Local CLI env files.** `clio-author` now loads `.env.local` (or `CLIO_ENV_FILE`) without
  overriding existing environment variables, so API keys do not need to be pasted into commands.
- **Security documentation and env template.** `.env.local.example` documents supported local
  credentials; `docs/SECURITY.md` covers key rotation, local env files, and S2 rate limits.

### Changed
- **Semantic Scholar throttling.** The S2 client now enforces a cross-process 1 request/second
  interval before HTTP calls and retries once after HTTP 429 to respect the API key rate limit
  across repeated CLI invocations.

## [0.2.3]

### Added
- **File inputs for the CLI** — `--blocks-file`, `--paper-file`, `--source-file`,
  `--candidates-file`. Real papers couldn't be passed inline (a 200 KB+ `--blocks-json` hit the
  shell's "Argument list too long" limit); the `*-file` variants read the file inside the CLI.
- **`--format structured|prose` on every text action** (`write` and `describe` were missing it).

### Fixed
- `clio-author write … --format prose` previously errored with "unrecognized arguments".
- `clio-author ask --blocks-file clio-out/<id>/blocks.json` (and `review`/`write` via `*-file`) now
  handle real-paper-sized inputs.

## [0.2.2]

### Added
- **Citation backend auto-wiring.** The CLI now selects the citation backend via the `CLIO_SCHOLAR`
  environment variable (`auto` (default) = real Semantic Scholar, reading `SEMANTIC_SCHOLAR_API_KEY`;
  `off`/`none` = disabled). `resolve_scholar_client()` makes `clio-author cite` work out of the box.
- **`CHANGELOG.md`.**

### Changed
- **Pinned `torch`/`torchvision` to the CPU index** in `pyproject.toml` (`[tool.uv.sources]` +
  `[[tool.uv.index]] pytorch-cpu`) and regenerated the lock, so `uv sync --all-extras` resolves
  matching CPU wheels and avoids the `torchvision::nms` mismatch. GPU users can override the index.

## [0.2.1]

### Added
- **`format` output option** (`structured` (default) | `prose`) on the actions, so a host can
  request prose output in addition to the structured result.
- **CLI / subagent invocation docs** — how to run via `uv run` and invoke clio-author as a subagent.

### Changed
- More concise README.

## [0.2.0]

### Added
- **Visible ingest output.** `clio-author ingest <id|url|title|topic|path>` writes a browsable
  `./clio-out/<slug>/` containing `paper.md`, `blocks.json`, and `img/figureN.png`. `IngestorExpert`
  now honors `out_dir` from the task payload and persists the Markdown + memory blocks.
- **Comprehensive `README.md`** + reconciled `docs/USAGE.md`: the 11-action catalog, every optional
  extra, model/env configuration, output locations, testing, CI, and troubleshooting.

### Changed
- Package version bumped to match the release line.

## [0.1.2]

### Added
- **GitHub Actions CI** — ruff (lint + format), mypy, and the hermetic pytest suite on every PR and
  push to `main`.
- **Ingest by paper title or topic** — `search_arxiv_pdf` / `resolve_source` resolve a title (exact
  match first) or topic to an arXiv PDF via the arXiv API, in addition to arXiv id / URL / local PDF.

## [0.1.1]

### Added
- **CLI real-provider selection** via `CLIO_LLM` (`echo` (default, offline) | `claude` | `codex` |
  `ollama`; model via `CLIO_LLM_MODEL`, Ollama URL via `CLIO_OLLAMA_URL`). Ready-made `LLMClient`
  providers in `clio_author.llm.providers`.

## [0.1.0]

### Added
- Initial release: a standalone, pure-Python multi-agent harness for processing, reviewing, and
  writing scientific papers (roadmap milestones M0–M8).
- **Harness** — `BaseAgent`/`AgentProtocol`/`Engine` + patterns (`Sequential`, `Parallel`,
  `CriticRefine`), `SessionContext`, Pydantic types; pluggable `LLMClient` (`EchoLLMClient` default).
- **Ingest** — Docling + PyMuPDF extraction with a deterministic academic post-process pass
  (sections, citations, equations, figures, bibliography, tables, cleanup) → memory blocks.
- **Retrieval** — `HashingEmbedder` + in-memory retriever (hermetic) and an optional
  SentenceTransformer + LanceDB backend; Semantic Scholar citation verification (suggestions only).
- **Experts** — ingestor, paper_qa, citation, reviewer, meta_reviewer, writer, editor, figure_agent.
- **Tools** — `SafeFiles` sandboxed read/write/edit; `eval/report.py` metrics.
- **Integration** — `ClioAuthorAgent` routing, `ClioAuthorSubagent` adapter, and the `clio-author` CLI.
- BSD-3-Clause. Adapted from paper-to-md (MIT), PaperBanana/PaperOrchestra (Apache-2.0); protoneo
  concepts re-implemented (not copied). ~300 hermetic tests.

<!-- Per-version release links are published on the repository's Releases page. -->
