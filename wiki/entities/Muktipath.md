---
title: Muktipath
type: entity
created: 2026-04-08
updated: 2026-04-08
tags: [project, ai, legal-tech, bangladesh, chatbot, rag]
sources: []
---

# Muktipath

AI-powered legal chatbot for Bangladesh. Pingu's major full-stack project.

## What it does

An AI legal assistant that helps Bangladeshi users understand and navigate legal topics. Supports English and Bengali.

### Core features
- **AI chat** — conversational legal assistance (requires login)
- **Legal topics** — structured coverage: Criminal Law, Family Law, Labor Law, Property Law
- **Document embeddings** — RAG pipeline for legal document understanding
- **Article versioning** — track changes to legal articles over time
- **Chat feedback** — users can rate and give feedback on AI responses
- **Categorization** — organize legal content by topic
- **File uploads** — user document upload support
- **Generated documents** — AI-generated legal documents

### User roles
| Role | Access |
|------|--------|
| Admin | Full system management |
| Paid | Full features |
| Free | Limited access (requires login for chat) |

## Tech stack

| Component | Technology |
|-----------|-----------|
| Framework | Next.js |
| Language | TypeScript |
| Database | PostgreSQL (Neon) |
| ORM | Prisma |
| Validation | Zod |
| API layer | tRPC |
| Data fetching | TanStack Query |
| Background jobs | Inngest |
| AI | RAG (document embeddings) |

See [[Tech stack]] for full context on Pingu's tools.

## Architecture notes

- **Modular seed system**: `seed.ts` split into modular seeders — users, legal topics, articles, documents, embeddings, chat sessions, uploads, generated docs
- Being built **step by step** with structured backend and seed data
- Route protection via BetterAuth

## Seed data includes

- Users: admin, free, paid accounts
- Legal topics: Criminal, Family, Labor, Property Law
- Articles, documents, embeddings
- Chat sessions
- Uploads and generated docs
- Content in English and Bengali

## Related pages

- [[Tech stack]]
- [[About Pingu]]
