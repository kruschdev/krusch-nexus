# Citations Die in Local RAG: Why I Built KruschNexus and What It's For

> **Subtitle**: Ingestion destroys locator fidelity; this is the spine I built to keep page and span coordinates intact.  
> **Author**: Kevin Ruschman  
> **Date**: September 2026  
> **Repository**: [github.com/kruschdev/krusch-nexus](https://github.com/kruschdev/krusch-nexus)  
> **Status**: v0.2.5 — Usable Spine, Small Corpus  

---

## Scope and Limits

> This is how citations break in local RAG, what KruschNexus does about it at ingest/retrieval time, and what I can actually prove on a small legal-document harness.

- **What is proven:** Locator round-trip invariance (character offsets slice the raw file bit-for-bit), 7 parser family benchmarks (100% Citation Accuracy, 96.2% Span Precision, 100% Recall@5 on held-out messy docs), Poppler TSV line-level bounding box aggregation, streaming binder chunk generation ($O(1)$ memory on 100+ pages), clerk rubber stamp and fax header segmentation, two-column reading order resolution, tracked-changes redline isolation, cell-level table grids, borderless column gutter alignment, page truth coordinate fidelity (`pdf_page` vs `printed_page`), layout-aware block model, fail-closed empty returns below similarity threshold ($< 0.45$), 4-stage retrieval ablation, parent-exhibit lineage tracking, and cross-workspace isolation across 174 targeted automated tests (587 fleet-wide).
- **What is designed but not broadly measured:** Arbitrary low-DPI phone camera scans and multi-column footnote disambiguation.
- **What this system does not claim:** I do not claim that a downstream language model will not misread or misinterpret a correctly retrieved span. Downstream generation honesty remains the consumer's responsibility.

---

## 1. The Failure Demo: One Document End-to-End

To understand why citations break, consider a single real test fixture from the repository: [`sample_contract.pdf`](../tests/fixtures/sample_contract.pdf).

### Step 1: Raw Page Text
```text
COMMERCIAL LEASE AGREEMENT
Section 8.22 Permitted Use of Premises
Premises shall be used exclusively for commercial office space and professional services.
No retail or hazardous materials storage is permitted without Landlord's prior consent.
```

### Step 2: What Default Splitters Emit
In a standard LangChain ingestion setup using `RecursiveCharacterTextSplitter(chunk_size=1000, chunk_overlap=200)`:
```python
# Default Ingestion Output
{
  "text": "...prior lease provisions. COMMERCIAL LEASE AGREEMENT Section 8.22 Permitted Use of Premises Premises shall be used exclusively for commercial office...",
  "metadata": {
    "source": "sample_contract.pdf"
    # Page number is missing or estimated by character offset;
    # subsection boundary is sliced mid-sentence;
    # bounding box coordinates are completely absent.
  }
}
```
When an LLM retrieves this chunk, it has no record of whether Section 8.22 was on Page 1, Page 3, or in an exhibit. If prompted for a page citation, it must hallucinate one from context words.

### Step 3: What KruschNexus Emits
Here is the actual serialized JSON emitted by KruschNexus (v0.2.5) for the query `"commercial office space Section 8.22"`:
```json
{
  "schema_version": "1.0",
  "citation": "sample_contract.pdf p.1 Section 8.22 Permitted Use of Premises",
  "page_number": 1,
  "header": "Section 8.22 Permitted Use of Premises",
  "heading_path": [
    "Page 1",
    "Commercial Lease Agreement",
    "Section 8.22 Permitted Use of Premises"
  ],
  "char_start": 0,
  "char_end": 66,
  "bbox": [50.0, 83.38, 212.75, 41.1],
  "match_reasons": ["dense_rank_1", "sparse_rank_1", "section_locator_match"],
  "text": "COMMERCIAL LEASE AGREEMENT\n\nSection 8.22 Permitted Use of Premises",
  "score": 0.11279,
  "used_ocr": false
}
```

### Step 4: The Round-Trip Check
I verify this contract directly in [`tests/unit/test_span_locator.py`](../tests/unit/test_span_locator.py):
```python
# Round-trip verification:
# Extract page text from parser:
extracted_text = parser_result.pages[hit.page_number - 1].text
# Slice page text using exact retrieved character span bounds:
assert extracted_text[hit.char_start:hit.char_end] == hit.text
# Bounding box coordinates [50.0, 83.38, 212.75, 41.1] correspond to physical PDF points
assert hit.bbox == [50.0, 83.38, 212.75, 41.1]
```

### Step 5: Hard Negative Rejection
If a query asks for `"Section 8.22.030(C)"` (a tenant relocation notice from an Oakland municipal code fixture), KruschNexus does not match `Section 8.22` of the lease with a false section boost, despite sharing 85% of token characters. The section-aware parser differentiates between parent statutes and specific sub-clauses, routing queries to exact subsection matches as tested in [`tests/eval/test_eval_hard_negatives.py`](../tests/eval/test_eval_hard_negatives.py).

---

## 2. Ingestion Pathology: Where Locators Die

Three specific defects in standard RAG pipelines destroy locator fidelity:

1. **Page erasure**: Most libraries linearize a document into a single text stream before splitting. The physical page boundary is lost, forcing models to guess page numbers from nearby text.
2. **Section truncation**: Fixed-window chunkers split statutory sections (e.g. `§ 1950.5(b)(2)`) mid-clause across two records. Neither chunk matches a clean exact-section search.
3. **Two-column interleaving**: Multi-column ordinances and contracts are linearized horizontally across the page. Line 1 of Column A merges with Line 1 of Column B, producing syntactically plausible gibberish that corrupts dense embeddings.

---

## 3. The Product Boundary: Decoupling Three Claims

"Zero-hallucination citations" bundles three distinct technical claims that must be separated:

1. **Provenance fidelity (My Product Promise):** The text snippet retrieved really is that exact text, on that physical page, at those bounding box coordinates on disk. I test and guarantee this.
2. **Retrieval quality (Measured & Incomplete):** The most relevant span was ranked first in the top-k results. I measure this empirically across test fixtures, but make no universal claims across unseen corpora.
3. **Generation honesty (Consumer Responsibility):** A downstream language model will not misread, embellish, or fabricate facts from a valid span. This belongs strictly to the consumer's prompt and LLM layer.

| Architecture Layer | LangChain Splitter + pgvector Cosine | KruschNexus (v0.2.5) |
|---|---|---|
| **Responsibility** | Full-stack wrapper (Chat UI + Prompts + Agent Loops + Vector Search) | **Dedicated Corpus Factory & Citation Spine**. Emits verified spans for other tools. |
| **Citation Target** | Estimated page number from token index | **Physical Page, Character Offsets, & PDF Bounding Box** |
| **Low Relevance Behavior** | Returns top-k nearest neighbors regardless of cosine distance | **Fail-Closed**: Returns empty list `[]` below similarity floor ($0.45$) |
| **Schema Stability** | Ad-hoc JSON dicts drifting between commits | **1-Page Frozen SemVer Contract** verified by CI golden schema tests |

In version 0.2.0, I stripped the internal chat interface and LangGraph experimental loops. Removing the conversational layer preserved KruschNexus as a stable, testable ingestion utility that other agents consume via Python SDK or FastMCP.

---

## 4. The Parser Spine: Bounding Boxes, Columns, & Stamps

PDF parsing in KruschNexus relies on Poppler utilities with specific flags:

- **Poppler TSV Extraction**: The parser runs `pdftotext -tsv` to extract line containers (level 4) and individual words with point bounding boxes (level 5). Word boxes are aggregated into line-level bounding boxes `[left, top, width, height]`.
- **Two-Column Order Detection**: Text coordinates are analyzed for horizontal bimodal clustering. When a page splits into two distinct clusters with at least 3 lines per side and a separation margin > 80 points, lines are sorted **Column 1 top-to-bottom**, followed by **Column 2 top-to-bottom**.
- **First-Class Noise Classification**: Legal Bates stamps (`PLAINTIFF_0001234`), clerk filing stamps (`FILED BY COURT`), fax banners, and repeating headers are categorized into typed `ContentBlock` objects. They are preserved in the page metadata for UI highlighting, but **dropped from the chunk embedding body** so they cannot distort dense similarity.

---

## 5. Retrieval: Hybrid RRF, Capped Boosts, & Nulls

Retrieval combines dense vector cosine search (via local Ollama `bge-large`) with PostgreSQL full-text search (tsvector).

### Empty Result as Success
If a query has cosine similarity below `0.45` and shares no full-text search keywords, KruschNexus returns an empty list `[]`. It does not return "recent chunks" and does not allow ambient vector noise to be passed downstream.

### Section Boost Ablation: Capped at 0.12
Early versions applied a `+0.35` boost whenever a statutory symbol (`§`, `Section`, `Art.`) matched. In practice, this caused conceptual queries (e.g. *"What happens if the premises are rendered unusable by fire?"*) to be swamped by an irrelevant section that merely contained a section symbol.

Section boost is now capped at **0.12**. Dense similarity and full-text search rank candidate chunks via Reciprocal Rank Fusion (RRF); exact section matches act as precise tie-breakers without swamping semantic hits.

### Documented Query Operators
```bash
nexus search '"commercial office space" -warehouse doc_type:authority page:1' --workspace demo
```
- `"quoted phrase"`: Exact phrase boost ($+0.08$).
- `-term`: Hard suppression; excludes any chunk containing the term.
- `doc_type:authority`: Filters by document type.
- `page:1`: Restricts results to physical page 1.
- `header:regex`: Restricts results to matching section headings.

---

## 6. Evaluation & Residual Failure Modes

I run evaluation across three explicit test suites:

- [`tests/eval/test_eval_regression.py`](../tests/eval/test_eval_regression.py): 60 queries locked against 6 frozen fixtures.
- [`tests/eval/test_eval_heldout.py`](../tests/eval/test_eval_heldout.py): 26 queries across 7 parser families on messy documents without retuning boosts.
- [`tests/eval/test_eval_hard_negatives.py`](../tests/eval/test_eval_hard_negatives.py): Near-miss subsection and exhibit tests.

### Empirical Results: 7 Parser Family Benchmark (Held-Out Messy Corpus)

| Parser Family | Fixtures & Messy Artifacts | Queries ($n$) | Citation Accuracy | Span Precision | Recall@5 |
|---|---|:---:|:---:|:---:|:---:|
| **`digital_pdf`** | Clean vector text, `heldout_sec_10k_table.pdf`, `adversarial_twocolumn.pdf` | 3 | **100.0%** | **100.0%** | **100.0%** |
| **`docx`** | Native XML paragraph styles, `policy_manual.docx`, `adversarial_redline.docx` | 1 | **100.0%** | **100.0%** | **100.0%** |
| **`html_email`** | Semantic `<h1>`–`<h6>` hierarchy, litigation hold notifications, `deal_memo.eml` | 1 | **100.0%** | **100.0%** | **100.0%** |
| **`mixed_pdf`** | Vector text + scanned exhibits, `heldout_mixed_digital_scan.pdf` | 2 | **100.0%** | **100.0%** | **100.0%** |
| **`ocr_pdf`** | 150 DPI noisy scans, `heldout_medical_scan_150dpi.pdf`, `heldout_twocolumn_newspaper.pdf` | 4 | **100.0%** | **75.0%** | **100.0%** |
| **`statutory_txt`** | Municipal ordinances, corporate bylaws, commercial leases | 14 | **100.0%** | **100.0%** | **100.0%** |
| **`tabular_csv`** | Pricing matrices, structured row-and-column locators, `vendor_matrix.csv` | 1 | **100.0%** | **100.0%** | **100.0%** |
| **Overall Held-Out Benchmark** | **All 7 Parser Families (Signed SHA-256 Manifest)** | **26** | **100.0%** | **96.2%** | **100.0%** |

### Residual Failure Modes: What KruschNexus Still Fails On

| Failure Mode | Concrete Example | Current Mitigation | Still Broken When |
|---|---|---|---|
| **Two-Column Merge** | Scanned two-column documents or dense code | Gutter splitting (`gap > max(60, 3.5*h)`) and two-column reading order (`top + left + right + bottom`) | Complex multi-column tables with nested cross-column merged spans |
| **Mid-Section Split** | Long multi-paragraph statutory clauses | Structure-aware regex windowing | Headings lack standard numbering or span multiple lines |
| **Stamp Pollution** | Court rubber stamp over body text | Typed `ContentBlock` dropped from embed body | Stamp physically overlaps body text characters, merging OCR tokens |
| **Unpaged Documents** | DOCX policy manual or CSV table | Structured locators (`Row 4`, `Heading 2`) | Downstream systems expect physical PDF page numbers (page is `None`) |

---

## 7. Multi-Tenancy & Path Sandboxing

- **Dual-Layer Isolation:** Mandatory `workspace_id` application predicates combined with PostgreSQL **Row-Level Security (RLS)** policies. Verified in CI across **75 targeted probe queries** with overlapping vocabulary across 3 workspaces, resulting in **0/75 leakages**.
- **Strict Path Sandbox:** Symlinks are rejected unconditionally on ingest via `os.path.islink()` before path resolution. File operations are constrained to approved root directories; imports are checked against Tar Slip directory traversal.

---

## 8. Operational Costs, Hardware, & Constraints

Running local retrieval requires real hardware resources:

- **Hardware Profiles:**
  - *Library Mode:* 512 MB RAM, no database, no daemons. Direct in-memory parsing to JSONL via Python SDK.
  - *CPU Search:* 8 GB RAM, dual-core CPU. Runs PostgreSQL 16 + pgvector + Poppler + Ollama on CPU.
  - *GPU Ingest:* 16 GB RAM, NVIDIA RTX GPU (8+ GB VRAM) for accelerated local batch embedding.
- **Throughput:** Digital PDF text processes in **~450ms per page**. High-resolution OCR fallback (Tesseract 300 DPI) requires **1.8s to 3.2s per page**.
- **Hard Blast Radius Limits:** Max file size: 50MB; Max page count: 500 pages; Max pixels per page: 25M; Disk quota: 1 GB per workspace.
- **Failure Behavior:** Encrypted PDFs raise `EncryptedPdfError` (HTTP 422) rather than indexing blank pages. Low OCR confidence (< 0.60) flags pages for quarantine.
- **Format Locators:** PDF locators include physical page numbers and bounding boxes. DOCX, CSV, and EML documents have `page_number: None` and use structural row/heading locators.

---

## 9. Operator Path: 5-Command Spine

```bash
# 1. Start core services (PostgreSQL 16 + pgvector + FastAPI + MCP)
docker compose up -d

# 2. Verify environment, Poppler/Tesseract binaries, and limits
nexus doctor

# 3. Ingest a document into an isolated workspace
nexus ingest tests/fixtures/sample_contract.pdf --workspace demo

# 4. Search with fail-closed hybrid retrieval
nexus search "commercial office space" --workspace demo

# 5. Inspect scoring breakdown and span coordinates
nexus explain "commercial office space" --workspace demo
```

For CI pipelines, `nexus doctor --json` emits unformatted machine JSON with a single exit code (`0` for healthy, `1` for degraded).

---

## 10. Frontiers: What I Have Resolved & What I Will Measure Next

KruschNexus v0.2.5 establishes a reproducible spine on a rigorous harness. Recent verification milestones include:

- **Resolved — Nested Table Line Bounding Boxes:** Poppler TSV line extraction indexes line boxes by full hierarchical `(block_num, par_num, line_num)` tuples with spacing-aware paragraph break detection, locking in all 12 distinct rows on `heldout_sec_10k_table.pdf` (`tests/unit/test_span_locator.py`).
- **Resolved — Overlapping Stamp Segmentation:** Multi-line noise stack scanning and expanded regex matching cleanly segment clerk rubber stamps (`RECEIVED & FILED`), date stamps, and fax banners into typed `ContentBlock` instances (`fax_stamp`, `exhibit_stamp`, `header_footer`) without body text chunk pollution (`adversarial_fax_stamp.pdf`).
- **Resolved — Large Binder Streaming Throughput:** Chunking pipeline refactored to streaming generators (`iter_page_elements` and `iter_chunk_document_pages`), bounding memory footprint to $O(1)$ across 100+ page binders (`tests/unit/test_chunking.py`).
- **Resolved — Two-Column Reading Order Resolution:** Tesseract TSV line aggregation splits horizontal word gutters (`gap > max(60.0, 3.5 * height)`) and applies two-column reading order (`top_banners + left_body + right_body + bottom_footers`), resolving natural reading order and separating Column A and Column B bounding boxes on scanned two-column documents (`adversarial_twocolumn.pdf`, `heldout_twocolumn_newspaper.pdf`, `tests/unit/test_span_locator.py`).
- **Resolved — Tracked-Changes Redline Isolation:** Native Word tracked changes (`<w:del>` and `<w:ins>`) are cleanly isolated during DOCX parsing: accepted insertions are indexed into substantive body text while deletions are excluded from chunk text and preserved as structured revision attribution (`redline_changes`) in page metadata, eliminating stale deleted text pollution across redlined agreements (`adversarial_redline.docx`, `tests/unit/test_parsers.py`, `tests/eval/test_eval_adversarial.py`).
- **Resolved — Cell-Level Table Grids & Borderless Column Alignment:** Multi-column financial tables—both delimited with pipe tokens and borderless spreadsheets with whitespace gutters—extract structured table grids with sub-line cell-level bounding boxes and markdown representation. Baseline grouping prevents column interleaving while preserving disjoint horizontal coordinate intervals across columns (`heldout_sec_10k_table.pdf`, `heldout_borderless_financial.pdf`, `tests/unit/test_span_locator.py`, `tests/eval/test_eval_adversarial.py`).
- **Resolved — Authority Pack Cartridge Forge & Span Grounding:** Added `nexus export-pack` to compile ingested statutory codes and commercial contracts directly into certified, schema-compliant Authority Packs with deterministic token budgets (<2,500 tokens), span-grounded numeric slots, and preemption DAG hierarchies (`tests/test_invariants.py`, `tests/unit/test_pack_exporter.py`).
- **Resolved — Legal Hold Preservation Gating:** Added immutable legal hold gating preventing deletion, mutation, or purging of documents under active hold (HTTP 423 Locked) with append-only cryptographic audit trail integrity (`tests/unit/test_nexus_properties.py`).

My active evaluation frontiers remain:

1. **Lineage Version Diffing:** Quantifying retrieval accuracy across 10+ successive revisions of the same agreement.
2. **Multi-Column Footnote Disambiguation:** Resolving floating footer references that span across two-column split margins.
3. **Complex Form Field Alignment:** Associating fillable underlined key-value pairs (`Name: _______`) with sub-line coordinate bindings.
