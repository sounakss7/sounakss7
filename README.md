<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1e293b,100:0f766e&height=220&section=header&text=Sounak%20Sarkar&fontSize=48&fontColor=ffffff&animation=fadeIn&desc=AI%2FML%20Engineer%20%E2%80%A2%20Agentic%20AI%20Systems%20Architect&descAlignY=62&descColor=94a3b8"/>
</p>

<p align="center">
  <a href="https://sounakss7.github.io/AI_PORTFOLIO/"><img src="https://img.shields.io/badge/Portfolio-Neural%20Cartographer-00A389?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/></a>
  <a href="https://www.linkedin.com/in/sounak-sarkar-aa230a248/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://github.com/sounakss7"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
  <a href="https://leetcode.com/sounakss7"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=white" alt="LeetCode"/></a>
  <a href="https://kaggle.com/sounakss7"><img src="https://img.shields.io/badge/Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white" alt="Kaggle"/></a>
  <a href="mailto:hrick3130@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Location-Kolkata%2C%20India-00A389?style=flat-square&logo=googlemaps&logoColor=white" alt="Location"/>
  <img src="https://img.shields.io/badge/Education-B.Tech%20CSE%20(AI%20%26%20ML)%20%2726-6366F1?style=flat-square&logo=academia&logoColor=white" alt="Education"/>
  <img src="https://img.shields.io/badge/Patent-Filed%20%23202631059925-F59E0B?style=flat-square&logo=buffer&logoColor=white" alt="Patent"/>
  <img src="https://img.shields.io/badge/Status-Open%20for%20Opportunities-10B981?style=flat-square&logo=target&logoColor=white" alt="Status"/>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=sounakss7&color=00c9a7&style=flat-square&label=Profile+Views" alt="Profile Views" />
  <img src="https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/sounakss7/sounakss7/main/views.json&style=flat-square" alt="Total Views"/>
  <img src="https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/sounakss7/sounakss7/main/visitors.json&style=flat-square" alt="Unique Visitors"/>
  <img src="https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/sounakss7/sounakss7/main/clones.json&style=flat-square" alt="Total Clones"/>
  <img src="https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/sounakss7/sounakss7/main/cloners.json&style=flat-square" alt="Unique Cloners"/>
</p>

---

### 👨‍💻 Executive Profile

I am an **AI/ML Engineer** pursuing a B.Tech in Computer Science & Engineering (Artificial Intelligence & Machine Learning) at **Dr. Sudhir Chandra Sur Institute of Technology (MAKAUT)**, graduating in **2026**.

My core focus lies in architecting **production-grade Autonomous Agentic AI Systems**, **Multi-Tenant Graph-RAG & Hybrid Retrieval engines**, and **Decoupled FastAPI Multi-Agent Backends** with reproducible quality benchmarks and zero-trust security guardrails.

- 🧠 **Multi-Agent Orchestration & HITL**: Designing cyclic **LangGraph** state machines with `interrupt` + `MemorySaver` Human-in-the-Loop (HITL) checkpointing, **Mixture of Agents (MoA)** blind LLM-as-a-judge arenas, and Planner-Researcher-Critic workflows backed by stateless **FastAPI** SSE services, **PostgreSQL (RLS)**, and **Redis** rate limiting.
- ⚡ **Multi-Tenant Graph-RAG & Isolated Sandboxes**: Building `X-Tenant-ID` isolated retrieval engines fusing **Qdrant** dense vectors, Lucene-smoothed **BM25**, and **2-hop NetworkX GraphRAG** via 3-Way RRF & FlashRank reranking, paired with async background ingestion queues and **AST-validated isolated `python -I` sandboxes**.
- 🛡️ **Zero-Trust AI Guardrails & Auth**: Engineering end-to-end defense pipelines (`InputGuard`, `OutputGuard`, `MemoryGuard`, `AuditLogger`), numeric faithfulness guards, **Dual JWT / Supabase Auth (`ES256`/`HS256`) + Google SMTP 6-digit Email OTP**, and `HMAC-SHA256` tenant-scoped vector memory.
- 🔬 **Published Research & Intellectual Property**: Co-authored award-winning research (*Best Paper Award*, indexed on Google Scholar), filed an Indian Patent (**Application No. 202631059925**, InPASS verified), and ranked **Semi-Finalist @ ET Gen AI Hackathon 2026**.

