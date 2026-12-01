# Hands-On Lab 2: Category-budget feature with OpenSpec (10 minutes)

## Steps (continues the Lab 1 repo)

### 1. Initialise
In `~/expense-tracker`, run:

```bash
openspec init --tools opencode
```

Then restart `opencode`.

### 2. Propose
Run `/opsx-propose add-category-budget` with this description:

> "Add a `set-budget <category> <amount>` command that stores monthly budgets in `budgets.json`; the summary command shows a warning when a category's spending for the current month exceeds its budget. Include pytest tests."

### 3. Review
Review `openspec/changes/add-category-budget/`, then run:

```bash
openspec validate add-category-budget --strict
```

### 4. Apply
Run `/opsx-apply`, then confirm `pytest -q` passes.

### 5. Archive
Run `/opsx-archive`, then commit:

```bash
git add -A && git commit -m "feat: category budgets"
```

## Run the new budget feature

```bash
python -m tracker.cli set-budget food 100
python -m tracker.cli add 95 food --note "team dinner"
python -m tracker.cli summary
python -m tracker.cli set-budget transport 200
python -m tracker.cli summary
pytest -q
openspec list --specs
```

### Sample summary output
*(Illustrative)*

```
food              107.50 / 100.00        WARNING: over budget
transport          45.00 / 200.00
TOTAL             152.50
```

## Quick fixes

| Problem | Fix |
|---|---|
| `/opsx:propose` not recognised | Use `/opsx-propose` |
| No `/opsx` commands | Restart OpenCode or re-run init |
| `openspec` not found | Add `~/.local/bin` to PATH |

---
*Internal Use - Confidential | Created by: APJ AI Innovation Hub | Page 18 | Copyright © Dell Inc. All Rights Reserved.*
