# AI Council

Ask several AI specialists to examine a decision, challenge each other's reasoning, and return a structured recommendation with evidence gaps.

![Blind expert opinions pass through rebuttals, a red team and an evidence judge before the chairman returns a verdict.](docs/media/overview.svg)

**Python 3.12+ · FastAPI · Browser UI · MIT declared in package metadata**

## What you get

| Step | Result |
| --- | --- |
| Describe the decision | A problem profile and relevant expert roles |
| Run blind expert rounds | Separate initial opinions before peer discussion |
| Review the disagreement | Rebuttals, Red Team and Evidence Judge checks |
| Read the conclusion | `GO`, `NO-GO`, `TEST` or `DEFER`, with assumptions and gaps |

Optional private knowledge retrieval adds context from authorized documents. Authenticated Decision Memory can store a sanitized result and later record the actual outcome.

## Run locally

Install [uv](https://docs.astral.sh/uv/getting-started/installation/) and Python 3.12 or later, then:

```bash
git clone https://github.com/MaciejZet/ai-council.git
cd ai-council
uv sync --extra dev
cp .env.example .env
```

Edit `.env` and configure at least one supported model provider. Provider calls may incur charges. Redis and Pinecone are optional integrations with separate setup.

```bash
uv run uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

Open **http://localhost:8000**. Select a configured provider, choose Council OS, and describe your decision. For example:

> Should we test a new onboarding flow with a small group first? Compare the options, identify missing evidence, and propose a bounded experiment.

## Understand the result

Separate agent calls are not necessarily independent models. When every role uses the same model, the roles still share that model's limitations. Frameworks organize analysis; they do not establish facts. Review the evidence and assumptions before acting on a verdict.

This repository is the Python application. The reusable [AI Council skill](https://github.com/CometWeb-io/agent-skills/tree/main/skills/ai-council) is a separate project.

## Documentation

| Topic | Read |
| --- | --- |
| Council stages and stored outcomes | [Council overview](docs/COUNCIL_OVERVIEW.md) |
| Framework selection | [Framework Selector](docs/FRAMEWORK_SELECTOR_V1.md) |
| Learning from past decisions | [Decision Memory](docs/DECISION_MEMORY_V2.md) |
| Private documents and Drive sync | [Private knowledge](docs/PRIVATE_KNOWLEDGE.md) |
| Setup problems | [Troubleshooting](TROUBLESHOOTING.md) |
| Example integrations | [Examples](examples/) |

The API schema is available at **http://localhost:8000/docs** while the app runs. `GET /health` reports application health; it does not certify decision quality or production readiness.

## Develop and contribute

```bash
uv run pytest tests/ -v
uv run python scripts/check_private_corpus.py --tracked-only
```

Keep API keys, private documents, retrieved passages and customer data out of commits and issue attachments. Do not expose a development server as a production deployment without reviewing authentication, network access and storage.

License: MIT as declared in [pyproject.toml](pyproject.toml).
