# Hands-On Lab 1: Expense-tracker CLI with OpenCode (10 minutes)

## Setup

```bash
mkdir ~/expense-tracker && cd ~/expense-tracker && git init
python3 -m venv .venv && source .venv/bin/activate && pip install pytest
opencode
```

## Steps

### 1. Plan mode
Press **Tab → Plan**, then enter:

> "Build a Python 3 command-line expense tracker in a package named `tracker`, runnable with `python -m tracker.cli`. Commands: `add <amount> <category> [--note TEXT]`, `list`, and `summary` (total per category). Store data in `expenses.json`, use `argparse` and `dataclasses`, keep storage in `tracker/storage.py`, and put pytest tests in `tests/`. Propose a plan first."

Refine once:

> "Reject negative amounts and store dates in ISO format."

### 2. Build mode
Press **Tab → Build**, then enter:

> "Implement the plan. Run `pytest -q` after the changes and show the output."

### 3. Initialize project rules
Run `/init`, then add this rule to `AGENTS.md`:

> Run `pytest -q` after every change

### 4. Commit

```bash
git add -A && git commit -m "feat: expense tracker CLI"
```

## Run the expense-tracker CLI

```bash
python -m tracker.cli --help
python -m tracker.cli add 12.50 food --note "lunch"
python -m tracker.cli add 45 transport --note "taxi"
python -m tracker.cli list
python -m tracker.cli summary
pytest -q
```

### Sample summary output
*(Illustrative; the exact format depends on the generated code.)*

```
food          12.50
transport     45.00
TOTAL         57.50
```

## Quick fixes

| Problem | Fix |
|---|---|
| `command not found` | `source ~/.bashrc` |
| Auth error | `/connect` |
| Unwanted edit | `/undo` |
| `ModuleNotFoundError` | Run from `~/expense-tracker` with `.venv` activated |

---
*Internal Use - Confidential | Created by: APJ AI Innovation Hub | Page 12 | Copyright © Dell Inc. All Rights Reserved.*
