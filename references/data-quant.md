# Data & Quant Scouting Lens

Load this lens when a user starts from rough analytical, retrieval, pipeline, or modeling goals—such as "clean up messy spreadsheets," "smart search across our docs," "build a trustworthy backtest," "spot anomalies," or "show trends clearly to executives"—without naming the data semantics, validation methodology, or analytical grammar.

## High-Leverage Contrast Axes

Lock time semantics, correctness invariants, and evaluation rigor before writing ingestion scripts or picking chart widgets:

- **Time & Data Semantics**
  - `Point-in-Time (As-Of / Bitemporal)` (tracks both *when a fact happened* and *when it was known*; essential for financial backtesting and auditability)
  - `Latest-Restated Snapshot` (stores only the newest revised figure; simpler for operational reporting, invalid for historical signal backtests)
  - `Slowly Changing Dimensions (SCD Type 2)` (preserves historical attribute rows with effective date ranges for longitudinal cohort tracking)
  - `Append-Only Immutable Fact Table` (never mutates raw ingested records; derives cleaned views downstream for reproducibility)
- **Search, Retrieval & Ranking**
  - `Hybrid Search (BM25 Lexical + Dense Vector + RRF)` (combines exact identifier/keyword hits with semantic recall via Reciprocal Rank Fusion)
  - `Pure Lexical Full-Text Search (FTS / BM25)` (fast, deterministic, zero embedding drift; wins when exact codes, tickers, or phrasing matter most)
  - `Structured SQL Filter + Semantic Rerank` (narrows candidate set deterministically by metadata before applying neural reranking)
  - `Entity / Graph Traversal` (resolves multi-hop relationships across companies, filings, citations, or ownership trees)
- **Pipeline & Transformation Architecture**
  - `Declarative SQL-First ELT` (raw staging + versioned SQL transformations; transparent, testable, easy to rerun)
  - `Incremental Materialized Views` (recomputes only changed partitions when full refreshes become slow)
  - `Streaming Window Aggregation` (continuous event-time tumbling/sliding windows when sub-minute freshness is genuinely required)
  - `Reproducible Batch Script / Notebook Pipeline` (lightweight parameterized scripts for ad-hoc research—keep data contracts explicit)
- **Quantitative & Evaluation Rigor**
  - `Walk-Forward / Expanding-Window Validation` (trains strictly on past periods and evaluates sequentially forward; respects temporal causality)
  - `Purged & Embargoed Cross-Validation` (prevents label leakage across overlapping time horizons in financial or sequential datasets)
  - `Monte Carlo / Scenario Stress Simulation` (maps tail risk and sensitivity across correlated parameter distributions)
  - `Deterministic Sensitivity Grid` (clean two-way assumption tables for valuation, underwriting, and investment memos)
- **Analytical Visual Grammar**
  - `Small Multiples` (aligned mini-charts sharing identical scales for effortless cross-entity comparison)
  - `Direct-Labeled Bridge / Waterfall or Slope Chart` (explains variance decomposition or before/after shifts without legend hunting)
  - `Distribution & Uncertainty View (Quantile Fan / Box / Violin)` (exposes dispersion and skew instead of hiding risk inside a single mean)
  - `KPI Variance Bullet / Sparkline` (high-density actual-vs.-plan tracking in management packs and executive summaries)

## Live-Search Targets: Public Examples & Top-10% Best Practices

Use live search both when grounding introduced terms and during Phase 4 before finalizing the implementation direction:

- **Public term examples & canonical references:** Pull clean, verified public links from official analytical and search engine documentation (DuckDB, Polars, PostgreSQL, SQLite FTS5), canonical IR/hybrid-search literature (BM25 + Reciprocal Rank Fusion), institutional quantitative validation references (walk-forward and purged/embargoed CV), and visual-grammar references (Financial Times Visual Vocabulary, Vega-Lite, Observable, Tufte principles) instead of fabricating examples.
- **Top-10% best-practice queries before finalizing the plan:** Actively search for high-rigor domain invariants matching the workspace language—strict point-in-time (`ASOF`) join rules guarding against look-ahead and survivorship bias, purged and embargoed cross-validation preventing overlapping-label leakage, explicit transaction-cost/slippage/turnover modeling, schema contract assertions (never silent null coercion), hybrid retrieval tuning that preserves exact ticker/clause matches, and direct-labeled chart scale hygiene.

## Common Traps & Negative Constraints to Probe

Explicitly check whether the user needs hard guards against these silent analytical failures:
- **NOT look-ahead or survivorship bias:** using restated financials, future index constituents, or unlagged reporting dates invalidates historical analysis.
- **NOT silent schema drift or null coercion:** quietly dropping malformed rows or casting missing values to zero corrupts aggregates without warning.
- **NOT vector-only search on exact identifiers:** pure semantic embeddings routinely miss exact tickers, clause numbers, SKUs, and legal entity names.
- **NOT frictionless backtest illusions:** ignoring transaction costs, slippage, liquidity constraints, or rebalancing lag inflates simulated performance.
- **NOT misleading chart optics:** dual-axis charts with arbitrary scales, truncated baselines on bar charts, or decorative 3D visuals distort magnitude.

## Interactive Board Demo & Example-File Blueprints

Let the user observe subtle data and analytical pitfalls live on `crystallize-board.html`:

- **Time & data semantics:** Render an interactive mini-dataset with a toggle between `Point-in-Time (AS-OF)` and `Latest-Restated Snapshot`, highlighting in real time how a revised filing leaks future information into an earlier signal date.
- **Search & retrieval:** Provide a live mini search box pre-seeded with an exact identifier/ticker (e.g., `301395.SZ` or `Clause 4.2(b)`) plus a semantic query so the user can test `Pure Lexical (BM25)` vs. `Pure Vector` vs. `Hybrid Search (BM25 + Dense + RRF)` side by side.
- **Analytical visual grammar:** Render an interactive inline SVG toggle comparing `Small Multiples` (shared scale, zero distortion) vs. a misleading `Dual-Axis` chart or showing `Direct-Labeled Bridge / Waterfall` variance decomposition.
- **Inserted example files:** Embed concrete, copyable artifacts (`asof-join.sql`, `hybrid-rrf.py`, `schema-contract.json`, or a real query/notebook excerpt from the user's workspace) alongside labeled inline SVG pipeline diagrams.
