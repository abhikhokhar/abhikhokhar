<div align="center">
<a href="https://github.com/abhikhokhar" target="_blank">
  <img src="https://readme-typing-svg.demolab.com?font=Raleway&weight=600&size=32&duration=3000&pause=1200&color=2BE642&center=true&vCenter=true&width=800&height=70&lines=Full-Stack+Developer;AI+%2F+GenAI+Engineer;RAG+%26+Vector+Search+Builder" alt="Typing SVG" />
</a>
</div>

<div align="center">
  <img src="https://github.com/user-attachments/assets/1af8b5bb-fa00-44c1-b5aa-c75e988437e4" width="100%" />
</div>

<div align="center">

Turning LLMs into grounded, retrieval-backed systems — RAG pipelines, vector search, and real infrastructure behind the API calls

[![Portfolio](https://img.shields.io/badge/Portfolio-abhikhokhar.tech-000?style=for-the-badge&logo=vercel&logoColor=white)](https://abhikhokhar.tech)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abhi-khokhar-131851284/)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/abhikhokhar)

</div>

---

---

## About

I design and ship full-stack applications with real AI infrastructure underneath — RAG pipelines, vector databases, semantic retrieval, and LLM integration — not just API calls to a chat model. My work spans backend architecture, cloud deployment, and building systems that stay reliable in production.

**Currently focused on:** RAG systems · vector search (pgvector) · LLM-backed applications · scalable backend architecture

---

## Tech Stack

| | |
|---|---|
| **Languages** | ![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=c%2B%2B&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white) |
| **Frontend** | ![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white) ![Tailwind](https://img.shields.io/badge/TailwindCSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![MUI](https://img.shields.io/badge/MUI-007FFF?style=flat-square&logo=mui&logoColor=white) |
| **Backend** | ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white) ![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socket.io&logoColor=white) |
| **AI / GenAI** | ![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white) ![Groq](https://img.shields.io/badge/Groq-F55036?style=flat-square) `RAG` `Vector Embeddings` `Semantic Search` `LLM Integration` |
| **Databases** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) `pgvector` ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white) |
| **Cloud / DevOps** | ![AWS](https://img.shields.io/badge/AWS_EC2-FF9900?style=flat-square&logo=amazonaws&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white) ![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white) |
| **Auth / Security** | `NextAuth.js` `JWT` `bcrypt` `OTP Verification` |
| **Tools** | ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white) ![Figma](https://img.shields.io/badge/Figma-F24E1E?style=flat-square&logo=figma&logoColor=white) |

---

## AI Engineering

I work with retrieval-first architectures — grounding LLM output in real, retrieved context instead of relying on model memory alone.

```mermaid
flowchart LR
    A[Document] --> B[Chunking]
    B --> C[Embeddings]
    C --> D[(pgvector)]
    E[Query] --> D
    D --> F[Semantic Retrieval]
    F --> G[Gemini]
    G --> H[Grounded Response]
```

**Core competencies:** document chunking · vector embeddings · semantic retrieval · context-aware generation · AI chat systems · AI-driven evaluation systems

---

## Deployment & Infrastructure

```mermaid
flowchart LR
    A[GitHub] --> B[AWS EC2 / Ubuntu]
    B --> C[Docker Compose]
    C --> D[Next.js + PostgreSQL/pgvector]
    D --> E[Nginx]
    E --> F[Cloudflare + HTTPS]
```

Applications are containerized, reverse-proxied, and served over HTTPS — built and shipped the way production systems actually run.

---

## Featured Projects

### 🧠 [Optivus AI](https://optivus.abhikhokhar.tech)
AI-powered career intelligence platform built on a real RAG pipeline.

`Next.js` `RAG` `PostgreSQL + pgvector` `Docker` `AWS EC2` `Dodo Payments`

- Resume/JD chunking → embeddings → **pgvector** semantic search → Gemini-grounded responses
- **AI Resume Chat** and **AI Mock Interview** with follow-up questions generated from prior answers
- Monetized via **Dodo Payments** with signature-verified webhooks for Pro access control
- Dockerized, deployed on AWS EC2 behind Nginx + Cloudflare

**[GitHub](https://github.com/abhikhokhar)** · **[Live Demo](https://optivus.abhikhokhar.tech)**

---

### 🤖 Lyftr AI
Full-stack AI chatbot with multi-turn conversations, persistent chat history, and intelligent response handling.

`React` `FastAPI` `Pyhon` `LiteLLM` `Postgress SQL` `Docker` `Caching`

- Integrated Google Gemini through LiteLLM with automatic API-key failover and response caching.
- Implemented multi-turn chat sessions with persistent conversation history.
- Built per-message analytics tracking token usage, response latency, model selection, and cache hits.
- Deployed frontend on Vercel and FastAPI backend on Render, with Neon PostgreSQL for production storage.

**[GitHub](https://github.com/Lyftr.ai)** · **[Live Demo](https://lyftr-ai.abhikhokhar.com/)**

---

### 💬 Whispr AI
Full-stack anonymous messaging platform with real-time delivery.

`Next.js` `MongoDB` `Socket.IO` `Groq` `Firebase Cloud Messaging`

- Real-time chat with typing indicators via Socket.IO
- Groq-powered AI message suggestions
- OTP-verified auth with JWT + bcrypt, push notifications via FCM

**[GitHub](https://github.com/abhikhokhar)** · **[Live Demo](https://whispr-amrt.onrender.com/)**

---

### 🎬 Vibio
Full-stack video-sharing application.

`Next.js` `MongoDB Atlas` `ImageKit` `NextAuth`

- ImageKit-backed media storage with metadata-driven personalized feed
- Protected API routes with server/client architecture

**[GitHub](https://github.com/abhikhokhar)** · **[Live Demo](https://vibio.abhikhokhar.tech)**

---

### 🗺️ NavigateIQ
Travel advisory app with real-time location discovery.

`React` `Material UI` `Google Maps API` `RapidAPI`

- Interactive maps with dynamic place markers
- Rating/price/category filters for location-based recommendations

**[GitHub](https://github.com/abhikhokhar)** · **[Live Demo](https://navigateiq.abhikhokhar.tech)**

---


<div align="center">

**[Portfolio](https://abhikhokhar.tech) · [LinkedIn](https://www.linkedin.com/in/abhi-khokhar-131851284/) · [GitHub](https://github.com/abhikhokhar)**

</div>