---

### 🌟 Flagship Engineering Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🧠 Neuroplexa AI (AGENT_MIND)</h3>
      <p><b>Patented Decoupled FastAPI + Streamlit Multi-Modal Agentic Workspace</b></p>
      <p>
        <img src="https://img.shields.io/badge/Patent-Filed_%23202631059925-orange?style=flat-square" />
        <img src="https://img.shields.io/badge/FastAPI-Docker_%2B_Render-009688?style=flat-square" />
        <img src="https://img.shields.io/badge/Auth-JWT_%2F_Supabase_%2F_OTP-6366F1?style=flat-square" />
        <img src="https://img.shields.io/badge/Tests-115_Passing-brightgreen?style=flat-square" />
      </p>
      <ul>
        <li><b>Decoupled Production Stack</b>: Modular <code>ui/</code> client talking via HTTP/ASGI to a stateless FastAPI SSE backend, backed by <b>PostgreSQL (RLS) / SQLite</b>, <b>Redis</b> sliding-window rate limiting, Docker Compose, and Render deployment.</li>
        <li><b>Dual Auth &amp; 6-Digit Email OTP</b>: PBKDF2-SHA256 + HS256 JWT, Supabase Auth (<code>ES256</code>/<code>HS256</code>), Google/Custom SMTP 6-digit OTP verification (465 SSL / 587 STARTTLS), and 1-Click Demo Guest mode.</li>
        <li><b>Evaluated Routing &amp; MoA Arena</b>: <code>SelfRouter</code> achieves <b>92.22% accuracy / 0.9222 Macro-F1</b> (0.018ms median, 0/12 neg-trap errors) with Groq <code>gpt-oss-120b</code> fallback (100% on edge cases); blind judge achieves <b>100% A/B position consistency</b> with HITL winner override.</li>
        <li><b>Zero-Trust Guardrails &amp; Dense Memory</b>: 4-layer security (<code>InputGuard</code> 90.48% acc, <code>OutputGuard</code> 91.67% acc with Luhn redaction) + <code>HMAC-SHA256</code> Qdrant isolation scoring <b>100% Hit@1 / 1.0000 MRR@5</b> with <b>0/15 cross-tenant leaks</b>.</li>
        <li><b>Intellectual Property</b>: Indian Patent Application <b>#202631059925</b> (IPO Kolkata Branch 31, InPASS verified).</li>
      </ul>
      <p>
        🔗 <a href="https://mutimodal.streamlit.app"><b>Live Application</b></a> &nbsp;|&nbsp;
        📂 <a href="https://github.com/sounakss7/AGENT_MIND"><b>Source Code</b></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>⚡ NexusRAG (agentic-rag-engine)</h3>
      <p><b>Multi-Tenant GraphRAG, Hybrid Retrieval &amp; Isolated Sandbox Engine</b></p>
      <p>
        <img src="https://img.shields.io/badge/FastAPI-Async_Jobs_%26_SSE-009688?style=flat-square" />
        <img src="https://img.shields.io/badge/Multi--Tenant-X--Tenant--ID-blue?style=flat-square" />
        <img src="https://img.shields.io/badge/GraphRAG-2--Hop_NetworkX-purple?style=flat-square" />
        <img src="https://img.shields.io/badge/CI-Ruff_%2B_Pytest-brightgreen?style=flat-square" />
      </p>
      <ul>
        <li><b>Multi-Tenant Isolation &amp; API Security</b>: Strict <code>X-Tenant-ID</code> isolation across Qdrant payload filters, per-tenant BM25 &amp; NetworkX graphs, Bearer/<code>X-API-Key</code> auth, sliding-window rate limits (<code>429</code>), and <code>202 Accepted</code> async ingestion jobs.</li>
        <li><b>3-Way Hybrid + 2-Hop GraphRAG</b>: Fuses Qdrant dense vectors (<code>gemini-embedding-001</code>), Lucene-smoothed BM25, and 1-hop/2-hop <code>NetworkX MultiDiGraph</code> traversal via RRF (<i>k</i>=60) &amp; FlashRank reranking over Parent-Child chunks.</li>
        <li><b>AST-Validated Isolated Python Sandbox</b>: Static AST allowlist + isolated <code>python -I</code> subprocess (stripped env, 5s timeout) paired with a programmatic citation index &amp; LLM grounding critic.</li>
        <li><b>Reproducible 30-Question PDF+MD Benchmark</b>: Live mode scores <b>0.963 Context Recall@4</b>, <b>0.781 MRR</b>, <b>1.000 Multi-Hop Recall</b>, <b>1.000 Quant Sandbox Accuracy (7/7)</b>, and <b>1.000 Negative Abstention (3/3)</b>.</li>
        <li><b>Cloud Ready</b>: Docker Compose, 1-click Render Blueprint (<code>render.yaml</code>), Streamlit Control Center, and GitHub Actions CI.</li>
      </ul>
      <p>
        🔗 <a href="https://agentic-rag-engine.streamlit.app"><b>Live Application</b></a> &nbsp;|&nbsp;
        📂 <a href="https://github.com/sounakss7/agentic-rag-engine"><b>Source Code</b></a>
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🌐 Indian Supply Chain Resilience Control Tower</h3>
      <p><b>5-Agent LangGraph System with Dijkstra/Batch OR Solver &amp; HITL</b></p>
      <p>
        <img src="https://img.shields.io/badge/LangGraph-5--Agent_%2B_HITL-orange?style=flat-square" />
        <img src="https://img.shields.io/badge/Core-Dijkstra_%2B_Batch_OR-blue?style=flat-square" />
        <img src="https://img.shields.io/badge/Models-Gemini_2.5_%2B_Groq-purple?style=flat-square" />
        <img src="https://img.shields.io/badge/CI-Ruff_%2B_Pytest-brightgreen?style=flat-square" />
      </p>
      <ul>
        <li><b>"The LLM Must NOT Do the Math"</b>: Deterministic Operations Research core (<code>resilience_solver.py</code>) computes graph Dijkstra routing, multi-order shared-quota batch allocation, and Total Landed Cost (₹) minimization with zero LLM arithmetic.</li>
        <li><b>Structured Intake, HITL &amp; Faithfulness Guard</b>: Gemini <code>2.5-flash</code> parses raw alerts into schema-validated <code>DisruptionEvent</code> objects and writes CSCO briefings checked by <code>verify_numeric_faithfulness</code>; Groq verifies carrier constraints; LangGraph <code>interrupt</code> + <code>MemorySaver</code> gates high-cost reroutes for human approval.</li>
        <li><b>Indian Freight Topology &amp; SQL Audit</b>: Models 25 FMCG SKUs across manufacturing, port, and hub corridors with 4 national carriers, persisting all plans, retries, HITL approvals, and quarantined payloads to SQLite / MySQL.</li>
        <li><b>Reproducible N=100 Benchmark (<code>seed=42</code>)</b>: Across 33 impacted orders (separating 67 unaffected), achieved <b>93.9% resolution rate (31/33)</b>, saving <b>₹12,35,531</b> (~₹12.36L) and avoiding <b>194.5 delay days</b> (avg 5.89 days/order) in <b>6.29s</b>.</li>
        <li><b>Accolade</b>: <b>Semi-Finalist at ET Gen AI Hackathon 2026</b> (Top ~6,000 of 55,000+ teams nationwide).</li>
      </ul>
      <p>
        🔗 <a href="https://scmworkflow.streamlit.app"><b>Live Application</b></a> &nbsp;|&nbsp;
        📂 <a href="https://github.com/sounakss7/SCM_AGENTIC_WORKFLOW"><b>Source Code</b></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>🎓 Multi-Agentic C Autograder &amp; Research</h3>
      <p><b>Deterministic Academic Assessment via Agentic AI</b></p>
      <p>
        <img src="https://img.shields.io/badge/Award-Best_Paper_Winner-gold?style=flat-square" />
        <img src="https://img.shields.io/badge/Indexed-Google_Scholar-4285F4?style=flat-square" />
        <img src="https://img.shields.io/badge/Domain-AST_%2B_Self--Oracle-darkgreen?style=flat-square" />
      </p>
      <ul>
        <li><b>Peer-Reviewed Publication</b>: <i>"Agentic AI in Academic Assessment: A Multi-Agentic Autograder for Robust and Deterministic C Programming Submissions."</i></li>
        <li><b>AST &amp; Self-Oracle Verification</b>: Combines Abstract Syntax Tree structural validation, dynamic self-oracle test generation, and OCR for handwritten code evaluation.</li>
        <li><b>Recognition</b>: Awarded <b>Best Paper Award</b>; indexed on <b>Google Scholar with assigned DOI</b>.</li>
      </ul>
      <hr style="margin: 8px 0; border: none; border-top: 1px solid #334155;"/>
      <h3>🎨 Neural Cartographer &amp; Applied Builds</h3>
      <ul>
        <li><b><a href="https://github.com/sounakss7/AI_PORTFOLIO">AI Portfolio (Neural Cartographer)</a></b>: Interactive React 19 + Vite 8 + Tailwind v4 control dashboard with custom HTML5 Canvas neural simulation &amp; GA4 telemetry (<a href="https://sounakss7.github.io/AI_PORTFOLIO/">Live</a>).</li>
        <li><b><a href="https://github.com/sounakss7/smart-expense-tracker-api">Smart Expense Tracker API</a></b>: FastAPI + Pydantic + hybrid Gemini Flash / offline NLP personal finance assistant with Chart.js visualizations.</li>
        <li><b>🩺 Breast Cancer Detection System</b>: XGBoost clinical classification pipeline (<b>98% accuracy</b>) served as a containerized FastAPI microservice.</li>
      </ul>
    </td>
  </tr>
