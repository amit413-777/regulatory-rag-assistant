# Regulatory RAG Assistant: project rules

## Purpose
A question-answering assistant over the EU AI Act and NIST's AI risk framework. Every answer cites its source, uses the law as it stands now, and refuses when the documents don't cover the question.

This is a **learning project**. Amit must be able to explain and defend every line in an interview. Finishing fast matters less than understanding.

Read before starting work: `docs/requirements.md`, `docs/architecture.md`, `docs/decisions.md`, `PROGRESS.md`.

## How to work with Amit
1. Explain each new concept in a few plain sentences before it is used, with one small example.
2. Amit writes the core code listed below. Give the function signature, the expected behaviour and one test, then stop and wait. Give hints before solutions.
3. If he is stuck after two attempts, show the solution and ask him to explain it back.
4. Disagree plainly when he is wrong. Never say code works unless it was run.
5. When fixing a bug, change only the affected part.
6. Work only on the current phase in `PROGRESS.md`. Do not build ahead.

### Amit writes
Chunking, vector search, BM25 and rank fusion, the answer prompt, the refusal rule, evaluation metrics, golden questions.

### Claude may write
Config, logging, file loading, test scaffolding, the simple UI, Dockerfile, CI file. Explain each briefly.

## Code rules
- Python 3.11, type hints, small functions, plain `.py` files in `src/`. No notebooks.
- Write the least code that meets the requirement. No LangChain or LlamaIndex (see `docs/decisions.md`).
- Every core function has a test in `tests/`, run with `pytest`.
- The shell is Windows PowerShell 5.1: do not join commands with `&&`.
- Edit files with the normal edit tool, one file at a time, so Amit can review each change. Don't use long scripts to edit files.
- Ask before adding a dependency, and say why it is needed.
- Ask before every commit and push.

## Never
- Never put API keys in code, commits, logs or chat. They live in `.env`, which is git-ignored.
- Never use any employer data, code, schema, query, screenshot or internal name.
- Never invent results. Every number in the README must come from a saved file in `evals/results/`.
- Never tune on the held-out test questions (see `docs/requirements.md`).

## End of each session
Update `PROGRESS.md`: what was done, what was learned, what is next.
