## Temporal Workshop Practice Repo

Sandbox repo for testing and preparing for the workshop. Use `temporal_workshop.ipynb` for lab notes and duplicate `.env.example` to `.env` so you can store your `OPENAI_API_KEY` locally without committing secrets.

### Local Environment Setup
1. Create a virtual environment: `python3 -m venv .venv`
2. Activate it:
   - macOS/Linux: `source .venv/bin/activate`
   - Windows (PowerShell): `.venv\Scripts\Activate.ps1`
3. Install dependencies: `pip install -r requirements.txt`
4. Copy env template: `cp .env.example .env` (or `copy` on Windows)
5. Edit `.env` and add your `OPENAI_API_KEY`
6. Launch Jupyter: `jupyter notebook temporal_workshop.ipynb`

Each time you return to the repo, reactivate `.venv` before running notebooks or Temporal examples.
