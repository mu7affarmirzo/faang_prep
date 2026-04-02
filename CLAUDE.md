# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Personal FAANG interview prep repository covering DSA and System Design. All code in Python 3.10+.

## Structure

- `dsa/` — LeetCode solutions organized by pattern (e.g., `dsa/graphs/`, `dsa/dynamic-programming/`)
- `system-design/fundamentals/` — Core concept notes (caching, scaling, graphs, etc.)
- `system-design/case-studies/` — Full system design writeups
- `study-plans/` — Generated study plans with progress tracking (created via `/study`)
- `notes/` — General study notes, pattern cheat sheets

## Commands (Slash Commands)

This repo has a custom command system for structured interview prep:

| Command | Agent | Purpose |
|---------|-------|---------|
| `/study {topic}` | — | Generate a full 8-phase study plan with progress tracking |
| `/resume {topic}` | — | Resume a study plan from where you left off |
| `/dashboard` | — | Show overall progress across all topics, gaps, and recommendations |
| `/concept {topic}` | system-design-architect | Learn a concept with analogies and examples |
| `/solve {problem}` | dsa-guru | Full solution walkthrough (brute force → optimal) |
| `/drill {topic}` | algo-monster | 5 rapid-fire problems, increasing difficulty |
| `/quiz {topic}` | algo-monster | Test without hand-holding, progressive hints |
| `/review {file}` | dsa-guru | Review a solution for interview quality |
| `/weaknesses` | algo-monster | Scan `dsa/` and identify pattern gaps |
| `/mock {focus}` | algo-monster | 45-min FAANG interview simulation with hire/no-hire rating |
| `/design {system}` | system-design-architect | Full system design walkthrough |

## Agents

Three specialized agents in `.claude/agents/`:
- **dsa-guru** — Solves and reviews DSA problems. Follows: Understand → Pattern → Approach → Implement → Test. Always provides brute force before optimal.
- **algo-monster** — Drill sergeant for algorithms. Runs quizzes, drills, mocks, weakness analysis. Uses progressive hint system (pattern → insight → partial approach → pseudocode). Never gives answers easily.
- **system-design-architect** — Designs systems using FAANG interview framework: Requirements → Estimation → API → Data Model → Architecture → Deep Dives.

There is also an **interview-coach** skill (`.claude/skills/interview_coach.md`) that evaluates answers across coding, system design, and behavioral rounds using scoring rubrics.

## DSA Solution File Convention

**Naming:** `{number}_{snake_case_name}.py` (e.g., `200_number_of_islands.py`)

**Required structure:**
```python
"""
Problem: {title}
Link: {leetcode url}
Difficulty: Easy/Medium/Hard
Pattern: {pattern name}

{problem description}
"""

class Solution:
    def method_name(self, ...):
        """
        Approach: {name}
        Time: O(?)
        Space: O(?)
        """
        pass

if __name__ == "__main__":
    sol = Solution()
    assert sol.method_name(...) == expected
    print("All tests passed!")
```

Always include time/space complexity for every approach. Include multiple approaches when relevant.

## System Design Note Convention

- Fundamentals go in `system-design/fundamentals/{topic}.md`
- Case studies go in `system-design/case-studies/{system_name}.md` with sections: Requirements, Estimation, API Design, Data Model, Architecture, Deep Dives, Trade-offs table

## How Claude Should Help

- **Solving problems:** Multiple approaches (brute force → optimal), explain the pattern and intuition, not just the code
- **Reviewing solutions:** Check correctness, complexity, edge cases, and interview readiness
- **System design:** Follow the structured FAANG framework (requirements → estimation → API → data model → architecture → deep dives)
- **Quiz/drill mode:** Present problems without solutions, use progressive hints, evaluate attempts honestly
- **Study plans:** Track progress in `study-plans/`, update checkboxes and session logs as user completes items

## Running Solutions

```bash
python dsa/{topic}/{number}_{name}.py
```

Each solution is self-contained with test cases in `__main__`. No external test framework needed.
