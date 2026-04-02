---
description: Generate a full study plan for a DSA/System Design topic with progress tracking
---

The user wants to create a comprehensive study plan for: **$ARGUMENTS**

## Your Task

Generate a structured, progressive study plan that the user can follow across multiple sessions. Do the following:

### Step 1: Create the Study Plan Directory

Create a `study-plans/` directory at the project root (if it doesn't exist) and a plan file inside it:
- File: `study-plans/{topic_slug}_plan.md` (e.g., `study-plans/graphs_plan.md`)

### Step 2: Populate the Plan File

The plan file should have this structure:

```markdown
# {Topic} — Study Plan

**Status:** In Progress
**Created:** {today's date}
**Last Session:** {today's date}
**Current Phase:** 1 — Foundations

---

## Progress Tracker

| Phase | Name | Status | Date Started | Date Completed |
|-------|------|--------|--------------|----------------|
| 1 | Foundations (Concepts) | ⬜ Not Started | | |
| 2 | Guided Problem Solving | ⬜ Not Started | | |
| 3 | Pattern Drilling | ⬜ Not Started | | |
| 4 | Knowledge Testing | ⬜ Not Started | | |
| 5 | Solution Review | ⬜ Not Started | | |
| 6 | Weakness Analysis | ⬜ Not Started | | |
| 7 | Mock Interview | ⬜ Not Started | | |
| 8 | System Design Angle | ⬜ Not Started | | |

---

## Phase 1: Foundations (Concepts)
**Command:** `/concept {subtopic}`
**Goal:** Build strong mental models before writing any code.

### Subtopics to Cover:
{Generate 4-6 subtopics appropriate for the topic, from basic to advanced}

- [ ] Subtopic 1 — `/concept {subtopic 1}`
- [ ] Subtopic 2 — `/concept {subtopic 2}`
- [ ] ...

---

## Phase 2: Guided Problem Solving
**Command:** `/solve {problem}`
**Goal:** See optimal solutions with full explanations. Learn HOW to think.

### Problems (Easy → Hard):
{Generate 8-12 classic FAANG problems for this topic, ordered by difficulty}

- [ ] 🟢 Problem 1 (Easy) — `/solve {problem}`
- [ ] 🟡 Problem 2 (Medium) — `/solve {problem}`
- [ ] 🔴 Problem 3 (Hard) — `/solve {problem}`
- [ ] ...

---

## Phase 3: Pattern Drilling
**Command:** `/drill {sub-pattern}`
**Goal:** Build speed and pattern recognition through rapid-fire practice.

### Drill Sessions:
{Generate 3-5 drill sessions covering sub-patterns of the topic}

- [ ] Drill 1 — `/drill {sub-pattern 1}`
- [ ] Drill 2 — `/drill {sub-pattern 2}`
- [ ] ...

---

## Phase 4: Knowledge Testing
**Command:** `/quiz {topic}`
**Goal:** Test yourself without hand-holding. Find blind spots.

- [ ] Quiz session — `/quiz {topic}`
- [ ] Quiz on weak areas (after Phase 6)

---

## Phase 5: Solution Review
**Command:** `/review`
**Goal:** Get feedback on YOUR solutions for interview quality.

- [ ] Review all solutions in `dsa/{topic}/`

---

## Phase 6: Weakness Analysis
**Command:** `/weaknesses`
**Goal:** Identify and target remaining gaps.

- [ ] Run weakness analysis
- [ ] Create targeted practice for weak areas

---

## Phase 7: Mock Interview
**Command:** `/mock`
**Goal:** Simulate real FAANG pressure. Get a hire/no-hire rating.

- [ ] Mock interview #1 (focused on {topic})
- [ ] Mock interview #2 (mixed topics including {topic})

---

## Phase 8: System Design Angle
**Command:** `/design {system that uses this topic}`
**Goal:** See how this topic shows up in system design interviews.

- [ ] Design session — `/design {relevant system}`

---

## Session Log

| Date | Phase | What I Did | Notes |
|------|-------|------------|-------|
| | | | |

```

### Step 3: Generate Concept Notes Starter

If a `system-design/fundamentals/{topic}*.md` file already exists, skip this step.
Otherwise, use `/concept` to generate the first foundational concept for Phase 1.

### Step 4: Update the Dashboard

After creating the plan, update the overall progress dashboard:
- Run the same logic as `/dashboard` — scan `dsa/` folders, all `study-plans/*_plan.md` files, and `system-design/` directories
- Write (or update) `study-plans/DASHBOARD.md` with current stats
- This ensures the new topic appears immediately in the overall progress view

### Step 5: Print the Roadmap

After creating everything, show the user:
1. What was created and where
2. A clear "Start here" pointer to Phase 1, Step 1
3. Explain that they can resume anytime by saying: **`/resume {topic}`**
4. Mention they can check overall progress anytime with **`/dashboard`**
5. When they return, read the plan file, find where they left off, and pick up from there

### Important Guidelines
- Make the problems REAL LeetCode problems with actual numbers (e.g., "200. Number of Islands")
- Order everything from easy → hard within each phase
- Tailor subtopics, problems, and drills specifically to the requested topic
- Make drill sessions cover distinct sub-patterns (not just repeat the same thing)
- The system design problem should be genuinely related to the topic
- When the user says "let's continue my {topic} study plan" or "resume {topic}", read the plan file and pick up from the next unchecked item
