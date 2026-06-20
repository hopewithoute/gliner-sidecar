# GLiNER Sidecar

A FastAPI-based local term and entity extraction sidecar powered by `GLiNER`. This service extracts domain-specific terms and named entities from text chunks.

## Features
- Batch entity prediction with CPU-optimized PyTorch.
- Easy setup for entity types (labels) and extraction threshold.
- Rest API endpoint `/extract`.

## Setup & Installation

1. **Install dependencies**:
   ```bash
   pip install uv
   uv pip install -r pyproject.toml
   ```

2. **Configure environment variables**:
   - `GLINER_MODEL`: Model name (default: `urchade/gliner_medium-v2.1`).
   - `GLINER_THRESHOLD`: Extraction confidence threshold (default: `0.5`).
   - `GLINER_SIDECAR_API_KEY`: API token (default: `dev-secret-key`).

3. **Run the server**:
   ```bash
   uvicorn main:app --host 0.0.0.0 --port 8000
   ```

## Running with Docker

Build the Docker image:
```bash
docker build -t gliner-sidecar .
```

Run the container:
```bash
docker run -p 8000:8000 gliner-sidecar
```
