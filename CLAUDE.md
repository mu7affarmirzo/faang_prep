# FAANG Interview Preparation

## Project Overview
Personal FAANG interview prep repository covering Data Structures & Algorithms (DSA) and System Design. All solutions in Python.

## Structure
- `dsa/` — LeetCode-style problems organized by pattern/topic
  - Each subfolder contains Python solution files named `{problem_number}_{problem_name}.py`
  - Each solution file includes: problem description (docstring), solution(s), time/space complexity, and test cases
- `system-design/` — System design notes and case studies
  - `fundamentals/` — Core concepts (scaling, caching, load balancing, databases, etc.)
  - `case-studies/` — Full system design writeups (e.g., design Twitter, URL shortener)
- `notes/` — General study notes, patterns cheat sheets

## Conventions
- **Solution format**: Each DSA solution file should have:
  1. Problem description as a module docstring
  2. One or more solution functions with complexity analysis in docstrings
  3. `if __name__ == "__main__":` block with test cases
- **Naming**: `{number}_{snake_case_name}.py` (e.g., `1_two_sum.py`)
- **Complexity**: Always document Time and Space complexity for each approach
- **Python version**: 3.10+

## How Claude Should Help
- When asked to solve a problem: provide clean, well-documented Python solution with multiple approaches when relevant (brute force → optimal)
- Explain the intuition and pattern behind each problem
- When reviewing solutions: suggest optimizations, edge cases, and alternative approaches
- For system design: use structured format (requirements → estimation → API → data model → high-level design → deep dives)
- Quiz mode: when asked, present problems without solutions and evaluate attempts
