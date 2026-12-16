<!-- ═══════════════════════ HEADER ═══════════════════════ -->
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=220&section=header&text=Ayush%20Purswani&fontSize=58&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=I%20build%20AI%20systems%20and%20then%20I%20try%20to%20break%20them&descSize=18&descAlignY=60" width="100%" alt="header"/>

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&pause=1200&color=5EEAD4&center=true&vCenter=true&width=700&lines=AI+Intern+%40+KPMG+India;GenAI+%7C+LLM+Red-Teaming+%7C+RAG+Systems;Full-Stack+%E2%80%A2+FastAPI+%E2%80%A2+React+%E2%80%A2+LangGraph;SIH+Finalist+%C3%97+3+Years" alt="Typing SVG" />
</a>

<br/>

![IIIT Bhopal](https://img.shields.io/badge/IIIT_Bhopal-B.Tech_IT_'27-0ea5e9?style=for-the-badge&logo=googlescholar&logoColor=white)
![KPMG](https://img.shields.io/badge/KPMG_India-AI_Intern-00338d?style=for-the-badge)
![SIH](https://img.shields.io/badge/SIH-Top_5_Finalist_×3-f59e0b?style=for-the-badge)

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](YOUR_LINKEDIN_URL)
[![Email](https://img.shields.io/badge/Email-Say_Hi-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:ayushpurswani32@gmail.com)
[![GitHub followers](https://img.shields.io/github/followers/ayushleo?style=flat-square&logo=github&label=Followers&color=181717)](https://github.com/ayushleo)

</div>

---

## `whoami`

```python
class Ayush:
    def __init__(self):
        self.role      = "AI Engineer (in the making) & Full-Stack Developer"
        self.studying  = "B.Tech IT @ IIIT Bhopal (2023 – 2027)"
        self.worked_at = ["KPMG India (AI Intern)", "Hyperweb LLP (Web Dev Intern)"]
        self.obsessed  = ["LLM security", "RAG pipelines", "agentic workflows"]
        self.stack     = ["Python", "FastAPI", "React", "LangGraph", "Redis", "Docker"]
        self.won       = "Inter-college coding competition @ Codame Club"

    def philosophy(self):
        return "Ship it, test it, then try to break it."

    def say_hi(self):
        return "Open to talking about AI, backend systems & weird ideas."
```

---

## What I did at KPMG

> Built a **GenAI red-teaming platform** that attacks LLM systems *before* they reach production, hunting for data leakage, bias and hallucinations.

```text
 ┌────────────────────────────┐
 │  Attack Modules (pluggable)│
 └─────────────┬──────────────┘
               │ events
               ▼
 ┌────────────────────────────┐
 │  Redis Event Bus           │
 └─────────────┬──────────────┘
               ▼
 ┌────────────────────────────┐
 │  Target LLM System         │
 └─────────────┬──────────────┘
               ▼
 ┌──────────────┐   ┌──────────────┐   ┌───────────────┐
 │ Tier 1       │──▶│ Tier 2       │──▶│ Tier 3        │
 │ Rule-based   │   │ Semantic     │   │ LLM-as-Judge  │
 └──────────────┘   └──────────────┘   └───────┬───────┘
                                               ▼
                       ┌─────────────────────────────────────┐
                       │ React Dashboard                     │
                       │ Guardrails · Audit · Telemetry      │
                       └─────────────────────────────────────┘
```

- **Event-driven & async** backend, so new LLM test modules plug in without touching existing code
- **Three-tier evaluation engine**: fast rule checks, then semantic analysis, then LLM-as-judge, which improved accuracy and cut false positives
- **Benchmarked** against Garak, PyRIT and promptfoo
- **Documented 15+ LLM vulnerabilities** and failure modes as actionable reports for developers

---

## Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### Gitomatic
**AI-powered engineering reviews for any public GitHub repo**

Analyzes up to 50 files across architecture, security, quality and testing, using parallel LangGraph agents, including a security agent that investigates and then verifies its own findings.

```text
            Router
              │
   ┌─────────┬┴────────┬─────────┐
   ▼         ▼         ▼         ▼
Structure  Security  Quality   Testing
           (iterative
            verify loop)
```

`Python` `FastAPI` `LangGraph` `PyGithub` `Next.js` `Docker` `GitHub Actions`

JWT auth · WebSocket live streaming · Dockerized · CI pipeline

[![Repo](https://img.shields.io/badge/View_Repo-Gitomatic-181717?style=for-the-badge&logo=github)](YOUR_GITOMATIC_REPO_URL)

</td>
<td width="50%" valign="top">

### Verdikt AI
**RAG-powered legal assistant grounded in the Indian legal corpus**

Hybrid retrieval (**Faiss dense + BM25 sparse**) with **Cross-Encoder re-ranking** over **InLegalBERT** embeddings, plus Redis caching and PDF upload-and-analyze for legal document review.

```text
   Query
     │
     ▼
 Faiss + BM25
     │
     ▼
 Cross-Encoder
   re-rank
     │
     ▼
   Gemini
     │
     ▼
   Answer
```

`React` `Fastify` `Python` `Flask` `Faiss` `Redis` `Gemini API`

[![Repo](https://img.shields.io/badge/View_Repo-Verdikt_AI-181717?style=for-the-badge&logo=github)](YOUR_VERDIKT_REPO_URL)

</td>
</tr>
</table>

---

## Tech Arsenal

<div align="center">

**Languages**

<img src="https://skillicons.dev/icons?i=python,js,ts,cpp,c,html,css&theme=dark" />

**Frameworks & Libraries**

<img src="https://skillicons.dev/icons?i=react,nextjs,nodejs,express,redux,fastapi,flask&theme=dark" />

**Databases**

<img src="https://skillicons.dev/icons?i=postgres,mongodb,mysql,redis,sqlite&theme=dark" />

**Tools & Infra**

<img src="https://skillicons.dev/icons?i=git,github,docker,aws,postman&theme=dark" />

**AI / GenAI**

![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge)
![Gemini](https://img.shields.io/badge/Gemini_API-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-Pipelines-7c3aed?style=for-the-badge)
![Prompt Engineering](https://img.shields.io/badge/Prompt-Engineering-db2777?style=for-the-badge)

</div>

<details>
<summary><b>Concepts I work with (click to expand)</b></summary>
<br/>

`SDLC` · `CI/CD` · `RAG` · `Generative AI` · `Machine Learning` · `LLM APIs` · `REST API Design` · `API Testing` · `Microservices` · `Distributed Systems` · `Concurrency & Multithreading` · `OOP` · `DSA` · `Docker Swarm`

</details>

---

## Wins & Milestones

| Category | Achievement |
|----------|-------------|
| Hackathon | **Smart India Hackathon** — top-5 finalist (final rounds), **3 years in a row (2023–2025)** |
| Competition | **Winner**, inter-college coding competition by Codame Club |
| Industry | **KPMG India** — built an LLM red-teaming platform as an AI Intern |
| Internship | **Hyperweb LLP** — shipped React pages & 10+ REST routes across 5 client apps |

---

## GitHub Stats

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=ayushleo&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117&count_private=true" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=ayushleo&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117" />

<img src="https://github-readme-streak-stats.herokuapp.com/?user=ayushleo&theme=tokyonight&hide_border=true&background=0d1117" />

<img src="https://github-profile-trophy.vercel.app/?username=ayushleo&theme=tokyonight&no-frame=true&no-bg=true&row=1&column=6" />

</div>

---

## Let's Build Something

```bash
$ ayush --status
> Building: AI systems that are useful and safe
> Breaking:  AI systems that claim to be safe
> Ask me about: LLM red-teaming, RAG, LangGraph, FastAPI, async backends
```

<div align="center">

[![LinkedIn](https://img.shields.io/badge/-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](YOUR_LINKEDIN_URL)
[![Gmail](https://img.shields.io/badge/-ayushpurswani32@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ayushpurswani32@gmail.com)

<br/>

<img src="https://komarev.com/ghpvc/?username=ayushleo&label=Profile+views&color=0e75b6&style=flat-square" />

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=120&section=footer" width="100%" alt="footer"/>

</div>
