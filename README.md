# ml-ai-portfolio

**Meta-repository for my ML Engineering and AI Engineering learning track on GitHub.**

This repo does not ship production services. It is the **map**: goals, project order, evaluation criteria, and links to implementation repos as they land. The bar is “hireable portfolio work”—measured systems, documented failures, and clear trade-offs—not tutorial demos.

## GitHub About (short description)

Paste this in the repository **About** field on GitHub:

```text
Roadmap & docs for an MLOps + LLMOps portfolio: eval-driven RAG, agents, live-data pipelines, and real-time ML serving.
```

Suggested topics: `machine-learning` `mlops` `llm` `rag` `portfolio`

---

## Why this exists

Hiring managers can tell when someone followed a template chatbot tutorial. This track is designed to show:

| Skill | Project |
|-------|---------|
| Retrieval quality, citations, automated evals | **P4** — Eval-driven RAG |
| Tools, guardrails, observability | **P5** — Reliable agent |
| Time-aware ML, drift, retraining | **P2** — E2E pipeline with live data |
| Train–serve parity, latency, serving | **P1** — Real-time inference |

Full write-up: **[PORTFOLIO-MLE-AI-GUIDE.md](./PORTFOLIO-MLE-AI-GUIDE.md)** (architecture notes, stacks, phased deliverables, and alignment with [this portfolio video](https://www.youtube.com/watch?v=IGEGgAKtA-4)).

Complementary reading and local-vs-cloud notes: **[LEARNING-RESOURCES.md](./LEARNING-RESOURCES.md)**.

---

## Project status

| ID | Repository | Status | Focus |
|----|------------|--------|--------|
| P4 | `portfolio-rag-eval` _(planned)_ | Not started | Hybrid retrieval, rerank, abstain, CI evals |
| P5 | `portfolio-reliable-agent` _(planned)_ | Not started | Tool use, sandbox, tracing |
| P2 | `portfolio-ml-pipeline` _(planned)_ | Not started | Scheduled ingest, MLflow, drift, retrain |
| P1 | `portfolio-realtime-ml` _(planned)_ | Not started | Feature parity, FastAPI, ONNX optional |
| P6 | `portfolio-personal-assistant` _(planned)_ | Blocked on P4+P5 | Capstone: compose prior projects; personal then work pilot |

Repos will be linked here as they are created. Capstone design: **[CAPSTONE-ASSISTANT.md](./CAPSTONE-ASSISTANT.md)**. Naming is intentional so each repo stays small and interview-friendly.

---

## Suggested build order

1. **P4** — Fast feedback loop; evals set the quality bar early.  
2. **P5** — Reuse eval and tracing habits; add agent failure modes.  
3. **P2** — Classical MLOps on live-ish data.  
4. **P1** — Serving and infra; builds on P2 features/models.  
5. **P6** — Personal/team assistant capstone (after P4 + P5; see [CAPSTONE-ASSISTANT.md](./CAPSTONE-ASSISTANT.md)).

Targeting a **tabular MLE** role first? Reverse to **P2 → P1 → P4 → P5** (see the guide).

---

## How to use this repo

- Read the [guide](./PORTFOLIO-MLE-AI-GUIDE.md) once, then implement one project at a time.
- Each code repo should own its own README (design doc, metrics, failure modes, `make test` / `make eval`).
- Keep personal GitHub work under a dedicated dev setup (separate SSH key and identity) if you also use a corporate Git host for work.

---

## Author

**Acacio Demetrio** — data & ML practitioner building production-minded portfolio projects.

Questions or collab on an open repo: open an issue here or reach out via the contact on [my profile](https://github.com/acaciodemetrio).

---

## License

Documentation in this repository is under the [MIT License](./LICENSE).