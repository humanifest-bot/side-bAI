# side-bAI build plan

## Goal

Demonstrate a cloud lead directing local document search and optional local extraction. The lead receives compact evidence with access to original sources. The local worker must never decide the final conclusion.

## Scope and decisions

- Python 3.11+, standard library and SQLite with FTS5. Work on UTF-8 `.txt` and `.md` files.
- The lead supplies a JSON plan with separate searches for supporting and contrary evidence. The CLI executes the searches locally.
- Optional Ollama extraction uses a model already installed at `127.0.0.1:11434`. No model installation or download is performed.
- Source lines, file hashes and relative paths identify evidence. Verify the packet against the original files before relying on it.
- The CLI can be called from a local Codex session. A dedicated MCP server and unattended cloud API orchestration are future work.

## Stages

1. **Implemented** — Index local text and retrieve ranked lines for each lead query. Preserve source references and query labels.
2. **Implemented** — Verify source hashes and exact lines. Optionally ask a local Ollama model to select exact quotes from retrieved lines, retaining all candidates for review.
3. **Pilot** — Use a synthetic collection and then an authorized real collection. Compare recall against a human review, including contrary evidence and material missed by search.
4. **Measure** — Record lead context size, elapsed time, local resource use, and cloud allowance before and after comparable tasks. Usage estimates depend on the provider and task.
5. **Decide** — Add PDF parsing, richer retrieval or MCP tools only when the pilot identifies a need. Add cloud API orchestration only with a spending limit and explicit data handling rules.

## Acceptance criteria for the pilot

- The same source bytes and plan produce the same ranked results.
- Every returned passage can be traced to its original file and line, and changed or missing sources fail verification.
- Optional model output cannot introduce a quote absent from its candidate. Extraction failures remain visible.
- The lead can request further searches and inspect original sources. Recall is measured on a separately reviewed sample, including contradictions.
- Compare quality and total cloud usage with the current workflow before claiming savings.

## Deferred

Model downloads, installation, performance benchmarking, PDF and OCR support, MCP integration, cloud API keys, and automated web research. No quality or savings claims have been validated on a real collection.
