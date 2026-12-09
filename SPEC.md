# DebtLens — Technical Specification

**Version:** 0.1  
**Status:** MVP specification

## 1. Project Overview

DebtLens is an AI agent that investigates technical debt in Python repositories.

The system combines deterministic static analysis, Git history inspection, project documentation retrieval, and LLM-based reasoning.

The agent should not simply generate generic code quality recommendations. Every finding must be supported by observable evidence from the repository.

### Main objectives

1. Collect repository context.
2. Detect potential technical debt.
3. Investigate findings using Git history.
4. Compare implementation with documented conventions.
5. Validate findings and assign priorities.
6. Generate a structured report.

## 2. Scope

### Included in MVP

- Public GitHub repositories.
- Python source code.
- Git history analysis.
- Static code analysis.
- Optional RAG over project documentation.
- One LangGraph agent.
- Three tools.
- FastAPI interface.
- LangSmith tracing and evaluation.

### Out of scope

- Automatic code modifications.
- GitHub Issues creation.
- Jira integration.
- Multi-agent architecture.
- Private repository authentication.
- Continuous repository monitoring.
- Support for programming languages other than Python.

## 3. Technology Stack

| Component | Technology |
|---|---|
| Runtime | Python 3.12+ |
| Package manager | uv |
| API | FastAPI |
| Agent orchestration | LangGraph |
| LLM | GigaChat |
| LLM integration | GigaChat-compatible LangChain client |
| Embeddings | GigaChat Embeddings Cloud API |
| Vector database | ChromaDB |
| Git operations | GitPython |
| Static analysis | Ruff, Radon, Python AST |
| Observability | LangSmith |
| Testing | pytest |

The LLM and embedding integrations must be isolated behind service interfaces to simplify future model replacement.

GigaChat credentials and Cloud API configuration must be provided through environment variables.

## 4. System Architecture

```text
                 User
                   |
                   v
                FastAPI
                   |
                   v
              Analysis Service
                   |
                   v
              LangGraph Graph
                   |
          +--------+--------+
          |        |        |
          v        v        v
        Tool 1   Tool 2   Tool 3
          |        |        |
          v        v        v
       GitHub    Static    Git
        /Git    Analysis  History
          |        |        |
          +--------+--------+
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
              FastAPI
```

RAG retrieval is implemented as a dedicated graph node rather than an additional agent tool.

## 5. Data Sources

### 5.1 GitHub API

Used to retrieve:

- Repository metadata.
- Default branch.
- Repository language.
- Basic project information.

### 5.2 Local Git Repository

The repository is cloned locally using GitPython.

Local Git provides access to:

- Commit history.
- File change statistics.
- Diffs.
- File-level change frequency.
- Contributors.
- Blame information (optional).

### 5.3 Project Documentation

Documents considered for RAG:

- README.md
- CONTRIBUTING.md
- ADR documents.
- Architecture documentation.
- Coding conventions.
- Development guidelines.

### 5.4 Source Code

The initial version analyzes:

- Python files.
- Project configuration files.
- Dependency manifests.
- Test directories.

## 6. Agent Tools

The agent has exactly three primary tools.

### Tool 1: get_repository_context

**Purpose:** Collect repository metadata, structure, and relevant documentation.

Input:

```json
{
  "repository_url": "https://github.com/example/project",
  "branch": "main",
  "target_directories": ["src", "tests"]
}
```

Output:

```json
{
  "repository_name": "project",
  "branch": "main",
  "languages": ["Python"],
  "file_tree": [],
  "documentation_files": [],
  "project_metadata": {}
}
```

Implementation:

- GitHub REST API or PyGithub for metadata.
- GitPython for cloning.
- pathlib for filesystem traversal.
- File filtering and size limits.

Responsibilities:

1. Validate repository URL.
2. Clone repository.
3. Identify relevant files.
4. Extract project metadata.
5. Collect documentation.
6. Return structured context.

The tool must not return the entire repository content without limits.

### Tool 2: analyze_code

**Purpose:** Detect objective code quality issues.

Input:

```json
{
  "repository_path": "./data/repos/project",
  "target_files": [],
  "analysis_scope": [
    "complexity",
    "todo",
    "duplication",
    "tests"
  ]
}
```

Output:

```json
{
  "findings": [
    {
      "type": "high_complexity",
      "file": "src/service.py",
      "symbol": "process_order",
      "line": 42,
      "metrics": {
        "cyclomatic_complexity": 18
      },
      "evidence": "Cyclomatic complexity is 18"
    }
  ]
}
```

Implementation:

| Component | Responsibility |
|---|---|
| Ruff | Linting and code quality rules |
| Radon | Cyclomatic complexity and maintainability |
| Python AST | Function structure and TODO/FIXME detection |
| pytest discovery | Test coverage structure and test presence |

The tool should return deterministic findings without LLM-generated explanations.

Note: pytest discovery alone does not establish test coverage. Actual coverage measurement is a separate optional extension.

### Tool 3: inspect_git_history

**Purpose:** Investigate historical changes in potentially problematic files.

