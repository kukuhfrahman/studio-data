# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Studio Data** is a personal experimentation lab at the intersection of data analytics, productivity, and AI adoption. Each folder under `experiments/` is a self-contained experiment with its own stack and README. The project prioritizes iteration speed and learning over engineering rigor.

## Architecture

Experiments follow this structure:

```
experiments/
└── {nn}-{experiment-name}/
    ├── README.md       # Problem statement, stack, learnings
    ├── data/           # Sample data files
    ├── scripts/        # Python scripts
    └── notebooks/      # Jupyter notebooks
```

Planned experiments:
- `01-metabase-slack/` — Metabase + Slack integration (Docker, Slack API)
- `02-ai-sql-assistant/` — AI-powered SQL assistant (Python, Claude API, DuckDB)
- `03-llm-dashboard-summary/` — LLM dashboard summarizer (Python, Claude API, Metabase API)

## Development

**No formal build process.** Notebooks run interactively; scripts run directly.

- **Language**: Python (PEP 8, but prioritize experimentation)
- **Dependencies**: Document in `requirements.txt` per experiment folder
- **Testing**: Manual testing with simple assertions; no test framework configured

To run a script:
```bash
python experiments/{experiment}/scripts/{script}.py
```

To run a Jupyter notebook:
```bash
jupyter notebook experiments/{experiment}/notebooks/
```

## Key Principles (from project guidelines)

- Each experiment lives in its own folder — no cross-experiment dependencies
- Document both successes and failures in each experiment's README
- Prioritize learning and iteration speed over production-quality code
- Use AI tools as productivity aids, not as a crutch
