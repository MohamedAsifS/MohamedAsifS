<div align="center">

<!-- Self-hosted Three.js 3D animated dark-obsidian banner -->
<img src="assets/banner-3d-v3.webp" width="100%" alt="Mohamed Asif S — AI & Backend Engineer" />

<br/>

<p align="center"><a href="https://mohamedasifs.tech"><img src="assets/icon-portfolio.svg" width="32" height="32" alt="Portfolio" /></a>&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://www.linkedin.com/in/MohamedAsifSCode/"><img src="assets/icon-linkedin.svg" width="32" height="32" alt="LinkedIn" /></a>&nbsp;&nbsp;&nbsp;&nbsp;<a href="mailto:maasifar@gmail.com"><img src="assets/icon-email.svg" width="32" height="32" alt="Email" /></a>&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://x.com/codeSaver10"><img src="assets/icon-x.svg" width="32" height="32" alt="X" /></a></p>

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

<img height="170" src="https://streak-stats.demolab.com?user=MohamedAsifS&theme=github-dark-blue&hide_border=true&background=0d1117&ring=58a6ff&fire=58a6ff&currStreakLabel=58a6ff" alt="GitHub Streak" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=MohamedAsifS&layout=compact&hide_border=true&bg_color=0d1117&title_color=58a6ff&text_color=c9d1d9" alt="Most Used Languages" />

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MohamedAsifS/MohamedAsifS/output/profile-3d-contrib/profile-night-view.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/MohamedAsifS/MohamedAsifS/output/profile-3d-contrib/profile-green-animate.svg" />
  <img src="https://raw.githubusercontent.com/MohamedAsifS/MohamedAsifS/output/profile-3d-contrib/profile-night-view.svg" width="100%" alt="Mohamed Asif S 3D Contribution Skyline" />
</picture>

</div>

---

<div align="center">
  <sub>Open to AI Engineering, Python Backend, and Cloud/Systems opportunities · <a href="mailto:maasifar@gmail.com">maasifar@gmail.com</a></sub>
</div>
