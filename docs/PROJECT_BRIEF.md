# PyFlow — project refresher
## Mission
Python tool for CSV/JSON ingestion, configurable validation, error explanations, transformations, repeatable workflows and exports. First practical example: weekly inventory/report normalization using synthetic or authorized data. Not a generic development tool runner.
## Historical baseline (verify fresh)
October 27, 2026 scope described main.py, src/reader.py, src/json_handler.py, sample data/dragon_ball_z.csv, pytest and GitHub Actions CI. Readers/validators had sample-specific fields. Fresh test status unknown; preserve existing behavior and tests first.
## Proposed core-first milestones
P0: audit code, dependencies, tests and existing data contracts. P1: introduce configurable schemas with backward-compatible defaults and test valid/invalid records. P2: deterministic transformations (normalize, deduplicate, rename/map, filter, sort) and preview. P3: reusable workflow contract, errors and output provenance; CLI/library API. P4: synthetic weekly inventory workflow; additional capabilities are outside this MVP. AI may suggest declarative allowed operations only, never run arbitrary generated Python.
## First acceptance criteria (proposed)
Preserve existing tests; validate at least two different schemas; explain invalid fields with record context; reconcile valid and invalid counts; test missing, malformed and wrong-type input. Record exact test results.
## Decisions to ask
Schema representation and type/coercion rules; keep standard library or adopt validation library; Pandas/Polars only when justified; error handling and export format; interface and private data policy.

## MVP release target — scope confirmed 2026-12-24
One local Python CLI/package that reads CSV/JSON, accepts configurable schema rules, separates invalid records with explanations, applies a small approved set of deterministic transformations, and exports clean data and an error report. Provide a sample inventory-normalization workflow using synthetic data. No scheduler, hosted service, accounts, database, dashboard or AI agent in V1.

## Confirmed product direction (2026-12-24)
The owner has explicitly chosen a simple, usable MVP, not a full SaaS product. This supersedes October 27 account-first plans. Do not propose or implement SaaS foundations, login, subscriptions, multi-tenancy, hosted infrastructure or unrelated features as prerequisites. Release the smallest useful local tool first. Exact MVP feature choices and architecture still need owner approval.

The owner also confirmed on 2026-12-24:
- **Sample data:** `data/dragon_ball_z.csv` is the deliberate learning and test dataset, because the owner knows the subject and can judge whether output is right. Keep it working. Weekly inventory is the first practical example.
- **Power BI:** PyFlow exports CSV files that Power BI loads; see [decision 0001](decisions/0001-power-bi-file-export.md). The report is built later on the owner's Windows PC. PyFlow itself still has no dashboard.
- **Working mode:** guided. The owner writes the core code.

## Still pending
Schema representation, type and coercion rules, validation library or standard library, transformation details, export file names and columns, and command-line design. The milestone order is in the [README roadmap](../README.md#roadmap); each milestone needs its own approval.
