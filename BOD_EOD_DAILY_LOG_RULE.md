# Daily BOD / EOD Logging Rules

This document defines the standard procedure and formatting rules for submitting daily Beginning of Day (BOD) and End of Day (EOD) logs on personal deployment tracking issues in `TechOptionsBD/dhee-deployment` (e.g., `TechOptionsBD/dhee-deployment#352`).

---

## 1. Schedule & Cadence

- **Personal Tracking Issue:** Each team member logs on their assigned tracking issue in `TechOptionsBD/dhee-deployment` (e.g. `Daily log – Sourav`, `Daily log – Joydip`).
- **Working Days:** Sunday to Thursday (Bangladesh Time, UTC+6). Friday and Saturday are weekend days and never count.
- **BOD Deadline:** Post by **10:00 AM BST** as a new comment with planned items and hour estimates.
- **EOD Deadline:** Post by **06:00 PM BST** as a comment (or edit the morning BOD comment if your tracking issue maintains a single combined entry per day).
- **Leave / Holiday:** When on leave or public holiday, log `OFF: YYYY-MM-DD` or `OFF: YYYY-MM-DD to YYYY-MM-DD` so the day does not count as a miss.

---

## 2. Total Daily Hours Requirement

- **Total Logged Hours:** The daily sum of logged hours across all tasks and activities must equal exactly **8:30 hours (8.5h)**.
- **Granularity:** All hour allocations must be rounded to **0.5h** increments (e.g. `0.5h`, `1h`, `1.5h`, `2h`). Fractions like `20m` or `15m` must be grouped and rounded to `0.5h` multiples.
- **Standard Time Buckets:** Only use the standard buckets:
  - `plan` — research, investigation, requirement clarification, problem explanation, solution design
  - `build` — writing code, schema migration, config updates, refactoring
  - `test` — unit tests, integration tests, manual test validation, pytest suites
  - `review` — self-review, PR review comments, reviewing peer PRs/diffs
  - `other` — meetings, cross-service coordination, environment/setup support, team communications
- **Hour Tally:** Hours allocated to `other` (such as meetings and communications) count directly toward the mandatory 8.5h daily sum.

---

## 3. Compact Link Formatting (Strict Rule)

GitHub issue comments automatically expand bare URLs or naked GitHub references (like `TechOptionsBD/repo#number`) into full issue/PR titles, creating excessively bloated comments.

**Mandatory Rule:**
- **Always use explicit Markdown links** with concise labels:
  - Issue link: `[<repo>#<number>](<full-issue-url>)` (e.g. `[lms-course-management-service#252](https://github.com/TechOptionsBD/lms-course-management-service/issues/252)`)
  - Pull Request link: `[PR #<number>](<full-pr-url>)` (e.g. `[PR #304](https://github.com/TechOptionsBD/lms-course-management-service/pull/304)`)
  - Commit link: `[<repo>](<commit-url>)`
- **Never** include full issue/PR titles in the item text.
- **Never** paste raw unformatted URLs.

---

## 4. Status Tagging

Every numbered item in EOD must begin with one of the following statuses:
- `done:` — completed task, PR opened/merged, or review finalized.
- `in progress:` — ongoing task active across days.
- `slipped: <reason>` — scheduled task not reached today.
- `blocked: <reason>` — blocked on external dependency, review, or permission.

---

## 5. Standard BOD Template

```text
BOD: YYYY-MM-DD
1. [<repo>#<issue-id>](<issue-url>) <planned task summary> | plan <X>h · build <X>h (est <X>h)
2. [<repo>#<issue-id>](<issue-url>) <planned task summary> | plan <X>h · build <X>h · test <X>h (est <X>h)
OTHER: <planned meetings or none> | other <X>h
BLOCKED: <known blockers or none>
```

---

## 6. Standard EOD Template

```text
EOD: YYYY-MM-DD
1. <status>: [<repo>#<issue-id>](<issue-url>), [<PR #<id>](<pr-url>) <brief summary> | plan <X>h · build <X>h · test <X>h · review <X>h (est <X>h)
2. <status>: [<repo>#<issue-id>](<issue-url>) <brief summary> | plan <X>h · build <X>h (est <X>h)
OTHER: meeting (20 mins), communications (15 mins) | other 0.5h
BLOCKED: none
```

---

## 7. Monthly Timesheet Synchronization (Google Sheets)

In addition to posting the EOD comment on the deployment tracking issue, daily hours must be synchronized with the personal Google Sheets timesheet.

### 7.1 Spreadsheet Reference & Target Tab
- **Spreadsheet:** `Suvro Timesheet` (`1gHph16iDXJy9ExTG7ZrjLPVV1g4UMlS8FSQok3qqAoo`)
- **Target Tab:** Month and year name (e.g., `"November 2026"`).

### 7.2 Grid Layout & Column Mapping
- **Date Columns (Row 1):** Days `1` to `31` map across columns `B` to `AF` (Day 1 = Col `B`, Day 26 = Col `AA`, Day 27 = Col `AB`, etc.).
- **Task / Category Column:** Column `A` contains task categories and numbered sub-items.
- **Standard Task Rows:**
  - **Row 2 (`Standup meeting`):** Standard `0:30` on working days.
  - **Row 8 (`Project Course Management`):** Feature builds, structural fixes, and service implementations.
  - **Row 32 (`PR closing`):** PR review rounds, review feedback fixes, and merges.
- **Total & Flag Rows:**
  - **Row 43 (`Total`):** Automatic formula `=SUM(<Col>2:<Col>41)`. Must evaluate to **`8:30:00`** on regular working days.
  - **Row 45 (`FLag`):** Day status:
    - `Regular` — standard working days (Sun–Thu).
    - `weekend` — Friday and Saturday.
    - `Leave` — approved leaves or public holidays.

### 7.3 Entry Formatting Rules
1. **Short, Human-Readable Lines (Strict):** In Column `A`, do not write long sentences, detailed paragraphs, or markdown URLs. Use small, human-readable numbered lines matching existing items (e.g., `9.course structure integrity (PR #338)`, `10.bulk enrollment fix (PR #341)`).
2. **Include PR Numbers:** Always specify the PR numbers in parentheses under the relevant task in Column `A` (e.g., `2.Course Result Engine (PR #331, #756, #267, #156)`, `3.Batch & Venue Integrity (PR #334)`).
3. **Time Format:** Enter times in `H:MM` format (e.g., `0:30`, `1:30`, `3:00`, `5:00`).
4. **Safe Edits:** Use `gsheets` CLI (`readonly read` before mutating; use `mutate write` or `mutate batch` with the narrowest cell ranges). Never overwrite existing formulas in Row 43 (`Total`) or Column `AG` (Row Totals), and never run destructive commands (`clear`, `delete`).
5. **Adding New Rows:** If a new major epic, feature, or activity category does not fit cleanly into existing template rows, you may add/insert a new row in Column `A` above the `Total` row (Row 43). When inserting a row, verify that the `=SUM(<Col>2:<Col><LastRow>)` formula in Row 43 covers the newly added row range.

---

> **Validation Checklist before posting:**
> 1. Do all issue and PR references use compact Markdown links?
> 2. Are hours split exclusively into `plan`, `build`, `test`, `review`, `other` in 0.5h steps?
> 3. Does the total sum of hours across all items (numbered tasks + `other`) equal exactly **8.5h (8:30 hours)**?
> 4. Has the timesheet date column been filled with matching hours, concise task/PR references in Column A, and the correct `FLag` (`Regular` / `weekend` / `Leave`)?
