# CLAUDE.md

This file gives Claude Code (and other AI assistants) the context needed to work in this repository.

## What this repo is

A workshop project (KIIT Coded Agents Workshop) for building a **UiPath Coded Agent** using **LangGraph** and **UiPath's LangChain integration** (`uipath-langchain`). The agent retrieves context from a UiPath Context Grounding index and uses an LLM (via `UiPathChat`) to generate exam-style study questions from that context.

Reference docs: UiPath Coded Agents — https://uipath.github.io/uipath-python/

## Repository layout

- `main.py` — the entire agent implementation: a single-node LangGraph graph (`generate_questions`) that retrieves context from a `ContextGroundingRetriever` and prompts an LLM to generate questions/answers, writing the result to `questions.txt`.
- `commands.txt` — the setup/CLI command sequence used to scaffold and initialize a UiPath coded agent project (see Development Workflow below).
- `README.md` — one-line pointer to the UiPath Coded Agents docs.
- `AI_Student_HandbookXII.pdf`, `IEM_Management.pdf` — source documents intended to be indexed into the UiPath Context Grounding index (`AINotesIndex`) that `main.py` queries at runtime. These are workshop content, not code.

There is no build system, package manifest (`pyproject.toml`/`requirements.txt`), test suite, or lint config in this repo — it's a minimal single-file example.

## Core architecture (`main.py`)

- **`GraphState`** (pydantic `BaseModel`): graph input, a single `topic: str` field.
- **`GraphOutput`** (pydantic `BaseModel`): graph output, a single `questions: str` field.
- **`context_grounding`**: a `ContextGroundingRetriever` pointed at index `AINotesIndex` in folder `CodedAgents`, returning top 5 results.
- **`generate_questions`** node (async): fetches context for `state.topic`, builds a system prompt (answer only from retrieved context) and human prompt (generate exam questions + answers for the topic), calls `llm.ainvoke(...)`, writes the raw response to `questions.txt`, and returns `GraphOutput`.
- **`llm`**: `UiPathChat` configured with `model="gpt-5-2025-08-07"`, `temperature=0`, `max_tokens=128000`.
- **Graph**: `StateGraph(GraphState, output=GraphOutput)` with a single edge chain `START -> generate_questions -> END`, compiled into the module-level `graph` object that UiPath's runtime invokes.

Error handling: `generate_questions` catches all exceptions, logs them, and returns a `GraphOutput` with a generic error message rather than raising — keep this pattern if you touch this function so the graph never crashes UiPath's calling process.

## Development workflow

Setup sequence (from `commands.txt`), run in order from the repo root:

```
python -m venv .venv
.venv\Scripts\activate          # Windows; use `source .venv/bin/activate` on macOS/Linux
pip install uipath-langchain
uipath new KIITAgent
uipath auth
uipath init
```

- `uipath new KIITAgent` scaffolds a new coded agent project named `KIITAgent`.
- `uipath auth` authenticates the local CLI against a UiPath Orchestrator/tenant.
- `uipath init` initializes the project's UiPath-specific config (e.g. `uipath.json`) for the agent defined in `main.py`.
- There is no `uipath run`/test command captured yet in this repo; if you add one, append it to `commands.txt` in sequence rather than replacing existing lines, since it's meant to be a runnable transcript.

## Conventions to follow

- Keep `main.py` as the single entry point exposing a module-level `graph` — that's the object UiPath's coded-agent runtime looks for.
- Preserve the `GraphState` / `GraphOutput` pydantic contract; if you add fields, keep them minimal and typed, matching the existing single-field style.
- Keep prompts driven strictly by retrieved context (no external knowledge) per the existing system prompt's rules — this is a deliberate constraint for exam-question generation accuracy.
- Don't commit secrets (UiPath auth tokens, API keys) — `uipath auth` stores credentials outside the repo; never hardcode them in `main.py`.
- This repo has no automated tests or CI. When changing `main.py`, verify manually by running the graph (e.g. via the UiPath CLI or a local script invoking `graph.ainvoke(...)`) rather than assuming correctness.
