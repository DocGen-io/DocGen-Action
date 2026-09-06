# DocGen-Action

GitHub Action that wraps the DocGen-RAG Docker image and writes documentation into a **persistent** Weaviate cluster.

Part of the M.Sc. thesis system ([DocGen-io](https://github.com/DocGen-io)). Not a public SaaS. Localhost / ephemeral Weaviate is **rejected** — data has to survive between CI runs.

Tree-sitter coverage: NestJS (TypeScript), Spring Boot (Java), ASP.NET (C#) only.

Image: `docker://ghcr.io/DocGen-io/docgen-rag-action:v1` (`action.yml`).

## Example

```yaml
name: Generate Documentation
on:
  push:
    branches: [main]
    paths:
      - 'src/api/**'

jobs:
  docgen:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: DocGen-io/DocGen-Action@main
        with:
          path: 'src/api'
          weaviate-url: ${{ secrets.WEAVIATE_URL }}
          gemini-api-key: ${{ secrets.GEMINI_API_KEY }}
```

Vertex / WIF: pass `google-cloud-project` and `google-cloud-location`, and add `google-github-actions/auth@v2` if you use that path. Ollama: `llm-provider: ollama` and `ollama-url`.

## Inputs (from `action.yml`)

**Secrets:** `weaviate-url` (required, persistent), `weaviate-api-key`, `gemini-api-key` **or** Vertex project/location, `ollama-url`.

**Required:** `path` (API source, default `.`).

**Optional:** `api-dir`, `llm-provider` (default `gemini`), `llm-model` (default `gemini-2.5-flash-lite`), `active-embedder`, `embedding-model`, `chunk-size` (500), `top-k` (2), `auto-group` (false), `api-title`, `api-version`, `base-url`.

Incremental runs use file hashes so unchanged files are skipped. Pass secrets via `${{ secrets.* }}`.

Pipelines: [DocGen-RAG](https://github.com/DocGen-io/DocGen-RAG).

Ali Saleem Hasan — [ali-hasan.me](https://ali-hasan.me)
