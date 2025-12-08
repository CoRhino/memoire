AI Memory System — TL;DR

Problem: AI agents forget between sessions.
Solution: Markdown-based memory system they read at startup.

## Core Files Included
- `docs/AI_MEMORY.md` — Main memory file (timeline, decisions, patterns)
- `docs/AI_MEMORY_QUICK_REF.md` — 30-second summary
- `docs/STATUS.md` — Current state and metrics
- `.claude/AI_MEMORY_INSTRUCTIONS.md` — Instructions for AI agents

## 🆕 Modules & Templates
- **`MEMORY_TEMPLATE.md`** — Template exemple de fichier mémoire (format changelog)
  - Structure complète pour démarrer
  - Format: plus récent en haut ⬆️
  - Sections: Timeline, Décisions, Préférences, Leçons apprises

- **`GIT_HISTORY_IMPORT.md`** — Module d'import depuis Git
  - Pour projets existants sans mémoire AI
  - Instructions complètes pour analyser l'historique Git
  - Extraction automatique des événements marquants
  - Process de validation humaine inclus

## Quick Start

### Pour nouveau projet
1. Copier `MEMORY_TEMPLATE.md` → `docs/AI_MEMORY.md`
2. Remplir avec votre historique de projet
3. Configurer `.claude/AI_MEMORY_INSTRUCTIONS.md`

### Pour projet existant
1. Suivre les instructions dans `GIT_HISTORY_IMPORT.md`
2. L'AI analysera votre historique Git
3. Valider le draft généré
4. Améliorer au fil du temps

Created: 2025-11-11
By: CoRhino + collaborators
Status: Ready to port and reuse
License: Choose when publishing (MIT recommended)