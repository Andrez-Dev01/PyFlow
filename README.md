# PyFlow

**From messy data to clean, explained data.**

PyFlow is a local Python tool for CSV and JSON files. The goal is to read a file, check it against rules you define, explain any bad records, clean the good ones, and export the results. It runs on your own computer, with no account or server.

> **Status: early development.** Reading and validating one fixed dataset works today. Configurable rules, cleaning, error reports, CSV export and a command-line interface are planned.

[Run it](#run-it) · [Roadmap](#roadmap) · [Project brief](docs/PROJECT_BRIEF.md)

## Why

Recurring reports often arrive with missing values, duplicates and inconsistent formats. Fixing them by hand is slow and leaves no record of what changed. PyFlow aims to make that cleanup repeatable and to show why each bad record was rejected.

The first practical example will be a **weekly inventory report**, using synthetic data.

## What works today

| Feature | Status |
| --- | --- |
| Read CSV (`src/reader.py`) | Works for the sample dataset's columns |
| Read and write JSON (`src/json_handler.py`) | Works for the same columns |
| Validation | Checks required fields and that `Power Level` is a whole number |
| Tests and CI | pytest, run by GitHub Actions on pushes and pull requests |
| Configurable schemas | Planned |
| Separating good and bad records | Planned |
| Transformations | Planned |
| CSV export and error report | Planned |
| Command-line interface | Planned |

### Current limitations

- Column names are fixed in the code, so other datasets are rejected.
- Loading stops at the first invalid record instead of reporting all of them.
- Some bad data is accepted, such as blank names and CSV rows with missing or extra values.
- CSV files that start with a byte order mark, such as Excel's "CSV UTF-8" format, fail with a false missing-column error.

## Sample data

`data/dragon_ball_z.csv` is the learning and test dataset. It was chosen on purpose: when the subject is familiar, it is easy to tell whether the program's output is right. It will keep working as new schemas are added.

## Run it

**Requirements:** Python 3.12 is the version tested in CI. Other versions may work.

```bash
git clone https://github.com/Andrez-Dev01/PyFlow.git
cd PyFlow
python -m venv .venv
```

Activate the environment:

```bash
# macOS / Linux
source .venv/bin/activate
```

```powershell
# Windows PowerShell
.venv\Scripts\Activate.ps1
```

Run the example, which loads the sample CSV and prints its records:

```bash
python main.py
```

The program uses only the Python standard library. To run the tests, install pytest first:

```bash
python -m pip install -r requirements.txt
python -m pytest
```

## Roadmap

- [x] **Foundation:** CSV reading, JSON reading and writing, basic validation, tests and CI.
- [ ] **1. Configurable schemas:** support a second dataset (inventory) while Dragon Ball Z keeps working.
- [ ] **2. Good and bad records:** report every bad record with a reason instead of stopping at the first.
- [ ] **3. Transformations:** normalize, deduplicate, rename, filter and sort.
- [ ] **4. Exports and command line:** write clean data and an error report as CSV files.
- [ ] **5. Inventory example:** a complete weekly workflow using synthetic data.
- [ ] **6. Power BI report:** build a report from the exported files.

## Power BI

PyFlow will not connect to Power BI directly. It will export CSV files that Power BI Desktop can load, so PyFlow stays local and works without Power BI. See the [decision record](docs/decisions/0001-power-bi-file-export.md).

## Out of scope

PyFlow is not a hosted service. Accounts, subscriptions, a web app, a database, scheduling and AI agents are not part of this version.

## License

There is no license file yet. Public source visibility does not grant general reuse or redistribution rights.
