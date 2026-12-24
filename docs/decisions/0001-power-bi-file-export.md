# 0001 — Connect to Power BI through exported files

- **Date:** 2026-12-24
- **Status:** Accepted by the project owner
- **Implementation:** Not started

## Context
The owner wants to use PyFlow's results in Power BI. PyFlow is a local tool developed on Linux. Power BI Desktop runs on Windows, and the owner has access to a Windows PC.

## Alternatives
- **A. Export files:** PyFlow writes CSV files and Power BI loads them. Simple, and adds no dependencies to PyFlow. Data updates only after PyFlow runs again and the report is refreshed.
- **B. Run Python inside Power BI:** Power BI Desktop runs a script that calls PyFlow. Requires Python, pandas and matplotlib on the Windows PC, and is harder to debug.
- **C. Push to the Power BI cloud:** PyFlow sends data through an API. Conflicts with the local-only scope, and Microsoft has announced that creating new push models ends on October 31, 2027 (date subject to change).

## Decision
Use option A.

## Rationale
It fits the local scope, and the exported files are useful even without Power BI. They are also easy to inspect and test.

## Consequences
- PyFlow needs a CSV export and an error report (roadmap milestone 4).
- Files must be moved to, or shared with, the Windows PC.
- The Power BI report is built later (roadmap milestone 6).

## Pending
File names, column layout, and how files reach the Windows PC.