Input:

```json
{
  "file_path": "src/service.py",
  "since_days": 90,
  "symbol": "process_order"
}
```

Output:

```json
{
  "file_path": "src/service.py",
  "period_days": 90,
  "commit_count": 28,
  "added_lines": 650,
  "deleted_lines": 410,
  "contributors_count": 4,
  "recent_commits": []
}
```

Implementation:

- GitPython.
- Commit iteration.
- Commit diffs.
- Per-file change statistics.
- Optional git blame.

The initial version focuses on file-level metrics. Function-level historical analysis is a future improvement.

Git metrics are indicators for investigation, not proof of technical debt.

## 7. RAG Architecture

RAG is used to provide architectural and organizational context.

### 7.1 Document ingestion

1. Collect relevant documentation.
2. Split documents into chunks.
3. Generate embeddings using GigaChat Embeddings Cloud API.
4. Store vectors and metadata in ChromaDB.

Suggested metadata:

- repository_name
- file_path
- document_type
- chunk_id

### 7.2 Retrieval

Retrieval runs after initial code analysis.

The agent uses findings to formulate retrieval queries.

Example:

Finding: Business logic is located inside API handlers.

Retrieval query: Project architecture rules for API handlers and service layer responsibilities.

Retrieved documents are added to the graph state.

### 7.3 RAG limitations

- RAG is optional.
- Empty documentation must not break analysis.
- Retrieval results must include source references.
- Embedding generation failures must not prevent basic static analysis.
- Repository-specific indexes must be isolated.

### 7.4 Embedding configuration

Use the official GigaChat Cloud embedding interface through a dedicated embedding service.

Model name, credentials, endpoint, and embedding dimensions must be configurable rather than hardcoded.

## 8. LangGraph Design

### 8.1 Graph Nodes

| Node | Responsibility |
|---|---|
| repository_context | Prepare repository context |
| investigation_agent | Select and execute tools |
| rag_retrieval | Retrieve relevant documentation |
| validate_findings | Validate and deduplicate findings |
| generate_report | Produce final report |

### 8.2 Graph Flow

```text
START
  |
  v
repository_context
  |
  v
investigation_agent
  |
  +----> analyze_code
  |
  +----> inspect_git_history
  |
  +----> get_repository_context
  |
  v
rag_retrieval
  |
  v
validate_findings
  |
  +---- insufficient evidence
  |          |
  |          v
  |    investigation_agent
  |
  v
generate_report
  |
  v
END
```

The investigation agent can select tools based on the available context.

The graph must limit the number of investigation iterations to prevent infinite loops.

A maximum of two additional investigation rounds is recommended for the MVP.

### 8.3 State Definition

Suggested state:

```python
class InvestigationState(TypedDict):
    repository_url: str
    branch: str
    repository_path: str

    repository_context: dict
    analysis_results: list
    git_insights: list
    retrieved_docs: list

    findings: list
    investigation_round: int

    final_report: dict
    errors: list
```

Use typed schemas for tool inputs and outputs.

## 9. Finding Model

Every finding must follow a unified schema.

```json
{
  "id": "finding_001",
  "type": "high_complexity",
  "severity": "high",
  "confidence": 0.92,
  "title": "High complexity in process_order",
  "description": "The function contains too many branching paths.",
  "file_path": "src/service.py",
  "line_start": 42,
  "line_end": 89,
  "evidence": [],
  "related_documents": [],
  "recommendation": "Split the function into smaller components."
}
```

### Severity

- Critical — potentially severe architectural or maintenance risk.
- High — significant maintainability concern.
- Medium — moderate maintenance concern.
- Low — minor improvement opportunity.

### Confidence

Confidence represents how strongly the available evidence supports the finding.

Severity and confidence must be evaluated independently.

The LLM must not invent source locations, metrics, or documentation references.

## 10. FastAPI

### POST /api/v1/analyze

Starts repository analysis.

Request:

```json
{
  "repository_url": "https://github.com/example/project",
  "branch": "main",
  "enable_rag": true
}
```

Response:

```json
{
  "analysis_id": "uuid",
  "status": "queued"
}
```

### GET /api/v1/analyze/{analysis_id}

Returns analysis status.

Possible statuses:

- queued
- running
- completed
- failed

### GET /api/v1/reports/{analysis_id}

Returns the final structured report.

### GET /health

Returns service health.

For the MVP, use a lightweight background execution mechanism with persistent status and report storage. The HTTP request must not remain open for the entire analysis.

A production-grade distributed queue is outside the initial scope.

## 11. LangSmith Observability

LangSmith must be integrated from the beginning.

Track:

- Graph execution.
- Node execution time.
- LLM calls.
- Token usage.
- Tool selection.
- Tool arguments and results.
- Errors and retries.
- Investigation iteration count.

### Evaluation Dataset

Prepare 30–50 test cases.

Include:

- Repositories with known code quality issues.
- Repositories with clean code.
- Repositories with documented architectural conventions.
- Repositories with intentionally introduced technical debt.

