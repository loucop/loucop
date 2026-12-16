# Leonardo Andrade
Backend & AI Systems — Rio de Janeiro, Brazil · C1 English

I build production systems that solve real operational problems. Not prototypes. Not tutorials. Systems that run in the real world.

## Shipped

**CarCheck v4.0** — Fleet inspection and trip-log platform for a security operations company. In real use since Aug 2026 across a 26-vehicle fleet. Damage attribution between pickup and return inspections, append-only audit trail, installable PWA that opens offline.
`Node.js` `Express` `MariaDB` `JWT` `Bcrypt` `HTML5 Canvas` `Zod` `Cloudflare Tunnel`
342/344 tests against a real database · 307 commits

**GuardianAI FileSearch** — Fully local semantic file search. No external APIs, no cloud. Hybrid retrieval: embeddings + BM25 merged with Reciprocal Rank Fusion, cross-encoder re-ranking, confidence verdict. OCR across PDF, DOCX, XLSX, PPTX and images. Currently in staging.
`Python` `FastAPI` `ChromaDB` `SQLite FTS5` `Celery` `Tesseract` `Docker`
1,091 tests (~76% coverage) · 636,920 chunks indexed · 89.8% top-3 retrieval accuracy

**Iris** — Portable offline AI agent. Runs from an external drive on any Windows or Linux PC with nothing installed, benchmarking the host to pick the fastest backend. The model only decides; a policy engine and sandbox control what actually executes, across 45 tools.
`Python` `llama.cpp` `SQLite` `PowerShell`
2,039 tests · 8 releases

**ContaCheck** — Escrow account reconciliation for public-sector contracts. Reads ~3,600 bank statement PDFs across 5 formats, OCR at three resolutions, values accepted only when they reconcile against the bank's own printed balances. Strictly read-only.
`Python` `Tesseract`
267 tests

## In progress

**OpCheck** — Supervisor visit checklists with photo and GPS, live dashboard, form versions stored as data so they change without code changes. Pilot stage.
`Node.js` `MariaDB` `Server-Sent Events` `PWA` `GitHub Actions CI`
247 tests

## Stack

**Backend** Python · FastAPI · Node.js · Express · TypeScript · Fastify · REST
**Data** MariaDB · PostgreSQL · SQLite/FTS5 · ChromaDB
**AI** RAG · embeddings · BM25 · RRF · cross-encoders · llama.cpp · Ollama · OCR
**Security** JWT · bcrypt/scrypt · RBAC · CSRF · CSP · HMAC · AES-GCM
**Infra** Docker · Cloudflare Workers & Tunnel · Linux · Windows Server · GitHub Actions

Designed, specified and verified by me; built with AI-assisted development.

## Currently
📍 Rio de Janeiro · 🛠 Backend & AI at Cemax Serviços · 📖 ADS — UNISUAM (2023–2025)
