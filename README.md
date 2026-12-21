<div align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:1a1b27,50:6c3fb5,100:e85d9e&height=160&section=header&text=AI%20Banking%20Assistant&fontSize=38&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Local%20LLM%20%2B%20RAG%20chatbot%20for%20a%20bank&descAlignY=58&descSize=15" alt="AI Banking Assistant"/>

  <img src="https://skillicons.dev/icons?i=java,spring,react,vite,maven" alt="Tech stack"/>
  <br/><br/>
  <img src="https://img.shields.io/badge/Type-Internship%20project-6c3fb5?style=flat" alt="Internship project"/>
  <img src="https://img.shields.io/badge/Code-Private-e85d9e?style=flat" alt="Code private"/>
  <img src="https://img.shields.io/badge/LLM-Llama%203.1%20(Ollama)-1a1b27?style=flat" alt="LLM"/>
</div>

> 📌 **This is a showcase repository.** The source code was built during my internship at **BIAT** (a Tunisian bank) and stays private. This page explains what I built and how it works.

## 🎯 What it is

A multilingual chatbot that helps bank customers with everyday questions. It runs **100% locally**, so no customer data leaves the bank's own servers.

- **Visitors** (not logged in) can ask general questions about the bank's products and services.
- **Logged-in customers** can check balances and recent transactions, and ask whether they are eligible for a loan.
- It answers in **French, English or Arabic**, and detects the language automatically.

## 🧠 How it works: RAG

The assistant uses **RAG (Retrieval-Augmented Generation)**. Instead of letting the AI answer from memory (where it can invent things), it first **searches** the bank's official documents for relevant passages, then asks the AI to answer **using those passages**.

```mermaid
flowchart LR
    U[👤 User question] --> F[React chat UI]
    F -->|REST /api/chat| S[Security layer<br/>rate limit · input sanitizer]
    S --> O[Orchestrator<br/>language detection · prompt building]
    O -->|1. embed question| E[Embedding model<br/>nomic-embed-text]
    E -->|2. similarity search| V[(Vector store<br/>chunked bank documents)]
    V -->|3. relevant passages| O
    O -->|customer context| D[(Customer data<br/>JPA · test data)]
    O -->|4. prompt + passages| L[LLM<br/>Llama 3.1 8B via Ollama]
    L -->|5. answer| F
```

## ✨ What I built

| Part | Details |
|---|---|
| **RAG pipeline** | Document scraper, text chunker, embeddings, and a custom vector store written in Java for semantic search |
| **LLM orchestration** | Language detection, prompt building, and combining customer data with the retrieved documents |
| **Authentication** | Login with ID number + PIN, PINs hashed with **BCrypt**, **JWT** sessions, account locked after 3 failed attempts |
| **Security** | Input sanitising against SQL injection, XSS and command injection; rate limiting (20 req/min per IP); HTTP security headers; audit logs |
| **Banking features** | Balances, last transactions, and loan eligibility based on income and credit score |
| **Frontend** | React 18 + Vite chat interface with typing indicator, session handling and auto-logout after 15 minutes |
| **Documentation** | Architecture, deployment, CI pipelines and a production-readiness checklist |

## 🛠️ Tech stack

`Java 17` · `Spring Boot 3` · `Spring Data JPA` · `JWT` · `BCrypt` · `React 18` · `Vite` · `Ollama` · `Llama 3.1 8B` · `nomic-embed-text` · `H2` · `Maven`

## 📚 What I learned

- How RAG reduces AI "hallucinations" by grounding answers in real documents
- How to run LLMs locally when data privacy is non-negotiable (banking)
- Securing an API that accepts free text written by users
- Writing documentation that a team can actually deploy from

<div align="center">
  <br/>
  <a href="https://github.com/jemaisarah"><img src="https://img.shields.io/badge/More%20projects-jemaisarah-6c3fb5?style=for-the-badge&logo=github&logoColor=white" alt="More projects"/></a>
</div>
