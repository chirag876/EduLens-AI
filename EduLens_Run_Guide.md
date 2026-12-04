# EduLens AI --- How to Run the Application

Run all commands from the project root. Activate your Python virtual environment, install dependencies using `pip install -r requirements.txt`, and configure `GROQ_API_KEY` and a supported `GROQ_MODEL_NAME` for question answering.

## 1. Run FastAPI without background jobs

``` bash
uvicorn app.main:app --reload
```

Swagger UI: http://127.0.0.1:8000/docs

-   Query existing ingested content using `POST /api/v1/query`.
-   List and delete existing documents using the ingestion management endpoints.
-   New ingestion through `POST /api/v1/ingest` requires Redis and Celery. The current endpoint always calls `ingest_task.delay()`.
-   Direct ingestion without Celery is possible by calling the existing `ingest_pdf()` or `ingest_video()` functions from a Python script, but no direct-ingestion API mode is currently implemented. Video ingestion also requires FFmpeg locally.

## 2. Run background services only

Start Docker Desktop, then run:

``` bash
docker compose up -d --build
```

With the original Compose file, this starts Redis and the Celery worker only. With the updated file below, use `docker compose up -d redis celery_worker` instead. It does not start FastAPI. The worker can process already queued jobs while FastAPI is stopped.

## 3. Run the complete application with background ingestion

Terminal 1:

``` bash
docker compose up -d --build redis celery_worker
```

Terminal 2 (with the virtual environment activated):

``` bash
uvicorn app.main:app --reload
```

Open http://127.0.0.1:8000/docs.

Submit ingestion requests using `POST /api/v1/ingest`. Each accepted request returns a job ID. Check progress using `GET /api/v1/ingest/status/{job_id}`.

The current Celery worker uses the `solo` pool, so multiple requests can be queued, but the worker processes one task at a time.

## 4. Manage background services

``` bash
docker compose ps
docker compose logs -f celery_worker
docker compose stop
docker compose down
```

Stop FastAPI using Ctrl+C in its terminal. Stop services after active jobs finish when possible.

## Summary

  -------------------------------------------------------------------------------------------------------------------
  Mode                       FastAPI        Redis          Celery         New ingestion via API
  -------------------------- -------------- -------------- -------------- -------------------------------------------
  Application only           Yes            No             No             No

  Background services only   No             Yes            Yes            No new HTTP requests; queued jobs can run

  Complete application       Yes            Yes            Yes            Yes
  -------------------------------------------------------------------------------------------------------------------

**Note:** The local FastAPI process and Docker worker should use the same ChromaDB data directory. The default project-relative path is `./chroma_db`, and the worker mounts the project directory. This guide is based on static source inspection; the application was not executed or tested.


## 5. Updated docker-compose.yml — all three services

Replace the existing `docker-compose.yml` with the following. The existing
`Dockerfile.worker` is reused for FastAPI by overriding its startup command.

```yaml
services:
  redis:
    image: redis:7-alpine
    container_name: edulens_redis
    ports:
      - "6379:6379"
    restart: unless-stopped

  celery_worker:
    build:
      context: .
      dockerfile: Dockerfile.worker
    container_name: edulens_celery_worker
    depends_on:
      - redis
    environment:
      - REDIS_URL=redis://redis:6379/0
    volumes:
      - .:/app
      - ./temp_videos:/app/temp_videos
    working_dir: /app
    restart: unless-stopped

  fastapi:
    build:
      context: .
      dockerfile: Dockerfile.worker
    container_name: edulens_fastapi
    command: ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--reload"]
    depends_on:
      - redis
    environment:
      REDIS_URL: redis://redis:6379/0
      GROQ_API_KEY: ${GROQ_API_KEY:-}
      GROQ_MODEL_NAME: ${GROQ_MODEL_NAME:-llama3-8b-8192}
    ports:
      - "127.0.0.1:8000:8000"
    volumes:
      - .:/app
    working_dir: /app
    restart: unless-stopped
```

Set `GROQ_API_KEY` and a supported `GROQ_MODEL_NAME` in the project-root `.env`
file or shell environment. Do not commit secrets. Compose passes these values
to FastAPI; for local Uvicorn, export them separately.

Start Docker Desktop and run from the project root:

```bash
docker compose up --build -d
```

This starts FastAPI, Redis and Celery together. No separate Uvicorn terminal
is required. Open http://127.0.0.1:8000/docs.

## 6. Docker Compose command differences

| Command | Behaviour |
|---|---|
| `docker compose` | Displays help; does not start services. |
| `docker compose up` | Starts all services, building or pulling missing images as needed; displays logs in the terminal. |
| `docker compose up --build` | Builds images before starting services (can reuse build cache); displays logs. |
| `docker compose up -d` | Starts services in detached/background mode. |
| `docker compose up --build -d` | Builds images and starts services in detached mode. |
| `docker compose up -d redis celery_worker` | Starts only Redis and Celery with the updated YAML. |
| `docker compose ps` | Shows service status. |
| `docker compose logs -f fastapi` | Follows FastAPI logs. |
| `docker compose logs -f celery_worker` | Follows worker logs. |
| `docker compose down` | Stops and removes Compose containers and networks. |

Neither `--build` nor `-d` is compulsory. Use `--build` after dependency or
Dockerfile changes. For routine startup, `docker compose up -d` is sufficient.
With the bind mount and Uvicorn reload, ordinary API source edits do not
normally require an image rebuild. Restart the worker after worker code edits.

**Important limitation:** This is a development configuration preserving the
existing embedded ChromaDB setup. Sharing the database directory between
processes does not guarantee safe concurrent access or fresh query results.
For reliable concurrent ingestion and retrieval, use a separate Chroma server
and change both clients to HTTP clients. The updated configuration has not
been run or integration-tested. Stop any locally running Uvicorn instance
before starting the Docker FastAPI service to avoid a port conflict.
