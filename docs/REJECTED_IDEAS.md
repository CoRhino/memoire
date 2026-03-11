# 🚫 Idées Rejetées

> **But** : Éviter que les agents AI répètent des suggestions déjà testées et rejetées.
> **Format** : Titre court, raison, contexte, alternative choisie.
> **Mise à jour** : Ajouter une entrée chaque fois qu'une idée est explicitement rejetée.

---

## Comment utiliser ce fichier

Les agents AI doivent consulter ce fichier **avant** de proposer une solution ou une approche.
Si l'idée est listée ici, ne pas la reproposer — sauf si les conditions ont changé (noter la date).

---

## Idées Rejetées

### ❌ Vector Database / RAG local
**Rejeté le** : 2025-12
**Raison** : Over-engineering pour le problème résolu élégamment par Markdown.
**Détails** : Une base vectorielle (Pinecone, Chroma, etc.) ajoute une dépendance infra
             sans bénéfice tangible pour un usage mono-utilisateur ou petite équipe.
**Alternative choisie** : Fichiers Markdown versionnés dans Git.
**Réévaluer** : Si le volume de mémoire dépasse ~50 fichiers ou si la recherche sémantique
                devient un besoin critique.

---

### ❌ Structure de dossiers très imbriquée (deep nesting)
**Rejeté le** : 2025-11
**Raison** : Complexité inutile, navigation difficile.
**Détails** : Une arborescence de 4+ niveaux pour les fichiers mémoire ralentit la lecture
             et l'édition manuelle.
**Alternative choisie** : Structure plate avec préfixes de noms explicites
                         (`backend.memory.md`, `frontend.memory.md`).
**Réévaluer** : Jamais pour un dépôt de taille standard.

---

### ❌ Over-documentation systématique
**Rejeté le** : 2025-11
**Raison** : Trop de documentation non maintenue est pire que pas de documentation.
**Détails** : Documenter chaque micro-décision crée du bruit et dilue le signal.
             L'AI finit par ignorer les parties répétitives.
**Alternative choisie** : Documenter les décisions **structurantes** et les rejets importants.
                         Laisser les détails dans le code et les commit messages.
**Réévaluer** : Non applicable — principe universel.

---

### ❌ Théorie musicale complexe (si applicable au projet hôte)
**Rejeté le** : 2025-11
**Raison** : Hors périmètre du système mémoire.
**Détails** : (Exemple de placeholder — remplacer par une vraie décision du projet hôte.)
**Alternative choisie** : N/A
**Réévaluer** : N/A

---

## Template pour ajouter une nouvelle entrée

```markdown
### ❌ [Titre de l'idée]
**Rejeté le** : YYYY-MM
**Raison** : Résumé en une ligne.
**Détails** : Contexte, tests effectués, pourquoi ça n'a pas marché.
**Alternative choisie** : Ce qu'on fait à la place.
**Réévaluer** : Condition sous laquelle reconsidérer.
```

---

**Dernière révision** : 2026-03-11