### Evaluation Metrics

| Metric | Description |
|---|---|
| Finding Precision | Proportion of valid findings |
| Finding Recall | Proportion of known issues detected |
| Evidence Correctness | Whether evidence supports the finding |
| Severity Accuracy | Correctness of severity assignment |
| Tool Selection Accuracy | Whether appropriate tools were selected |
| Recommendation Quality | Usefulness of recommendations |

Evaluation should distinguish deterministic checks from LLM-based judgments.

## 12. Security and Reliability

Repository contents must be treated as untrusted input.

Requirements:

- Validate GitHub repository URLs.
- Prevent arbitrary local path access.
- Avoid executing repository code.
- Do not run setup.py, install dependencies, or execute arbitrary scripts from cloned repositories.
- Apply repository size and file count limits.
- Set timeouts for external operations.
- Handle GitHub rate limits.
- Keep credentials in environment variables.
- Never expose secrets in logs or LLM prompts.
- Use isolated temporary directories for cloned repositories.

Static analysis must operate on source files without executing them.

## 13. Project Structure

```text
debtlens/
├── app/
│   ├── main.py
│   ├── api/
│   │   └── routes.py
│   ├── agent/
│   │   ├── graph.py
│   │   ├── state.py
│   │   ├── nodes.py
│   │   └── prompts.py
│   ├── tools/
│   │   ├── repository.py
│   │   ├── code_analysis.py
│   │   └── git_history.py
│   ├── analysis/
│   │   ├── complexity.py
│   │   ├── lint.py
│   │   └── ast_analysis.py
│   ├── rag/
│   │   ├── ingestion.py
│   │   ├── retriever.py
│   │   └── embeddings.py
│   ├── services/
│   │   ├── repository_service.py
│   │   └── report_service.py
│   └── schemas/
│       ├── requests.py
│       └── findings.py
├── tests/
│   ├── unit/
│   ├── integration/
│   └── evaluation/
├── data/
├── config/
├── .env.example
├── pyproject.toml
└── README.md
```

## 14. Environment Configuration

Suggested environment variables:

```env
GIGACHAT_CREDENTIALS=
GIGACHAT_MODEL=
GIGACHAT_EMBEDDING_MODEL=

LANGSMITH_TRACING=true
LANGSMITH_API_KEY=
LANGSMITH_PROJECT=debtlens

GITHUB_TOKEN=

CHROMA_PERSIST_DIRECTORY=./data/chroma
REPOSITORY_STORAGE_PATH=./data/repos
```

Actual GigaChat model identifiers and embedding configuration must be verified against the selected Cloud API and client version.

## 15. Implementation Roadmap

### Phase 1 — Git Integration

- Initialize project.
- Implement repository cloning.
- Retrieve commit history.
- Calculate file-level change frequency.
- Calculate code churn.
- Generate a basic report.

Acceptance criteria: successfully analyze a public Python repository without using an LLM.

### Phase 2 — Static Analysis

- Integrate Ruff.
- Integrate Radon.
- Implement AST-based TODO/FIXME detection.
- Normalize findings.

Acceptance criteria: produce structured findings with file locations and objective evidence.

### Phase 3 — RAG

- Implement document ingestion.
- Integrate GigaChat embeddings.
- Set up ChromaDB.
- Implement retrieval.
- Add repository-specific indexes.

Acceptance criteria: retrieve relevant architectural rules and associate them with code findings.

### Phase 4 — LangGraph

- Implement State.
- Implement three tools.
- Implement investigation agent.
- Add conditional edges.
- Add finding validation.
- Implement report generation.

Acceptance criteria: agent can investigate a repository using multiple tools and produce an evidence-based report.

### Phase 5 — FastAPI

- Implement analysis endpoint.
- Add analysis status management.
- Add report retrieval.
- Add error handling.

Acceptance criteria: run an analysis through HTTP and retrieve its result.

### Phase 6 — LangSmith

- Integrate tracing.
- Prepare evaluation dataset.
- Implement evaluators.
- Run experiments with prompts and models.

Acceptance criteria: inspect full agent traces and compare evaluation results across experiments.

### Phase 7 — Finalization

- Add tests.
- Add Docker support.
- Add configuration documentation.
- Prepare demo repositories.
- Document known limitations.

## 16. MVP Definition of Done

The MVP is considered complete when:

1. A user can submit a public GitHub repository URL.
2. The application clones the repository safely.
3. Static analysis produces structured findings.
4. Git history analysis identifies frequently modified files.
5. RAG retrieves relevant project documentation when enabled.
6. LangGraph agent investigates findings using its tools.
7. The system generates a structured report with evidence and recommendations.
8. FastAPI exposes analysis status and reports.
9. LangSmith records agent execution traces.
10. Automated tests and a basic evaluation dataset are available.

## 17. Future Extensions

Potential future development directions:

- GitHub Issues integration.
- Jira integration.
- Technical debt backlog.
- Historical tracking of findings.
- Regression detection.
- Multi-language support.
- Automated refactoring proposals.
- Periodic repository analysis.
