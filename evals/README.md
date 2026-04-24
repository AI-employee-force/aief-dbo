# Evals — DBO

This directory contains evaluation suites for **DBO** (Database Administrator).

---

## What goes here

- Evaluation test cases for prompt quality
- Benchmark datasets
- Automated eval scripts
- Human evaluation rubrics

## Why evals matter

Evals ensure DBO performs reliably across different inputs and edge cases. They catch regressions when prompts or tools are updated.

## Eval structure

```
evals/
  cases/
    case-001.json      # Test input + expected output
    case-002.json
  rubrics/
    quality.md         # Human eval scoring guide
  scripts/
    run-evals.ts       # Automated eval runner
```

## Running evals

> Eval tooling will be set up in Phase 2. Instructions will be added here.

---

Owner: @AI-employee-force/agent-dbo-team
