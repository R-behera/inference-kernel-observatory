# Inference Kernel Observatory

Serving teams need visibility into kernel-level performance tradeoffs before deploying costly inference changes.

Inspired by [facebookresearch/xformers](https://github.com/facebookresearch/xformers).

## What is included

- Production-style FastAPI app scaffold
- 3D GitHub Pages landing page
- Upstream issue and pull request review memo
- Docker, Compose, CI, and smoke test

## Run locally

```bash
pip install -r requirements.txt
uvicorn src.app.main:app --reload
```

## Pages target

`https://r-behera.github.io/inference-kernel-observatory/`
