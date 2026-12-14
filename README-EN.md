# 🛡️ Sentinela AI

<p align="center">
  <img src="https://img.shields.io/badge/python-3.10+-blue?logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/FastAPI-backend-009688?logo=fastapi&logoColor=white" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/frontend-Streamlit-FF4B4B?logo=streamlit&logoColor=white" alt="Streamlit"/>
  <img src="https://img.shields.io/badge/database-PostgreSQL-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL"/>
  <img src="https://img.shields.io/badge/cache-Redis-DC382D?logo=redis&logoColor=white" alt="Redis"/>
  <img src="https://img.shields.io/badge/LLM_Judge-OpenAI_GPT--4o--mini-412991?logo=openai&logoColor=white" alt="OpenAI"/>
  <img src="https://img.shields.io/badge/containers-Docker-2496ED?logo=docker&logoColor=white" alt="Docker"/>
  <img src="https://img.shields.io/badge/license-MIT-green" alt="MIT"/>
</p>

<p align="center">
  <strong>Open-source evaluation and observability platform for LLMs in production</strong>
</p>

<p align="center">
  <em>Do you know how many responses your AI system is hallucinating right now?<br/>
  Sentinela does — and it alerts you before your users notice.</em>
</p>

---

## The Problem

Teams spend weeks building RAG and LLM agents, but zero time monitoring whether the responses are actually good. By the time they discover the model is hallucinating or generating toxic content, they've already lost user trust — and sometimes caused real harm.

---

## What It Is

Sentinela is an open-source **evaluation and observability** platform for LLM-based applications. It monitors, evaluates, and protects AI systems in production — capturing every interaction, running automatic evaluations, and alerting when something goes wrong.

**Tagline:** *"Your quality copilot for LLMs in production"*

---

## Demo

Access: **https://sentinela.klauberfischer.online/**

<p align="center">
  <img src="sentinela.gif" alt="Sentinela AI Demo" width="100%"/>
</p>

---

## Features

- **Automatic trace collection** — captures input, output, latency, tokens, and cost of every LLM call
- **Automatic evaluation** — faithfulness, relevance, toxicity, coherence, and PII detection
- **Guardrails** — blocks or logs problematic responses before they reach the user
- **Drift detection** — detects when response quality drops over time
- **Regression testing** — tests golden datasets before changing prompts or models
- **Interactive dashboard** — visualizes everything in real time with filters, trends, and A/B comparisons
- **Alerts** — notifies via Slack or Discord when scores fall below the threshold

---

## Quick Start

```bash
# 1. Start the entire infrastructure
docker-compose up -d

# 2. Install the SDK
pip install git+https://github.com/klaubeer/sentinela-ai.git#subdirectory=sdk
```

```python
# 3. Instrument in 3 lines
from sentinela import Sentinela, observe

sentinela = Sentinela(api_key="sk-demo", base_url="http://localhost:8000")

@observe(name="my-chatbot")
def my_chatbot(question: str) -> str:
    context = retrieve_documents(question)
    response = llm.invoke(question, context=context)
    return response
```

Dashboard available at `http://localhost:8501`

---

## LangChain Integration

```python
from sentinela.integracoes import SentinelaCallbackHandler

chain.invoke(input, config={"callbacks": [SentinelaCallbackHandler()]})
```

---

## Available Evaluators

| Evaluator | Type | What it measures |
|-----------|------|-----------------|
| **Faithfulness** | LLM-as-Judge | Is the response faithful to the RAG context? |
| **Relevance** | LLM-as-Judge | Does the response actually answer the question? |
| **Toxicity** | LLM-as-Judge | Inappropriate or dangerous language? |
| **Coherence** | LLM-as-Judge | Is the response coherent and well-structured? |
| **Context Precision** | Heuristic | Are the retrieved documents relevant? |
| **Latency** | Metric | Is response time within acceptable limits? |
| **Cost Efficiency** | Metric | Is the cost/quality ratio satisfactory? |
| **PII Detection** | Regex + NER | Does the response leak personal data? |
| **Custom** | Configurable | Any criterion defined via prompt |

---

## Tech Stack

