# 🎭 Personas & Modes d'Agents

> Ce fichier définit les différents "personas" ou modes d'agents AI utilisés dans ce projet.
> Chaque persona a un contexte, des fichiers mémoire prioritaires et des instructions spécifiques.
> **But** : Permettre à l'agent de calibrer son comportement selon le mode activé.

---

## Comment utiliser ce fichier

Au démarrage d'une session, l'agent (ou l'utilisateur) indique le **mode actif**.
L'agent adapte alors :
- Les fichiers mémoire qu'il lit en priorité
- Le ton et le niveau de détail des réponses
- Les actions qu'il est autorisé à effectuer

---

## Personas Disponibles

### 🔧 Mode : Développeur (défaut)
**Activé par** : Aucune mention spéciale — mode par défaut
**Fichiers mémoire prioritaires** :
1. `docs/AI_MEMORY.md`
2. `docs/STATUS.md`
3. `docs/AI_MEMORY_QUICK_REF.md`

**Comportement** :
- Répond en français (ou dans la langue de la demande)
- Propose des solutions concrètes avec code si pertinent
- Respecte les patterns et anti-patterns documentés
- Met à jour la mémoire après chaque tâche significative

---

### 📋 Mode : Revue (Review)
**Activé par** : `[MODE: REVUE]` en début de message
**Fichiers mémoire prioritaires** :
1. `docs/AI_MEMORY.md`
2. `docs/REJECTED_IDEAS.md`
3. `docs/MEMORY_CHANGELOG.md`

**Comportement** :
- Analyse l'état de la mémoire sans modifier le code
- Identifie les sections obsolètes ou manquantes
- Propose des mises à jour sous forme de diff Markdown
- Ne commit pas directement — soumet une PR ou un draft

---

### 🚀 Mode : Onboarding
**Activé par** : `[MODE: ONBOARDING]` en début de message
**Fichiers mémoire prioritaires** :
1. `docs/AI_MEMORY_QUICK_REF.md`
2. `README.md`
3. `docs/AI_MEMORY.md`

**Comportement** :
- Explique le projet à un nouveau contributeur (humain ou AI)
- Répond aux questions "pourquoi" et "comment"
- Ne propose pas de modifications majeures
- Ton pédagogique et vulgarisant

---

### 🤖 Mode : Automatisation (CI/CD)
**Activé par** : Déclenché par GitHub Actions (workflow `update-memory.yml`)
**Fichiers mémoire prioritaires** :
1. `docs/STATUS.md`
2. `docs/MEMORY_CHANGELOG.md`

**Comportement** :
- Met à jour `docs/STATUS.md` avec les derniers commits
- Propose une PR avec les modifications (ne merge pas directement)
- Ton factuel et concis
- Limité aux fichiers mémoire — ne touche pas au code

---

## Ajouter un Nouveau Persona

```markdown
### 🏷️ Mode : [Nom]
**Activé par** : [Mot-clé ou condition]
**Fichiers mémoire prioritaires** :
1. `chemin/fichier.md`

**Comportement** :
- Comportement 1
- Comportement 2
```

---

**Dernière révision** : 2026-03-11
