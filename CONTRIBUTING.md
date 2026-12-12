# Contributing to Mars BEACON

Thanks for your interest. Mars BEACON is a hackathon research prototype, so small, focused pull requests are easiest to review.

## Getting set up

See [docs/SETUP.md](docs/SETUP.md) for the full guide. In short:

```bash
git clone https://github.com/sahaj2310-tech/Mars-Beacon.git
cd Mars-Beacon
git lfs pull                      # model weights in models/ are stored with Git LFS
git config core.hooksPath .githooks

# Frontend (React + Three.js, Vite)
cd frontend && npm ci && npm run dev    # http://localhost:5173/#/app

# Backend (FastAPI), optional
cd backend && python -m venv .venv && . .venv/bin/activate
pip install -r requirements-dev.txt && pytest
```

## Workflow

1. Branch from `main` with a descriptive name: `yourname/what-you-are-doing`.
2. Keep changes within the area you are working on (`frontend/`, `backend/`, `pipeline/`, ...).
3. Before opening a pull request, run the checks for what you touched:
   - Frontend: `npm run typecheck` and `npm test` in `frontend/`
   - Backend: `pytest` in `backend/`
   - Simulation: `pytest pipeline/sim/test_sim.py`
4. Open a pull request against `main` and describe what changed and how you verified it.

`main` must always build. Please don't force-push shared branches.

## Ground rules

- **No secrets in Git.** Use environment variables. Only `.env.example` files are committed.
- **No large raw data in Git.** Source rasters and training data belong in external storage. See [pipeline/README.md](pipeline/README.md).
- **Keep the API contract in sync.** Backend responses must match [contracts/api_contract.yaml](contracts/api_contract.yaml).
- **Be honest about limits.** Don't present model predictions as observations, or prototype checks as safety certification. See [docs/VALIDATION_AND_LIMITATIONS.md](docs/VALIDATION_AND_LIMITATIONS.md).
- **Credit sources.** New data or assets need an entry in [REFERENCES.md](REFERENCES.md) or [assets/ASSET_CREDITS.csv](assets/ASSET_CREDITS.csv). AI-generated media needs a visible label (see [AI_USAGE.md](AI_USAGE.md)).

## Licence

By contributing, you agree that your contributions are licensed under the [Apache License 2.0](LICENSE).
