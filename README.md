<div align="center">

<!-- Minimalist dark-slate banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:154d78,100:0f172a&height=160&section=header&text=Mohamed%20Asif%20S&fontSize=44&fontColor=f8fafc&fontAlignY=38&desc=AI%20%26%20Backend%20Engineer%20%C2%B7%20Distributed%20Systems%20%C2%B7%20Cloud%20%26%20Edge&descAlignY=62&descSize=16&descColor=cbd5e1" width="100%" alt="Mohamed Asif S banner" />

[![Portfolio](https://img.shields.io/badge/Portfolio-mohamedasifs.tech-154D78?style=flat-square&logo=googlechrome&logoColor=white)](https://mohamedasifs.tech)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-MohamedAsifSCode-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/MohamedAsifSCode/)
[![Email](https://img.shields.io/badge/Email-maasifar%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:maasifar@gmail.com)
[![X](https://img.shields.io/badge/X-%40codeSaver10-111827?style=flat-square&logo=x&logoColor=white)](https://x.com/codeSaver10)

</div>

---

### About Me

AI and Backend Engineer based in **Karur, Tamil Nadu, India**, focused on building reliable systems around LLMs, APIs, and cloud infrastructure.

- **Co-Founder | Backend & AI Engineer** at **[LockAndOpen LLP](https://lockandopen.in)** — building **[ScholarSuite](https://scholarsuite.live)** (collaborative AI research workspace) and **[PicStream](https://picstream.in)** (creator media workspace with Cloudflare Workers + private R2 edge delivery).
- **Previously Founding Engineer / Full Stack Developer** at **[Lexi (YC F25)](https://getlexi.io)** — built multi-agent legal chronology workflows, RAG contract review with Qdrant, dual document-ingestion pipelines, and court-tracking backend services.
- **Independent Engineering:** Shipping security-focused developer tools including a hosted remote **PostgreSQL MCP server** and a **Chrome Manifest V3** extension.

---

### Featured Showcases

| Project | Stack | Links |
| :--- | :--- | :--- |
| **Secure Database — Remote PostgreSQL MCP Server**<br/>Multi-user MCP server with Supabase OAuth, 7 user-scoped tools, SQLGlot AST validation, read-only transactions, Fernet-encrypted credentials, and DNS-pinned SSRF protection. | FastAPI · FastMCP · PostgreSQL · SQLGlot · React · AWS ECS · Cloudflare Tunnel | [Live Site](https://mcp.mohamedasifs.tech) · [Showcase Repo](https://github.com/MohamedAsifS/secure-database-mcp) |
| **LeetRevise — Chrome Extension & Sync Backend**<br/>Manifest V3 extension using `MAIN`/`ISOLATED` script worlds to capture Accepted verdicts without polling, syncing across 30+ languages via FastAPI, rotating JWTs, and atomic PostgreSQL idempotency. | Chrome MV3 · JavaScript · FastAPI · PostgreSQL · GitHub OAuth · Docker | [Web Store](https://chromewebstore.google.com/detail/leetrevise/gigpcnianepfkkeohokfdbcgeggmdgnk) · [Showcase Repo](https://github.com/MohamedAsifS/leetrevise-extension) |
| **Legal RAG Citation API**<br/>FastAPI RAG backend for Indian legal judgments using PyMuPDF chunking, `all-MiniLM-L6-v2` embeddings, FAISS similarity search, and citation-grounded DeepSeek-V3 responses. | FastAPI · FAISS · SentenceTransformers · LangChain · DeepSeek-V3 | [Repo](https://github.com/MohamedAsifS/legal-rag-citation-api) |

<details>
<summary><strong>Explore Technical Architecture Highlights</strong></summary>

- **Edge Media Delivery (PicStream):** Cloudflare Python Worker in front of private R2 storage with HMAC cookie verification before edge cache lookup, ETag/304 responses, and HMAC-signed cache purge.
- **Async Pipelines & Auth (PicStream):** Dedicated Celery queues (image processing & album ZIP export), Redis caching & Pub/Sub, SSE updates, and AWS Cognito HttpOnly sessions with HKDF/AES-256-GCM encryption and CAS refresh rotation.
- **Legal AI & Case Tracking (Lexi YC F25):** 3-agent chronology extraction in 5-page batches, Qdrant RAG contract review, and court-specific queued ingestion workers across District, High, and Consumer courts with N+1 query fixes.
- **Research Discovery (ScholarSuite):** Concurrent field-routed search with query expansion, DOI/title deduplication, and LLM paper ranking backed by Qdrant and Cloudflare R2.

</details>

---

### Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square&logo=qdrant&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=111827)

![AWS](https://img.shields.io/badge/AWS_ECS_·_ECR_·_Cognito-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare_Workers_·_R2-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

---

### GitHub Activity

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=MohamedAsifS&show_icons=true&hide_border=true&bg_color=0d1117&title_color=58a6ff&icon_color=58a6ff&text_color=c9d1d9" alt="GitHub Stats" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=MohamedAsifS&layout=compact&hide_border=true&bg_color=0d1117&title_color=58a6ff&text_color=c9d1d9" alt="Top Languages" />

<br/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=MohamedAsifS&bg_color=0d1117&color=c9d1d9&line=58a6ff&point=f8fafc&area=true&area_color=154d78&hide_border=true" width="100%" alt="Contribution Graph" />

</div>

---

<div align="center">
  <sub>Open to AI Engineering, Python Backend, and Cloud/Systems opportunities · <a href="mailto:maasifar@gmail.com">maasifar@gmail.com</a></sub>
</div>
