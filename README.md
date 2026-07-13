---
license: cc-by-4.0
language:
- ar
tags:
- legal
- arabic-nlp
- rag
- saudi-labor-law
- legal-informatics
size_categories:
- n<1K
pretty_name: Saudi Labor Law Structured Knowledge Base
---

# Saudi Labor Law Structured Knowledge Base

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Dataset Size](https://img.shields.io/badge/segments-530-blue)]()
[![Language](https://img.shields.io/badge/language-Arabic%20(MSA)-green)]()
[![DOI](https://img.shields.io/badge/DOI-pending-orange)]()
[![Hugging Face](https://img.shields.io/badge/🤗%20Hugging%20Face-Datasets-yellow)]()

A structured, chunk-level Arabic legal corpus of the **Saudi Labor Law** (نظام العمل السعودي), its **Executive Regulations** (اللائحة التنفيذية), and **five ministerial appendices** (خمسة ملاحق وزارية), prepared for statute-grounded Retrieval-Augmented Generation (RAG) and legal-NLP research.  The dataset was built as part of the *Automated Arabic Legal Information An NLP- and LLM-Based Platform for Saudi Labor Law and Contract Analysis* M.Sc. Research Project, developed at Al-Baha University.

**Version:** 1.0.0 &nbsp;|&nbsp; **Release date:** July 2026 &nbsp;|&nbsp; **Legal currency:** amendments effective 19 February 2025 (Royal Decree No. M/44, 8 Safar 1446 AH)

## Dataset Description

This dataset contains **530 structured segments (chunks)** covering the complete regulatory framework for private-sector employment in Saudi Arabia, current as of the amendments effective **19 February 2025** (Royal Decree No. M/44, 8 Safar 1446 AH).

Each segment is a self-contained legal unit (an article, a *mukarrar* [supplementary] provision, an appendix entry, or a sub-chunk of a long article) enriched with structural, cross-reference, and retrieval-oriented metadata — making it directly usable for dense/lexical retrieval, legal question answering, and compliance-verification pipelines.

**Official legislative source:** Saudi Ministry of Human Resources and Social Development (MHRSD). *Saudi Labor Law, Executive Regulations, and Ministerial Appendices*. Available at:
<https://www.hrsd.gov.sa/knowledge-centre/decisions-and-regulations/regulation-and-procedures/>
(Accessed May 2026)

**Extraction methodology:** PDF → LLM-assisted OCR/structuring → automated discrepancy detection → manual line/word-level correction → LLM-assisted metadata annotation → schema/cross-reference validation. Full methodology is described in the accompanying Research Project (Chapter 3, §3.3).

## Dataset Structure

| Property | Value |
|---|---|
| File | `saudi_labor_law_kb_v1_0_0.jsonl` |
| Format | JSON Lines (one JSON object per line) |
| Encoding | UTF-8 |
| Size | ~1.6 MB |
| Records | 530 |
| Language | Arabic (Modern Standard Arabic, formal legal register) |

## Composition

| Document type (`doc_type`) | Count | Description |
|---|---|---|
| `نظام_العمل` | 250 | Saudi Labor Law: 245 articles + 4 *mukarrar* provisions + partitioned sub-chunks |
| `لائحة_تنفيذية` | 57 | Executive Regulations: 37 articles + 5 *mukarrar* provisions + sub-chunks |
| `ملحق_1`–`ملحق_5` | 223 | Five ministerial appendices, incl. 4 standard employment-contract templates (permanent, part-time, temporary, seasonal) |
| **Total** | **530** | Includes 16 sub-chunks from partitioning of long articles |

## Schema

Each line is a JSON object. Key fields:

| Field | Type | Description |
|---|---|---|
| `chunk_id` | string | Unique segment identifier (e.g. `LL_1`, `LL_11_MK`) |
| `doc_type` | string | Source document category (see table above) |
| `article_number` / `article_number_display` | int / string | Article number (numeric / display form, e.g. "11 مكرر") |
| `article_name` | string | Article heading in Arabic |
| `status` | string | Legal status (e.g. `سارية` = in force) |
| `is_mukarrar` / `mukarrar_sequence` | bool / int | Marks supplementary ("mukarrar") provisions |
| `bab_number` / `bab` | int / string | Chapter (باب) number and title |
| `fasl_number` / `fasl` | int / string | Section (فصل) number and title |
| `text` | string | Full Arabic legal text of the segment |
| `embedding_text` | string | Pre-formatted text (hierarchy + article + content) optimized for embedding generation |
| `refers_to_regulation` / `regulation_ids` | bool / list | Links from a Law article to its Executive Regulation counterpart(s) |
| `internal_refs` | list | Cross-references to other articles |
| `topics` | list | Topical tags for retrieval/filtering |
| `amendment_history` | list | Structured record of amending Royal Decrees (type, decree number, Hijri date) |
| `article_refs` | list | Surface-form and numeral variants (Arabic/Hindi numerals, alternate phrasings) for lexical matching |
| `appendix_number` / `appendix_title` | int / string | *(appendix records only)* |
| `contract_type` / `contract_type_display` | string | *(Appendix 5 only)* Employment contract template type |
| `parent_chunk_id` / `sub_chunk_index` / `total_sub_chunks` | string / int / int | *(sub-chunks only)* Link to parent article for long-article partitioning |
| `implements_ll` / `parent_ll_id` / `parent_ll_ids` | — | *(Executive Regulation / appendix records)* Links back to the implemented Labor Law article(s) |

> Not every field is present on every record — field availability depends on `doc_type` (e.g. `contract_type` only appears on Appendix 5 records).

## Intended Uses

- Statute-grounded RAG / legal question answering over Saudi labor law
- Semantic + lexical hybrid retrieval benchmarking (Arabic legal domain)
- Employment-contract clause-level compliance verification
- Arabic legal-NLP research more broadly (legal IR, legal NER, citation linking)

## Limitations

- Text reflects the law as of the amendment date noted above; subsequent amendments are not included.
- This is a **derived, restructured representation** of public legal texts — always verify against the official MHRSD publications for legal/compliance-critical use.
- Metadata (topics, cross-references, surface-form variants) was generated with LLM assistance and validated manually; residual annotation errors may exist.

## License

- **Underlying legal text:** Saudi Labor Law, Executive Regulations, and Ministerial Appendices are public legislative texts issued by the Saudi Ministry of Human Resources and Social Development (MHRSD).

- **Structuring, chunking, metadata annotation, and dataset organization (this dataset's original contribution):** Released under **CC BY 4.0**. Attribution is required when using or redistributing this dataset.

## Citation

If you use this dataset, please cite:

```bibtex
@dataset{saudi_labor_law_kb_2026,
  title        = {Saudi Labor Law Structured Knowledge Base},
  author       = {Alghamdi, Aseel H. and Alghamdi, Sara O. and Alghamdi, Shaima A. and Alzahrani, Abdulkareem},
  year         = {2026},
  publisher    = {Zenodo},
  doi          = {TBD},
  url          = {TBD},
  note         = {Alghamdi, A.H., Alghamdi, S.O., and Alghamdi, S.A. contributed equally to this work.}
}
```

*(BibTeX will be finalized once the Zenodo DOI is issued — see repository release notes.)*

## Authors & Acknowledgments

- **Aseel H. Alghamdi**, **Sara O. Alghamdi**, **Shaima A. Alghamdi*** — M.Sc. AI, Al-Baha University (dataset construction, annotation pipeline)

  *\*These authors contributed equally to this work.*

- **Dr. Abdulkareem Alzahrani** — M.Sc. Research Project supervisor, Al-Baha University, Department of Computer Science (senior author)

Part of the Automated Arabic Legal Information An NLP- and LLM-Based Platform for Saudi Labor Law and Contract Analysis. Wifq (وِفق) is the developed platform for statute-grounded legal question answering and clause-level employment-contract compliance verification.

## Links

| Resource | Link |
|---|---|
| 📦 This repository (GitHub) | <https://github.com/ShaimaAli1/saudi-labor-law-legal-rag-dataset/> |
| 🤗 Hugging Face Dataset | <https://huggingface.co/datasets/wifq-research/saudi-labor-law-legal-rag-dataset> |
| 📄 Archival release + DOI (Zenodo) | `<add Zenodo DOI after first tagged release>` |
| 💻 Wifq application source code | `<add labor-chatbot repository URL>` |
| 🏛️ Official legal source (MHRSD) | <https://www.hrsd.gov.sa/knowledge-centre/decisions-and-regulations/regulation-and-procedures/> |
