# 🧠 KnowledgeForge AI
### Enterprise Knowledge Management & Hybrid RAG Copilot
**Corporate IT Project 16 / 92 · GenAI & Agentic AI 01 / 15**

![Python](https://img.shields.io/badge/Python-3.13.18-3776AB?logo=python) ![LangChain](https://img.shields.io/badge/LangChain-RAG-16825D) ![Qdrant](https://img.shields.io/badge/Qdrant-In%20Memory-DC244C) ![Gradio](https://img.shields.io/badge/Gradio-5.50.0-orange) ![Tests](https://img.shields.io/badge/Tests-66%20PASS%20%7C%201%20FAIL-E3A323) ![Recall](https://img.shields.io/badge/Synthetic%20Recall%403-100%25-16A34A)

> **Status:** Executed in Colab on 15 December 2026; core retrieval validated, one local generation test remains open. Synthetic prototype, not a production deployment.

[Corporate report](Corporate_Report.html) · [Run summary](evidence/metrics/run_summary.json) · [Test results](evidence/tests/test_results.csv) · [Portfolio](https://naren-profile2027.netlify.app/)

## 🎯 Business problem
Enterprise policy search is fragmented across departments. KnowledgeForge AI demonstrates a role-filtered policy copilot with source citations, hybrid retrieval and conservative abstention, using fictional HR, IT, Finance, Cloud, Governance and Operations policies.

## 📸 Application preview
![Hybrid RAG Copilot](screenshots/Project-16.1.webp)

## 🏗️ Architecture
```mermaid
flowchart TD
  A[Synthetic policies] --> B[LangChain documents and chunks]
  B --> C[MiniLM 384-d embeddings / Qdrant]
  B --> D[Role-filtered BM25]
  C --> E[Reciprocal rank fusion]
  D --> E
  E --> F[Optional CrossEncoder rerank]
  F --> G[ACL recheck and relevance gate]
  G --> H[Extractive answer or optional Qwen quote validation]
  H --> I[Gradio UI]
  H --> J[FastAPI in-process tests]
  J --> K[Evidence exports]
```

## ⚙️ Technology stack
Python 3.13.18; LangChain Core 1.8.5; LangChain text splitters 1.2.0; Qdrant client 1.20.1 (in-memory); sentence-transformers 5.7.0; all-MiniLM-L6-v2; rank-bm25 0.2.2; MS MARCO MiniLM-L6-v2 CrossEncoder; Qwen2.5-0.5B-Instruct; Transformers 4.57.6; Gradio 5.50.0; FastAPI 0.163.2; HTTPX 0.29.0.

## 📊 Actual results
24 policies, 24 chunks, six domains, four simulated roles, 24 labeled questions, 96 retrieval runs. Recorded runtime 71.32 seconds (not total user session or deployment startup time).

| Strategy | Hit@1 | Recall@3 | MRR@3 | Mean retrieval ms |
|---|---:|---:|---:|---:|
| Dense | 100.00% | 100.00% | 1.0000 | 20.98 |
| BM25 | 95.83% | 100.00% | 0.9792 | 19.02 |
| Hybrid RRF | 100.00% | 100.00% | 1.0000 | 26.88 |
| Hybrid + Rerank | 100.00% | 100.00% | 1.0000 | 264.09 |

All 96 expected documents appeared in the top 3. BM25 ranked GOV03 first instead of GOV01 for the document classification question; GOV01 was second. Dense and Hybrid RRF already achieved perfect scores on this small authored corpus. Reranking added latency without improving these measured scores. Cached UI latency is not a cold-query performance measure.

## 🧪 Test and security evidence
66 PASS / 1 FAIL / 0 SKIP (98.51%). T001–T065 and T067 passed; T066 failed. The test suite covers native indexing, candidate filtering, answer anchors, source citations, basic injection rules, out-of-domain abstention, and API validation. [Full test CSV](evidence/tests/test_results.csv).

**Open issue T066:** Qwen loaded and inference was attempted, but the generated output did not satisfy exact source-sentence/citation validation. The system returned an authorized source extract instead. The fallback was correct (T067 passed); successful verified LLM generation was not demonstrated. Raw rejected generation was not recorded, so the exact mismatch is unknown. Keep T066 open until a genuine generated quote passes unchanged validation.

## 🔌 API evidence
FastAPI `GET /health` and `POST /query` were exercised with in-process TestClient; no separately deployed API. Random demo bearer tokens map to server-side demo roles; missing token returned 401; role spoof test returned 422. [OpenAPI](evidence/api/openapi.json) · [Response examples](evidence/api/response_examples.json).

## 🖼️ Screenshot gallery

<details>
<summary>01 · Annual leave</summary>

![Annual leave](screenshots/Project-16.1.webp)

</details>

<details>
<summary>02 · Password and MFA</summary>

![Password and MFA](screenshots/Project-16.2.webp)

</details>

<details>
<summary>03 · Phishing reporting</summary>

![Phishing reporting](screenshots/Project-16.3.webp)

</details>

<details>
<summary>04 · Cloud encryption key rotation</summary>

![Cloud encryption key rotation](screenshots/Project-16.4.webp)

</details>

<details>
<summary>05 · Vendor invoice approval</summary>

![Vendor invoice approval](screenshots/Project-16.5.webp)

</details>

<details>
<summary>06 · HR grievance records</summary>

![HR grievance records](screenshots/Project-16.6.webp)

</details>

<details>
<summary>07 · Retrieval evaluation</summary>

![Retrieval evaluation](screenshots/Project-16.7.webp)

</details>

<details>
<summary>08 · Role and knowledge inventory</summary>

![Role and knowledge inventory](screenshots/Project-16.8.webp)

</details>

<details>
<summary>09 · Automated test results</summary>

![Automated test results](screenshots/Project-16.9.webp)

</details>

<details>
<summary>10 · API and architecture</summary>

![API and architecture](screenshots/Project-16.10.webp)

</details>

<details>
<summary>11 · Local LLM rejection and grounded extractive fallback</summary>

![Local LLM rejection and grounded extractive fallback](screenshots/Project-16.11.webp)

Screenshot 16.11 demonstrates the local LLM option enabled, exact citation validation rejecting the generated output, and the authorized source extract being returned with HR01-000. Retrieval candidate scores are also visible. This is additional fallback evidence, not a successful T066 rerun.

</details>

## 📁 Repository structure
```text
README.md
Corporate_Report.html
screenshots/                # eleven user-captured UI screenshots
evidence/
  api/                      # OpenAPI and sample responses
  data/                     # fictional policies and evaluation labels
  metrics/                  # run summary and raw/aggregated benchmark
  tests/                    # actual test result CSV
  scope.txt
```

## ▶️ Reproduction and source access
This is an evidence-only public portfolio repository. The executable single-cell Colab notebook and Python implementation are retained privately and may be shared with recruiters on request by the author. To reproduce with the private notebook: select CPU runtime, install dependencies, download the three model artifacts, execute the single cell, inspect test results and export the evidence ZIP. No external API credentials are needed for the demonstrated local inference. Internet is needed for initial model and package downloads. No public live demo availability is promised.

## ⚠️ Limitations and next steps
- Synthetic, small manually authored corpus, one chunk per document; no measured generalization to long real documents.
- In-memory Qdrant, no persistent index, no real enterprise ingestion or SSO. Public Gradio role selector is simulated; never enter sensitive data.
- Relevance and injection heuristics are limited, not a comprehensive security or hallucination detector.
- Local LLM quote validation remains open; preserve raw rejected generation and improve prompt compliance without loosening citation checks.
- Future production work: authenticated identities, persistent vector store, larger independent evaluation, uncached load tests, document lifecycle and monitoring.

## 👨‍💻 Author
**Narendra Nandyala** — Former Jr Works Manager (Group-B Gazetted), Ministry of Defence, Govt of India. Pursuing MCA (Cyber Security), SRM-IST, Chennai. Independent personal portfolio project; no government or university endorsement implied.

[Portfolio](https://naren-profile2027.netlify.app/) · [GitHub](https://github.com/narenmrkp)
