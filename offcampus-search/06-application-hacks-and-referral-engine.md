# Application Hacks, Portal Algorithms & IIIT-A Referral Engine

Applying blindly to 500 portals produces a `<2%` callback rate. Treating off-campus applications as an engineering funnel raises shortlisting rates **5x–10x**.

---

## 1. The #1 Rule for Tier-1 Tech: Referrals BEFORE Portal Submission

> **CRITICAL ATS TRAP:** Most Workday, Greenhouse, and Taleo systems (`NVIDIA, Qualcomm, Adobe, Google, Amazon, Cisco, Visa, PayPal, Rubrik, Databricks`) lock your email address the moment you cold-apply on their portal. If an employee later tries to refer you, **the ATS often rejects the referral because your email already exists in the requisition!**

### The Correct Referral Sequence:
1. Find the open Job ID / Requisition URL on the company portal (do **NOT** hit Submit yet).
2. Use LinkedIn Boolean Search to find **IIIT Allahabad alumni** currently working at that company:
   ```text
   "IIIT Allahabad" AND ("Machine Learning" OR "Software Engineer" OR "SDE") AND "<Company Name>"
   ```
   *(Also run a second search with `"Indian Institute of Information Technology Allahabad"` — many alumni list the full name!)*
3. Message **3–5 alumni** (prefer SDE-1/SDE-2/MLE/Applied Scientists who joined in the last 1–3 years—they respond fastest and remember the fresher struggle).
4. Once an alumnus generates your **referral link**, submit your tailored PDF (`Resume_A_AIML.pdf` or `Resume_B_SDE1.pdf`) through *that specific referral URL*. (Wait max 48–72 hours for fast-moving startups before cold-applying if no reply.)

---

## 2. Copy-Paste Cold Outreach Templates

### Template 1: IIIT-A Alumni Referral Request (LinkedIn Note / DM)
> *"Hi [First Name],*  
> *Hope you're doing great! I'm currently in my final year of M.Tech (ML specialization) at IIIT Allahabad (2026 batch).*  
> *I came across the **[Role Title]** opening at **[Company Name]** (**Job ID: [Req ID]**) in [Bengaluru/Hyderabad]. My thesis and projects center on **[e.g., PyTorch, LLM/RAG evaluation pipelines, and Python/C++ backend systems]**, which aligns closely with the role.*  
> *I haven't applied on the portal yet—could you please refer me if my profile looks like a fit?*  
> *Resume (1-page Drive PDF): [Link]*  
> *Thank you so much for your time!"*

### Template 2: Direct Startup / Engineering Manager Cold Email (Wellfound / Ashby / Lever)
*(Best for Series A–C AI startups like Sarvam, Ema, AccuKnox, Discover Dollar, Stackular, JuiceLabs AI)*  
**Subject:** `IIIT-A M.Tech (ML) Grad | Built [Specific Project] | Application for [Role]`
> *"Hi [Name],*  
> *I saw [Company] is hiring for **[Role]** in [Bengaluru/Hyderabad]. I'm graduating with an M.Tech in Machine Learning from IIIT Allahabad and built **[1-sentence concrete project matching their exact stack, e.g., a hybrid BM25+FAISS RAG system with Ragas evals and FastAPI serving at <400ms latency]**.*  
> *Here is my GitHub repo ([Link]) and 1-page resume ([Link]). Would love 15 minutes to discuss how I can contribute immediately to your engineering team."*

### Template 3: Wellfound Application Note (Short & High-Signal)
> *"Final-year M.Tech (ML) at IIIT Allahabad. Hands-on with Python, PyTorch, LangGraph/RAG, FastAPI & Docker; built [Project Name] ([GitHub Link]). Available immediately for 6M intern/FTE in Bengaluru/Hyderabad."*

---

## 3. Portal Algorithm Hacks (India Tech Market)

