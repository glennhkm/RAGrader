# Developer Guide

This guide takes you from a fresh clone to a running RAGrader, a Moodle site with the plugins, and a full local test run. Every command was run on a clean checkout; the "Expected" lines show what success looks like.

- Just want to try it? Do [1. Prerequisites](#1-prerequisites), [2. Get the code](#2-get-the-code) and one path from [3. Choose how to run the backend](#3-choose-how-to-run-the-backend).
- Changing code? Also read [6. Run the tests](#6-run-the-tests) and [CONTRIBUTING.md](../CONTRIBUTING.md).
- Deploying for real users? Use the [Production Deployment Guide](deployment.md) instead.

## Contents

1. [Prerequisites](#1-prerequisites)
2. [Get the code](#2-get-the-code)
3. [Choose how to run the backend](#3-choose-how-to-run-the-backend)
4. [Configure the backend (`.env`)](#4-configure-the-backend-env)
5. [Run Moodle with the plugins](#5-run-moodle-with-the-plugins)
6. [Run the tests](#6-run-the-tests)
7. [Troubleshooting](#7-troubleshooting)
8. [Repository map](#8-repository-map)

## 1. Prerequisites

| Tool | Version | Needed for |
|---|---|---|
| Git | any recent | cloning |
| Docker Engine + Docker Compose v2 (`docker compose`, not `docker-compose`) | Docker 24+ | every Docker path, integration tests, local Moodle |
| Python | **3.12** (what CI and the Docker image use), with `venv` | backend in a virtualenv, unit tests, CLI |
| PHP CLI | 8.1+ | `make lint-php` |
| `zip`, `make`, `bash` | any | `make build-plugins` and the other `make` targets |
| `curl` | any | the health checks below |

On Debian and Ubuntu, `python3.12 -m venv` also needs the `python3.12-venv` package (`sudo apt install python3.12-venv`); without it the command fails with `ensurepip is not available`. Alternatively, [uv](https://docs.astral.sh/uv/) can create the environment: `uv venv --python 3.12 .venv`, then `uv pip install -r requirements.txt`.

Operating system: Linux or macOS. On Windows, use WSL2 with Docker Desktop's WSL integration.

Hardware:

- Backend with a cloud model, or with the stub model: 2 CPU cores and 2 GB of free RAM are enough.
- Bundled Ollama (path A): about 8 GB of free RAM and 6 GB of disk for `qwen2.5:7b-instruct` and `bge-m3`. A GPU is not required, but grading on a CPU takes tens of seconds per answer.
- Local Moodle (section 5): about 2 GB of RAM and 1 GB of disk for the Moodle code.

Check your tools:

```bash
git --version
docker --version && docker compose version
python3.12 --version
php --version
```

## 2. Get the code

```bash
git clone https://github.com/glennhkm/RAGrader.git
cd RAGrader
```

All commands below start from the repository root unless they say `cd backend`.

## 3. Choose how to run the backend

| Path | Model | API keys | Best for |
|---|---|---|---|
| [A. Docker + bundled Ollama](#path-a-docker--bundled-ollama-no-keys) | local `qwen2.5:7b-instruct` | none | trying RAGrader offline |
| [B. Docker + a cloud model](#path-b-docker--a-cloud-model) | OpenRouter, Groq, OpenAI, … | one LLM key + one embedding key | realistic grades on a laptop |
| [C. Python virtualenv + stub model](#path-c-python-virtualenv--stub-model-backend-development) | deterministic stub | none | backend development, fast restarts, debugging |
| [D. Production stack](#path-d-production-stack) | any | depends | servers; see [deployment.md](deployment.md) |

Paths A and B use `backend/docker-compose.dev.yml`: one API container with embedded Chroma, no Redis and no load balancer. Its data lives in the Docker volume `api_data`.

### Path A: Docker + bundled Ollama (no keys)

```bash
cd backend
cp .env.dev.example .env.dev
docker compose -f docker-compose.dev.yml --profile local up -d --build
docker compose -f docker-compose.dev.yml exec ollama ollama pull qwen2.5:7b-instruct   # ~4.7 GB
docker compose -f docker-compose.dev.yml exec ollama ollama pull bge-m3                # ~1.2 GB
curl -fsS http://127.0.0.1:8000/health
```

Expected: `{"status":"healthy","version":"1.5.0"}`. The first build takes a few minutes.

Then [try a grading](#try-a-grading).

### Path B: Docker + a cloud model

1. Get keys. A common choice is one [OpenRouter](https://openrouter.ai/) key, which serves both the chat model and the `baai/bge-m3` embeddings. Any OpenAI-compatible endpoint works (OpenAI, Groq, a vLLM server, …).
2. Create the env file and edit the LLM and embedding lines:

   ```bash
   cd backend
   cp .env.dev.example .env.dev
   ```

   ```dotenv
   LLM_PROVIDER=openai_compatible
   LLM_BASE_URL=https://openrouter.ai/api/v1
   LLM_API_KEY=sk-or-v1-...
   LLM_MODEL=openai/gpt-oss-120b

   EMBEDDING_PROVIDER=openai_compatible
   EMBEDDING_BASE_URL=https://openrouter.ai/api/v1
   EMBEDDING_API_KEY=sk-or-v1-...
   EMBEDDING_MODEL=baai/bge-m3
   ```

3. Start it without the Ollama profile:

   ```bash
   docker compose -f docker-compose.dev.yml up -d --build
   curl -fsS http://127.0.0.1:8000/health
   ```

Cloud providers charge per token and receive the answers you grade. Use a key with a spending limit, and do not send real student work to a provider your institution has not approved.

### Path C: Python virtualenv + stub model (backend development)

No Docker and no model: the backend runs from your checkout and calls a small stub server (`backend/integration_tests/stub_ai.py`) that returns fixed grades and hash-based embeddings. Use it to work on the API, ingestion or retrieval; the grades themselves are meaningless.

```bash
cd backend
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Terminal 1, the stub model:

```bash
cd backend && source .venv/bin/activate
python -m uvicorn integration_tests.stub_ai:app --port 9000
```

Terminal 2, the API. The variables below override `backend/.env` if you have one:

```bash
cd backend && source .venv/bin/activate
export LLM_PROVIDER=openai_compatible LLM_BASE_URL=http://127.0.0.1:9000/v1 LLM_MODEL=stub
export EMBEDDING_PROVIDER=openai_compatible EMBEDDING_BASE_URL=http://127.0.0.1:9000/v1 EMBEDDING_MODEL=stub-embed
export CHROMA_CLIENT_MODE=persistent CHROMA_PERSIST_DIRECTORY=./data/chroma_db DISTRIBUTED_LOCK_ENABLED=false
python run_api.py
```

Expected in a third terminal: `curl -fsS http://127.0.0.1:8000/health` prints `{"status":"healthy","version":"1.5.0"}`, and <http://127.0.0.1:8000/docs> shows the interactive API reference.

To use a real model instead of the stub, put the settings from path B (with `CHROMA_CLIENT_MODE=persistent`) in `backend/.env` and skip the stub.

### Path D: Production stack

`backend/docker-compose.yml` runs HAProxy, two or more API replicas, a Chroma server and Redis. It needs `backend/.env` (from `.env.example`) and a `chown` of the data folders; follow [deployment.md](deployment.md). `make up`, `make down` and `make logs` wrap it.

### Try a grading

With any path running, the CLI ingests the sample Week 1–4 notes and grades a Week 4 quiz scoped to Weeks 1–3. The CLI needs the packages of `backend/requirements-cli.txt` (also part of `requirements.txt`), so activate the virtualenv from path C first, or install that file into another environment. From the repository root:

```bash
source backend/.venv/bin/activate
RAG_API_URL=http://127.0.0.1:8000 ./examples/week1_to_week4_quiz/run_demo.sh
```

Expected: one `OK   week-N.txt: … chunks` line per week, `Graded 4/4 rows (… flagged for review)`, then `==> Results written to …/graded.csv`. The CSV gains `score`, `confidence`, `needs_review`, `feedback`, `citations` and `error` columns; no citation points to `week-4.txt`. See [the example's README](../examples/week1_to_week4_quiz/README.md).

One answer at a time:

```bash
cd backend
python -m src.cli grade --namespace net-101-demo --module week-1 \
  --question "What does the transport layer do?" \
  --answer "It moves data between processes using ports, with TCP or UDP."
```

Expected: JSON with `"success": true`, a `score`, `feedback`, `citations` and `confidence`.

Stop the dev stack with `docker compose -f docker-compose.dev.yml down` (add `-v` to delete its data and the downloaded Ollama models).

## 4. Configure the backend (`.env`)

### Which file is read

| How you run the backend | File | Template |
|---|---|---|
| `docker-compose.dev.yml` (paths A, B) | `backend/.env.dev` | `backend/.env.dev.example` |
| `docker-compose.yml` (path D, production) | `backend/.env` | `backend/.env.example` |
| `python run_api.py` (path C) and the CLI | `backend/.env`, then the shell environment | either template |

Variables already set in the shell win over the file. `.env` and `.env.*` are git-ignored except the two templates; never commit a real one.

### The settings that matter

Both templates document every variable in comments. These are the ones you are likely to change:

| Variable | What it does | Typical values |
|---|---|---|
| `LLM_PROVIDER` | how the chat model is called | `openai_compatible` (one endpoint), `provider_chain` (ordered fallback, production default), `local` (in-process GGUF) |
| `LLM_BASE_URL`, `LLM_API_KEY`, `LLM_MODEL` | the endpoint, key and model for `openai_compatible` | `http://ollama:11434/v1` + `qwen2.5:7b-instruct`; `https://openrouter.ai/api/v1` + `openai/gpt-oss-120b` |
| `LLM_PROVIDER_ORDER`, `GROQ_API_KEY`, `OPENROUTER_API_KEY`, `LLM_CUSTOM_<N>_*` | the fallback chain of `provider_chain` | `groq,openrouter` |
| `EMBEDDING_PROVIDER`, `EMBEDDING_BASE_URL`, `EMBEDDING_API_KEY`, `EMBEDDING_MODEL` | the embedding model | `openai_compatible` + `bge-m3`; `huggingface` + `BAAI/bge-m3` (needs `HUGGINGFACE_API_TOKEN`); `local` (needs the local extras) |
| `API_AUTH_TOKEN` | when set, every endpoint except `/` and `/health` requires `Authorization: Bearer <token>` | a long random string in production; the CLI reads it as `RAG_API_TOKEN` |
| `CHROMA_CLIENT_MODE` | `http` talks to the Chroma server (production stack); `persistent` stores vectors in `CHROMA_PERSIST_DIRECTORY` | `persistent` outside the production stack |
| `DISTRIBUTED_LOCK_ENABLED`, `REDIS_URL` | Redis locks shared by API replicas | `true` only with Redis (production stack) |
| `PROMPT_LANGUAGE` | language of the grading prompt and feedback | `auto`, `en`, `id` |
| `RETRIEVAL_TOP_K`, `ENABLE_RERANKING`, `RERANKER_TYPE` | how many passages reach the model, and how they are re-ordered | see [deployment.md §6](deployment.md#6-model-providers) |
| `LOG_LEVEL` | `INFO` never logs student or document content; `DEBUG` does | `INFO` |

More provider recipes (vLLM, LM Studio, llama.cpp, TEI, local embeddings and rerankers, vision captioning): [deployment.md §6](deployment.md#6-model-providers).

Changing the embedding provider or model on a backend that already has materials makes those collections return HTTP 409. Delete and re-ingest the materials, or start from an empty data volume.

## 5. Run Moodle with the plugins

`dev/moodle/docker-compose.yml` starts a throwaway Moodle and PostgreSQL. It mounts the four plugin folders from `moodle-plugins/` into the Moodle code, so your edits are live, and it joins the backend's Docker network, so Moodle reaches the API by its service name.

1. Start the backend with path A, B or D first. Both backend compose files create the network `backend_default`.

2. Get the Moodle code (about 500 MB) and make its root writable for the installer, which writes `config.php` there:

   ```bash
   git clone --depth 1 -b MOODLE_405_STABLE https://github.com/moodle/moodle.git dev/moodle/moodle
   chmod a+w dev/moodle/moodle
   ```

3. Start Moodle and install it. Pick your own admin password:

   ```bash
   docker compose -f dev/moodle/docker-compose.yml up -d --wait
   docker compose -f dev/moodle/docker-compose.yml exec web chown www-data /var/www/moodledata
   docker compose -f dev/moodle/docker-compose.yml exec -u www-data web php admin/cli/install.php \
     --non-interactive --agree-license --lang=en \
     --wwwroot=http://localhost:8090 --dataroot=/var/www/moodledata \
     --dbtype=pgsql --dbhost=db --dbname=moodle --dbuser=moodle --dbpass=moodle \
     --fullname="RAGrader Dev" --shortname=ragrader \
     --adminuser=admin --adminpass='choose-a-password' --adminemail=admin@example.com
   ```

   Expected: the install ends with `Installation completed successfully.`, and the four RAGrader plugins are installed with it because they are already mounted.

4. Point the plugins at the backend. Use `http://api:8000` for the dev stack (paths A and B), or `http://load-balancer:8000` for the production stack:

   ```bash
   M="docker compose -f dev/moodle/docker-compose.yml exec -u www-data web php admin/cli/cfg.php"
   $M --component=mod_airagmaterial   --name=serverurl  --set=http://api:8000
   $M --component=mod_airagassign     --name=serverurl  --set=http://api:8000
   $M --component=local_assign_ai_rag --name=server_url --set=http://api:8000
   $M --component=aiprovider_rag      --name=serverurl  --set=http://api:8000
   ```

   If the backend has `API_AUTH_TOKEN`, also set `apikey` (`api_key` for `local_assign_ai_rag`) to the same value.

5. Open <http://localhost:8090> and log in as `admin`. Create a course, add an **AI RAG Material** with a few files, then an **AI RAG Assignment** linked to it.

6. Run cron whenever something should happen in the background (vectorizing materials, grading queued answers). The container has no cron daemon:

   ```bash
   docker compose -f dev/moodle/docker-compose.yml exec -u www-data web php admin/cli/cron.php
   ```

After editing plugin code, purge caches (Site administration → Development → Purge all caches). After changing a `version.php`, run the upgrade:

```bash
docker compose -f dev/moodle/docker-compose.yml exec -u www-data web php admin/cli/upgrade.php --non-interactive
```

**Moodle 5.1 and later** keep the web root in `public/` and Moodle 5.3 needs PostgreSQL 17 (the default here). Clone another branch and set the two path variables:

```bash
git clone --depth 1 -b MOODLE_503_STABLE https://github.com/moodle/moodle.git dev/moodle/moodle
chmod a+w dev/moodle/moodle
export DOCROOT=/var/www/html/public PLUGIN_ROOT=/var/www/html/public
docker compose -f dev/moodle/docker-compose.yml up -d --wait
```

Remove everything with `docker compose -f dev/moodle/docker-compose.yml down -v`. To test the release ZIPs instead of mounted folders, see [moodle-setup.md](moodle-setup.md).

## 6. Run the tests

CI runs these on every push and pull request (`.github/workflows/ci.yml`). Run the ones that cover your change before opening a pull request.

| What | Command | Needs | Time | Expected |
|---|---|---|---|---|
| Backend unit tests (network blocked) | `make test` | virtualenv from path C | ~20 s | `Ran 484 tests` … `OK (skipped=1)` (the count grows over time) |
| Evaluation smoke | `cd backend && python -m src.evaluation smoke --check evaluation/synthetic/expected_summary.json` | virtualenv | ~10 s | `smoke summary matches evaluation/synthetic/expected_summary.json` |
| Full-stack integration | see below | Docker, virtualenv | ~3 min | `Ran 7 tests` … `OK` |
| PHP syntax | `make lint-php` | PHP CLI | ~10 s | only `No syntax errors detected` lines |
| Plugin ZIPs | `make build-plugins` | `zip` | ~2 s | four `Built dist/….zip` lines |
| Release notes | `make release-notes VERSION=1.1.1` | bash | instant | the CHANGELOG section of 1.1.1 |
| Moodle PHPUnit, upgrade and plugin checks | CI job `moodle-plugin-ci` | a PostgreSQL and a Moodle checkout | 5–10 min per leg | green in CI |

`make test` uses `python3`; inside the virtualenv that is Python 3.12. Use `make test PYTHON=python3.12` otherwise.

### Full-stack integration tests

They start the production stack (HAProxy, two API replicas, Chroma, Redis) with the stub model and exercise it over HTTP:

```bash
cd backend
cp .env.example .env            # skip if you already have a .env
mkdir -p data/chroma_db data/uploads
sudo chown -R 10001:10001 data/chroma_db data/uploads
docker compose -f docker-compose.yml -f docker-compose.ci.yml up -d --build --wait
RAG_IT_URL=http://127.0.0.1:8000 RAG_IT_TOKEN=ci-token RAG_IT_EXPECT_REPLICAS=2 \
  python -m unittest discover -s integration_tests -v
docker compose -f docker-compose.yml -f docker-compose.ci.yml down -v
```

Without `sudo`, let Docker change the owner: `docker run --rm -v "$PWD/data:/data" alpine chown -R 10001:10001 /data/chroma_db /data/uploads`. The folders then belong to uid 10001, so clear them the same way: `docker run --rm -v "$PWD/data:/data" alpine sh -c 'rm -rf /data/chroma_db/* /data/uploads/*'`.

The `docker-compose.ci.yml` override replaces the model settings of your `.env` with the stub and sets the token to `ci-token`, so no keys are used. The tests skip themselves when `RAG_IT_URL` is unreachable. Port 8000 must be free: stop the dev stack first.

### Moodle PHPUnit locally (optional)

CI runs [moodle-plugin-ci](https://moodlehq.github.io/moodle-plugin-ci/) for each plugin on Moodle 4.5, 5.1, 5.2 and 5.3. To run the same checks locally, follow its documentation with the plugin path, for example `moodle-plugin-ci install --plugin ./moodle-plugins/mod_airagmaterial --db-host=127.0.0.1`, then `moodle-plugin-ci phpunit`. `mod_airagassign` needs `mod_airagmaterial`, and `local_assign_ai_rag` needs `aiprovider_rag`, passed through `EXTRA_PLUGINS_DIR`, as in the CI job. Most contributors rely on CI for this.

## 7. Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `Bind for 127.0.0.1:8000 failed: port is already allocated` | Another stack or process uses port 8000. Stop it (`docker ps`), or set `API_PORT=8001` in the env file. |
| Chroma: `unable to open database file` (production or integration stack) | The data folders are not owned by uid 10001. Run the `chown` shown above. |
| `ensurepip is not available` when creating the virtualenv | Install `python3.12-venv`, or use `uv` (see section 1). |
| `ModuleNotFoundError: No module named 'httpx'` from the demo script or CLI | The virtualenv is not active. Run `source backend/.venv/bin/activate`. |
| `/health` works, but grading fails with a model error | The model is not pulled (path A: run the `ollama pull` commands), or the key or model id is wrong. Check `docker compose -f docker-compose.dev.yml logs api`. |
| HTTP 409 mentioning the embedding model | The collection was built with another embedding model. Re-ingest the materials or use a fresh data volume. |
| HTTP 401 | `API_AUTH_TOKEN` is set. Pass the same value as `RAG_API_TOKEN` (CLI) or the plugins' API key. |
| `network backend_default declared as external, but could not be found` | Start the backend first, or set `RAGRADER_NETWORK` to its network (`docker network ls`). |
| Moodle install: `config.php` cannot be written | Run `chmod a+w dev/moodle/moodle`. |
| Materials stay "pending" in Moodle | Cron has not run. Run the cron command in section 5. |
| Moodle cannot reach the backend | Inside Docker, `127.0.0.1` is the Moodle container itself. Use `http://api:8000` (dev stack) or `http://load-balancer:8000` (production stack). |
| Unit tests fail with a network error | The suite blocks network access on purpose; a test that needs the network is a bug. Mock the call. |

## 8. Repository map

```text
backend/
  src/api/            FastAPI app and routes (/v1 and the Moodle adapter)
  src/rag/            grading pipeline, prompts, grading guard (citations, injection)
  src/ingestion/      document parsing and chunking
  src/vectorstore/    Chroma access
  src/grading/        grader entry point used by the API
  src/evaluation/     offline evaluation harness (python -m src.evaluation)
  src/cli.py          CLI (python -m src.cli)
  tests/              unit tests (run_offline.py blocks the network)
  integration_tests/  full-stack tests and the stub model
  evaluation/         experiment configs, frozen splits, synthetic set
moodle-plugins/       four Moodle plugins (GPL-3.0-or-later)
dev/moodle/           throwaway Moodle for development
examples/             sample materials, rubric, answers and demo script
scripts/              plugin packaging and release notes
docs/                 architecture, deployment, Moodle setup, evaluation
```

See [architecture.md](architecture.md) for the API contract and how the plugins call it.
