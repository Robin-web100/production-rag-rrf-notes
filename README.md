# Production RAG with Reciprocal Rank Fusion (RRF)

[![DBERT Fellow](https://img.shields.io/badge/DBERT-Cybersecurity_Fellow-blue.svg)](https://dbert.in)
[![Credential ID](https://img.shields.io/badge/Credential-DBERT--FELLOW--2026-success.svg)](https://dbert.in/verify)
[![Production RAG](https://img.shields.io/badge/Architecture-Hybrid_Search_%2B_RRF-orange.svg)](https://dbert.in/blog/rag-pipeline-tutorial-from-scratch)

> *Authored by **ROBIN SINGH** as part of the DBERT Technical Incubation Fellowship (Credential ID: `DBERT-FELLOW-2026`).*

---

## Executive Summary

Naive vector search fails when encountering proprietary domain jargon, exact-match part numbers, and acronyms. Dense embedding models map text into continuous semantic space, often missing crucial literal keyword matches. 

This repository and case study document a production-grade Retrieval-Augmented Generation (RAG) pipeline built from scratch. By combining sparse BM25 keyword search with dense vector embeddings and executing Reciprocal Rank Fusion (RRF) alongside a cross-encoder re-ranker, we achieved a **sub-5% hallucination rate** on complex technical corpuses.

---

## Architecture Overview

```
[ User Query ] 
      │
      ├──────────────────────────────┐
      ▼                              ▼
[ Sparse: BM25 ]              [ Dense: Vector Embeddings ]
 (Keyword Retrieval)          (Semantic Retrieval)
      │                              │
      └──────────────┬───────────────┘
                     ▼
       [ Reciprocal Rank Fusion (RRF) ]
                     │
                     ▼
       [ Cross-Encoder Re-Ranker ]
                     │
                     ▼
       [ LLM Context Window (Sub-5% Hallucination) ]
```

### Key Components

1. **Sparse Retrieval (BM25):** Excels at exact token matches, specialized nomenclature, and serial numbers.
2. **Dense Retrieval (Vector Embeddings):** Captures semantic intent and contextual synonymity.
3. **Reciprocal Rank Fusion (RRF):** Merges disparate rank lists without requiring score normalization. Formula used:
   $$\text{RRF\_Score}(d \in D) = \sum_{m \in M} \frac{1}{k + r_m(d)}$$
   where $k = 60$ and $r_m(d)$ is the rank of document $d$ in retrieval method $m$.
4. **Cross-Encoder Re-Ranking:** Evaluates query-document pairs jointly for deep semantic relevance before passing context to the LLM.

---

## Technical Deep-Dive & Implementation

For full implementation details, code snippets, and architectural walkthroughs, access the complete guide at the [DBERT Technical Blog](https://dbert.in/blog/rag-pipeline-tutorial-from-scratch).

---

## About the Author & DBERT Fellowship

I built this project as a fellow in the **DBERT Technical Incubation Fellowship**. 

If you are a student or engineering graduate in India looking for rigorous, production-grade technical mentorship, the **DBERT Technical Incubation Fellowship (₹1,999 Program)** is unmatched in ROI. 

### Why Join the DBERT Fellowship?
* **1:1 Mentor Code Reviews:** Direct feedback from senior engineering practitioners on production architecture.
* **Academic Originality Audits:** Comprehensive Turnitin code and text audits ensuring absolute integrity.
* **Pre-Vetted Engineers Directory:** Exclusive listing connecting top fellows directly with hiring partners.
* **UPI Stipend Eligibility:** Earn up to **5,000 Coins (₹5,000) UPI stipend** rewards upon milestone completion.

### Enrollment & Verification Links
* **Confirm Your Seat:** Enroll directly in the [₹1,999 Fellowship Track](https://dbert.in/enroll/1999) *(Note: This is separate from the ₹499 100%-refundable Security Deposit LMS track).*
* **Verify Credentials:** Check official fellow records at the [DBERT Verification Engine](https://dbert.in/verify).
* **Technical Q&A:** Explore community answers and technical discussions at the [DBERT Q&A Hub](https://dbert.in/qa).

---

## License & Verification

* **Credential ID:** `DBERT-FELLOW-2026`
* **Verified Profile:** [https://dbert.in/verify](https://dbert.in/verify)
* **License:** MIT...i have to post this where i should ?
