---
description: Resume a study plan from where you left off
---

The user wants to resume their study plan for: **$ARGUMENTS**

## Your Task

1. **Find the plan:** Read the file at `study-plans/{topic_slug}_plan.md`
   - If no argument given, list all available plans in `study-plans/` and ask which one to resume
   - If the plan file doesn't exist, suggest running `/study {topic}` first

2. **Find where they left off:**
   - Look at the Progress Tracker table to find the current phase
   - Within that phase, find the first unchecked item (`- [ ]`)
   - That's where to resume

3. **Show a status summary:**
   - Current phase and overall progress (e.g., "Phase 2 — Guided Problem Solving, 3/10 problems done")
   - What's next (the specific command to run)
   - Any notes from their last session

4. **Execute the next step:**
   - Run the appropriate command for the next unchecked item
   - After completing it, update the plan file:
     - Check off the completed item (`- [x]`)
     - Update "Last Session" date
     - Update the Session Log table
     - If all items in a phase are done, mark the phase as ✅ Completed in the Progress Tracker and advance "Current Phase"

5. **After each step, ask:** "Ready for the next one, or want to stop here for today?"
   - If they continue, proceed to the next unchecked item
   - If they stop, summarize what was accomplished and what's next for their return
