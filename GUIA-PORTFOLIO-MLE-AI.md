# Guia de portfólio — Engenharia de ML e Engenharia de IA

Documento de referência para construir repositórios no GitHub que demonstrem **ML clássico + MLOps** e **LLMs + LLMOps**, alinhado à trilha escolhida (projetos 1, 2, 4 e 5) e enriquecido por insights do vídeo [*Stop Watching Tutorials - Build These 3 AI Projects to Get Hired in 2026*](https://www.youtube.com/watch?v=IGEGgAKtA-4) (transcrição em `~/Downloads/transcripts.md`).

---

## 1. Para que serve este guia

| Objetivo | O que este guia cobre |
|----------|------------------------|
| Aprender conceitos | Cada projeto lista **conceitos**, **artefatos** e **métricas** esperadas |
| Montar portfólio | Padrão de README, testes, CI e o que mostrar em entrevista |
| Priorizar tempo | Ordem sugerida e MVP vs. versão “portfólio forte” |

**Projetos da trilha (seus):**

| ID | Nome curto | Foco principal |
|----|------------|----------------|
| **P1** | Inferência em tempo real | Paridade train–serve, latência, feature store |
| **P2** | Pipeline E2E com dados vivos | Drift, validação, retreinamento, champion/challenger |
| **P4** | RAG guiado por evals | Recuperação híbrida, rerank, abstain, suite de eval no CI |
| **P5** | Agente confiável | Tool use, sandbox, guardrails, tracing |

---

## 2. O vídeo do YouTube: o quanto ajuda?

**Resumo:** o vídeo é **muito útil como “north star” de o que recrutadores querem ver no GitHub** e como **roteiro de evolução** em RAG e agentes. Ele **não substitui** a profundidade dos projetos P1 e P2 (MLOps tabular/temporal). Use-o como **camada de narrativa de portfólio** e para ideias de dados públicos.

### 2.1 Tese central do vídeo `[00:00–01:17]`

- Chatbot tutorial **não** diferencia candidato.
- Três habilidades que ele quer ver: **RAG confiável**, **agente com ferramentas em tempo real**, **híbrido ML + LLM** (saber quando o LLM não é necessário).
- Projetos devem partir de **curiosidade genuína** ou **alinhamento com empresa-alvo** `[04:40–05:13]`.

### 2.2 Projeto do vídeo 1 → alinhamento com **P4**

| Vídeo sugere | Seu P4 (mais profundo) |
|--------------|------------------------|
| Docs públicos (ex.: NASA NTRS, tema Mars) `[02:43–03:19]` | Qualquer corpus técnico; foque em **ingestão + eval** |
| LangChain/LlamaIndex + Chroma/pgvector | OK no MVP; documente **trade-offs** |
| **Híbrido + reranker + recusar pergunta** `[03:52–04:08]` | Igual — obrigatório no seu P4 |
| Test set: precision/recall, faithfulness, citação, latência `[04:10–04:18]` | Automatizar no CI (Ragas, DeepEval ou suite própria) |
| README: arquitetura, fontes, eval, acertos e **falhas** `[04:21–04:30]` | Igual — seção **Failure modes** é diferencial |

**Dados públicos citados:** [NASA Technical Reports Server (NTRS)](https://ntrs.nasa.gov/) — bom corpus para P4 se o tema te motivar.

**Gap do vídeo vs. seu P4:** pouco sobre chunking estrutural, ingestão incremental, busca híbrida (BM25 + vetor) com métricas por estágio. **Seu portfólio fica acima** se você documentar ganho de cada camada (ex.: “+12 pp Recall@5 com reranker”).

### 2.3 Projeto do vídeo 2 → complementa **P5** (não duplica)

| Vídeo sugere | Relação com P5 |
|--------------|----------------|
| Agente **de voz** (restaurante: reserva + alergênios) `[05:25–08:07]` | P5 pode ser **texto** (SQL, logs, tickets) — mesma engenharia: tools, guardrails, falhas |
| STT → LLM + tools → TTS; FastAPI, SQLite `[07:11–07:37]` | Mesmo padrão de orquestração; voz é opcional no portfólio |
| Guardrail: alergênios só de campo verificado; não inventar `[07:48–08:04]` | Transfira para P5: **read-only SQL**, PII, confirmação antes de ações destrutivas |
| Testar interrupção, STT errado, tool fail; métricas: task completion, tool accuracy, latência `[08:07–08:36]` | Suite de cenários + tracing (MLflow Phoenix, OTel) no P5 |
| Pergunta: “tudo precisa de LLM?” `[08:40–08:46]` | Ótima seção no README do P5 (roteamento para regras/SQL template) |

**Conclusão:** se tempo for limitado, **não** construa o agente de voz *e* o P5 completo; use o vídeo como checklist de **testes de falha** e **métricas de agente** no P5.

### 2.4 Projeto do vídeo 3 → **opcional** (não estava na sua lista)

Moderação híbrida: regras → logistic regression → LLM só em baixa confiança; datasets Jigsaw / Civil Comments `[09:03–11:18]`; comparar três cenários (só ML, só LLM, híbrido) em **F1, custo, nº de chamadas LLM**.

**Utilidade para você:**

- Excelente **projeto 5º** ou **módulo dentro do P1** (roteador: modelo barato vs. caro).
- Reforça o mesmo julgamento de engenharia que P2 (custo/latência) sem substituir feature store ou drift.

### 2.5 O que o vídeo não cobre (e seus P1/P2 cobrem)

- Point-in-time features, leakage, ONNX/Triton, testes de carga.
- Contratos de dados (Pandera), orquestração (Prefect/Dagster), MLflow registry, Evidently/drift.
- Champion/challenger e labels atrasados.

**Veredito:** use o vídeo para **P4 e narrativa de entrevista**; use este guia para **execução técnica** dos quatro projetos.

---

## 3. Stack e padrão de repositório (comum aos quatro)

### 3.1 Estrutura mínima

```text
repo-name/
├── src/<pacote>/
├── tests/
├── docs/           # arquitetura, ADRs curtos
├── notebooks/      # só exploração; lógica em src/
├── pyproject.toml  # uv recomendado
├── Makefile        # make up | make test | make eval
├── docker-compose.yml
└── README.md       # design doc resumido
```

### 3.2 README que impressiona (checklist do vídeo + engenharia)

- [ ] Diagrama Mermaid (arquitetura e fluxo de dados)
- [ ] Origem dos dados e licença
- [ ] Por que esta arquitetura (2–3 trade-offs explícitos)
- [ ] Como rodar em um comando
- [ ] Métricas com números (não só “funciona”)
- [ ] Exemplos que **funcionaram** e que **falharam**
- [ ] Próximos passos honestos (o que você não fez)

### 3.3 Ferramentas sugeridas (por camada)

| Camada | Opções razoáveis para portfólio |
|--------|----------------------------------|
| Dados local | DuckDB, Polars, SQLite/Postgres |
| Validação | Pandera |
| Treino / tracking | scikit-learn, LightGBM, MLflow |
| Serving | FastAPI; ONNX Runtime opcional (P1) |
| Vetores | Qdrant, pgvector, Chroma (MVP P4) |
| Eval LLM | Ragas, DeepEval, ou golden set + pytest |
| Agente | LangGraph, PydanticAI, ou state machine em Python puro (P5) |
| Observabilidade | MLflow Tracing, Phoenix, OpenTelemetry |
| CI | GitHub Actions: lint (ruff), test, eval gate (P4) |

---

## 4. Ordem recomendada e dependências

```mermaid
flowchart LR
  P4[P4 RAG + evals]
  P5[P5 Agente]
  P2[P2 Pipeline E2E]
  P1[P1 Real-time]
  P4 --> P5
  P2 --> P1
  P4 -.->|opcional: mesmo mono-repo docs| P2
```

| Ordem | Motivo |
|-------|--------|
| **1º P4** | Feedback rápido, evals ensinam disciplina de medição; alinha com vídeo |
| **2º P5** | Reaproveita mentalidade de eval + tracing; tools são o próximo salto |
| **3º P2** | ML “de verdade” com tempo, drift e MLflow — base para serving sério |
| **4º P1** | Mais infra; beneficia de tudo que você já formalizou em P2 (features, modelo) |

**Alternativa:** se sua meta imediata é vaga **MLE tabular**, inverta: **P2 → P1 → P4 → P5**.

---

## 5. Projeto P1 — Inferência em tempo real (paridade train–serve)

### 5.1 Problema de referência (escolha um)

- **Fraude / risco:** eventos de transação → score em &lt;100 ms.
- **ETA / demanda:** features de janela (últimos N minutos) → predição online.
- **Preço dinâmico (sintético):** stream simulado + histórico Parquet.

### 5.2 Conceitos que você deve conseguir explicar em entrevista

- Prediction timestamp e **leakage** temporal.
- Offline store vs. online store (mesma semântica de feature).
- Latência p50/p95/p99 e cold start.
- Export ONNX (ou nativo LightGBM) vs. PyTorch full.

### 5.3 Arquitetura alvo

```mermaid
flowchart TB
  subgraph ingest
    E[Event generator / Kafka ou Redis stream]
  end
  subgraph features
    FS[Feature definitions]
    OFF[DuckDB/Parquet offline]
    ON[Redis online]
  end
  subgraph serve
    API[FastAPI predict]
    M[Model ONNX ou LGBM]
  end
  E --> ON
  OFF --> FS
  FS --> ON
  ON --> API --> M
```

### 5.4 Fases

| Fase | Entregável | Critério de pronto |
|------|------------|-------------------|
| MVP | Treino offline + API batch | Baseline AUC/MAE documentado |
| v1 | Stream simulado + features de janela | Testes unitários de agregação |
| v2 | Paridade offline/online | Testes point-in-time em entidades fixas |
| v3 | ONNX + load test | Gráfico ou tabela p95 &lt; meta (ex. 50 ms local) |

### 5.5 Artefatos no GitHub

- `docs/architecture-p1.md`
- Model card (métricas, slices, limitações)
- Script `locust` ou `k6` + resultado colado no README

---

## 6. Projeto P2 — Pipeline E2E com dados vivos

### 6.1 Problema de referência

Previsão **horária** com fonte que atualiza sozinha, por exemplo:

- Clima: Open-Meteo API.
- Demanda pública: NYC TLC, bike sharing, ou série do GitHub Archive (volume menor).

### 6.2 Conceitos

- Split **temporal** (nunca random em série).
- **Delayed labels** e backtesting honesto.
- Data drift vs. concept drift.
- Champion/challenger e gates de promoção.

### 6.3 Componentes

| Componente | Função |
|------------|--------|
| Ingestão agendada | GitHub Actions cron ou Prefect/Dagster local |
| `validate.py` | Pandera no batch novo |
| `train.py` | Baseline + LightGBM; log MLflow |
| `predict.py` | Batch de previsões versionadas |
| `monitor.py` | Compara predição passada com realizado; Evidently opcional |
| `retrain_policy.yaml` | Regras explícitas (ex.: RMSE 7d &gt; baseline + X%) |

### 6.4 Fases

| Fase | Entregável |
|------|------------|
| MVP | Pipeline manual: ingest → train → predict |
| v1 | Agendamento + MLflow |
| v2 | Monitor + relatório semanal automático (markdown ou issue) |
| v3 | Retreino condicional + registro de modelo “champion” |

### 6.5 Métricas no README

- Métrica principal temporal (RMSE, MAPE, AUC PR).
- Janela de avaliação e **última data** dos dados.
- Taxa de falha de ingestão e comportamento em falha (não treinar com batch inválido).

---

## 7. Projeto P4 — RAG guiado por evals (alinhado ao vídeo, mais rigoroso)

### 7.1 Escopo narrativo (escolha tema que te prende)

- NASA / Mars (como no vídeo), documentação open source (FastAPI, Polars), legislação técnica, ou **domínio da empresa-alvo** (logística, retail, cloud).

### 7.2 Pipeline

1. Ingestão: download, hash por documento, extração de texto (pypdf, unstructured).
2. Chunking: tamanho + overlap; ideal: chunks por seção (markdown/HTML).
3. Index: embeddings + **BM25** (híbrido).
4. Query: retrieve top-k → **cross-encoder rerank** → top-n ao LLM.
5. Geração: prompt com citações obrigatórias; **abstain** se score &lt; limiar.
6. Eval: golden set (50–200 pares Q/A ou Q + doc_id esperado).

### 7.3 Métricas (vídeo + extras)

| Métrica | Uso |
|---------|-----|
| Context precision / recall | Qualidade da recuperação |
| Faithfulness | Resposta ancorada no contexto |
| Citation accuracy | Citação corresponde ao chunk |
| Latência p95 | Custo de rerank + LLM |
| Abstain rate / precision em abstain | Perguntas fora do corpus |

Ferramentas: [Ragas](https://docs.ragas.io/) (citado no vídeo `[04:16]`) ou pytest + LLM-as-judge com seed fixa.

### 7.4 CI

- `make eval` falha se Recall@5 ou faithfulness médio cair abaixo do baseline commitado (`eval/baseline.json`).

### 7.5 README obrigatório

- Tabela: **configuração → métrica** (ex.: “só vetor” vs. “híbrido + rerank”).
- 3 perguntas respondidas bem + 3 que falharam ou abstiveram.

---

## 8. Projeto P5 — Agente confiável (tools + sandbox)

### 8.1 Problema de referência (escolha um)

- **Analista de dados:** NL → SQL **read-only** em DuckDB; gráfico ou tabela como resposta.
- **SRE lite:** logs + métricas sintéticas → hipótese de causa + próximos passos.
- **Suporte interno:** busca em runbook (pode reutilizar índice do P4).

### 8.2 Arquitetura

```mermaid
stateDiagram-v2
  [*] --> Plan
  Plan --> ToolCall: precisa dado
  ToolCall --> Validate: resultado
  Validate --> Plan: erro recuperável
  Validate --> Answer: ok
  Validate --> Escalate: limite iterações / baixa confiança
  Answer --> [*]
  Escalate --> [*]
```

### 8.3 Guardrails (do vídeo, adaptados)

| Cenário | Comportamento |
|---------|----------------|
| Dado ausente (alergênio / coluna) | Dizer “não consta”; não inventar |
| Tool falha | Retry com backoff; mensagem ao usuário |
| SQL | Apenas SELECT; timeout; limite de linhas |
| Custo | Max tokens / max steps por sessão |

### 8.4 Métricas

- Task completion rate (cenários scriptados).
- Tool selection accuracy.
- Latência end-to-end.
- Traços exportados (1 exemplo anonimizado no `docs/`).

### 8.5 Diferencial vs. agente de voz do vídeo

Documente por que você escolheu **texto/CLI ou UI simples** em vez de voz (custo, reprodutibilidade de eval, foco em raciocínio e tools).

---

## 9. Projeto opcional do vídeo — Moderação híbrida (ML + LLM)

Use se quiser um **quinto** repositório rápido ou um capítulo em `docs/` ligado a P2.

1. Regras para casos óbvios.
2. Logistic regression / LinearSVC em TF-IDF (Jigsaw Toxic Comments no Kaggle).
3. LLM só se `max(proba) &lt; τ`.
4. Fila humana simulada para “alto impacto”.
5. Tabela comparativa: só ML / só LLM / híbrido — **F1, custo estimado, latência** `[11:09–11:18]`.

Reforça a pergunta do vídeo: *nem tudo precisa de LLM* — ótimo para entrevistas.

---

## 10. Cronograma sugerido (solo, ~8–12 h/semana)

| Semanas | Foco | Meta |
|---------|------|------|
| 1–3 | P4 MVP → híbrido + evals | CI com `make eval` verde |
| 4–6 | P5 | 10 cenários de teste + tracing |
| 7–10 | P2 | Pipeline agendado + MLflow + monitor |
| 11–14 | P1 | Stream + paridade + load test leve |

Ajuste se priorizar MLE tabular (P2/P1 antes).

---

## 11. O que falar em entrevista (roteiro)

1. **Problema de negócio** em uma frase.
2. **Baseline** e por que a métrica escolhida importa (AUC-PR vs. AUC-ROC, etc.).
3. **Maior bug** (leakage, chunk ruim, tool hallucination) e como detectou.
4. **Trade-off custo/latência** (especialmente P4/P5 e opcional moderação).
5. **O que colocaria em produção amanhã** vs. o que ficou como exercício.

---

## 12. Próximos passos práticos

- [ ] Escolher **tema do P4** (curiosidade ou empresa-alvo).
- [ ] Criar repositório `portfolio-rag-eval` com esqueleto da seção 3.
- [ ] Copiar este guia para o wiki ou `docs/` do mono-repo, se preferir um único GitHub org profile.
- [ ] (Opcional) Adicionar link da transcrição: `~/Downloads/transcripts.md`.

---

## Referências rápidas

| Recurso | Uso |
|---------|-----|
| [NASA NTRS](https://ntrs.nasa.gov/) | Corpus P4 (vídeo) |
| [Jigsaw Toxic Comments (Kaggle)](https://www.kaggle.com/c/jigsaw-toxic-comment-classification-challenge) | Projeto opcional híbrido |
| Ragas | Eval RAG (vídeo) |
| Vídeo original | https://www.youtube.com/watch?v=IGEGgAKtA-4 |

---

*Última atualização: 2026-12-22. Revisar stack (versões Spark/Databricks, libs) antes de cada novo projeto.*