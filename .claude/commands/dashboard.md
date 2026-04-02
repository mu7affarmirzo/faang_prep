---
description: Show overall study progress across all topics and identify gaps
---

The user wants to see their overall FAANG prep progress.

## Your Task

Generate (or update) the file `study-plans/DASHBOARD.md` by scanning the actual state of the repository.

### Step 1: Scan the Repository

Gather data from these sources:

**A. DSA solutions** — Scan all `dsa/*/` subdirectories:
- Count Python files per topic folder
- For each file, extract difficulty from the docstring (Easy/Medium/Hard) if available
- Extract the pattern from the docstring if available

**B. Study plans** — Read all `study-plans/*_plan.md` files:
- For each plan, count checked `- [x]` vs unchecked `- [ ]` items per phase
- Determine current phase and overall % completion
- Read the last session log entry for "last active" date

**C. System design notes** — Count files in `system-design/fundamentals/` and `system-design/case-studies/`

### Step 2: Generate the Dashboard

Write `study-plans/DASHBOARD.md` with this structure:

```markdown
# FAANG Prep Dashboard

**Last Updated:** {today's date}
**Total Problems Solved:** {count}
**Study Plans Active:** {count}

---

## Topic Progress

| Topic | Problems Solved | 🟢 | 🟡 | 🔴 | Study Plan | Plan Progress | Last Active |
|-------|----------------|-----|-----|-----|------------|---------------|-------------|
| Arrays | 12 | 4 | 5 | 3 | ✅ | 7/8 phases | 2026-03-20 |
| Graphs | 2 | 1 | 1 | 0 | 🟡 | 1/8 phases | 2026-03-25 |
| DP | 0 | 0 | 0 | 0 | ⬜ | — | — |
| ... | | | | | | | |

Legend: 🟢 Easy | 🟡 Medium | 🔴 Hard | ✅ Has plan | 🟡 Plan in progress | ⬜ No plan

---

## Difficulty Distribution

| Difficulty | Count | Target | Status |
|------------|-------|--------|--------|
| 🟢 Easy | {n} | ~30% | {on track / need more / enough} |
| 🟡 Medium | {n} | ~50% | {on track / need more / enough} |
| 🔴 Hard | {n} | ~20% | {on track / need more / enough} |

---

## Pattern Coverage

Check which of the 17 core DSA patterns have at least 3 solved problems:

| Pattern | Problems | Status |
|---------|----------|--------|
| Sliding Window | 5 | ✅ Covered |
| Two Pointers | 3 | ✅ Covered |
| Dynamic Programming | 0 | ❌ Gap |
| Graphs/BFS/DFS | 2 | ⚠️ Weak (need 1 more) |
| ... | | |

---

## System Design Progress

| Type | Count | Topics |
|------|-------|--------|
| Fundamentals | {n} | {list of topic names} |
| Case Studies | {n} | {list of system names} |

---

## Gaps & Recommendations

### 🔴 Critical Gaps (0 problems solved)
{List topics with zero solutions — these need immediate attention}
- **Recommended:** `/study {topic}` for each

### ⚠️ Weak Areas (1-2 problems)
{List topics with minimal coverage}
- **Recommended:** `/drill {topic}` or `/resume {topic}`

### ✅ Strong Areas (5+ problems)
{List topics with good coverage}

---

## Recommended Next Steps

Based on your current progress, here's what to focus on:

1. {Highest priority recommendation with specific command}
2. {Second priority}
3. {Third priority}

---

## Weekly Streak

| Week | Problems Solved | Sessions |
|------|----------------|----------|
| {current week} | {count from git/session logs} | {count} |
| {last week} | | |

```

### Step 3: Display Summary to User

After generating/updating the dashboard, print a concise summary to the terminal:
- Overall stats (total problems, plans active, strongest/weakest areas)
- Top 3 recommended next actions with specific commands
- Link to the full dashboard file

### Important Guidelines
- Always use REAL data from scanning files — never fabricate numbers
- If a `dsa/` subfolder exists but is empty, count it as 0 problems (it's a known topic with no solutions)
- All 17 topic folders under `dsa/` should appear in the table, even if empty
- Pattern coverage should map to the dsa-guru's pattern library (sliding window, two pointers, etc.)
- Difficulty detection: look for "Difficulty: Easy/Medium/Hard" in file docstrings; if not found, mark as "?"
- Keep the dashboard file clean and scannable — this is a quick-reference doc
- The target distribution (30% easy, 50% medium, 20% hard) reflects FAANG interview reality
