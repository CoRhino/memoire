# 📋 Changelog — Mémoire du Projet

> Ce fichier suit l'évolution des **fichiers mémoire** eux-mêmes (pas du code du projet).
> Chaque fois qu'un fichier mémoire est créé, mis à jour ou archivé, noter l'entrée ici.
> **Format** : Chronologique inversé (récent → ancien).

---

## [2026-03-11] — Initialisation du Changelog Mémoire

### Ajouté
- **`docs/REJECTED_IDEAS.md`** — Fichier dédié aux idées rejetées (extrait de la mémoire principale)
- **`docs/MEMORY_CHANGELOG.md`** — Ce fichier, pour tracer l'évolution de la mémoire
- **`docs/PERSONAS.md`** — Définition des personas / modes d'agents utilisés
- **`.claude/commands/update-memory.md`** — Commande Claude pour mettre à jour la mémoire
- **`.claude/commands/bootstrap-memory.md`** — Commande Claude pour bootstrap depuis Git
- **`.claude/commands/review-memory.md`** — Commande Claude pour révision mensuelle

### Contexte
Amélioration du système suite à l'analyse Copilot (issue #X) recommandant :
- Un `REJECTED_IDEAS.md` séparé pour lookup rapide
- Des commandes Claude dans `.claude/commands/`
- Un changelog dédié à la mémoire
- Un fichier `PERSONAS.md` si multi-agents/modes

---

## [2025-12-05] — Système Multi-Agent (v2.0)

### Ajouté
- **`ai-memory-system/MULTI_AGENT_MEMORY.md`** — Documentation multi-agents
- **`ai-memory-system/examples/backend.memory.example.md`**
- **`ai-memory-system/examples/frontend.memory.example.md`**

### Modifié
- **`docs/AI_MEMORY.md`** — Mise à jour avec références multi-agents
- **`README.md`** — Refonte complète de la documentation

---

## [2025-11-22] — Fondations (v1.0)

### Ajouté
- **`docs/AI_MEMORY.md`** — Mémoire principale
- **`docs/AI_MEMORY_QUICK_REF.md`** — Résumé 30 secondes
- **`docs/STATUS.md`** — État actuel du projet
- **`.claude/AI_MEMORY_INSTRUCTIONS.md`** — Instructions pour agents Claude

---

## Template pour ajouter une nouvelle entrée

```markdown
## [YYYY-MM-DD] — Titre du changement

### Ajouté / Modifié / Archivé
- **`chemin/fichier.md`** — Description du changement

### Contexte
Pourquoi ce changement a été effectué.
```

---

**Maintenu par** : CoRhino + agents AI
