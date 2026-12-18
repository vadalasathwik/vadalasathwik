# Hi, I'm Sathwik Vadala

### Generative AI & Agentic AI Engineer | Full-Stack Software Engineering

Hyderabad, India · [LinkedIn](https://www.linkedin.com/in/sathwikvadala/) · [Portfolio](https://sathwik-portfolio-xi.vercel.app/) · [Email](mailto:sathwik.vdl@gmail.com)

I build AI-powered applications that combine LLMs, retrieval-augmented generation (RAG), controlled agent workflows and full-stack engineering. My focus is on translating AI capabilities into usable products with structured outputs, source-grounded answers, deterministic business rules and explicit human control over consequential actions.

## What I build

- **Agentic AI:** LangGraph workflows, tool registries, permission-scoped execution and bounded retrieval.
- **Document intelligence:** document parsing, embeddings, vector search, citation validation and schema-validated LLM extraction.
- **Applied AI:** career intelligence, multilingual speech recognition, document scrutiny and personal-finance assistants.
- **Full-stack systems:** authenticated APIs, relational databases, responsive web applications, local-first persistence and automated regression testing.

## Featured projects

### [DocuMind AI](https://github.com/vadalasathwik/documind-ai) — Agentic RAG & Local AI

*Private repository · local-development project*

A local-first assistant platform with general chat, document intelligence and a synthetic-only medical document review workspace. Finance is a preview.

- Designed a LangGraph document workflow with intent routing, retrieval planning, bounded tool execution, evidence assessment and citation validation.
- Integrated Ollama, local embeddings and PostgreSQL/pgvector for selected-document retrieval.
- Implemented assistant-specific tool permissions, execution budgets and owner-scoped data access.
- Built synthetic medical evidence review and deterministic laboratory history, with a document-scoped RAG implementation.

**Architecture:** Next.js → FastAPI → assistant registry / LangGraph → permission-scoped retrieval → pgvector + Ollama → evidence-backed response.

**Stack:** Python, FastAPI, Pydantic, LangGraph, Ollama, PostgreSQL, pgvector, SQLite, Next.js, TypeScript.

Medical features are a synthetic-data demonstration only, not a clinically validated system; live Medical Ask AI acceptance remains outstanding.

### [Dhruva AI (ధృవ AI)](https://github.com/vadalasathwik/dhruva-ai) — Human-in-the-loop Document Intelligence

A Telugu-first prototype for preliminary scrutiny of electricity consumer name-transfer applications.

- Uses Gemini to classify uploaded documents and extract structured evidence validated with Zod.
- Applies deterministic checks to service numbers, names, addresses and required documents.
- Supports officer corrections and human decisions, with database-enforced approval checks, officer-scoped access and activity history.
- Uses authenticated, server-side access to private document storage.

**Architecture:** Next.js → private Supabase Storage → Gemini extraction → deterministic validation → officer review → PostgreSQL decision record.

**Stack:** Next.js, TypeScript, Google Gemini, Zod, Supabase Auth, PostgreSQL, Row Level Security.

Demonstration only; not an official government service or automated ownership/eligibility determination.

### [AI Career Copilot](https://github.com/vadalasathwik/ai-career-copilot) — Resume Intelligence & Job Matching

A career workspace for resume analysis, job matching and application tracking.

- Parses PDF and DOCX resumes and extracts skills.
- Uses Gemini with structured output validation for resume and job-description analysis.
- Implements deterministic local job matching with skill and experience alignment, plus curated learning recommendations.
- Persists resumes, analysis reports, matches and application records with Prisma/PostgreSQL; supports credential and Google OAuth login.

**Architecture:** Next.js App Router → service layer → Gemini / local scoring engine → Prisma → PostgreSQL.

**Stack:** Next.js, React, TypeScript, Google Gemini, Zod, Auth.js, Prisma, PostgreSQL.

### [SpendTrack AI](https://github.com/vadalasathwik/SpendTrack-AI) — Local-first Personal Finance PWA

An installable finance workspace with offline expense, income, bill, savings and investment tracking.

- Provides device-local CFO workflows with explicit user confirmation before creating financial records.
- Supports Gemini-assisted receipt extraction when connectivity and the provider are available.
- Uses owner-scoped IndexedDB persistence, OPFS attachment storage with fallback, and AES-GCM encryption for supported vault data.

**Architecture:** React PWA → local CFO and financial repositories → IndexedDB / OPFS; Express provides OAuth and optional AI integration.

**Stack:** React, TypeScript, Vite, Express, IndexedDB, Web Crypto, Gemini, Playwright.

[Application](https://spend-track-ai-five.vercel.app/) · Device-local records do not automatically sync across devices.

### [SpeechFlow AI](https://github.com/vadalasathwik/speechflow-ai) — Multilingual Speech-to-Text

A speech-recognition application for English, Hindi and mixed Hindi-English audio, supporting file uploads and buffered near-real-time transcription.

- Streams microphone PCM through WebSockets and uses Faster-Whisper for recognition.
- Uses overlapping transcription windows for provisional text and a final full-session transcription.
- Persists finalized transcript text and metadata in PostgreSQL with session-scoped access and CSRF protections.

**Architecture:** Next.js audio capture → WebSocket / HTTP → FastAPI → Faster-Whisper → PostgreSQL transcript history.

**Stack:** Python, FastAPI, Faster-Whisper, WebSockets, Next.js, SQLAlchemy, Alembic, PostgreSQL, Docker.

## Technical toolkit

| Area | Technologies and practices |
| --- | --- |
| Languages | Python, TypeScript, JavaScript, SQL |
| Generative & Agentic AI | Google Gemini, Ollama, LangGraph, RAG, embeddings, tool registries, structured outputs |
| Data | PostgreSQL, pgvector, SQLite, Prisma, SQLAlchemy, Alembic, IndexedDB |
| Backend | FastAPI, Pydantic, REST APIs, WebSockets, Node.js, Express |
| Frontend | React, Next.js, Vite, Tailwind CSS, PWAs |
| Security & quality | OAuth, JWT, RLS, owner-scoped access, Zod validation, pytest, Playwright |
| Delivery | Git, GitHub, Docker, Vercel, Supabase |

## Additional work

- [CareerCopilot AI — frontend](https://github.com/vadalasathwik/careercopilot-ai-frontend) / [backend](https://github.com/vadalasathwik/careercopilot-ai-backend): a separate Next.js and FastAPI implementation of a Gemini-powered resume and JD analysis workspace.
- [Resume Analyzer](https://github.com/vadalasathwik/resume-analyzer-backend): Python resume parsing, skill extraction and keyword-based candidate scoring.
- [Engineering Portfolio](https://github.com/vadalasathwik/sathwik-portfolio): Next.js portfolio with project case studies and Playwright checks.

## Let's connect

I'm interested in opportunities involving Generative AI, Agentic AI, Python backend engineering and intelligent full-stack products.

[LinkedIn](https://www.linkedin.com/in/sathwikvadala/) · [GitHub](https://github.com/vadalasathwik) · [Email](mailto:sathwik.vdl@gmail.com)