### A. Naukri Resdex Visibility Hacks
Naukri's recruiter backend (**Resdex**) ranks candidates primarily on **recency** and **exact keyword clustering**:
1. **The 48-Hour Freshness Loop:** Log in every 2 days at ~9:00 AM IST, make a tiny 1-word edit in your Profile Summary or re-upload the exact same PDF resume. This resets your `Last Modified` timestamp and pushes you back to Page 1 of recruiter searches.
2. **Exact-Match Headline Formula:**
   `AI/ML Engineer & SDE-1 | Python, PyTorch, LLMs, RAG, FastAPI, C++, SQL | M.Tech ML IIIT Allahabad 2026`
3. **Max Out All 15 Key Skill Slots:** Never leave slots blank. Include exact variants recruiters search (`Machine Learning`, `Generative AI`, `LLM`, `RAG`, `PyTorch`, `Python`, `FastAPI`, `NLP`, `Deep Learning`, `Docker`, `SQL`, `Data Structures`, `Algorithms`, `AWS`, `LangChain`).
4. **Notice Period Setting:** Set to **`Immediate Joiner / 15 Days or Less`** (do not mark 2–3 months unless restricted by academic NOC).

### B. Instahyre & Wellfound Hacks
* **Instahyre CTC Filter Trap:** Never set an unrealistic expected CTC floor when creating a fresher profile, or automated startup filters hide your profile before matching. Leave flexible or set realistic baseline (`10–15 LPA` min filter so you still see ₹25L+ startups too). Respond to recruiter messages within hours—Instahyre boosts high-responsiveness profiles.
* **Wellfound Seed/Series-A Sweet Spot:** Filter by **11–50** and **51–200** employees in Bengaluru & Hyderabad. Founders/CTOs personally screen these queues and value **GitHub READMEs with architecture diagrams + live demos** over years-of-experience counters.

---

## 4. Early-Applicant & ATS-Direct Hacks

1. **The `<25 Applicants` LinkedIn Filter:**
   * Apply within **24 hours** of posting (`f_TPR=r86400`). Listings under 25 applicants have 4–6x higher human-review probability than 500+ applicant reposts.
   * Use our `job-search` MCP tool with `max_applicants: 25` and `date_posted: "24hr"` every morning.
2. **Watch Direct ATS Endpoints (Greenhouse, Lever, Ashby, Workday):**
   * Companies publish roles on their Ashby/Greenhouse/Workday boards **24–72 hours before LinkedIn crawls them**.
   * Bookmark direct company boards (listed in [`02-companies-hiring-directory.md`](./02-companies-hiring-directory.md)) and run weekly sweeps using our local MCP tools.
3. **Avoid Automated Bot Bans:**
   * If ever pairing discovery with browser auto-apply tools (`pulkit017/job-apply-mcp`), strictly cap submissions at **20–25 applications per day** to prevent LinkedIn/Naukri account throttling or shadow-bans.
   * Always keep **human-in-the-loop** review for Tier-1 companies, Visa/Cisco/Rubrik/Sarvam/Sony Research, and custom Workday forms.

---

## 5. Ready-to-Use LinkedIn Boolean Search Strings

Paste these directly into LinkedIn Search → **Posts** (to catch hiring managers posting `"Hiring freshers / interns — DM me"` BEFORE jobs hit the Jobs tab!) and **People**:

* **Catch Direct Hiring Manager Posts (Often Zero ATS Competition!):**
  ```text
  ("hiring" OR "looking for") AND ("ML intern" OR "AI intern" OR "SDE intern" OR "freshers" OR "2026 batch") AND ("Bengaluru" OR "Bangalore" OR "Hyderabad")
  ```
* **Catch GenAI / M.Tech Research Openings in Posts:**
  ```text
  ("hiring" OR "opening") AND ("M.Tech" OR "Machine Learning" OR "GenAI" OR "RAG") AND ("Bengaluru" OR "Hyderabad") AND ("email" OR "DM" OR "apply")
  ```
* **Find IIIT-A Alumni for Referrals (People Tab):**
  ```text
  "IIIT Allahabad" AND ("Software Engineer" OR "Machine Learning" OR "Applied Scientist" OR "Data Scientist")
  ```
