# DebtLens

**AI-powered Technical Debt Investigator**

DebtLens is an AI-powered tool for investigating technical debt in Python repositories. It analyzes source code, Git history, and project documentation to identify potential technical debt, assess its impact, and provide actionable recommendations.

The project combines static analysis, Git metadata, RAG, and an LLM agent orchestrated with LangGraph.

## Features

- **Code Analysis** — detect code smells, high cyclomatic complexity, TODO/FIXME markers, and other potential issues.
- **Git History Analysis** — investigate frequently modified files, code churn, and change patterns.
- **Architecture Awareness** — compare the actual codebase with documented architectural decisions and coding conventions.
- **AI-powered Investigation** — correlate findings from different sources and prioritize potential technical debt.
- **Structured Reports** — generate findings with severity, confidence, evidence, and recommendations.
- **Observability** — trace agent execution and evaluate its performance with LangSmith.

## Architecture

```text
                 Client
                    |
                    v
                 FastAPI
                    |
                    v
              LangGraph Agent
                    |
          +---------+---------+
          |         |         |
          v         v         v
      Repository  Code     Git History
       Context   Analysis   Analysis
          |         |         |
          +---------+---------+
                    |
                    v
              RAG Retrieval
                    |
                    v
            Finding Validation
                    |
                    v
             Report Generation
                    |
                    v
               JSON Report
```

## Tech Stack

| Component | Technology |
|---|---|
| Language | Python |
| API | FastAPI |
| Agent Framework | LangGraph |
| LLM | GigaChat |
| Embeddings | GigaChat Embeddings |
| Git Integration | GitPython |
| Static Analysis | Ruff, Radon, Python AST |
| Vector Database | ChromaDB |
| Observability | LangSmith |
| Package Management | uv |

## API

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/analyze` | Start repository analysis |
| GET | `/api/v1/analyze/{id}` | Get analysis status |
| GET | `/api/v1/reports/{id}` | Retrieve analysis report |
| GET | `/health` | Health check |

## Analysis Scope

The initial version focuses on Python repositories and the following categories:

- High cyclomatic complexity.
- TODO/FIXME markers.
- Potential code duplication.
- Frequently modified files.
- High code churn.
- Architectural convention violations.

Findings are hypotheses supported by evidence, not guaranteed defects.

## Project Structure

```text
debtlens/
├── app/
│   ├── api/
│   ├── agent/
│   │   ├── graph.py
│   │   ├── state.py
│   │   ├── nodes.py
│   │   └── prompts.py
│   ├── tools/
│   ├── analysis/
│   ├── rag/
│   ├── services/
│   └── schemas/
├── tests/
├── data/
├── config/
├── .env.example
├── pyproject.toml
└── README.md
```

## Observability

LangSmith is used to track:

- Graph execution and node latency.
- LLM requests and token usage.
- Tool calls and their results.
- Agent iterations.
- Errors and retries.
- Evaluation metrics.

## Limitations

The MVP:

- Supports Python repositories only.
- Targets public GitHub repositories.
- Does not modify source code.
- Does not create GitHub Issues or Jira tasks.
- Does not guarantee detection of every type of technical debt.

## Future Improvements

- Support for additional programming languages.
- GitHub Issues integration.
- Technical debt tracking over time.
- Historical reports and trend analysis.
- Jira integration.
- Automated refactoring suggestions.

## Goal

The primary goal is to explore practical LLM agent engineering: tool calling, state management, conditional graph execution, RAG, evaluation, and production-oriented observability.
