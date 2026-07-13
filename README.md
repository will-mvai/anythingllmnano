# anythingllmnano

[AnythingLLM](https://github.com/Mintplex-Labs/anything-llm) — a self-hosted
chat UI and RAG (retrieval-augmented generation) platform — running on a
Jetson Orin Nano Super, using a GPU-accelerated Ollama container for both
LLM generation and embeddings.

This is a separate, independent project from `openclaw` on the same
device — different ports, different Docker volumes, no shared services.
Either can run alone, or both at once, without interfering with each other.

## Architecture

Two containers, defined in `docker-compose.yml`:

- **`ollama`** — [Ollama](https://ollama.com), serving models with GPU
  acceleration (`dustynv/ollama:r36.4.0`, the same Jetson-native image
  already proven working via the `openclaw` project on this device).
  Published on host port **11435** (not 11434 — that's already used by
  openclaw's own Ollama).
- **`anythingllm`** — the [AnythingLLM](https://hub.docker.com/r/mintplexlabs/anythingllm)
  app itself. A plain Node.js app with no GPU dependency of its own — every
  LLM/embedding call goes to the `ollama` container over HTTP. Vector
  storage is [LanceDB](https://github.com/lancedb/lancedb), embedded
  directly in this container (no separate service, and not GPU-accelerated
  — it's a CPU-based on-disk index; the GPU work happens entirely in
  Ollama, both for generating responses and for computing embedding
  vectors, before LanceDB ever sees them). App data (users, workspaces,
  chat history) is SQLite, also embedded. Published on host port **3001**,
  no reverse proxy in front.

Both containers are on the same private Compose network, so `anythingllm`
reaches `ollama` by service name (`http://ollama:11434`) rather than
needing any host-networking workaround.

## Prerequisites

- Docker + Docker Compose v2 on the Jetson.
- `nvidia-container-toolkit` configured as Docker's GPU runtime — this is a
  one-time, host-wide setting. If you've already run openclaw on this
  device, it's already done. Otherwise:
  ```bash
  sudo nvidia-ctk runtime configure --runtime=docker
  sudo systemctl restart docker
  ```

## First-time setup

1. Clone this repo onto the Jetson, as a sibling directory to `openclaw`
   (not inside it):
   ```bash
   git clone git@github.com:will-mvai/anythingllmnano.git
   cd anythingllmnano
   ```

2. **Change the secret** in `docker-compose.yml` before first boot —
   find `JWT_SECRET=change-me-to-a-long-random-secret-in-production` under
   the `anythingllm` service and replace it:
   ```bash
   openssl rand -hex 32
   ```

3. Start the stack:
   ```bash
   docker compose up -d
   ```
   `anythingllm` waits on `ollama` to start (`depends_on`), but not on it
   being fully ready — if the UI shows the LLM/embedding provider as
   "offline" for the first few seconds, that's normal; refresh once
   `ollama`'s healthcheck passes (`docker compose ps`).

4. Pull the models used by default in `docker-compose.yml` (same ones
   already proven on this hardware via openclaw — swap them for anything
   else you want to test, just update `OLLAMA_MODEL_PREF`/
   `EMBEDDING_MODEL_PREF` in `docker-compose.yml` to match):
   ```bash
   docker compose exec ollama ollama pull llama3.2:3b-instruct-q4_K_M
   docker compose exec ollama ollama pull nomic-embed-text
   ```

5. Visit `http://<jetson-ip>:3001`. Since the LLM/embedding provider and
   vector store are already configured via environment variables, the
   setup wizard should show them pre-filled — confirm through it, create
   an admin account, and you're in.

6. Create a workspace, upload a small test document, and ask it a
   question — this exercises the full path (Ollama embeddings → LanceDB
   storage → retrieval → Ollama generation).

## Starting and stopping

Every service is set to `restart: "no"` — this stack **never starts
itself**. It won't come back after a Jetson reboot, a Docker daemon
restart, or a container crash, regardless of what state it was in when
that happened; the only thing that starts it is an explicit command
(matching the convention already set for openclaw on this device):

```bash
# Start
docker compose up -d

# Stop (data persists in Docker volumes)
docker compose down

# Stop AND delete all data (destructive!)
docker compose down -v
```

## Testing a different model

```bash
docker compose exec ollama ollama pull <model-name>
```
Then either switch it in AnythingLLM's UI (Settings → LLM Preference /
Embedding Preference), or update `OLLAMA_MODEL_PREF`/`EMBEDDING_MODEL_PREF`
in `docker-compose.yml` and `docker compose up -d` again to change the
default.

## Troubleshooting

| Symptom | Check |
|---|---|
| LLM shows "offline" in the UI | `docker compose ps` — is `ollama` healthy? `docker compose logs ollama` |
| Responses are slow / no GPU acceleration | Run `docker compose exec ollama ollama ps` **while a response is streaming** — it should show GPU memory allocation. If not, GPU passthrough isn't working — check `docker compose logs ollama` for `runtime: nvidia` errors, and confirm `nvidia-ctk runtime configure --runtime=docker` has been run on this host. |
| Port 3001 or 11435 already in use | Something else on the Jetson has it — `sudo lsof -i :3001` (or `:11435`) to find what, or change the host-side port in `docker-compose.yml` |
| Want to run this alongside openclaw | No changes needed — the two projects use entirely different ports (openclaw: 80/6333/6334/6379/11434/5555; this project: 3001/11435) and separate Docker volumes |
| Document upload / scraping fails | Check `docker compose logs anythingllm` — the `SYS_ADMIN` capability (already set in `docker-compose.yml`) is required for its Puppeteer-based document processing; if it's missing that's the first thing to check |

## Notes

- `VECTOR_DB=lancedb` and the SQLite app database are both embedded in the
  `anythingllm` container's own storage volume — no separate database
  service to run or maintain for this deployment.
- Everything here is scoped to a single-user test deployment. AnythingLLM
  also supports Qdrant, Postgres+pgvector, and several other backends if
  this ever needs to grow past what LanceDB/SQLite comfortably handle —
  see [AnythingLLM's docs](https://docs.anythingllm.com/installation-docker/overview)
  for those options.
