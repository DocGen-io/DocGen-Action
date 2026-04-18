# DocGen — AI Documentation Generator 

Automatically analyze your REST API codebase and sync AI-powered semantic documentation to your Weaviate vector database — on every push.

## Quick Start

Create a workflow file in your repository at `.github/workflows/docs.yml`:

```yaml
name: Generate Documentation
on:
  push:
    branches: [main]
    paths:
      - 'src/api/**' # Only trigger when API code changes

jobs:
  docgen:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0 # Important for incremental hash checks!
          
      - uses: DocGen-io/docgen-action@main
        with:
          path: 'src/api'
          weaviate-url: ${{ secrets.WEAVIATE_URL }}
          gemini-api-key: ${{ secrets.GEMINI_API_KEY }}
```

## Prerequisites

1. **A persistent Weaviate instance** — [Get a free cluster](https://console.weaviate.cloud)
2. **A Gemini API key** — [Get one here](https://aistudio.google.com/app/apikey)
   - *Alternatively, a Vertex AI Google Cloud Project/Location.*
3. **Add them as GitHub Secrets** in your repo → Settings → Secrets → Actions

## Inputs Reference

###  Secrets (pass via `${{ secrets.* }}`)

| Input | Required | Description |
|---|---|---|
| `weaviate-url` |  | Persistent Weaviate Cloud or self-hosted URL. **Localhost/Transient is rejected.** |
| `weaviate-api-key` | No | Auth key for your Weaviate cluster |
| `gemini-api-key` | If using standard Gemini | Google Gemini API key |
| `google-cloud-project` | If using Vertex AI | GCP Project ID |
| `google-cloud-location` | If using Vertex AI | GCP Location (e.g. `us-central1`) |
| `ollama-url` | If using Ollama | Your Ollama server network URL |

###  Required Inputs

| Input | Default | Description |
|---|---|---|
| `path` | `.` | Local Repo directory containing the API source code |

###  Optional Tuning Config

| Input | Default | Description |
|---|---|---|
| `api-dir` | `""` | Subdirectory filter within `path` |
| `llm-provider` | `gemini` | LLM provider: `gemini` or `ollama` |
| `llm-model` | `gemini-2.5-flash-lite` | Model name for code analysis |
| `active-embedder` | `gemini` | Embedder provider: `gemini` or `ollama` |
| `embedding-model` | `gemini-2.5-flash-lite` | Model used for embedding |
| `chunk-size` | `500` | Max characters per code chunk |
| `top-k` | `2` | Retrieval depth for semantic search |
| `auto-group` | `false` | Automatically cluster related endpoints |
| `api-title` | `API Documentation` | Title in the generated OpenAPI spec |
| `api-version` | `1.0.0` | Version string in OpenAPI spec |
| `base-url` | `http://localhost:3000` | Mocked Base URL of the API inside specs |

## Supported Frameworks

DocGen automatically detects the following AST patterns via AST Tree-Sitter:
- **NestJS** (TypeScript)
- **SpringBoot** (Java)
- **.NET** (C#)

## How It Works Under The Hood
DocGen utilizes a pre-compiled headless Docker container Image (published directly from the `DocGen-io` Core repo). Because GitHub downloads the cache-ready image rather than re-installing Python and thousands of dependencies every run, pipeline spinups trigger practically instantly!

It deeply performs **incremental analysis** — securely tracking file hashes to ensure that Weaviate strictly updates what's actively changed, shielding against thousands of wasteful LLM tokens being burned sequentially.

---
**License**: MIT
