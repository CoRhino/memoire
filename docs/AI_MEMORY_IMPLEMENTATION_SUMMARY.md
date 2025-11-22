AI Memory — Implementation Summary

- Design: Markdown-first memory files that AI reads at startup.
- Files: AI_MEMORY.md (full), AI_MEMORY_QUICK_REF.md (fast), .claude/AI_MEMORY_INSTRUCTIONS.md (agent instructions), STATUS.md (live state).
- Principles: Keep memory short, actionable, versioned in git; archive rejected ideas; update state on commit.
- Integration pattern: AI session bootstrap reads memory files, then performs tasks; at session end, append new entries and commit.
- License: permissive (choose one when publishing).