</table>

---

### 🛠️ Technical Arsenal & Competencies

<table>
  <thead>
    <tr>
      <th width="28%" align="left">Domain</th>
      <th width="72%" align="left">Technologies &amp; Frameworks</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Agentic AI &amp; Orchestration</b></td>
      <td>
        <img src="https://img.shields.io/badge/LangGraph_(StateGraph_%2B_HITL)-1C3C3C?style=flat-square&logo=langchain&logoColor=white" />
        <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" />
        <img src="https://img.shields.io/badge/Deterministic_OR_Solver-0284C7?style=flat-square" />
        <img src="https://img.shields.io/badge/Planner--Researcher--Critic-0284C7?style=flat-square" />
        <img src="https://img.shields.io/badge/GraphRAG_(2--Hop)-2563EB?style=flat-square" />
        <img src="https://img.shields.io/badge/Corrective_RAG_(CRAG)-0284C7?style=flat-square" />
        <img src="https://img.shields.io/badge/Mixture_of_Agents_(MoA)-6366F1?style=flat-square" />
        <img src="https://img.shields.io/badge/SelfRouter_Automata-0D9488?style=flat-square" />
        <img src="https://img.shields.io/badge/Zero--Trust_%26_Faithfulness_Guards-059669?style=flat-square" />
      </td>
    </tr>
    <tr>
      <td><b>Vector DBs &amp; Knowledge Graphs</b></td>
      <td>
        <img src="https://img.shields.io/badge/Qdrant_Vector_DB_(Multi--Tenant)-DC2626?style=flat-square&logo=qdrant&logoColor=white" />
        <img src="https://img.shields.io/badge/NetworkX_MultiDiGraph-007ACC?style=flat-square" />
        <img src="https://img.shields.io/badge/BM25_Okapi-3B82F6?style=flat-square" />
        <img src="https://img.shields.io/badge/3--Way_RRF_Fusion-D97706?style=flat-square" />
        <img src="https://img.shields.io/badge/FlashRank_Cross--Encoder-10B981?style=flat-square" />
        <img src="https://img.shields.io/badge/Parent--Child_Chunking-7C3AED?style=flat-square" />
        <img src="https://img.shields.io/badge/gemini--embedding--001-6366F1?style=flat-square" />
        <img src="https://img.shields.io/badge/all--MiniLM--L6--v2-6B7280?style=flat-square" />
      </td>
    </tr>
    <tr>
      <td><b>LLMs &amp; Inference Engines</b></td>
      <td>
        <img src="https://img.shields.io/badge/Google_Gemini_2.5_Flash-4285F4?style=flat-square&logo=google&logoColor=white" />
        <img src="https://img.shields.io/badge/Groq_Cloud_(Llama_3.3_%2F_gpt--oss--120b)-F55036?style=flat-square" />
        <img src="https://img.shields.io/badge/DeepSeek--V3_%2F_R1-1E40AF?style=flat-square" />
        <img src="https://img.shields.io/badge/Moonshot_Kimi-059669?style=flat-square" />
        <img src="https://img.shields.io/badge/Mistral_AI_Judge-E04E39?style=flat-square" />
        <img src="https://img.shields.io/badge/Tavily_Search_API-0D9488?style=flat-square" />
      </td>
    </tr>
    <tr>
      <td><b>ML, Evals &amp; Code Sandbox</b></td>
      <td>
        <img src="https://img.shields.io/badge/Operations_Research_(Dijkstra_%2F_Batch)-007ACC?style=flat-square" />
        <img src="https://img.shields.io/badge/AST_%2B_Isolated_Python_Sandbox-FACC15?style=flat-square&logo=python&logoColor=black" />
        <img src="https://img.shields.io/badge/XGBoost-EB5424?style=flat-square" />
        <img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white" />
        <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" />
        <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" />
        <img src="https://img.shields.io/badge/RAGAS_%26_Ablation_Benchmarks-8B5CF6?style=flat-square" />
        <img src="https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black" />
      </td>
    </tr>
    <tr>
      <td><b>Backend, Auth &amp; Databases</b></td>
      <td>
        <img src="https://img.shields.io/badge/FastAPI_(Async_%2B_SSE_%2B_Jobs)-009688?style=flat-square&logo=fastapi&logoColor=white" />
        <img src="https://img.shields.io/badge/Python_3.11+-3776AB?style=flat-square&logo=python&logoColor=white" />
        <img src="https://img.shields.io/badge/Pydantic_v2-E92063?style=flat-square&logo=pydantic&logoColor=white" />
        <img src="https://img.shields.io/badge/PostgreSQL_(RLS)-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
        <img src="https://img.shields.io/badge/Redis_Rate_Limiter-DC382D?style=flat-square&logo=redis&logoColor=white" />
        <img src="https://img.shields.io/badge/Supabase_Auth_%26_JWT_%2F_SMTP_OTP-3ECF8E?style=flat-square&logo=supabase&logoColor=white" />
        <img src="https://img.shields.io/badge/MySQL_%2F_SQLite-4479A1?style=flat-square&logo=mysql&logoColor=white" />
        <img src="https://img.shields.io/badge/Streamlit_%2F_React_19-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" />
      </td>
    </tr>
    <tr>
      <td><b>DevOps, Testing &amp; Infrastructure</b></td>
      <td>
        <img src="https://img.shields.io/badge/Docker_%26_Compose-2496ED?style=flat-square&logo=docker&logoColor=white" />
        <img src="https://img.shields.io/badge/Render_Blueprints-46E3B7?style=flat-square&logo=render&logoColor=black" />
        <img src="https://img.shields.io/badge/Pytest_Suite-0A9EDC?style=flat-square&logo=pytest&logoColor=white" />
        <img src="https://img.shields.io/badge/Ruff_Linter-D7FF64?style=flat-square&logo=ruff&logoColor=black" />
        <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white" />
        <img src="https://img.shields.io/badge/Git_%2F_Linux-F05032?style=flat-square&logo=git&logoColor=white" />
      </td>
    </tr>
  </tbody>
