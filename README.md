<div align="center">

# 📖 Saudi Labor Law Structured Knowledge Base

**A statute-grounded Arabic legal corpus for RAG and legal-NLP research**

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Version](https://img.shields.io/badge/version-v1.0.2-blue)](https://github.com/ShaimaAli1/saudi-labor-law-legal-rag-dataset/releases/tag/v1.0.2)
[![Dataset Size](https://img.shields.io/badge/segments-530-blue)](https://github.com/ShaimaAli1/saudi-labor-law-legal-rag-dataset)
[![Fields](https://img.shields.io/badge/fields-36-blue)](https://github.com/ShaimaAli1/saudi-labor-law-legal-rag-dataset)
[![Language](https://img.shields.io/badge/language-Arabic%20(MSA)-green)](https://github.com/ShaimaAli1/saudi-labor-law-legal-rag-dataset)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21368299.svg)](https://doi.org/10.5281/zenodo.21368299)
[![Hugging Face](https://img.shields.io/badge/🤗%20Hugging%20Face-Dataset-yellow)](https://huggingface.co/datasets/wifq-research/saudi-labor-law-legal-rag-dataset)

*نظام العمل السعودي · اللائحة التنفيذية لنظام العمل وملحقاتها*

</div>

---

### 📑 Table of Contents

- [Overview](#-overview)
- [Dataset Structure](#-dataset-structure)
- [Composition](#-composition)
- [Schema](#-schema)
- [Changelog](#-changelog)
- [Intended Uses](#-intended-uses)
- [Limitations](#-limitations)
- [License](#-license)
- [Citation](#-citation)
- [Authors & Acknowledgments](#-authors--acknowledgments)
- [Links](#-links)

---

## 🔎 Overview

A structured, chunk-level Arabic legal corpus of the **Saudi Labor Law** (نظام العمل السعودي), its **Executive Regulations** (اللائحة التنفيذية), and **five ministerial appendices** (خمسة ملاحق وزارية), prepared for statute-grounded Retrieval-Augmented Generation (RAG) and legal-NLP research. The dataset was built as part of the *Automated Arabic Legal Information: An NLP- and LLM-Based Platform for Saudi Labor Law and Contract Analysis* M.Sc. Research Project, developed at Al-Baha University.

<div align="center">

| | | |
|:---:|:---:|:---:|
| **Version** | **Release Date** | **Legal Currency** |
| 1.0.2 | December 2026 | Amendments effective 19 Feb 2025 (Royal Decree No. M/44, 8 Safar 1446 AH) |

</div>

This dataset contains **530 structured segments (chunks)** covering the Saudi Labor Law, its Executive Regulations, and five ministerial appendices, current as of the amendments effective **19 February 2025** (Royal Decree No. M/44, 8 Safar 1446 AH).

Each segment is a self-contained legal unit (an article, a *mukarrar* [supplementary] provision, an appendix entry, or a sub-chunk of a long article/section) enriched with structural, cross-reference, and retrieval-oriented metadata — making it directly usable for dense/lexical retrieval, legal question answering, and compliance-verification pipelines.

> **📚 Official legislative source:** Saudi Ministry of Human Resources and Social Development (MHRSD). *Saudi Labor Law, Executive Regulations, and Ministerial Appendices*. Available at: [hrsd.gov.sa — Regulations & Procedures](https://www.hrsd.gov.sa/knowledge-centre/decisions-and-regulations/regulation-and-procedures/) *(accessed May 2026)*

> **⚙️ Extraction methodology:** PDF → LLM-assisted OCR/structuring → automated discrepancy detection → manual line/word-level correction → LLM-assisted metadata annotation → schema/cross-reference validation. Full methodology is described in the accompanying Research Project (Chapter 3, §3.3).

---

## 📦 Dataset Structure

| Property | Value |
|:---|:---|
| **File** | `saudi_labor_law_kb_v1_0_2` |
| **Available formats** | JSONL (primary), CSV, and SQL|
| **Encoding** | UTF-8 |
| **Size** | ~1.7 MB (JSONL) |
| **Records** | 530 |
| **Language** | Arabic (Modern Standard Arabic, formal legal register) |

---

### Quick start

```python
from datasets import load_dataset

ds = load_dataset("wifq-research/saudi-labor-law-legal-rag-dataset", split="train")
in_force = ds.filter(lambda r: r["status"] == "سارية")  # exclude repealed articles
```

Or from a local clone:

```python
import json

with open("data/saudi_labor_law_kb_v1_0_2.jsonl", encoding="utf-8") as f:
    records = [json.loads(line) for line in f]
```

> **SQL users:** import the `.sql` file once. It has no primary key, so running it again appends duplicate rows.

---

## 🧩 Composition

<div align="center">
<img src="images/dataset_structure.png" alt="Dataset structure: 530 chunks, of which 250 Labor Law, 57 Executive Regulations and 223 ministerial appendices" width="850">
</div>

| `doc_type` | Count | Description |
|:---|:---:|:---|
| `نظام_العمل` (LL) | 250 | Saudi Labor Law: 245 articles (1 split into 2 sub-chunks) + 4 *mukarrar* provisions |
| `لائحة_تنفيذية` (ER) | 57 | Executive Regulations: 37 articles (6 long articles split into 2–8 sub-chunks) + 5 *mukarrar* provisions (6 chunk-level records — one *mukarrar* provision is split into 2 sub-chunks) |
| `ملحق_1` (App1) | 78 | Unified Model for Work-Organization Bylaws (النموذج الموحد للائحة تنظيم العمل); 1 article split into 7 sub-chunks |
| `ملحق_2` (App2) | 8 | Disability accommodation/services table (جدول الترتيبات والخدمات التيسيرية لذوي الإعاقة); 6 sections, 2 of which are split into 2 sub-chunks each |
| `ملحق_3` (App3) | 20 | Rules for Saudi-employment intermediation activity (ضوابط وقواعد ممارسة نشاط التوسط في توظيف السعوديين); no sub-chunks |
| `ملحق_4` (App4) | 76 | Rules for recruitment & labor-service-provision activity (قواعد ممارسة نشاط الاستقدام وتقديم الخدمات العمالية); 4 articles split into 2 sub-chunks each |
| `ملحق_5` (App5) | 41 | Unified employment contract templates (النماذج الموحدة لعقود العمل): 4 templates — permanent (16 clauses), part-time (8), casual/temporary (8), seasonal (8); 1 part-time clause split into 2 sub-chunks |
| **Total** | **530** | Includes **45 sub-chunk records** produced by partitioning **16** long articles/sections/clauses (net +29 records vs. an unpartitioned count) |

<details>
<summary><b>🔍 Partitioning detail — 16 parent units → 45 sub-chunk records</b></summary>
<br>

`APP1_72`(7) · `REG_14`(8) · `REG_27`(3) · `REG_38`(3) · `APP2_SEC_1`(2) · `APP2_SEC_6`(2) · `APP4_1`(2) · `APP4_8`(2) · `APP4_10`(2) · `APP4_14`(2) · `APP5_C2_CLAUSE_3`(2) · `LL_2`(2) · `REG_16_MK`(2) · `REG_23`(2) · `REG_29`(2) · `REG_9`(2)

</details>

> **⚖️ Legal status distribution:** `status = سارية` (in force) — 492 records · `status = ملغاة` (repealed/superseded) — 38 records, all within `نظام_العمل`

---

## 🗂️ Schema

Each line is a JSON object. The dataset has **36 distinct fields**; no field is universal to all 530 records except the eight listed first. Two fields (`parent_ll_id`, `parent_reg_id`) hold **mixed types** — a string in some document types and a list of strings in others (see the cross-reference table) — so consumers must handle both shapes.

> **Legend:** `LL` = نظام_العمل · `ER` = لائحة_تنفيذية · `App1–5` = ملحق_1 … ملحق_5

<details open>
<summary><b>Universal fields</b> — present on all 530 records</summary>
<br>

| Field | Type | Description |
|:---|:---:|:---|
| `chunk_id` | `string` | Unique segment identifier (e.g. `LL_1`, `LL_11_MK`, `REG_16_MK1_P1`) |
| `doc_type` | `string` | Source document category (see Composition table) |
| `status` | `string` | Legal status: `سارية` (in force) or `ملغاة` (repealed/superseded) |
| `text` | `string` | Full Arabic legal text of the segment |
| `embedding_text` | `string` | Pre-formatted text (hierarchy + article + content) optimized for embedding generation |
| `internal_refs` | `list` | Cross-references to other articles (may be empty) |
| `topics` | `list` | Topical tags for retrieval/filtering |
| `article_refs` | `list` | Surface-form and numeral variants (Arabic/Hindi numerals, alternate phrasings) for lexical matching |

</details>

<details>
<summary><b>Article-structure fields</b> — LL, ER, and applicable appendices</summary>
<br>

| Field | Type | Applies to | Description |
|:---|:---:|:---|:---|
| `article_number` | `int` \| `null` | LL, ER, App1–4 | Numeric article number; explicitly `null` (key present) on all 8 App2 records, which are organized by section, not article |
| `article_number_display` | `string` | LL, ER, App1, App3, App4 | Display form (e.g. `"11 مكرر"`); absent on App2 and App5 |
| `article_name` | `string` | LL, ER, App1, App3, App4 | Article heading in Arabic; absent on App2 and App5 |
| `is_mukarrar` | `bool` | LL, ER | Marks supplementary ("mukarrar") provisions |
| `mukarrar_sequence` | `int` \| `null` | LL, ER | Sequence number when `is_mukarrar = true`; explicit `null` (key present, not omitted) for the 297 non-mukarrar LL/ER records |
| `bab_number` / `bab` | `int` / `string` | LL, App3, App4 | Chapter (باب) number and title; **not present in ER** |
| `fasl_number` / `fasl` | `int` / `string` | LL only | Section (فصل) number and title; not present in any other `doc_type`, including ER |

</details>

<details>
<summary><b>Cross-reference fields</b></summary>
<br>

| Field | Type | Applies to | Description |
|:---|:---:|:---|:---|
| `refers_to_regulation` | `bool` | LL | Whether the article has a linked Executive Regulation counterpart |
| `regulation_ids` | `list` | LL | IDs of the linked Executive Regulation article(s); non-empty ⇔ `refers_to_regulation = true` (verified, no mismatches) |
| `implements_ll` | `list` | ER | Labor Law article(s) this regulation implements (never empty on ER records) |
| `references_appendix` | `list` | ER | Appendix ID(s) referenced by this regulation article (e.g. `["APP1"]`); may be empty |
| `parent_ll_id` | `string` \| `list` | App1, App2, App3, App4 | Labor Law article(s) this appendix entry relates to — string in App1–2 (86 records), list in App3–4 (96 records) |
| `parent_ll_ids` | `list` | App5 only | Labor Law article(s) relevant to the contract clause — always a list, even for a single reference |
| `parent_reg_id` | `string` \| `list` | App1–5 (all appendices) | Executive Regulation article(s) this appendix entry relates to — string in App1–3 and App5 (147 records), list in App4 (76 records) |
| `amendment_history` | `list` | LL, ER | Structured amendment records (key present with `[]` when none apply). Each entry has 4 sub-fields: `amendment_type`, `royal_decree`, `amendment_date_hijri`, `full_note`. Non-empty on 110/307 records |

</details>

<details>
<summary><b>Appendix-specific fields</b></summary>
<br>

| Field | Type | Applies to | Description |
|:---|:---:|:---|:---|
| `appendix_number` | `int` | App1–5 | Appendix number 1–5; verified consistent with the `ملحق_N` doc_type on every record |
| `appendix_title` | `string` | App1–5 | Appendix title in Arabic (one fixed title per appendix number) |
| `section_number` / `section_title` | `int` / `string` | **App2 only** | Disability-category section number (1–6) and title |
| `contract_type` / `contract_type_display` | `string` | **App5 only** | Employment-contract template type — 4 values: `عقد_العمل_الدائم` (permanent, 16), `عقد_العمل_لبعض_الوقت` (part-time, 9), `عقد_العمل_العرضي_المؤقت` (casual/temporary, 8), `عقد_العمل_الموسمي` (seasonal, 8) |
| `clause_number` / `clause_title` | `int` / `string` | **App5 only** | Clause number and heading within the contract template |

</details>

<details>
<summary><b>Partitioning fields</b> — sub-chunks only</summary>
<br>

| Field | Type | Applies to | Description |
|:---|:---:|:---|:---|
| `parent_chunk_id` | `string` | LL, ER, App1, App2, App4, App5 (45 records) | ID of the original (pre-partitioning) article/section/clause; **not used in App3**, which has no partitioned records |
| `sub_chunk_index` | `int` | same 45 records | 1-based position of this sub-chunk within its parent |
| `total_sub_chunks` | `int` | same 45 records | Total number of sub-chunks the parent was split into |

</details>

---

## 🔄 Changelog

| Version | Date | Changes |
|:---|:---|:---|
| **1.0.2** | Dec 2026 | Restored a missing space in `text` and `embedding_text` of `APP3_18`; synced the corrected amounts to `embedding_text` in `APP3_3` and `APP3_6`; corrected the structure figure and citation metadata |
| **1.0.1** | Dec 2026 | Corrected two amounts in `text` (`APP3_3`: 500,000 SAR; `APP3_6`: 100,000 SAR) and a spelling error in `APP3_18` |
| **1.0.0** | Jul 2026 | Initial release |

Record count (530), identifiers, and schema are unchanged across all versions. If you built embeddings from an earlier version, re-embed `APP3_3`, `APP3_6`, and `APP3_18`.

---

## 🎯 Intended Uses

- Statute-grounded RAG / legal question answering over Saudi labor law
- Semantic + lexical hybrid retrieval benchmarking (Arabic legal domain)
- Employment-contract clause-level compliance verification
- Arabic legal-NLP research more broadly (legal IR, legal NER, citation linking)

---

## ⚠️ Limitations

- Text reflects the law as of the amendment date noted above; subsequent amendments are not included.
- This is a **derived, restructured representation** of public legal texts — always verify against the official MHRSD publications for legal/compliance-critical use.
- Metadata (topics, cross-references, surface-form variants) was generated with LLM assistance and validated manually; residual annotation errors may exist.
- Two cross-reference fields (`parent_ll_id`, `parent_reg_id`) are not type-uniform (string or list); downstream code must handle both shapes explicitly.

---

## 📄 License

- **Underlying legal text:** Saudi Labor Law, Executive Regulations, and Ministerial Appendices are public legislative texts issued by the Saudi Ministry of Human Resources and Social Development (MHRSD).
- **Structuring, chunking, metadata annotation, and dataset organization** *(this dataset's original contribution)*: Released under **CC BY 4.0**. Attribution is required when using or redistributing this dataset.

---

## 📝 Citation

If you use this dataset, please cite:

```bibtex
@dataset{saudi_labor_law_kb_2026,
  title        = {Saudi Labor Law Structured Knowledge Base},
  author       = {Alghamdi, Aseel H. and Alghamdi, Sara O. and Alghamdi, Shaima A. and Alzahrani, Abdulkareem},
  year         = {2026},
  version      = {1.0.2},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.21368299},
  url          = {https://doi.org/10.5281/zenodo.21368299},
  note         = {Alghamdi, A.H., Alghamdi, S.O., and Alghamdi, S.A. contributed equally to this work.}
}
```

The DOI above always resolves to the latest version. To cite v1.0.2 specifically, use [10.5281/zenodo.25546531](https://doi.org/10.5281/zenodo.25546531).

---

## 👥 Authors & Acknowledgments

**Aseel H. Alghamdi**\*, **Sara O. Alghamdi**\*, **Shaima A. Alghamdi**\* — M.Sc. AI, Al-Baha University *(dataset construction, annotation pipeline)*

<sub>\*These authors contributed equally to this work.</sub>

**Dr. Abdulkareem Alzahrani** — M.Sc. Research Project supervisor, Al-Baha University, Department of Computer Science *(senior author)*

Part of the *Automated Arabic Legal Information: An NLP- and LLM-Based Platform for Saudi Labor Law and Contract Analysis*. **Wifq (وِفق)** is the developed platform for statute-grounded legal question answering and clause-level employment-contract compliance verification.

---

## 🔗 Links

| Resource | Link |
|:---|:---|
| 📦 This repository (GitHub) | <https://github.com/ShaimaAli1/saudi-labor-law-legal-rag-dataset/> |
| 🤗 Hugging Face Dataset | <https://huggingface.co/datasets/wifq-research/saudi-labor-law-legal-rag-dataset> |
| 📊 Kaggle Dataset | <https://www.kaggle.com/datasets/shaimali/saudi-labor-law-structured-knowledge-base> |
| 📄 Archival release + DOI (Zenodo) | <https://doi.org/10.5281/zenodo.21368299> |
| 💻 Wifq application source code | <https://github.com/ShaimaAli1/wifq-app-public> |
| 🌐 Wifq live demo | <https://wifq-app.streamlit.app> |
| 🏛️ Official legal source (MHRSD) | <https://www.hrsd.gov.sa/knowledge-centre/decisions-and-regulations/regulation-and-procedures/> |

<div align="center">

<sub>Made with 🤍 as part of the Wifq (وِفق) Research Project — Al-Baha University</sub>

</div>