| Layer | Technology | Why |
|-------|-----------|-----|
| **API** | FastAPI | Async, fast, typed, industry standard |
| **SDK** | Python (decorator) | Integration in 3 lines |
| **Task Queue** | Celery + Redis | Evals run in background without blocking the app |
| **Database** | PostgreSQL | Traces, scores, metadata and analytics |
| **Cache** | Redis | Rate limiting, eval cache, alert pub/sub |
| **Eval Engine** | Custom + RAGAS + DeepEval | Flexible and extensible evaluation |
| **Guardrails** | Custom | PII, toxicity, and off-topic blocking |
| **Dashboard** | Streamlit | Visual, interactive, and fast to build |
| **Alerts** | Webhooks (Slack/Discord) | Real-time notification |
| **Containerization** | Docker + docker-compose | One command to start everything |

---

## Data Model

```
┌─────────────┐     ┌──────────────┐     ┌──────────────────────┐
│   Project   │────▶│    Trace     │────▶│  EvaluationResult    │
│             │     │              │     │                      │
│ id          │     │ id           │     │ id                   │
│ name        │     │ project_id   │     │ trace_id             │
│ api_key     │     │ input        │     │ evaluator            │
│ created_at  │     │ output       │     │ score (0.0 - 1.0)    │
└─────────────┘     │ context      │     │ reasoning            │
                    │ model        │     │ created_at           │
                    │ input_tokens │     └──────────────────────┘
                    │ output_tokens│
                    │ latency_ms   │     ┌──────────────┐
                    │ cost_usd     │     │  AlertRule   │
                    │ metadata     │     │              │
                    │ created_at   │     │ evaluator    │
                    └──────────────┘     │ threshold    │
                                         │ window_min   │
                    ┌──────────────┐     │ channel      │
                    │   Dataset    │     └──────────────┘
                    │              │
                    │ id           │
                    │ name         │
                    │ items[]      │
                    │  - input     │
                    │  - expected  │
                    │  - context   │
                    └──────────────┘
```

---

## Projects with Active Integration

Real projects already monitored by Sentinela AI in development:

| Project | Description | Stack | Repository |
|---------|-------------|-------|------------|
| **Vértice AI** | Multi-agent customer service system for a fashion brand — RAG + intent routing | Claude + LangChain + Chroma | [github.com/klaubeer/vertice-ai](https://github.com/klaubeer/vertice-ai) |
| **Postador** | Content generation and publishing agent for social media | OpenAI + LangChain | [github.com/klaubeer/postador-ai-agent](https://github.com/klaubeer/postador-ai-agent) |
| **Data Navigator** | Metadata catalog platform with conversational agent for dataset discovery | GPT-4o-mini + LangChain + pgvector | [github.com/klaubeer/ai-metadata-catalog](https://github.com/klaubeer/ai-metadata-catalog) |

> In all cases, integration was done in **fewer than 20 lines of code**, without changing the application's behavior.

---

## Roadmap

See the detailed feature tracking and progress in [STATUS.md](STATUS.md).

---

## Documentation

- [SDK Reference](docs/referencia_sdk.md)
- [Custom Evaluators](docs/avaliadores_customizados.md)
- [Deploy Guide](docs/deploy.md)
- [Architecture](docs/arquitetura.md)

---

## Security and Privacy

The SDK captures **only what is inside the function decorated with `@observe()`**. Nothing else.

**What is collected:**
- Input and output of the instrumented function
- Latency, tokens used, and estimated cost
- Model used and any metadata you add yourself

**What is never accessed:**
- Environment variables or application secrets
- File system
- Any data outside the scope of the decorated function
- Other functions, classes, or non-instrumented modules

**You have full control:**

```python
@observe()
def monitored_function(question: str) -> str: ...  # captured

def private_function(sensitive_data: str) -> str: ...  # invisible to Sentinela
```

The server can run **100% on your own infrastructure** — no data ever needs to leave your environment. Sentinela AI is open-source: anyone can audit the SDK code and verify what it does before installing.

---

## License

MIT — use, modify, and distribute freely.

## Author

Klauber Fischer
