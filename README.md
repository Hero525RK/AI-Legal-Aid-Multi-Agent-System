# AI-Powered Multi-Agent Legal Aid System

An accessible legal-support platform that helps individuals and small businesses understand contracts, rights, and regulatory compliance using **Retrieval-Augmented Generation (RAG)**, automated document parsing, and **specialized collaborative agents** inside a visual dashboard.

> **Disclaimer:** For informational, educational, and triage purposes only. This system does **not** provide legal advice, create an attorney-client relationship, or replace a licensed attorney.

---

## Overview

Legal help is often expensive, slow, and gated behind scattered sources and dense jargon, while traditional legal aid programs face limited real-time capacity. This project coordinates four specialized agents through an orchestrator—backed by a cited legal knowledge base and clause-level parsing—to surface risks, compliance gaps, and relevant precedents in plain language.

---

## Core Capabilities

- **Legal Information Retrieval (RAG):** Indexes statutes, regulations, and case law with jurisdiction and effective-date metadata to ground summaries in verifiable citations.
- **Document Parsing & Analysis:** Extracts parties, dates, obligations, renewal/termination terms, and risky clauses from contracts, policies, and notices.
- **Conversational Legal Assistant:** Explains concepts through empathetic, plain-language dialogue with disclaimers and escalation cues for human counsel.
- **User-Friendly Dashboard:** Consolidates risk flags, clause highlights, compliance checklists, case briefs, and next steps.

---

## Multi-Agent Architecture

```text
                        +-------------------------+
                        |  User / Web Dashboard   |
                        +------------+------------+
                                     |
                        +------------v------------+
                        |  Orchestrator / Router  |
                        +------------+------------+
         +---------------------------+---------------------------+
         |                           |                           |
+--------v--------+         +--------v--------+         +--------v--------+
| Contract        |         | Compliance      |         | Q&A RAG         |
| Reviewer Agent  |         | Checker Agent   |         | Agent           |
+--------+--------+         +--------+--------+         +--------+--------+
         |                           |                           |
         +---------------------------+---------------------------+
                                     |
                        +------------v------------+
                        |  Case Research Agent    |
                        +------------+------------+
                                     |
                        +------------v------------+
                        | Hybrid Vector DB & Docs |
                        +-------------------------+
```

| Agent | Role | Primary Output |
| :--- | :--- | :--- |
| **Contract Reviewer Agent** | Flags one-sided terms, ambiguities, missing protections, and contradictions | Risk ratings, clause summaries, redline notes |
| **Compliance Checker Agent** | Checks policies, workflows, or notices against applicable rules | Gap checklist, pass/warn/fail flags, remediation steps |
| **Q&A RAG Agent** | Answers user-specific questions from indexed legal corpora | Cited plain-language explanations |
| **Case Research Agent** | Retrieves relevant judgments and precedent summaries | Case briefs, holdings, relevance notes |

---

## Target Users

- **Individuals:** Tenants, freelancers, consumers, and employees reviewing leases, NDAs, offer letters, or notices.
- **Small & Medium Businesses (SMBs):** Founders checking vendor terms, privacy policies, and baseline compliance readiness.
- **Legal Aid Clinics (Assistive):** Intake triage, document summarization, and preliminary research support.

---

## Project Structure

```text
multi-agent-legal-aid/
├── apps/
│   ├── api/                 # Orchestrator, agent workflows, RAG pipeline
│   └── web/                 # Visual review dashboard
├── agents/
│   ├── contract_reviewer/
│   ├── compliance_checker/
│   ├── qa_rag/
│   └── case_research/
├── ingestion/               # Parsers, chunkers, metadata & vector indexers
├── evals/                   # Grounding, citation, and risk benchmarks
└── docs/                    # Architecture notes, disclaimers, schemas
```

---

## Getting Started

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd multi-agent-legal-aid
   ```
2. **Configure environment variables** (LLM provider keys, vector database URL, jurisdiction defaults) in `.env` based on `.env.example`.
3. **Ingest reference corpora** using the scripts under `ingestion/` with jurisdiction and effective-date tags.
4. **Start the API and dashboard** services from `apps/api` and `apps/web`.

---

## Guardrails, Privacy & Limitations

- **UPL & Escalation Controls:** Explicit disclaimers, scope boundaries, and prompts to consult qualified lawyers for high-stakes or contested matters.
- **Citation & Abstention:** Grounded retrieval with refusal/uncertainty behavior when authoritative sources are missing or outdated.
- **Data Protection:** Support PII redaction, encryption in transit/at rest, and tenant isolation before handling real client documents.

---

## Roadmap

- [ ] Clause-aware document ingestion and metadata tagging
- [ ] Hybrid RAG retrieval with jurisdiction/date filtering
- [ ] Structured JSON handoffs across all four agents
- [ ] Interactive dashboard with clause-level risk highlights
- [ ] Citation-grounding, refusal, and escalation evaluation suite
