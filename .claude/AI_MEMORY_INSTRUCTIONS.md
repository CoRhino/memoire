AI Memory — Agent Instructions

At start of session:
1. Read docs/AI_MEMORY.md
2. Read docs/STATUS.md
3. Read docs/AI_MEMORY_QUICK_REF.md
4. Check recent git commits (git log --oneline -20)
5. If the task touches rejected ideas, consult docs/REJECTED_IDEAS.md — do NOT repeat them.
6. Check docs/PERSONAS.md to calibrate behavior if a specific mode is requested.

During session:
- Update STATUS.md & AI_MEMORY.md with outcomes and decisions.
- Add rejected ideas to docs/REJECTED_IDEAS.md (not just inline in AI_MEMORY.md).
- Commit changes with a descriptive message.

Before finishing:
- Ensure memory files are up-to-date and pushed.
- Run the update-memory command (.claude/commands/update-memory.md) after significant tasks.

Available Claude commands (.claude/commands/):
- update-memory.md     → update memory files after a commit
- bootstrap-memory.md  → generate memory from git history (new projects)
- review-memory.md     → monthly review and cleanup of memory files