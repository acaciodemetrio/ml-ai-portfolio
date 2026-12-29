# Learning resources — portfolio track (P4 → P5 → P2 → P1)

Curated **complementary material** for each project. Use alongside [PORTFOLIO-MLE-AI-GUIDE.md](./PORTFOLIO-MLE-AI-GUIDE.md). Each implementation repo can copy the relevant section into its own `docs/reading-list.md` as you start that project.

**Legend:** 📘 book · 📄 paper/article · 🎓 course/tutorial · 📚 official docs · 🔧 hands-on

---

## Cross-cutting (all projects)

| Resource | Why it matters |
|----------|----------------|
| 📘 [*Designing Machine Learning Systems*](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/) — Chip Huyen | ML lifecycle, deployment, monitoring, data distribution — backbone for P1/P2 |
| 📘 [*Machine Learning Design Patterns*](https://www.oreilly.com/library/view/machine-learning-design/9781098115777/) — Lakshmanan, Robinson, Munn | Serving, retraining, workflows — maps directly to portfolio patterns |
| 🎓 [Made With ML](https://madewithml.com/) — Goku Mohandas | End-to-end MLOps in code; good mental model before you customize |
| 📄 [Rules of Machine Learning](https://developers.google.com/machine-learning/guides/rules-of-ml) — Google | Baselines, leakage, iteration discipline |
| 📚 [MLOps maturity / ML test score ideas](https://ml-ops.org/) | Vocabulary for READMEs and interviews |
| 📄 Eugene Yan — [eugeneyan.com](https://eugeneyan.com/) (esp. RAG, evals, production ML essays) | Practical engineering write-ups |

---

## Evals (cross-cutting — RAG & agents; interview-heavy)

| Resource | Focus |
|----------|--------|
| 📄 [hamel.dev](https://hamel.dev/blog/posts/evals/) — evals for AI products | Golden sets, CI, what *not* to measure |
| 📄 Shreya Shankar — [agent evaluation essays](https://www.sh-reya.com/) | Trajectory evals, production discipline |
| 📚 [DeepEval](https://docs.confident-ai.com/) | pytest-style LLM metrics (compare to Ragas) |
| 📚 [Ragas](https://docs.ragas.io/) | RAG-focused faithfulness / context metrics |
| 📄 [OpenAI — evals guide](https://platform.openai.com/docs/guides/evals) | Dataset design vocabulary |
| 📄 [Anthropic — evaluating AI systems](https://www.anthropic.com/research) (browse eval-related posts) | Safety + capability framing |
| 🔧 [Phoenix evals](https://docs.arize.com/phoenix) | Trace-linked eval experiments |

**Practice:** maintain one **sanitized** `eval/README.md` in P4 and P5 explaining dataset provenance (hand-written vs synthetic vs log-inspired). Interviewers ask this often.

**Optional fine-tuning (not required for track):** 📚 [Hugging Face PEFT / LoRA](https://huggingface.co/docs/peft) — only if you add optional LoRA milestone.

**Semantic cache:** 📚 [GPTCache](https://github.com/zilliztech/GPTCache) or a minimal cosine-sim cache you own — measure hit rate and eval non-regression.

---

## P4 — Eval-driven RAG

### Core concepts

| Resource | Focus |
|----------|--------|
| 📄 [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401) — Lewis et al. | Original RAG framing |
| 📄 [Precise Zero-Shot Dense Retrieval without Relevance Labels](https://arxiv.org/abs/2212.10496) — HyDE / follow-on retrieval ideas | When naive embeddings fail |
| 📚 [Anthropic — Contextual retrieval](https://www.anthropic.com/news/contextual-retrieval) | Chunk + contextual prefix pattern |
| 📚 [LlamaIndex — Evaluation](https://docs.llamaindex.ai/en/stable/optimizing/evaluating/evaluating/) | Retrieval/generation eval concepts |
| 📚 [Ragas documentation](https://docs.ragas.io/) | Faithfulness, context precision/recall (aligned with portfolio video) |

### Search & ranking

| Resource | Focus |
|----------|--------|
| 📄 [The Probabilistic Relevance Framework: BM25 and Beyond](https://www.staff.city.ac.uk/~sb317/papers/foundations_bm25_review.pdf) | Why hybrid lexical+dense helps |
| 📄 [Passage Re-ranking with BERT](https://arxiv.org/abs/1901.04085) | Reranking intuition |
| 📚 [Qdrant — Hybrid search](https://qdrant.tech/articles/hybrid-search/) | BM25 + vector in practice |

### Engineering & eval culture

| Resource | Focus |
|----------|--------|
| 📄 Hamel Husain / Shreya Shankar — [evals for AI products](https://hamel.dev/blog/posts/evals/) (blog index) | Golden sets, CI for LLM apps |
| 📄 [“We need to talk about the Netflix Recommendation System”](https://arxiv.org/abs/1307.3641) style thinking | Offline metrics ≠ online success — borrow the *mindset* for RAG evals |
| 📘 [*Building LLM Powered Applications*](https://www.oreilly.com/library/view/building-llm-powered/9798983454464/) — Valentina Alto | RAG pipelines and pitfalls (complement to your deeper eval layer) |

### Suggested hands-on

- 🔧 Ingest a **small** public corpus first (10–30 docs), not NASA full dump — [NASA NTRS](https://ntrs.nasa.gov/) or OSS docs (FastAPI, Polars).
- 🔧 Build eval set **before** tuning prompts; lock `eval/baseline.json` in git.

---

## P5 — Reliable agent (tools + sandbox)

### Agents & tools

| Resource | Focus |
|----------|--------|
| 📄 [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629) | Tool loop pattern |
| 📄 [Toolformer](https://arxiv.org/abs/2302.04761) | When tool calls beat pure text |
| 📚 [LangGraph — Concepts](https://langchain-ai.github.io/langgraph/concepts/) | Explicit state machines vs “magic” chains |
| 📚 [PydanticAI](https://ai.pydantic.dev/) | Structured outputs + tool validation |
| 📚 [OpenAI — Function calling](https://platform.openai.com/docs/guides/function-calling) / [Anthropic tool use](https://docs.anthropic.com/en/docs/build-with-claude/tool-use) | Provider-native tool schemas |

### Safety, guardrails, observability

| Resource | Focus |
|----------|--------|
| 📚 [OWASP LLM Top 10](https://owasp.org/www-project-top-10-for-large-language-model-applications/) | Threat framing for README “failure modes” |
| 📚 [MLflow — Tracing for GenAI](https://mlflow.org/docs/latest/llms/tracing/index.html) | Traces for debugging agent steps |
| 📚 [Arize Phoenix](https://docs.arize.com/phoenix) | Open-source trace + eval UI |
| 📄 [“Building effective agents”](https://www.anthropic.com/research/building-effective-agents) — Anthropic | Keep agents simple; composable patterns |

### Text-to-SQL / analyst agent (if you pick that variant)

| Resource | Focus |
|----------|--------|
| 📄 [Bird / Spider benchmarks](https://bird-bench.github.io/) | NL→SQL difficulty calibration |
| 📚 [DuckDB documentation](https://duckdb.org/docs/) | Local analyst sandbox |
| 📘 *SQL for Data Scientists* (various) + practice on read-only views | Ground truth queries for eval |

### Suggested hands-on

- 🔧 Script **10–15 scenario tests** (happy path + tool failure + ambiguous request) before adding UI.
- 🔧 Cap steps/tokens per session; log every tool call with latency.
- 🔧 Add `eval/guardrails_sql.jsonl` with only destructive statements — expect 100% block before running.

---

## P2 — E2E pipeline with live data

### Time-aware ML & validation

| Resource | Focus |
|----------|--------|
| 📘 *Designing ML Systems* — Ch. on data, deployment, monitoring (Huyen) | Temporal splits, production feedback |
| 📄 [Forecasting: Principles and Practice](https://otexts.com/fpp3/) — Hyndman (free online) | Temporal CV mindset (even if not only forecasting) |
| 📚 [scikit-learn — TimeSeriesSplit](https://scikit-learn.org/stable/modules/cross_validation.html#time-series-split) | No random split on time series |
| 📚 [Pandera](https://pandera.readthedocs.io/) | Data contracts at ingest |

### MLOps tooling

| Resource | Focus |
|----------|--------|
| 📚 [MLflow Tracking & Model Registry](https://mlflow.org/docs/latest/index.html) | Experiments and promotion |
| 📚 [Prefect](https://docs.prefect.io/) or [Dagster](https://docs.dagster.io/) | Orchestration (pick one for portfolio) |
| 📚 [Evidently AI — Drift](https://docs.evidentlyai.com/) | Data/target drift reports |
| 📄 [Hidden Technical Debt in Machine Learning Systems](https://papers.nips.cc/paper/5656-hidden-technical-debt-in-machine-learning-systems) — Sculley et al. | Why pipelines and contracts matter |

### Suggested hands-on

- 🔧 One **scheduled** job (GitHub Actions `cron` is enough) + manual `make pipeline` locally.
- 🔧 Compare champion vs challenger on **last N days** only; document delayed labels.

---

## P1 — Real-time inference & train–serve parity

### Feature stores & leakage

| Resource | Focus |
|----------|--------|
| 📚 [Feast — Concepts](https://docs.feast.dev/getting-started/concepts/feature-store) | Offline/online stores, point-in-time joins |
| 📄 [Feature Store for ML](https://www.featurestore.org/) (articles & talks) | Industry patterns |
| 📘 *Designing ML Systems* — feature serving chapters | Leakage and skew |
| 📚 [LightGBM](https://lightgbm.readthedocs.io/) / ONNX export guides | Fast tabular serving |

### Serving & performance

| Resource | Focus |
|----------|--------|
| 📚 [FastAPI](https://fastapi.tiangolo.com/) | Prediction API |
| 📚 [ONNX Runtime](https://onnxruntime.ai/docs/) | Portable inference |
| 📄 [Amazon — millisecond ML serving posts (SageMaker/ELB patterns)](https://aws.amazon.com/blogs/machine-learning/) (browse serving/latency topics) | Latency budgets |
| 🔧 [Locust](https://locust.io/) or [k6](https://k6.io/docs/) | Load tests; report p95 in README |

### Streaming (lightweight portfolio)

| Resource | Focus |
|----------|--------|
| 📚 [Redpanda / Kafka quickstarts](https://docs.redpanda.com/) or **Redis streams** | Event source for demo |
| 📚 [Redis](https://redis.io/docs/) | Online feature cache |

### Suggested hands-on

- 🔧 Prove **one feature** with offline vs online parity test on fixed entity IDs.
- 🔧 Load test only after correctness; goal is a number in the README, not cluster scale.

---

## Optional video-aligned project — Hybrid moderation (ML + LLM)

| Resource | Focus |
|----------|--------|
| 🎓 [Jigsaw Toxic Comment Classification (Kaggle)](https://www.kaggle.com/c/jigsaw-toxic-comment-classification-challenge) | Labels + class imbalance |
| 📄 [Civil Comments dataset paper](https://arxiv.org/abs/1907.09190) | Moderation benchmarks |
| 📘 *Designing ML Systems* — human-in-the-loop, monitoring | Route low-confidence to LLM/human |

---

## Local machine vs cloud — recommendation

### Short answer

**Start and finish most portfolio work on your local machine** (Docker Compose + free tiers). Add **selective cloud** only when a milestone clearly needs it (public demo URL, managed GPU fine-tune, or always-on schedule you do not want on GitHub Actions).

### By project

| Project | Local-first setup | When cloud helps |
|---------|-------------------|------------------|
| **P4 RAG** | DuckDB/SQLite, Chroma or Qdrant in Docker, local embeddings (sentence-transformers), dev LLM via **Ollama** or small API budget | Heavy embedding rebuild on huge corpus; hosted demo (Fly.io, Railway, Modal) |
| **P5 Agent** | FastAPI + DuckDB/SQLite, local or API LLM, Phoenix/MLflow local | None required for portfolio; API keys for stronger model in eval |
| **P2 Pipeline** | Local runs + **GitHub Actions cron** for ingest | MLflow server on VM if you outgrow local UI; not required initially |
| **P1 Real-time** | Docker: Redis + API + optional Redpanda; load test from laptop | Load test at scale / multi-AZ — **out of scope** for first portfolio version |

### Practical local stack (suggested)

```text
Docker Compose:  vector DB (Qdrant) + Redis + (optional) Redpanda
Python:          uv + pyproject.toml per repo
LLM dev:         Ollama (local) OR paid API with spend cap for evals only
CI:              GitHub Actions (free tier) — lint, test, eval gate (P4)
Secrets:         GitHub Actions secrets or .env (never committed)
```

### What to avoid early

- Full Kubernetes for portfolio v1 (high ops, low learning per hour).
- Databricks/SageMaker **unless** you already use them at work and want to mirror that story — not required for hireability.
- Sending every LLM call to the largest frontier model — defeats P5/P4 cost lessons.

### Portfolio narrative in interviews

> “I developed on laptop + CI; I know what I would change for production (managed feature store, canary deploy, autoscaling inference).”

That is stronger than a fragile cloud bill with shallow code.

---

## How to use this with your tutor (Cursor / this guide)

1. Pick **one project** and one **MVP milestone** from [PORTFOLIO-MLE-AI-GUIDE.md](./PORTFOLIO-MLE-AI-GUIDE.md).
2. Copy the matching section of this file into `docs/reading-list.md` in the implementation repo.
3. Read **one** book chapter + **one** doc article + **one** paper abstract per week while coding — avoid tutorial paralysis.
4. Ask your tutor to **review design before code** (splits, eval set, tool schemas) and **review README metrics** before calling a phase “done”.

---

## Maintenance

- When you finish a phase, add a line under that project: “**What I actually used:** …” with links to commits or ADRs.
- Remove resources you did not use — a short honest list beats a bibliography no one read.

*Last updated: 2026-12-23*