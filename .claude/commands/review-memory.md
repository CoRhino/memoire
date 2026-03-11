# Commande Claude : Révision Mensuelle de la Mémoire

> **Usage** : Exécuter une fois par mois (ou par sprint) pour maintenir la mémoire à jour et pertinente.
> **But** : Nettoyer, archiver, et valider que la mémoire reflète fidèlement l'état du projet.

---

## Prompt

```
Effectue une révision complète des fichiers mémoire du projet.

Étapes à suivre :

1. Lire tous les fichiers mémoire :
   - docs/AI_MEMORY.md
   - docs/STATUS.md
   - docs/AI_MEMORY_QUICK_REF.md
   - docs/REJECTED_IDEAS.md
   - docs/PERSONAS.md
   - docs/MEMORY_CHANGELOG.md

2. Analyser l'état actuel :
   git log --oneline -30
   git branch -a

3. Identifier les problèmes :
   a) Entrées de Timeline vieilles de +6 mois sans pertinence active → proposer archivage
   b) Idées rejetées dont les conditions ont potentiellement changé → noter [À RÉÉVALUER]
   c) Métriques dans STATUS.md qui n'ont pas été mises à jour depuis +30 jours → signaler
   d) Références à des fichiers qui n'existent plus → corriger
   e) Sections vides ou avec du contenu placeholder → remplir ou supprimer

4. Vérifier la cohérence :
   - Le Quick Ref reflète-t-il bien AI_MEMORY.md ?
   - Les rejected ideas sont-elles dupliquées entre AI_MEMORY.md et REJECTED_IDEAS.md ?
   - Les personas de PERSONAS.md sont-ils utilisés ?

5. Proposer les modifications :
   - Présenter une liste des changements recommandés
   - Demander validation avant d'appliquer

6. Après validation :
   - Appliquer les changements
   - Ajouter une entrée dans MEMORY_CHANGELOG.md
   - git commit -m "docs: monthly memory review [YYYY-MM]"

Règle d'or : Moins c'est plus. Une mémoire courte et précise est plus utile
             qu'une longue liste exhaustive que personne ne lit.
```

---

**Version** : 1.0
**Dernière révision** : 2026-03-11