</table>

---

### 📜 Patents & Honors

- 🏛️ **Indian Patent Filed**: *Application No. 202631059925* — **Multi-Model Agentic AI System with Mixture of Agents & Vector Security Pipeline (AGENT_MIND)** | Indian Patent Office (IPO), Kolkata Branch `31` • Controller General of Patents, Designs & Trade Marks (CGPDTM) • Verified on [InPASS](https://ipindiaservices.gov.in/publicsearch).
- 🏆 **Best Paper Award**: International Academic Research Conference — *Co-authored research on Multi-Agentic Autograder systems for robust C program assessment* (Indexed on Google Scholar with assigned DOI).
- 🌟 **Semi-Finalist @ ET Gen AI Hackathon 2026**: Ranked among the **top ~6,000 of 55,000+ teams** nationwide for the Indian Supply Chain Resilience Control Tower (5-Agent LangGraph + Deterministic Dijkstra/Batch OR Solver + HITL Checkpointing).

---

### 📊 GitHub & Problem Solving Analytics

<p align="center">
  <img src="https://github-trophies.vercel.app/?username=sounakss7&theme=tokyonight&no-frame=true&row=1&column=6" alt="Trophies" />
</p>

<p align="center">
  <img width="49%" src="https://github-readme-stats-sigma-five.vercel.app/api?username=sounakss7&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" alt="GitHub Stats" />
  <img width="49%" src="https://github-readme-stats-sigma-five.vercel.app/api/top-langs/?username=sounakss7&layout=compact&theme=tokyonight&hide_border=true" alt="Top Languages" />
</p>

<p align="center">
  <img width="49%" src="https://streak-stats.demolab.com?user=sounakss7&theme=tokyonight&hide_border=true" alt="Streak Stats" />
  <img width="49%" src="https://leetcard.jacoblin.cool/sounakss7?theme=nord&font=Inter&ext=heatmap" alt="LeetCode Stats" />
</p>

<p align="center">
  <img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=sounakss7&theme=tokyonight" alt="Repos Per Language" />
  <img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=sounakss7&theme=tokyonight" alt="Most Commit Language" />
</p>

---

### 🤝 Let's Collaborate & Connect

I am actively open to discussions on **Agentic AI Systems**, **Enterprise Multi-Tenant Graph-RAG Engineering**, **Applied Machine Learning**, and **Full-time / High-Impact Roles**.

<p align="center">
  <a href="https://sounakss7.github.io/AI_PORTFOLIO/">
    <img src="https://img.shields.io/badge/Portfolio-Live%20Site-00A389?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/>
  </a>
  &nbsp;
  <a href="https://www.linkedin.com/in/sounak-sarkar-aa230a248/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  &nbsp;
  <a href="mailto:hrick3130@gmail.com">
    <img src="https://img.shields.io/badge/Email-Direct%20Inquiry-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
  &nbsp;
  <a href="https://kaggle.com/sounakss7">
    <img src="https://img.shields.io/badge/Kaggle-Datasets%20%26%20Notebooks-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white" alt="Kaggle"/>
  </a>
  &nbsp;
  <a href="https://leetcode.com/sounakss7">
    <img src="https://img.shields.io/badge/LeetCode-Algorithms-FFA116?style=for-the-badge&logo=leetcode&logoColor=white" alt="LeetCode"/>
  </a>
</p>

<p align="center">
  <sub>⚡ <i>"Architecting resilient agentic intelligence from fundamental principles to production scale."</i> ⚡</sub>
</p>
