# Comprehensive Interview Prep Roadmap (AI/ML & SDE-1)

A structured preparation blueprint calibrated for Bengaluru and Hyderabad interview loops across **FAANG, Quant Firms, Product Unicorns, and AI Startups**.

---

## 1. Verified Company-by-Company Interview Loops (India)

| Company | Typical Fresher / 0–2 YOE Loop | Primary Gatekeepers & Focus Areas |
| :--- | :--- | :--- |
| **Google** | 1. OA (New Grad) → 2. Phone Screen → 3. 3–4 Onsite Coding + Googleyness → 4. HC & Team Match | **LeetCode Med/Hard:** Graphs (BFS/DFS/Topo/Shortest Path), DP, Trees/Tries, 2D Grids. Clean doc/CoderPad code without IDE autocomplete. L3 rarely tests HLD. |
| **Microsoft (IDC)** | 1. Codility OA (2–3 problems) → 2. 3–4 Technical Rounds → 3. AA (Hiring Manager) Round | **Compilable DSA + OOD/LLD:** Arrays, Strings, Sliding Window, Trees, Linked Lists + SOLID, Singleton/Strategy patterns (e.g., LRU Cache). AA round tests Growth Mindset (STAR). |
| **Amazon** | 1. OA (2 DSA + Debugging + Work Simulation) → 2. 3–4 Technical Rounds (incl. Bar Raiser) | **Narrative DSA + 16 Leadership Principles (LPs):** Grids, Sliding Windows, Heaps, Graphs, Binary Search on Answer. **LPs tested in EVERY round** (*Ownership, Dive Deep, Bias for Action*). |
| **Flipkart** | 1. OA (90m: 3 story-wrapped DSA + CS MCQs) → 2. **Machine Coding (90–120m)** → 3. PSDS → 4. LLD/HM | **Machine Coding is the differentiator:** Build a working extensible console app (Parking Lot, Splitwise, Food Delivery) with clean OOP, then handle live feature extensions. |
| **PhonePe** | 1. OA (4 DSA problems) → 2. Coding + Core CS Grilling → 3. HLD/Machine Coding → 4. HM | **Transactional Backend Rigor:** DSA + ACID/DBMS transactions, HTTP codes, Kafka, Redis atomic ops, designing Rate Limiters / Distributed Schedulers. |
| **Razorpay** | 1. OA (3–4 DSA + OS/DBMS/CN MCQs) → 2. Fast DSA → 3. Machine Coding/LLD → 4. Backend/HM | **Fintech LLD & Consistency:** Building a Load Balancer, Pub-Sub queue, or in-memory DB; database sharding, idempotency, and ACID payment flows. |
| **D. E. Shaw** | 1. Hard OA (90–120m) → 2. 2× Deep DSA Proofs → 3. OS/DBMS/LLD → 4. Hiring Manager | **Extreme Algorithmic Rigor:** Optimal time/space complexity, rigorous proofs on Graphs/DP/Trees, ACID transactions, OS internals, deep project breakdown. |
| **Goldman Sachs** | 1. HireVue Video → 2. HackerRank OA + CS MCQs → 3. CoderPad Screen → 4. 2–3 Superday Rounds | **DSA + Clean Code:** String parsing, DP, Graphs, Sliding Window, LRU Cache, basic LLD, plus behavioral alignment. |
| **Tower Research** | 1. Competitive Programming OA → 2. Live Coding → 3. Deep C++/OS/Linux → 4. LLD + Quant Puzzles | **Low-Latency Systems:** C++ internals, memory management, multithreading, Linux syscalls, networking, probability & math puzzles. |
| **Sprinklr** | 1. OA (3 Med-Hard problems) → 2. DSA + OS/DBMS → 3. Live Coding/LLD → 4. DB/Design + HR | **2D DP, Trees, Graphs, Interval problems** + SQL vs NoSQL, indexing, ER modeling, scheduling. |
| **NVIDIA (ML/AI)** | 1. Coding/DL Screen → 2–3. Deep ML + Systems Panels → 4. Final Panel/HM | **Hardware-Software Co-Design:** Implement `Conv2D` or `Attention` in NumPy/PyTorch; GPU memory bandwidth (SRAM vs HBM), FP8/INT4 quantization, TensorRT, mixed-precision stability. |

---

## 2. Track B: DSA & Machine Coding / LLD Checklist

### High-Yield DSA Topics (Target: 200–250 Curated Problems)
1. **Arrays, Hashing & Sliding Window / Two Pointers:** Subarrays, prefix sums, monotonic queues.
2. **Trees & Graphs (Mandatory for Tier-1):** BFS/DFS, Topological Sort, Dijkstra, Union-Find (DSU), LCA, Trie.
3. **Dynamic Programming:** 1D/2D DP, Knapsack variants, Grid DP, LIS/LCS, Tree DP, State-compression basics.
4. **Heaps, Intervals & Binary Search on Answer:** Merge intervals, K-way merge, Painter's partition / Aggressive cows variants.
5. **Stacks, Queues & Linked Lists:** Monotonic stack, LRU/LFU cache implementation.

