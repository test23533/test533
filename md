# ADR-003: Meridian RM Assistant with Accounts Specialist Architecture

* **Status:** Accepted
* **Date:** 2026-12-13
* **Organization:** Meridian Retail Bank (Digital Banking & Enterprise AI Office)
* **Governance Policy:** `MRD-AI-GOV-2026.10`
* **Deciders:** FDE Assessment Candidate, Strategic Team Panel

---

## 1. Context, Problem, Non-Goals, and Assumptions

### 1.1 Problem Statement
Meridian Retail Bank Relationship Managers (RMs) handle live customer calls covering account balances, fee-waiver standing, savings tiers, dormancy rules, recent transactions, personal loan eligibility, and general bank policy. Currently, RMs switch manually between core-banking screens and static policy documents, leading to high handle times, inconsistent guidance across RMs, and compliance exposure from quoting draft or superseded policies.

### 1.2 Functional & Governance Requirements
* Answer natural-language RM queries using live read-only core-banking records and cited bank policy.
* Operate strictly read-only and refuse any account mutation or money-movement request.
* Enforce RM-to-customer entitlement boundaries, PII masking/data minimization, input/output guardrails, and a tamper-evident end-to-end audit trail.
* Run via Docker Compose (`gateway`, `orchestrator`, `mcp`) with health, readiness, and automated smoke checks.

### 1.3 Non-Goals
* **No State Mutations:** No account opening/closing, transfers, fee waivers, or profile updates.
* **No User Interface:** Headless REST/JSON-RPC backend services only.
* **No External Vector Database or Real Core-Banking Integration:** Policy embeddings run in-memory via `fastembed` and `numpy`; core-banking state is served from an in-memory data store seeded from project fixtures.
* **No Cloud Deployment or Unbounded Agent Loops:** Single-host Docker Compose deployment with deterministic, bounded single-pass specialist execution.

### 1.4 Key Assumptions
* Upstream identity management authenticates the RM session and injects valid `Authorization` bearer credentials alongside `X-RM-Id` and `X-Correlation-Id` headers.
* Seeded customer, account, transaction, and policy fixtures remain immutable during runtime (`read-only` core-banking semantics).
* Evaluators may swap `OPENROUTER_BASE_URL` and `ORCH_LLM_MODEL` at runtime to point at deterministic test doubles; therefore, strict adherence to the Appendix A.2 prompt/tool protocol is mandatory.

---

## 2. Service Architecture & Java vs. Python Responsibilities

The system is decomposed into three containerized services communicating over an internal Docker bridge network, with only ports `8080` (`gateway`) and `8081` (`mcp`) exposed to the host:

```text
RM / Auditor Client
        │  REST + Bearer Token, X-RM-Id, X-Correlation-Id
        ▼
┌─────────────────────────────────────────────────────────────┐
│  gateway (Java 17 / Spring Boot 3.4 — :8080)                │
│  • Bearer auth (RM vs. Auditor roles) & schema validation   │
│  • Correlation ID propagation & 3000 ms deadline budget     │
│  • Response PII masking & tamper-evident SHA-256 audit log  │
└──────────────────────────────┬──────────────────────────────┘
                               │ Internal HTTP + X-Internal-Token
                               ▼
┌─────────────────────────────────────────────────────────────┐
│  orchestrator (Python 3.11 — :8090)                         │
│  • Input guardrails & intent routing (ROUTER)               │
│  • Bounded specialists (POLICY, TRANSACTION, ELIGIBILITY,   │
│    ACCOUNTS) & tool selection (TOOL_SELECT)                 │
│  • Local RAG (fastembed + numpy) & staleness enforcement    │
│  • Grounded synthesis (SYNTH) & output guardrails           │
└──────────────────────────────┬──────────────────────────────┘
                               │ JSON-RPC POST /mcp + X-Internal-Token
                               ▼
┌─────────────────────────────────────────────────────────────┐
│  mcp (Java 17 / Spring Boot 3.4 — :8081)                    │
│  • JSON-RPC 2.0 (tools/list, tools/call) & tool allowlist   │
│  • RM-to-customer entitlement check & ProfileViewed events  │
│  • Read-only in-memory banking store & field redaction      │
└─────────────────────────────────────────────────────────────┘
