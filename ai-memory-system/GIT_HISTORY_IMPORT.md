# 🔄 Import Git History → AI Memory

> **Objectif**: Bootstrapper la mémoire AI à partir de l'historique Git d'un projet existant
> **Utilisation**: Pour projets qui n'ont pas encore de système de mémoire AI

---

## 📋 Vue d'ensemble

Ce module permet de:
1. Analyser l'historique Git (commits récents → anciens)
2. Identifier les événements marquants du projet
3. Générer une première version de `AI_MEMORY.md`
4. Faire valider par l'humain avant finalisation

---

## 🚀 Instructions pour l'AI Agent

### Étape 1: Analyse de l'historique Git

Exécutez ces commandes pour extraire l'historique:

```bash
# Obtenir un résumé des derniers 100 commits (ajustable)
git log --oneline --decorate --all -100 > /tmp/git_history.txt

# Version plus détaillée avec stats
git log --stat --pretty=format:"%h - %an, %ar : %s" -50 > /tmp/git_history_detailed.txt

# Identifier les tags/releases
git tag -l --sort=-v:refname | head -20

# Voir l'évolution des fichiers principaux
git log --follow --oneline --all -- README.md package.json

# Analyser la fréquence de commits par fichier (top modifiés)
git log --pretty=format: --name-only | sort | uniq -c | sort -rg | head -20
```

### Étape 2: Identifier les Grands Événements

Cherchez dans l'historique:

#### 🔍 Patterns de commits importants
- **Releases/Tags**: `v1.0.0`, `v2.0.0` → versions majeures
- **Merge commits**: `Merge pull request #123` → features complètes
- **Mots-clés**: `BREAKING CHANGE`, `feat:`, `refactor:`, `migration`
- **Gros commits**: Commits avec beaucoup de fichiers modifiés
- **Branches importantes**: `main`, `develop`, `release/*`

#### 📅 Regrouper par périodes
Analysez par tranches chronologiques:
```bash
# Derniers 3 mois
git log --since="3 months ago" --oneline --all

# Derniers 6 mois
git log --since="6 months ago" --until="3 months ago" --oneline --all

# Dernière année
git log --since="1 year ago" --until="6 months ago" --oneline --all
```

#### 🎯 Questions clés à répondre
Pour chaque période majeure identifiée:
1. **Quoi**: Quel changement a été fait?
2. **Pourquoi**: Quelle était la motivation? (check commit messages)
3. **Impact**: Combien de fichiers touchés? Quelle partie du code?
4. **Résultat**: Y a-t-il un tag/release après?

### Étape 3: Extraire les Décisions Architecturales

```bash
# Chercher des fichiers de migration/config
git log --oneline --all -- migrations/ config/ .env.example

# Chercher des refactorings majeurs
git log --grep="refactor" --grep="migration" --oneline -20

# Identifier changements de dépendances
git log --oneline --all -- package.json requirements.txt Cargo.toml pom.xml
```

### Étape 4: Générer le Premier Draft

**Template à remplir** (du plus récent au plus ancien):

```markdown
## 📅 Timeline & Histoire du Projet

### [DATE] — [TITRE_ÉVÉNEMENT]
**Contexte**: [Pourquoi ce changement? Check commit messages]
**Actions**:
- [Action extraite du commit/PR]
- Commits: `abc1234`, `def5678`
- Fichiers: [Principaux fichiers touchés]

**Résultat**: [Impact observable: release? tag? metrics?]
**Décisions**:
- ✅ [Approche choisie]
- ❌ [Si mentions d'alternatives dans commits]
```

**Exemple de génération**:
```bash
# Pour chaque événement majeur trouvé:
git show <commit-hash> --stat
git log <commit-hash> -1 --pretty=full

# Compiler les infos en format memory
```

### Étape 5: Identifier Structure Actuelle

```bash
# Structure des fichiers
tree -L 3 -I 'node_modules|.git|dist|build'

# Ou
find . -type f -name "*.js" -o -name "*.py" -o -name "*.rs" | head -30

# Fichiers les plus importants (par taille de code)
find . -name "*.js" -o -name "*.ts" | xargs wc -l | sort -rn | head -20
```

### Étape 6: Extraire Patterns de Travail

```bash
# Convention de commits
git log --oneline -50 | grep -oE "^[a-f0-9]+ [a-z]+:" | cut -d: -f1 | sort | uniq -c

# Contributeurs principaux
git shortlog -sn --all

# Fichiers jamais touchés (potentiel code mort)
git log --all --pretty=format: --name-only | sort -u > /tmp/all_files.txt
```

---

## 🤖 Prompt Complet pour l'AI

Copiez ce prompt et lancez-le dans votre session AI:

```
Contexte: Je veux démarrer le système AI Memory pour ce projet existant.

Tâche: Analyse l'historique Git et crée un premier draft de AI_MEMORY.md

Étapes:
1. Exécute les commandes Git pour extraire l'historique (voir ai-memory-system/GIT_HISTORY_IMPORT.md)
2. Identifie les 10-15 événements les plus importants de l'historique du projet
3. Pour chaque événement, extrais:
   - Date (du commit)
   - Titre clair et concis
   - Contexte (pourquoi? check messages de commit)
   - Actions prises (fichiers modifiés, commits impliqués)
   - Résultat/Impact observable
4. Organise ces événements du PLUS RÉCENT au PLUS ANCIEN
5. Utilise le template dans ai-memory-system/MEMORY_TEMPLATE.md
6. Génère un premier draft dans docs/AI_MEMORY_DRAFT.md
7. PRÉSENTE-MOI le draft pour validation AVANT de finaliser

Contraintes:
- Maximum 15 événements pour commencer (on itèrera)
- Privilégie qualité > quantité
- Focus sur: releases, refactorings majeurs, migrations, décisions archi
- Ignore: typos, formatting, petits bugfixes

Après ma validation, tu renommeras AI_MEMORY_DRAFT.md → AI_MEMORY.md
```

---

## ✅ Checklist de Validation Humaine

Avant de finaliser le fichier AI_MEMORY.md, vérifier:

### Contenu
- [ ] Les événements sont dans l'ordre chrono inverse (récent → ancien)
- [ ] Chaque événement a: date, contexte, actions, résultat
- [ ] Les décisions importantes sont documentées
- [ ] Les références (commits, fichiers) sont correctes
- [ ] Le langage est clair et concis

### Précision
- [ ] Les dates correspondent aux vrais commits/tags
- [ ] Les motivations reflètent les vrais messages de commit
- [ ] Les fichiers mentionnés existent dans le repo
- [ ] Pas d'hallucinations (événements inventés)

### Structure
- [ ] Format respecte le template (MEMORY_TEMPLATE.md)
- [ ] Sections principales présentes (Timeline, Structure, Rejetées, etc.)
- [ ] Markdown valide (preview avant commit)

### Utilité
- [ ] Un nouveau dev/AI pourrait comprendre l'évolution du projet
- [ ] Les décisions passées sont justifiées
- [ ] Les erreurs passées sont documentées (pour ne pas répéter)

---

## 🔄 Amélioration Continue

Après import initial:

### Court terme (1ère semaine)
- [ ] Ajouter section "Préférences Utilisateur" basée sur observations
- [ ] Compléter "Idées Rejetées" en relisant issues/PRs fermés
- [ ] Ajouter métriques actuelles (coverage, perf, etc.)

### Moyen terme (1er mois)
- [ ] Affiner la timeline avec plus de détails si nécessaire
- [ ] Ajouter références vers docs techniques existantes
- [ ] Documenter patterns de code récurrents
- [ ] Créer AI_MEMORY_QUICK_REF.md (résumé 30s)

### Long terme (continu)
- [ ] Mise à jour après chaque feature majeure
- [ ] Review mensuel pour archiver événements trop vieux
- [ ] Synchroniser avec CHANGELOG.md du projet

---

## 📚 Exemples de Commandes Avancées

### Analyser un domaine spécifique

```bash
# Historique de la partie authentification
git log --oneline --all -- '**/auth/**' -- '**/authentication/**'

# Historique des tests
git log --oneline --all -- '**/*test*' -- '**/*spec*'

# Historique de la CI/CD
git log --oneline --all -- .github/ .gitlab-ci.yml Jenkinsfile
```

### Trouver quand un fichier a été introduit

```bash
# Premier commit d'un fichier
git log --follow --diff-filter=A --oneline -- path/to/file.js

# Dernière grosse modification
git log --follow --oneline -1 -- path/to/file.js
```

### Analyser les décisions par mots-clés

```bash
# Commits mentionnant "decision" ou "because"
git log --grep="decision\|because\|reason" -i --oneline -20

# Commits avec discussions longues (probable décision importante)
git log --pretty=format:"%h %s" | while read line; do
  hash=$(echo $line | cut -d' ' -f1)
  lines=$(git show $hash | wc -l)
  if [ $lines -gt 100 ]; then
    echo "$line ($lines lines)"
  fi
done
```

---

## 🆘 Troubleshooting

### Problème: Trop de commits, difficile à trier
**Solution**: Limiter l'analyse
```bash
# Seulement la branche main
git log --oneline main -50

# Seulement les merges (features complètes)
git log --oneline --merges -30
```

### Problème: Messages de commit peu informatifs
**Solution**: Analyser les diffs et fichiers
```bash
git show <commit> --stat
git diff <commit>~1 <commit> --name-only
```

### Problème: Historique Git pollué/mal organisé
**Solution**: Focus sur tags et releases
```bash
git tag -l | while read tag; do
  echo "=== $tag ==="
  git log $tag -1 --oneline
  git show $tag --stat
done
```

---

## 📎 Ressources Additionnelles

- **Git Log Format**: https://git-scm.com/docs/git-log
- **Conventional Commits**: https://www.conventionalcommits.org/
- **Changelog Best Practices**: https://keepachangelog.com/

---

**Version**: 1.0.0
**Dernière mise à jour**: 2024-12-05
**Auteur**: AI Memory System
