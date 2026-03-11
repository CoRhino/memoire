# Commande Claude : Bootstrap Mémoire depuis Git

> **Usage** : Exécuter sur un projet existant pour créer la mémoire initiale depuis l'historique Git.
> **But** : Générer `docs/AI_MEMORY.md` en extrayant les événements marquants du passé.

---

## Prompt

```
Génère le fichier de mémoire AI pour ce projet à partir de l'historique Git.

Étapes à suivre :

1. Extraire l'historique Git :
   git log --oneline --decorate --all -100
   git log --pretty=format:"%H %ad %s" --date=short -50

2. Identifier les événements marquants :
   - Merges de branches de features importantes
   - Commits avec "feat:", "refactor:", "fix:" majeurs
   - Changements de configuration significatifs
   - Tags de version

3. Créer `docs/AI_MEMORY.md` en suivant ce format :
   - Section Timeline (chronologique inversé)
   - Section Structure & Fichiers Actifs
   - Section Idées Rejetées (laisser vide si inconnues)
   - Section Préférences Utilisateur (déduire des patterns de commits)
   - Section Leçons Apprises

4. Créer `docs/STATUS.md` avec :
   - Date de dernière mise à jour
   - Version actuelle (depuis le dernier tag Git ou CHANGELOG)
   - Priorités immédiates (inférées depuis les branches actives ou issues)

5. Créer `docs/AI_MEMORY_QUICK_REF.md` avec un résumé de 5 lignes maximum.

6. Présenter un draft à valider avant de commit :
   - "Voici ce que j'ai extrait. Est-ce correct ?"
   - Attendre confirmation avant git commit

IMPORTANT : Si tu n'es pas sûr d'une information, marque-la [À VALIDER] plutôt que d'inventer.
Ne commit pas sans confirmation explicite de l'utilisateur.
```

---

**Version** : 1.0
**Dernière révision** : 2026-03-11
