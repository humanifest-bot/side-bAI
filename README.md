# side-bAI

A small proof of concept for a cloud research lead using local document processing. The lead writes a search plan, the worker returns source lines, and the lead checks the evidence and reaches a conclusion.

The default workflow uses Python and SQLite FTS5. It needs no cloud API key, model or network connection. An optional extractor can ask an already running local Ollama instance to select quotations. This repository does not install or download models.

## Quick start

Use Python 3.11 or newer with SQLite FTS5 enabled. From the repository root:

~~~sh
export PYTHONPATH="$PWD/src"
work_dir=$(mktemp -d)
python3 -m local_research_worker.cli index examples/documents "$work_dir/index.sqlite"
python3 -m local_research_worker.cli collect "$work_dir/index.sqlite" examples/plan.json > "$work_dir/packet.json"
python3 -m local_research_worker.cli verify examples/documents "$work_dir/packet.json"
cat "$work_dir/packet.json"
~~~

The example documents are fictional. The index is created exclusively and an existing file is never overwritten by the index command. Keep the index outside the source directory. If indexing fails, the new index may be incomplete.

Alternatively, install the package in a virtual environment with `python3 -m pip install -e .` and use the `side-bai` command. The `research-worker` command remains available.

## Lead workflow

1. Write a plan in the format shown in [examples/plan.json](examples/plan.json). Include searches for supporting evidence, contrary evidence and alternative explanations.
2. Index a directory of UTF-8 text or Markdown files. Each nonempty line becomes a searchable record.
3. Run `collect` with the plan and review the returned candidate lines. The default is 20 results per query. Use `--limit` to change it.
4. Run `verify` against the original directory. A changed file or mismatched line causes verification to fail.
5. Give the lead the packet and access to the originals. Request additional searches when coverage is uncertain.

The packet records relative paths, line numbers, file hashes, text and query labels. Labels identify the search that found a line. They do not establish whether the line supports a claim. Search can miss relevant evidence, particularly when it uses different wording.

Codex can invoke these commands in its local execution environment. A ChatGPT conversation can also use a manually supplied packet. A dedicated MCP server is planned. Each cloud model request still consumes its applicable allowance or API budget.

## Optional local extraction

After separately setting up Ollama and installing `qwen3.5:4b`, run:

~~~sh
python3 -m local_research_worker.cli extract examples/documents "$work_dir/packet.json" > "$work_dir/extracted.json"
~~~

The command verifies the source files, then sends up to 20 candidate lines to the local Ollama endpoint at `127.0.0.1:11434`. It retains all candidates and records the model's exact quotations or errors by candidate index. A quote must occur in the original line. An empty quote means the model selected nothing. Extraction errors produce a nonzero exit status.

Ollama must be configured to use a local model. Review its configuration and any network policy before processing sensitive material. The model can miss relevant lines or select misleading excerpts. Review surrounding source text before drawing conclusions.

## Development

See [BUILD_PLAN.md](BUILD_PLAN.md) for scope, acceptance criteria and deferred work. The implementation uses the standard library and has no runtime package dependencies. No real research records or credentials belong in this repository.

## License

MIT. See [LICENSE](LICENSE).
