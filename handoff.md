# Torino Student Assistant — Handoff

> Single source of truth for progress and decisions. **Every PR updates this file** (status, decisions, log).

## 1. What this is

A website + API that helps new international students settle in Turin (permesso di soggiorno, codice fiscale, housing, transport, health, banking, universities).
Users ask questions in a chat; answers come from curated, cited documents via RAG.

## 2. Team

| Person | GitHub | Focus |
|---|---|---|
| Amir | @aexomir | TBD |
| Negar | @negarHosseinAliPour | TBD |

### Workstreams (assign owners together)

| Workstream | Scope | Owner |
|---|---|---|
| Frontend | Next.js chat UI | TBD |
| API | FastAPI, Bedrock calls | TBD |
| RAG & content | Source docs in `content/`, answer quality | TBD |
| Infra & CI/CD | Terraform, GitHub Actions, AWS | TBD |

## 3. Current status

**Phase:** 0, planning. No code yet.

## 4. Decisions

Add new rows at the bottom. Never delete a row; if a decision changes, add a new row that replaces the old one (say so in "Notes").

| # | Date | Decision | Why | Notes |
|---|---|---|---|---|
| D1 | 2026-12-08 | Product = website + separate REST API | Portfolio shows both frontend and backend skills | |
| D2 | 2026-12-08 | Frontend: **Next.js (TypeScript)** | Popular, SSR, good DX | |
| D3 | 2026-12-08 | Backend: **Python FastAPI** | Python is the native RAG/AI ecosystem | |
| D4 | 2026-12-08 | Both apps ship as **Docker** images | Same image runs locally and on AWS | |
| D5 | 2026-12-08 | Hosting: **AWS ECS Fargate**, images in **ECR** | Industry-standard container hosting | |
| D6 | 2026-12-08 | RAG: **Amazon Bedrock Knowledge Bases** with an LLM hosted on Bedrock | Managed ingest + retrieval, stays inside AWS | |
| D7 | 2026-12-08 | Vector store: **Amazon S3 Vectors** | Simple, pay-per-use | |
| D8 | 2026-12-08 | Infra as code: **Terraform** | Reviewable, reproducible | |
| D9 | 2026-12-08 | CI/CD: **GitHub Actions** | Lives next to the code | |
| D10 | 2026-12-08 | Git flow: **trunk-based**, feature branch → PR → other person reviews → merge to `main` → auto-deploy | Simple for two people, every change reviewed | |
| D11 | 2026-12-08 | MVP scope: **RAG chat only** | Ship the core value first | |
| D12 | 2026-12-08 | Source docs live in the repo under `content/` | Content changes are reviewed in PRs like code | |
| D13 | 2026-12-29 | Public traffic enters through an **Application Load Balancer** (HTTPS) | Single public entry point | |
| D14 | 2026-12-29 | FastAPI is **private**; only the Next.js server calls it | Harder to abuse, protects Bedrock spend | Refines D1 |

## 5. Architecture

```mermaid
flowchart TB
    student(["Student"])
    dev(["Amir & Negar"])

    subgraph GH["GitHub"]
        repo[("Repo")]
        gha["GitHub Actions<br/>test · build · deploy"]
        tf["Terraform<br/>creates AWS resources"]
    end

    subgraph AWS["AWS"]
        alb["Load balancer<br/>(HTTPS)"]
        ecr[("ECR")]
        subgraph ECS["ECS Fargate"]
            web["Next.js<br/>(Docker)"]
            api["FastAPI<br/>(Docker, private)"]
        end
        subgraph RAG["Bedrock RAG"]
            kb["Knowledge Base"]
            llm["LLM<br/>(Bedrock)"]
            docs[("S3 docs")]
            vec[("S3 Vectors")]
        end
    end

    dev -- "PR / merge" --> repo --> gha
    gha -- "runs" --> tf
    tf -- "creates" --> AWS
    gha -- "Docker images" --> ecr --> ECS
    gha -- "content/ + sync" --> docs --> kb
    kb <--> vec

    student --> alb --> web --> api
    api -- "question" --> kb
    kb -- "chunks" --> llm
    llm -- "answer + sources" --> api
```

## 6. Open questions

- Which Bedrock model?

## 7. Progress log

Newest first. One entry per PR or work session: date, who, what changed, links.

| Date | Who | What |
|---|---|---|
| 2026-12-29 | Negar | Reviewed architecture: added load balancer, made API private (D13, D14), clarified Terraform in the diagram, added open question on the Bedrock model. |
| 2026-12-08 | Amir | Added README.md and Python .gitignore. |
| 2026-12-08 | Amir | Project kicked off. Stack and architecture decided (D1–D12). Created this handoff. |

## 8. How to update this file

- Every PR that changes code, infra, content structure or a decision **must** update this file in the same PR.
- New decision → add a row to §4. Changed decision → add a new row that replaces the old one.
- Finished something → update §3 and add a row to §7.
- New unknown → add it to §6; when resolved, record the decision in §4.
- Changed architecture → update the diagram in §5 in the same PR.
