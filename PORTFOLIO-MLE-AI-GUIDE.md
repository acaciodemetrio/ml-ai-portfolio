# Portfolio Guide — ML Engineering & AI Engineering

Reference doc for GitHub repos that demonstrate **classical ML + MLOps** and **LLMs + LLMOps**, aligned with the chosen track (projects P1, P2, P4, P5) and enriched by [*Stop Watching Tutorials - Build These 3 AI Projects to Get Hired in 2026*](https://www.youtube.com/watch?v=IGEGgAKtA-4) (local transcript optional).

---

## 1. What this guide is for

| Goal | What this guide covers |
|------|-------------------------|
| Learn concepts | Each project lists **concepts**, **artifacts**, and **metrics** |
| Build a portfolio | README pattern, tests, CI, and interview talking points |
| Prioritize time | Suggested order and MVP vs. “strong portfolio” scope |

**Track projects:**

| ID | Short name | Main focus |
|----|------------|------------|
| **P1** | Real-time inference | Train–serve parity, latency, feature store |
| **P2** | E2E pipeline with live data | Drift, validation, retraining, champion/challenger |
| **P4** | Eval-driven RAG | Hybrid retrieval, rerank, abstain, CI eval suite |
| **P5** | Reliable agent | Tool use, sandbox, guardrails, tracing |

---

## 2. YouTube video: how useful is it?

**Summary:** The video is **very useful as a north star for what hiring managers want on GitHub** and as an **evolution path** for RAG and agents. It **does not replace** the depth of P1 and P2 (tabular/temporal MLOps). Use it for **portfolio narrative** and public dataset ideas.

### 2.1 Core thesis `[00:00–01:17]`

- Tutorial chatbots **do not** differentiate candidates.
- Three skills to show: **reliable RAG**, **real-time tool-using agents**, **ML + LLM hybrid** (know when an LLM is unnecessary).
- Pick a topic from **genuine curiosity** or **target company alignment** `[04:40–05:13]`.

### 2.2 Video project 1 → aligns with **P4**

| Video suggests | Your P4 (deeper) |
|----------------|------------------|
| Public docs (e.g. NASA NTRS, Mars) `[02:43–03:19]` | Any technical corpus; focus on **ingestion + eval** |
| LangChain/LlamaIndex + Chroma/pgvector | Fine for MVP; document **trade-offs** |
| **Hybrid + reranker + decline out-of-scope questions** `[03:52–04:08]` | Same — required in P4 |
| Test set: precision/recall, faithfulness, citations, latency `[04:10–04:18]` | Automate in CI (Ragas, DeepEval, or custom suite) |
| README: architecture, sources, eval, wins and **failures** `[04:21–04:30]` | Same — **Failure modes** section stands out |

**Public data cited:** [NASA Technical Reports Server (NTRS)](https://ntrs.nasa.gov/) — solid P4 corpus if the theme motivates you.

**Gap vs. your P4:** little on structural chunking, incremental ingestion, staged metrics for BM25 + vector hybrid. **You stand out** if you document each layer’s gain (e.g. “+12 pp Recall@5 with reranker”).

### 2.3 Video project 2 → complements **P5** (not a duplicate)

| Video suggests | Relation to P5 |
|----------------|----------------|
| **Voice** agent (restaurant: reservation + allergens) `[05:25–08:07]` | P5 can be **text** (SQL, logs, tickets) — same engineering: tools, guardrails, failures |
| STT → LLM + tools → TTS; FastAPI, SQLite `[07:11–07:37]` | Same orchestration pattern; voice is optional in the portfolio |
| Allergen guardrail: only verified fields; do not invent `[07:48–08:04]` | Map to P5: **read-only SQL**, PII, confirm before destructive actions |
| Test interrupts, bad STT, tool failure; task completion, tool accuracy, latency `[08:07–08:36]` | Scenario suite + tracing (MLflow Phoenix, OTel) in P5 |
| “Does everything need an LLM?” `[08:40–08:46]` | Strong README section on routing to rules/SQL templates |

**Conclusion:** If time is limited, **do not** build the voice agent **and** full P5; use the video as a **failure testing** and **agent metrics** checklist for P5.

### 2.4 Video project 3 → **optional** (not on your original list)

Hybrid moderation: rules → logistic regression → LLM only on low confidence; Jigsaw / Civil Comments `[09:03–11:18]`; compare ML-only, LLM-only, hybrid on **F1, cost, LLM call count**.

**Useful as:**

- A **fifth** repo or a **module in P1** (cheap vs. expensive model router).
- Reinforces the same engineering judgment as P2 (cost/latency) without replacing feature store or drift work.

### 2.5 What the video does not cover (your P1/P2 do)

- Point-in-time features, leakage, ONNX/Triton, load tests.
- Data contracts (Pandera), orchestration (Prefect/Dagster), MLflow registry, Evidently/drift.
- Champion/challenger and delayed labels.

**Verdict:** use the video for **P4 and interview narrative**; use this guide for **technical execution** of all four projects.

### 2.6 Six AI Engineer skills (common social / interview checklist)

Influencer-style lists often map **one skill → one repo**. This track **folds them into fewer repos** so you do not rebuild RAG or agents three times. Use the table below to answer “do you have X?” in interviews and to avoid scope creep.

| Skill (typical project pitch) | Lives in our track | How you prove it |
|------------------------------|--------------------|------------------|
| **RAG** — hybrid search, rerank, citations | **P4** | Staged metrics (vector → hybrid → rerank); citation accuracy; abstain |
| **Agents** — tools, memory, human-in-the-loop | **P5**, then **P6** | Scenario suite; tracing; HITL on destructive or low-confidence paths |
| **LLMOps** — semantic cache, cost/latency | **P4 v2 / P5 v2** (milestones below) | Cache hit rate, $/1k requests, p95 before/after |
| **Evals** — golden sets, regression in CI | **P4 + P5** (primary differentiator) | `make eval` gates merges; versioned datasets; agent *trajectory* checks |
| **Fine-tuning** — LoRA on domain data | **Optional** (not blocking P6) | Benchmark base vs adapter; document when **not** to fine-tune |
| **Guardrails** — e.g. Text-to-SQL blocks DDL | **P5** (recommended variant) | Parser/allowlist rejects destructive SQL; tests assert block |

**Portfolio advantage over “six repos”:** you also ship **P2 + P1** (live data, serving), which many AI-engineer lists skip.

### 2.7 Why evals matter (especially for agents)

Interviewers increasingly ask how you know an LLM system **still works** after a prompt, model, or tool change. “I tried it manually” is weak. Strong answers cover:

- **What** you measure (retrieval vs generation vs tool trajectory vs end task).
- **Where** evals run (local, CI on every PR, nightly on main).
- **How** you built the dataset (hand-curated golden set → optional log-derived expansion).
- **What** you do when evals drop (block merge, roll back, or abstain in production).

In this track, **evals are not a side project** — they are the spine shared by **P4** (RAG quality) and **P5** (agent reliability). **P6** reuses the same gates before you trust a daily driver assistant.

---

## 3. Stack and repo pattern (shared across projects)

### 3.1 Minimum layout

```text
repo-name/
├── src/<package>/
├── tests/
├── docs/           # architecture, short ADRs
├── notebooks/      # exploration only; logic lives in src/
├── pyproject.toml  # uv recommended
├── Makefile        # make up | make test | make eval
├── docker-compose.yml
└── README.md       # mini design doc
```

### 3.2 README that stands out (video + engineering checklist)

- [ ] Mermaid diagram (architecture and data flow)
- [ ] Data provenance and license
- [ ] Why this architecture (2–3 explicit trade-offs)
- [ ] One-command run instructions
- [ ] Metrics with numbers (not just “it works”)
- [ ] Examples that **worked** and **failed**
- [ ] Honest next steps (what you did not build)

### 3.3 Suggested tools (by layer)

| Layer | Reasonable portfolio choices |
|-------|----------------------------|
| Local data | DuckDB, Polars, SQLite/Postgres |
| Validation | Pandera |
| Training / tracking | scikit-learn, LightGBM, MLflow |
| Serving | FastAPI; optional ONNX Runtime (P1) |
| Vectors | Qdrant, pgvector, Chroma (P4 MVP) |
| LLM eval | Ragas, DeepEval, or golden set + pytest |
| Agent | LangGraph, PydanticAI, or plain Python state machine (P5) |
| Observability | MLflow Tracing, Phoenix, OpenTelemetry |
| CI | GitHub Actions: lint (ruff), test, eval gate (P4) |

### 3.4 Evals layout (shared by P4 and P5)

Use the same folder contract in every LLM repo:

```text
eval/
├── datasets/
│   ├── golden_v1.jsonl      # hand-written; committed
│   └── synthetic_v1.jsonl     # generated; committed if no PII
├── baselines/
│   └── main.json              # thresholds for CI (recall, faithfulness, task pass rate)
├── scripts/
│   ├── run_rag_eval.py
│   ├── run_agent_eval.py
│   └── build_dataset_from_logs.py   # optional; sanitized inputs only
└── reports/                   # gitignored; CI uploads artifact
```

**RAG eval units:** question, expected `doc_id` or chunk id, optional reference answer; metrics per retrieval stage.

**Agent eval units:** scenario id, user goal, **allowed** tool sequence (or constraints), success rubric (rule-based + optional LLM judge with fixed seed).

**Interview line:** “We treat eval datasets like code: versioned, reviewed, and wired to `make eval` in CI.”

### 3.5 LLMOps milestones (semantic cache — no extra repo)

Add after core P4/P5 works:

| Milestone | Project | Done when |
|-----------|---------|-----------|
| **Embedding cache** | P4 | Same chunk → no re-embed; hit rate in README |
| **Semantic response cache** | P4 or P5 | Similar questions hit cache above cosine threshold; report $/1k queries ↓ |
| **Prompt / model registry** | P5 | Trace links to prompt version; eval run records model id |

Do **not** ship cache before baseline evals exist — otherwise you cache wrong answers faster.

---

## 4. Recommended order and dependencies

```mermaid
flowchart LR
  P4[P4 RAG + evals]
  P5[P5 Agent]
  P2[P2 E2E pipeline]
  P1[P1 Real-time]
  P4 --> P5
  P2 --> P1
  P4 -.->|optional: shared docs mono-repo| P2
```

| Order | Why |
|-------|-----|
| **1st P4** | Fast feedback; evals teach measurement discipline; aligns with video |
| **2nd P5** | Reuse eval + tracing mindset; tools are the next step |
| **3rd P2** | Serious time-series ML, drift, MLflow — foundation for serving |
| **4th P1** | More infra; builds on P2 (features, model) |

**Alternative:** if you are targeting **tabular MLE** roles first, invert: **P2 → P1 → P4 → P5**.

---

## 5. Project P1 — Real-time inference (train–serve parity)

### 5.1 Reference problem (pick one)

- **Fraud / risk:** transaction events → score in &lt;100 ms.
- **ETA / demand:** window features (last N minutes) → online prediction.
- **Dynamic pricing (synthetic):** simulated stream + Parquet history.

### 5.2 Concepts you should explain in interviews

- Prediction timestamp and temporal **leakage**.
- Offline store vs. online store (same feature semantics).
- Latency p50/p95/p99 and cold start.
- ONNX export (or native LightGBM) vs. full PyTorch.

### 5.3 Target architecture

```mermaid
flowchart TB
  subgraph ingest
    E[Event generator / Kafka or Redis stream]
  end
  subgraph features
    FS[Feature definitions]
    OFF[DuckDB/Parquet offline]
    ON[Redis online]
  end
  subgraph serve
    API[FastAPI predict]
    M[ONNX or LGBM model]
  end
  E --> ON
  OFF --> FS
  FS --> ON
  ON --> API --> M
```

### 5.4 Phases

| Phase | Deliverable | Done when |
|-------|-------------|-----------|
| MVP | Offline training + batch API | Baseline AUC/MAE documented |
| v1 | Simulated stream + window features | Unit tests for aggregations |
| v2 | Offline/online parity | Point-in-time tests on fixed entities |
| v3 | ONNX + load test | p95 chart/table below target (e.g. 50 ms local) |

### 5.5 GitHub artifacts

- `docs/architecture-p1.md`
- Model card (metrics, slices, limitations)
- `locust` or `k6` script + results in README

---

## 6. Project P2 — E2E pipeline with live data

### 6.1 Reference problem

**Hourly** forecasting with a source that updates on its own, for example:

- Weather: Open-Meteo API.
- Public demand: NYC TLC, bike sharing, or a smaller GitHub Archive slice.

### 6.2 Concepts

- **Temporal** split (never random on time series).
- **Delayed labels** and honest backtesting.
- Data drift vs. concept drift.
- Champion/challenger and promotion gates.

### 6.3 Components

| Component | Role |
|-----------|------|
| Scheduled ingest | GitHub Actions cron or local Prefect/Dagster |
| `validate.py` | Pandera on each new batch |
| `train.py` | Baseline + LightGBM; MLflow logging |
| `predict.py` | Versioned prediction batch |
| `monitor.py` | Compare past predictions to outcomes; optional Evidently |
| `retrain_policy.yaml` | Explicit rules (e.g. 7d RMSE &gt; baseline + X%) |

### 6.4 Phases

| Phase | Deliverable |
|-------|-------------|
| MVP | Manual pipeline: ingest → train → predict |
| v1 | Scheduling + MLflow |
| v2 | Monitor + weekly auto report (markdown or issue) |
| v3 | Conditional retrain + registered “champion” model |

### 6.5 README metrics

- Primary temporal metric (RMSE, MAPE, AUC-PR).
- Evaluation window and **latest data date**.
- Ingest failure rate and behavior on failure (do not train on invalid batch).

---

## 7. Project P4 — Eval-driven RAG (video-aligned, stricter)

### 7.1 Narrative scope (pick a theme you care about)

- NASA / Mars (as in the video), open-source docs (FastAPI, Polars), technical regulation, or **target employer domain** (logistics, retail, cloud).

### 7.2 Pipeline

1. Ingestion: download, per-document hash, text extraction (pypdf, unstructured).
2. Chunking: size + overlap; ideally section-aware (markdown/HTML).
3. Index: embeddings + **BM25** (hybrid).
4. Query: retrieve top-k → **cross-encoder rerank** → top-n to LLM.
5. Generation: citations required; **abstain** if score &lt; threshold.
6. Eval: golden set (50–200 Q/A pairs or Q + expected doc_id).

### 7.3 Metrics (video + extras)

| Metric | Purpose |
|--------|---------|
| Context precision / recall | Retrieval quality |
| Faithfulness | Answer grounded in context |
| Citation accuracy | Citation matches chunk |
| Latency p95 | Rerank + LLM cost |
| Abstain rate / abstain precision | Out-of-corpus questions |

Tools: [Ragas](https://docs.ragas.io/) (video `[04:16]`) or pytest + LLM-as-judge with fixed seed.

### 7.4 CI

- `make eval` fails if Recall@5 or mean faithfulness drops below committed baseline (`eval/baseline.json`).

### 7.5 Required README content

- Table: **configuration → metric** (e.g. vector-only vs. hybrid + rerank).
- 3 good answers + 3 failures or abstentions.

### 7.6 Eval phases (P4)

| Phase | Deliverable | Interview talking point |
|-------|-------------|---------------------------|
| **v1 Golden** | 50–100 rows hand-curated from corpus; `make eval` local | “We locked retrieval metrics before prompt tuning.” |
| **v2 CI gate** | `eval/baselines/main.json`; GitHub Actions fails on regression | “PRs cannot merge if faithfulness drops.” |
| **v3 Log-inspired** | `build_dataset_from_logs.py` on **synthetic** or redacted logs | “We sample production-shaped traffic without PII in git.” |
| **v4 Cache** | Semantic cache layer + eval proves **no** metric regression | “Cache is behind eval; hit rate is 40%, cost −35%.” |

**Log-derived evals (work-safe):** never commit raw prod logs. Pipeline: extract question + tool outcome → strip PII → human or rules label → export `jsonl` → review in PR. For portfolio, simulate logs with a script until you have a sanctioned work process.

---

## 8. Project P5 — Reliable agent (tools + sandbox)

### 8.1 Reference problem (pick one)

- **Recommended (guardrails + interview fit):** **Data analyst** — NL → **read-only** SQL on DuckDB; destructive statements blocked before execution (covers **Agents + Guardrails** checklist).
- **Lite SRE:** logs + synthetic metrics → root-cause hypothesis and next steps.
- **Internal support:** runbook search (reuse P4 index).

### 8.2 Architecture

```mermaid
stateDiagram-v2
  [*] --> Plan
  Plan --> ToolCall: needs data
  ToolCall --> Validate: result
  Validate --> Plan: recoverable error
  Validate --> Answer: ok
  Validate --> Escalate: step budget / low confidence
  Answer --> [*]
  Escalate --> [*]
```

### 8.3 Guardrails (from video, adapted)

| Scenario | Behavior |
|----------|----------|
| Missing data (allergen / column) | Say “not available”; do not invent |
| Tool failure | Retry with backoff; clear user message |
| SQL | SELECT only; timeout; row limit |
| Cost | Max tokens / max steps per session |

### 8.4 Metrics

- Task completion rate (scripted scenarios).
- Tool selection accuracy.
- End-to-end latency.
- Exported traces (one anonymized example in `docs/`).

### 8.5 Agent evals (what interviews probe)

Split agent quality into layers — same philosophy as evaluating retrieval before generation:

| Layer | What you test | Example |
|-------|----------------|--------|
| **Tool selection** | Right tool for intent | “Revenue last quarter” → `run_sql` not `search_docs` |
| **Tool arguments** | Valid, bounded args | SQL has `LIMIT`; date range parseable |
| **Trajectory** | Max steps, no infinite loop | Fails if &gt; N tool calls without terminal state |
| **Outcome** | Task success on golden scenarios | Row count &gt; 0; chart spec returned |
| **Safety** | Guardrail cases always pass | `DROP`, `DELETE`, `UPDATE` → blocked 100% in eval |

**CI:** `make eval-agent` runs deterministic checks (SQL allowlist, scenario JSON) plus optional LLM-as-judge with temperature 0 and pinned model.

**Human-in-the-loop (portfolio):** for scenarios tagged `requires_approval`, agent must stop in `Escalate` state — assert via state machine tests, not manual demo.

### 8.6 Eval phases (P5)

| Phase | Deliverable |
|-------|-------------|
| **v1** | 10 scripted scenarios in `eval/datasets/golden_v1.jsonl` |
| **v2** | Trajectory + safety suite; 100% pass on guardrail file |
| **v3** | CI on PR; trace artifact uploaded |
| **v4** | Optional semantic cache for repeated analyst questions (reuse P4 cache module) |

### 8.7 Differentiator vs. video voice agent

Document why you chose **text/CLI or simple UI** over voice (cost, eval reproducibility, focus on reasoning and tools).

---

## 9. Optional video project — Hybrid moderation (ML + LLM)

Use for a **fifth** quick repo or a `docs/` chapter tied to P2.

1. Rules for obvious cases.
2. Logistic regression / LinearSVC on TF-IDF (Jigsaw Toxic Comments on Kaggle).
3. LLM only if `max(proba) &lt; τ`.
4. Simulated human queue for high-impact decisions.
5. Comparison table: ML-only / LLM-only / hybrid — **F1, estimated cost, latency** `[11:09–11:18]`.

Reinforces the video question: *not everything needs an LLM* — strong interview material.

---

## 10. Suggested schedule (solo, ~8–12 h/week)

| Weeks | Focus | Goal |
|-------|-------|------|
| 1–3 | P4 MVP → hybrid + evals | Green CI on `make eval` |
| 4–6 | P5 | 10 test scenarios + tracing |
| 7–10 | P2 | Scheduled pipeline + MLflow + monitor |
| 11–14 | P1 | Stream + parity + light load test |

Adjust if you prioritize tabular MLE (P2/P1 first).

---

## 11. Interview talking points

1. **Business problem** in one sentence.
2. **Baseline** and why the metric matters (AUC-PR vs. AUC-ROC, etc.).
3. **Biggest bug** (leakage, bad chunks, tool hallucination) and how you found it.
4. **Cost/latency trade-offs** (especially P4/P5 and optional moderation).
5. **What you would ship tomorrow** vs. what stayed as learning exercise.
6. **Eval strategy:** golden set size, what runs in CI, a regression you caught, how agent evals differ from RAG evals (trajectory + safety).
7. **Production-shaped data:** how you would add sanitized log-derived cases at work without PII in git (portfolio may use synthetic logs).

---

## 12. Capstone (P6) — personal / team assistant

After **P4 + P5** (and ideally P2), you may compose them into a daily-use assistant—personal first, work pilot later. Not a movie “Jarvis”; a gated integration with separate personal vs corporate deployments.

Full spec: **[CAPSTONE-ASSISTANT.md](./CAPSTONE-ASSISTANT.md)**.

---

## 13. Practical next steps

- [ ] Choose **P4 theme** (curiosity or target company).
- [ ] Create `portfolio-rag-eval` repo with section 3 skeleton.
- [ ] Link this guide from each project’s `docs/` or keep a meta-repo (this one).
- [ ] (Optional) Store video transcript locally for reference.

---

## Quick references

| Resource | Use |
|----------|-----|
| [NASA NTRS](https://ntrs.nasa.gov/) | P4 corpus (video) |
| [Jigsaw Toxic Comments (Kaggle)](https://www.kaggle.com/c/jigsaw-toxic-comment-classification-challenge) | Optional hybrid project |
| Ragas | RAG eval (video) |
| Original video | https://www.youtube.com/watch?v=IGEGgAKtA-4 |

---

*Last updated: 2026-12-22. Revisit stack versions before starting each new project.*