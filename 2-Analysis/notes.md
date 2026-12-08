# 2-Analysis: notes (Hexaphase Lite)

*All deliverables for this phase go in this one file.*

## 1. Tech options

### Language: **Python 3** (decided 2026-11-17)
| Option | Pros | Cons |
|---|---|---|
| **Python 3** ✅ | Standard library covers the MVP: `argparse` (commands), `csv` (US-04), `decimal` (2-decimal amounts, US-01), `datetime` (`--date`, `--month`). No runtime dependencies. Preinstalled on macOS/most Linux. One-command install via `pipx`. | Not preinstalled on Windows. Packaging/entry-point setup needed for a `spend` command. |
| Node | `npx` can run without a separate install step. Good if users already have Node. | Needs a decimal library or integer cents for safe money handling. Node not universally installed. |

**Why Python:** zero dependencies and stdlib support for every MVP story fits NFR-01 (offline) and NFR-02 (install to first expense in under 1 minute).

### Storage
*To decide: JSON file vs CSV vs SQLite.*

## 2. Risks
*To do.*

## 3. Open unknowns
*To do.*
