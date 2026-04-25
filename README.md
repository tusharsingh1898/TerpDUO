# Terp-Duo

Terp-Duo is a local-first research assistant built for the UMD hackathon. It lets you ingest papers, notes, and drafts into isolated project vaults, retrieve the most relevant evidence locally, redact sensitive content before any outbound request, and then route the query through a configurable LLM stack.

The goal is simple: make research workflows feel smarter without uploading an entire unpublished corpus to the cloud.

## What it does

- Creates per-project vaults with isolated local storage
- Ingests `.pdf`, `.txt`, and `.md` files into a local ChromaDB index
- Retrieves top matching chunks for a question using local embeddings
- Redacts emails, IPs, filesystem paths, keys, and custom regex matches before sending anything out
- Routes requests across multiple providers with fallback support
- Supports multiple research personas:
  - Researcher
  - Peer Reviewer #2
  - Innovation Gap Finder
  - Citation Auditor
- Generates BibTeX bundles from local PDFs
- Audits whether LaTeX citations actually support the claims they are attached to
- Logs model routing, prompt size estimates, redactions, and latency in a transparency panel

## Why it exists

Typical chat tools are convenient, but they are a bad fit for sensitive research work:

- they reset context every session
- they encourage uploading raw documents
- they rarely show what actually got sent
- they hallucinate citations and page numbers

Terp-Duo is designed around the opposite assumptions:

- keep the corpus local
- send the minimum necessary context
- show the exact route and redactions
- let the user switch between explanation, critique, and audit modes

## How it works

```text
files -> local parsing -> chunking -> local embeddings -> ChromaDB
     -> retrieve top-k snippets -> redact outbound text
     -> route across providers -> render answer + transparency log
```

More concretely:

1. A user creates a vault.
2. Uploaded papers are copied into that vault and chunked.
3. Chunks are embedded locally with `sentence-transformers`.
4. The vector index is stored on disk in ChromaDB.
5. A user asks a question.
6. Terp-Duo retrieves the most relevant chunks locally.
7. Outbound text is scrubbed through the redaction pipeline.
8. The request is sent to the first configured provider in the route.
9. If that provider fails, Terp-Duo falls back to the next one.
10. The response and egress metadata are shown in the UI.

## Provider routing

The current default provider order is:

```text
anthropic -> gemini -> groq -> openrouter -> ollama -> echo
```

- `anthropic`: primary Claude path
- `gemini`: Google fallback
- `groq`: fast OpenAI-compatible fallback
- `openrouter`: free/aggregated router fallback
- `ollama`: fully local model route
- `echo`: last-resort local fallback that returns retrieved evidence instead of a normal LLM answer

You can change the route order in `.env` with:

```bash
TERPDUO_LLM_ORDER=anthropic,gemini,groq,openrouter,ollama,echo
```

## Research modes

Terp-Duo changes behavior by swapping the system prompt:

- `Researcher`: grounded synthesis and comparison
- `Peer Reviewer #2`: criticism, weaknesses, missing controls
- `Innovation Gap Finder`: missing experiments, baselines, or metrics
- `Citation Auditor`: support checking for LaTeX citation claims

## Project structure

```text
terp-duo/
├── app.py
├── run.sh
├── requirements.txt
├── .env.example
├── .streamlit/
│   └── config.toml
├── terpduo/
│   ├── __init__.py
│   ├── citations.py
│   ├── claude_client.py
│   ├── ingestion.py
│   ├── prompts.py
│   ├── redaction.py
│   └── vault.py
├── tests/
│   └── smoke_test.py
└── demo_corpus/
```

## Main modules

- `app.py`
  Streamlit UI, interaction flow, and transparency display

- `terpduo/vault.py`
  Vault creation, metadata, Chroma paths, and vault deletion

- `terpduo/ingestion.py`
  File parsing, chunking, embedding, and retrieval

- `terpduo/redaction.py`
  Outbound scrubbing for sensitive text

- `terpduo/claude_client.py`
  Provider routing, fallback logic, prompt construction, and transparency entries

- `terpduo/prompts.py`
  Mode-specific system prompts

- `terpduo/citations.py`
  BibTeX helpers and LaTeX citation extraction

## Run locally

### 1. Move into the project

```bash
cd /Users/tusu18/Documents/terp-duo
```

### 2. Create the environment file

```bash
cp .env.example .env
```

### 3. Add at least one provider

Example options:

```bash
ANTHROPIC_API_KEY=
GEMINI_API_KEY=
GROQ_API_KEY=
OPENROUTER_API_KEY=
OLLAMA_MODEL=
```

You only need one real provider to get started. `OLLAMA_MODEL` is useful if you want a local route. `echo` is always available as a fallback, but it is not a full model.

### 4. Start the app

```bash
./run.sh
```

Then open:

[http://localhost:8501](http://localhost:8501)

## Manual run

If you do not want to use `run.sh`:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

## Example workflow

1. Create a vault for one project or paper set.
2. Ingest a few PDFs or notes.
3. Ask a research question in `Chat workspace`.
4. Switch modes if you want critique or gap-finding instead of explanation.
5. Use `BibTeX + audit` to generate a `.bib` bundle or check LaTeX citations.
6. Inspect `Transparency log` to see route attempts, redactions, and prompt sizes.

## Privacy model

Terp-Duo is local-first, not cloud-first.

- source files stay on your machine
- embeddings are generated locally
- retrieval happens locally
- only retrieved snippets plus the current question are sent outbound
- outbound text is scrubbed before routing
- each vault is isolated on disk

The transparency tab is intentionally part of the product, not just a debug tool.

## Current limitations

- PDF parsing is still based on `pypdf`, so scanned or complex academic PDFs can degrade badly
- chunking is paragraph-based, not fully structure-aware
- retrieval is currently dense-vector only
- BibTeX extraction is heuristic and local-only
- the UI is optimized for demos and iteration, not yet for production deployment

## Dependencies

Core Python dependencies:

- `streamlit`
- `anthropic`
- `chromadb`
- `sentence-transformers`
- `pypdf`
- `python-dotenv`
- `tiktoken`
- `watchdog`
- `bibtexparser`

## Testing

Run the smoke tests with:

```bash
.venv/bin/python tests/smoke_test.py
```

## License

MIT
