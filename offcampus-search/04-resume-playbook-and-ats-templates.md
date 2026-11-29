# Dual-Resume Playbook & ATS Optimization Guide

For an **IIIT Allahabad M.Tech (MLIS)** final-year student targeting both AI/ML and SDE-1 tracks, **using a single blended resume hurts both pipelines**:
* Core SDE ATS parsers reject resumes overloaded with research jargon lacking DSA, OOP, concurrency, and backend API keywords.
* AI/ML ATS parsers reject resumes lacking PyTorch, LLMs, RAG, evaluation metrics, and production deployment (`FastAPI`, `Docker`, `SQL`).

**Solution:** Maintain **two razor-sharp 1-page resumes** (`Resume_A_AIML.pdf` and `Resume_B_SDE1.pdf`) generated from clean single-column LaTeX (Jake's Resume or Deedy single-column layout).

---

## 1. Track A vs. Track B Resume Blueprint

| Section | Resume A: AI / ML & GenAI Engineer | Resume B: SDE-1 / Backend Systems |
| :--- | :--- | :--- |
| **Header / Tagline** | *M.Tech IT (ML Specialization), IIIT Allahabad \| PyTorch, LLMs, RAG, Python, FastAPI* | *M.Tech IT, IIIT Allahabad \| C++, Python, Java, Distributed Systems, DSA* |
| **Top Highlight** | **M.Tech Thesis & Research** (quantified metrics: latency, F1, perplexity, ROUGE, recall@k) | **Competitive Coding & Systems** (LeetCode rating, Codeforces rank, hackathon wins) |
| **Core Projects (2–3)** | 1. End-to-end Hybrid RAG / Agentic AI system with **Ragas evals + FastAPI + Docker**<br>2. Deep Learning / Fine-tuning project (**LoRA/QLoRA, PyTorch, Hugging Face, W&B**) | 1. High-concurrency microservice (**REST/gRPC, Redis caching, Kafka queue, PostgreSQL**)<br>2. Low-level systems / distributed utility (**Rate Limiter, Search Engine, or Lock-free Cache**) |
| **Skills Section** | **Languages:** Python, C++, SQL<br>**AI/ML:** PyTorch, TensorFlow, Hugging Face, LangChain, LangGraph, RAG, Scikit-learn, NLP, Computer Vision<br>**Serving & Infra:** FastAPI, Docker, Git, Linux, AWS, Vector DBs (FAISS/pgvector), MLflow | **Languages:** C++, Python, Java, SQL<br>**Core CS:** Data Structures & Algorithms, OOP, OS, DBMS, Computer Networks, System Design (LLD/HLD)<br>**Backend & Cloud:** FastAPI/Spring Boot, PostgreSQL, Redis, Kafka, Docker, Kubernetes, AWS, Git, CI/CD |
| **IIIT-A Coursework** | Deep Learning, Probabilistic ML & Graphical Models, Convex Optimization, NLP, Information Retrieval, Computer Vision | Data Structures & Algorithms, Big Data Analytics, Distributed Systems, DBMS, Operating Systems, Programming Practices |

---

## 2. Mandatory ATS Keyword Checklist (Derived from 641 Mined JDs)

Ensure **every relevant keyword below appears organically** inside Skills or Project bullets so automated parsers score >80%:

### Track A (AI / ML) High-Frequency Keywords (`N=173` JDs)
* [ ] **Python** (`63.0%` of ML JDs) + **SQL** (`23.1%`)
* [ ] **LLMs / Generative AI** (`55.5%`) + **AI Agents / Agentic Workflows / LangGraph** (`43.9%`)
* [ ] **Evaluation / Guardrails / Prompt Engineering** (`32.9%`) — *include concrete eval metrics like Ragas, groundedness, or F1!*
* [ ] **RAG (Retrieval-Augmented Generation)** (`23.7%`) + **Vector DBs** (`FAISS`, `Chroma`, `Pinecone`, `pgvector` — `11.6%`)
* [ ] **Cloud & Containers:** `AWS` (`27.2%`), `Azure`/`GCP` (`21–23%`), `Docker` (`17.3%`), `CI/CD` (`16.2%`)
* [ ] **Core DL & Frameworks:** `PyTorch` (`12.1%`), `Deep Learning` (`15.0%`), `NLP` (`12.7%`), `LangChain / LlamaIndex` (`12.1%`), `Hugging Face / Transformers` (`8.7%`), `Fine-tuning / LoRA` (`10.4%`)
* [ ] **Bonus Differentiators:** `MCP / Tool Calling` (`14.5%`), `MLflow / MLOps` (`11.6%`), `CUDA / vLLM / Quantization` (`4.6–5.8%`)

### Track B (SDE-1) High-Frequency Keywords (`N=468` JDs)
* [ ] **Python** (`41.5%`), **Java** (`24.8%`), **C++** (`9.4%`), **Go** (`23.3%`), **TypeScript/JS** (`17.5%`)
* [ ] **System Design / Distributed Systems / Concurrency** (`40.0%`)
* [ ] **Databases & Streaming:** `PostgreSQL / MySQL / RDBMS` (`22.2%`), `SQL` (`16.7%`), `Redis / Kafka` (`14.7%`)
* [ ] **APIs & Architecture:** `REST APIs / gRPC / Microservices` (`20.1%`), `Data Structures & Algorithms` (`14.9%` in fresher JDs)
* [ ] **DevOps & Cloud:** `AWS` (`37.0%`), `Kubernetes` (`28.4%`), `CI/CD` (`25.4%`), `Git / Linux` (`25.4%`), `Docker` (`22.9%`)
* [ ] **AI-Aware Engineering:** `LLMs / GenAI` (`19.4%` of SDE JDs mention AI workflow familiarity!)

---

## 3. High-Impact Bullet Formulas (Google XYZ Method)

Formula: **`Accomplished [X] as measured by [Y], by doing [Z].`**

### Weak vs. Strong Resume Bullets (M.Tech Thesis & ML Projects)
* ❌ *Weak:* "Worked on a RAG chatbot for PDFs using LangChain and OpenAI."
* ✅ *Strong:* "Architected a hybrid **RAG** retrieval pipeline combining **BM25** and **FAISS** dense embeddings with cross-encoder reranking in **Python/FastAPI**, boosting retrieval **Recall@5 from 68% to 91%** on **Ragas** evaluation benchmarks while cutting P95 latency to **420ms** via semantic Redis caching."

* ❌ *Weak:* "Fine-tuned an LLM for my M.Tech thesis."
* ✅ *Strong:* "Fine-tuned a 7B Transformer model using **PyTorch, Hugging Face PEFT (QLoRA)**, and **4-bit quantization**, reducing GPU VRAM footprint by **62%** and improving domain F1-score by **+11.4%** over zero-shot baselines across 15k evaluation samples."

* ❌ *Weak:* "Built a backend API for e-commerce in Python/Java."
* ✅ *Strong:* "Engineered a fault-tolerant order & rate-limiting microservice using **FastAPI/Spring Boot, PostgreSQL, Redis, and Kafka**, sustaining **1,200+ req/sec** under **Locust/JMeter** load testing with **Dockerized CI/CD** pipelines on GitHub Actions."

---

## 4. Framing M.Tech Thesis & Coursework to Beat "0 YOE" Filters

Many automated portals auto-reject candidates whose `Years of Experience` parses as `0`. Protect your applications:
1. **Treat Your M.Tech Thesis / Research Assistantship as Technical Work Experience** (if you spent 12 months building, training, and benchmarking systems in a lab):
   * Label it clearly: **`Graduate ML Researcher (M.Tech Thesis)`** — *IIIT Allahabad | Aug 2025 – May 2026*.
   * Include exact engineering tools (`PyTorch`, `Docker`, `Linux`, `Git`, `Weights & Biases`) so ATS keyword extractors count it toward technical execution.
2. **List Any Previous Internships / B.Tech Capstone / Freelance Projects Prominently.**
3. **Portfolio Proof-of-Work Links in Header:**
   * Always make `GitHub`, `LinkedIn`, `LeetCode`, and `Hugging Face / Portfolio` clickable blue hyperlinks at the top of the PDF.

---

## 5. Technical ATS Traps to Avoid

1. **Multi-Column / Table / Graphic LaTeX Templates:** Workday (`nvidia`, `qualcomm`, `visa`, `cisco`, `adobe`) and Taleo parsers frequently scramble 2-column resumes. **Use a clean single-column Jake's Resume LaTeX template.**
2. **Export as Text-Selectable PDF (Not Image/Canva PDF):** Run `pdftotext Resume.pdf -` in terminal—if text comes out jumbled or blank, the ATS sees a blank file!
3. **Never Leave `"Notice Period"` Blank or `"90 Days"`:** Set Naukri/Instahyre/Workday availability to **`Immediate / Final-Semester NOC Available`** (since M.Tech 4th-semester thesis students at IIIT-A can typically join full-time for 6-month internships/FTEs).
4. **Never Reuse Resume A for Core SDE Jobs (and vice versa):** Having two separate PDFs (`<Name>_ML.pdf` and `<Name>_SDE.pdf`) takes 2 hours to prepare once and doubles shortlisting rates.
