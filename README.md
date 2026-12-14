# SAMA & ZATCA Regulatory RAG Engine

Citation-grounded bilingual Retrieval-Augmented Generation (RAG) and retrieval-ablation benchmark over public **ZATCA Phase 2 Fatoora**, **SAMA Open Banking**, **SAMA Cyber Security Framework (CSF)**, **PDPL Article 29**, and **NCA Cloud Controls** technical specifications.

> **Project Scope:** Independent Applied AI / RegTech R&D project built on publicly published technical compliance controls and a 160-chunk curated evaluation corpus with 50 bilingual (English & Arabic) golden queries.

---

## Key Capabilities

- **Regulatory Knowledge Coverage:**
  - **ZATCA Phase 2 Fatoora:** UBL 2.1 XML, PDF/A-3 embedded XML, ECDSA `secp256k1` CSR, Compliance CSID (CCSID) to Production CSID (PCSID) X.509 onboarding, 128-bit UUID, ICV, SHA-256 Previous Invoice Hash (PIH) chaining, real-time B2B clearance vs. 24-hour B2C simplified reporting, and 9-tag TLV QR codes.
  - **SAMA Open Banking & CSF:** FAPI 1.0 Advanced security profiles, JWS signed requests, mutual TLS (mTLS) certificate-bound tokens, OAuth 2.0 AIS/PIS consent scoping with Strong Customer Authentication (SCA), NTP-synchronized tamper-evident audit logging, RBAC/MFA, and FIPS 140-2 Level 3 HSM encryption.
  - **PDPL & Cloud Governance:** PDPL Article 29 cross-border transfer safeguards & Transfer Risk Assessments, data minimization, 72-hour breach notification, NCA Cloud residency controls, and AML velocity monitoring.
- **4-Way Retrieval Ablation Harness:** Systematically benchmarks `BM25`, `Multilingual Dense FAISS`, `Hybrid RRF`, and `Hybrid RRF + Cross-Encoder Reranking` across 160 chunks (20 core regulatory controls + 140 overlapping hard-negative operational distractors) and 50 bilingual queries.
- **Anti-Hallucination Controls:** Deterministic citation-ID verification and cross-encoder logit-threshold abstention for out-of-scope queries.
- **Production Serving Ready:** Packaged with a containerized **FastAPI + Docker** microservice exposing `/health` and `/query`.

---

## Architecture

```text
User Query (English / Arabic)
        │
        ├──► BM25 Sparse Index (Exact Acronyms: CSID, PIH, mTLS, AIS/PIS)
        │
        └──► Multilingual Dense FAISS Index (paraphrase-multilingual-MiniLM-L12-v2)
                        │
                        ▼
           Reciprocal Rank Fusion (RRF)
                        │
                        ▼
        Cross-Encoder Reranker & Abstention Gate
                        │
                        ▼
      Grounded Response + Verified Clause Citation IDs
```

---

## Verified 160-Chunk / 50-Query Ablation Benchmark

Evaluated zero-shot (no fine-tuning on evaluation clauses) on CPU in Google Colab across **160 chunks** (20 core clauses + 140 hard-negative distractors) and **50 bilingual English/Arabic queries**:

| Pipeline | Recall@1 | Recall@3 | Recall@5 | MRR@5 | P95 Latency (ms) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| 1. BM25 Sparse Only | 80.0% | 90.0% | 92.0% | 0.852 | 0.6 |
| **2. Multilingual Dense FAISS Only** | **94.0%** | **100.0%** | **100.0%** | **0.970** | **66.1** |
| 3. Hybrid (BM25 + Dense RRF, 50/50) | 88.0% | 92.0% | 92.0% | 0.900 | 68.9 |
| 4. Hybrid RRF + Cross-Encoder (`ms-marco-MiniLM`) | 90.0% | 92.0% | 92.0% | 0.910 | 1626.6 |

### Key Engineering Findings

1. **Cross-Lingual Retrieval Behavior:** Because 10% of evaluation queries are in Arabic against an English regulatory corpus, lexical `BM25` dropped to `80.0%` Recall@1 and pulled down unweighted 50/50 RRF (`88.0%`). Multilingual Dense FAISS bridged Arabic-to-English semantics cleanly at **94.0% Recall@1**, **100.0% Recall@3**, and **0.970 MRR@5**.
2. **Latency vs. Accuracy Trade-Off:** Running an English-only CPU Cross-Encoder (`ms-marco-MiniLM-L-6-v2`) increased P95 latency **24.6x** (`66.1 ms` → `1626.6 ms`) without surpassing multilingual dense recall on bilingual queries.
3. **Production Optimization Path:** For bilingual compliance workloads, deploy **language-aware weighted RRF** (higher dense weight for cross-lingual queries) and GPU-accelerated multilingual reranking (`BAAI/bge-reranker-v2-m3`) only when latency budgets allow.

---

## Repository Structure

```text
├── 02_sama_zatca_hybrid_rag.ipynb   # 160-chunk / 50-query Colab ablation & evaluation notebook
├── main.py                          # FastAPI production REST service (/health, /query)
├── requirements.txt                 # Pinned Python dependencies
├── Dockerfile                       # Containerized serving build
└── README.md                        # Architecture, benchmark methodology & findings
```

---

## Quickstart

### 1. Run Evaluation Notebook
Open `02_sama_zatca_hybrid_rag.ipynb` in **Google Colab** or Jupyter and run all cells — no external API keys required.

### 2. Run FastAPI Service Locally
```bash
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8000
# Interactive Swagger UI: http://localhost:8000/docs
```

### 3. Run via Docker
```bash
docker build -t sama-zatca-rag .
docker run -p 8000:8000 sama-zatca-rag
```

### Sample API Request
```bash
curl -X POST http://localhost:8000/query \
  -H "Content-Type: application/json" \
  -d '{
    "query": "What cryptographic stamp, UUID, and clearance rules apply to ZATCA Phase 2 B2B invoices?",
    "top_k": 2
  }'
```

---

## Tech Stack

`Python` · `FAISS` · `Sentence-Transformers` · `Rank-BM25` · `Cross-Encoder` · `FastAPI` · `Pydantic` · `Docker`

---

## Author

**Uzma Akthar** — Full Stack (RAG & Agentic) AI/ML Engineer  
- GitHub: [github.com/Uzmaakhter110](https://github.com/Uzmaakhter110)  
- LinkedIn: [linkedin.com/in/uzma-akhtar-4666b35a](https://www.linkedin.com/in/uzma-akhtar-4666b35a)  
- Email: `aiinfo365@gmail.com`