### Top 6 Machine Coding / LLD Problems to Master (In Python/Java/C++)
Practice implementing each in **75–90 minutes** with clean interfaces, Strategy/Factory/Observer patterns, and thread safety:
1. **Rate Limiter** (Token Bucket / Sliding Window Log)
2. **In-Memory Cache (LRU / LFU)** with TTL expiry
3. **Parking Lot / Elevator / Vending Machine** (State pattern)
4. **Splitwise / Expense Sharing System** (Balance graph simplification)
5. **Pub-Sub Message Queue / Task Scheduler** (Producer-consumer concurrency)
6. **Load Balancer** (Round-robin, Weighted, Consistent Hashing)

---

## 3. Track A: AI / ML & GenAI System Design Blueprint

### A. Hands-On ML Coding Questions (Be Ready Without High-Level Wrappers)
* Implement **Scaled Dot-Product Self-Attention & Multi-Head Attention** from scratch in PyTorch/NumPy.
* Implement **K-Means Clustering**, **Logistic Regression with L2 Regularization**, or **Linear Regression Gradient Descent** in NumPy.
* Write a custom **PyTorch `Dataset` + `DataLoader`**, training loop with **gradient accumulation**, **mixed-precision (`torch.amp`)**, and cosine LR scheduler.
* Implement **Byte-Pair Encoding (BPE)** tokenizer logic or **Beam Search / Top-k / Top-p (Nucleus) Sampling**.

### B. The 5-Stage LLM & RAG System Design Framework
When asked *"Design an enterprise RAG assistant over 5M internal PDFs/tickets"* or *"Design a low-latency customer support copilot"*, structure your answer cleanly across these 5 layers:

```mermaid
flowchart LR
    Ingest["1. Ingestion & Layout Parsing"] --> Retrieve["2. Hybrid Retrieval (BM25 + Dense Vector)"]
    Retrieve --> Rerank["3. Cross-Encoder Reranking"]
    Rerank --> Gen["4. Generation + Prompt Caching + Guardrails"]
    Gen --> Eval["5. Offline/Online Evals (Ragas Triad)"]
```

1. **Requirements & Constraints:** Clarify P99 latency (e.g., `<2s`), QPS, document freshness SLA, and data modalities (tables/charts in PDFs).
2. **Ingestion & Chunking:** Layout-aware PDF parsing (extracting tables cleanly) → Recursive/Semantic chunking with overlap → Versioned embeddings (e.g., open-source multilingual or domain embeddings).
3. **Hybrid Retrieval & Reranking:** Store dense embeddings in **FAISS / Qdrant / pgvector** (`HNSW` index), combine with **BM25** sparse search (essential for exact IDs, SKUs, and error codes), retrieve top-50, and narrow to top-5 via a **Cross-Encoder Reranker** (e.g., `BGE-Reranker`).
4. **Generation, Cost & Latency Optimization:**
   * Semantic caching (Redis) for repeated queries.
   * Prompt caching + KV-cache optimization, **vLLM continuous batching**, and **INT4/FP8 quantization**.
   * Input/output **Guardrails** (PII masking, prompt-injection checks, forced `"I don't know"` fallback).
5. **Evaluation & Debugging:**
   * **RAG Triad (`Ragas` / `TruLens`):** *Context Relevance* (did retriever pull the right chunks?), *Groundedness / Faithfulness* (did LLM hallucinate beyond context?), *Answer Relevance*.
   * Explicitly explain how to isolate whether failure happened in **Retrieval** (`Recall@K`) vs. **Generation**.

### C. Core ML Theory Rapid-Fire Topics (Aligned with IIIT-A MLIS)
* **RAG vs. Fine-Tuning (LoRA/QLoRA) vs. Prompt Engineering:** Fine-tune for output structure, domain tone, or tool-calling mechanics; use RAG for dynamic, private, verifiable knowledge bases.
* **Transformers Mechanics:** Why scale dot-product by $\sqrt{d_k}$? Positional encodings (Sinusoidal vs. RoPE). Encoder-only vs. Decoder-only vs. Encoder-Decoder.
* **Optimization & Regularization:** AdamW vs. SGD+Momentum, vanishing/exploding gradients, LayerNorm vs. BatchNorm, Bias-Variance tradeoff, L1 vs. L2 geometry.
* **Post-Training & Alignment:** SFT → Reward Modeling → PPO vs. DPO vs. GRPO.

---

## 4. 3-Minute M.Tech Thesis Pitch (Behavioral / HM Gold)

Prepare a crisp narrative using this 4-step template for every Hiring Manager round:
1. **Problem (20s):** What real bottleneck or research limitation did your thesis tackle?
2. **Approach (60s):** What baseline did you beat, what architecture/loss/pipeline did you design, and *why* (trade-offs considered)?
3. **Engineering Rigor (40s):** How did you handle dataset noise, compute/memory bottlenecks, or evaluation metrics?
4. **Quantified Result (30s):** Exact improvement over baseline (accuracy, F1, latency, memory reduction) + link to public code/paper.
