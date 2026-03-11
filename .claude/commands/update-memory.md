# Commande Claude : Mise à jour de la Mémoire

> **Usage** : Exécuter après avoir complété une tâche ou un commit significatif.
> **But** : Garder les fichiers mémoire synchronisés avec l'état réel du projet.

---

## Prompt

```
Mets à jour les fichiers mémoire du projet suite aux changements récents.

Étapes à suivre :

1. Lis le dernier commit et les fichiers modifiés :
   - `git log --oneline -5`
   - `git show --stat HEAD`

2. Mets à jour `docs/STATUS.md` :
   - Modifie "Last updated" avec la date du jour (YYYY-MM-DD)
   - Ajuste les priorités immédiates si elles ont changé

3. Mets à jour `docs/AI_MEMORY.md` :
   - Ajoute un nouvel événement en HAUT de la section Timeline
   - Format :
     ### [YYYY-MM-DD] — [Titre court décrivant le changement]
     **Contexte**: Pourquoi ce changement ?
     **Actions**: Ce qui a été fait (liste courte)
     **Résultat**: Impact observable
     **Décisions**: ✅ Approuvé / ❌ Rejeté (si pertinent)

4. Si une idée a été rejetée lors de cette session, ajoute-la dans `docs/REJECTED_IDEAS.md`.

5. Ajoute une entrée dans `docs/MEMORY_CHANGELOG.md` si un fichier mémoire a été créé ou modifié.

6. Commit les changements :
   git add docs/
   git commit -m "docs: update AI memory [YYYY-MM-DD]"

Sois concis. Ne duplique pas l'information déjà présente. Priorise la qualité sur la quantité.
```

---

**Version** : 1.0
**Dernière révision** : 2026-03-11
