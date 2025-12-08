# 🧠 Multi-Agent Memory System

> Mémoire modulaire par domaine d'expertise
> Permet à différents agents AI (ou le même agent en différents modes) d'accéder à la mémoire pertinente

---

## 🎯 Vision

Au lieu d'un seul fichier monolithique `AI_MEMORY.md`, le système supporte des **mémoires spécialisées par domaine** :

```
docs/memory/
├── AI_MEMORY.md              # Mémoire principale (overview, coordination)
├── backend.memory.md         # Expert Backend/API
├── frontend.memory.md        # Expert Frontend/UI
├── devops.memory.md          # Expert DevOps/Infrastructure
├── security.memory.md        # Expert Sécurité
├── database.memory.md        # Expert Database/Data
└── architecture.memory.md    # Architecte Système
```

**Principe** : Chaque agent/mode lit la mémoire principale + sa mémoire spécialisée

---

## 💡 Avantages du Système

### 1. **Séparation des préoccupations**
- Chaque domaine a ses propres patterns, décisions, leçons
- Évite la surcharge cognitive (fichier trop long)
- Plus facile à maintenir et naviguer

### 2. **Expertise ciblée**
- L'agent Backend n'a pas besoin des détails CSS du Frontend
- L'agent Security se concentre sur les vulnérabilités passées
- Chaque mémoire est dense et pertinente au contexte

### 3. **Collaboration entre agents**
- Simule une vraie équipe avec différents experts
- Permet de référencer les autres mémoires : "Voir `backend.memory.md` pour API design"
- Facilite les handoffs entre agents

### 4. **Évolutif**
- Ajouter un nouveau domaine = nouveau fichier `.memory.md`
- Pas de refactoring du fichier principal
- Scaling horizontal de la mémoire

---

## 📐 Architecture du Système

### Structure des fichiers

```
docs/
├── memory/
│   ├── AI_MEMORY.md                 # Index & coordination
│   ├── *.memory.md                  # Mémoires spécialisées
│   └── _template.memory.md          # Template pour nouveau domaine
├── AI_MEMORY_QUICK_REF.md           # Résumé global (30s)
└── STATUS.md                        # État actuel du projet
```

### Contenu de `AI_MEMORY.md` (principale)

```markdown
# AI Memory — Main Index

## 🗺️ Mémoires Spécialisées Disponibles

- **backend.memory.md** — API, services, business logic
- **frontend.memory.md** — UI/UX, components, state management
- **devops.memory.md** — CI/CD, deployment, infrastructure
- **security.memory.md** — Vulnérabilités, best practices, audits
- **database.memory.md** — Schema, migrations, optimizations
- **architecture.memory.md** — System design, patterns, decisions

## 📋 Instructions pour Agents

### Mode Backend
Read: `AI_MEMORY.md` + `backend.memory.md` + `database.memory.md`

### Mode Frontend
Read: `AI_MEMORY.md` + `frontend.memory.md`

### Mode Full-Stack
Read: `AI_MEMORY.md` + `backend.memory.md` + `frontend.memory.md`

### Mode DevOps
Read: `AI_MEMORY.md` + `devops.memory.md` + `security.memory.md`

### Mode Architect
Read: ALL memory files (overview complet)

## 🔄 Timeline Globale (Cross-Domain)

### [2024-12-05] — Migration vers Microservices
**Domaines impliqués**: Backend, DevOps, Architecture
**Impact**:
- Backend: Voir `backend.memory.md#microservices-migration`
- DevOps: Voir `devops.memory.md#k8s-deployment`
- Architecture: Voir `architecture.memory.md#monolith-to-micro`

### [2024-11-20] — Refonte UI/UX
**Domaines impliqués**: Frontend, Architecture
**Impact**:
- Frontend: Voir `frontend.memory.md#design-system-v2`
- Architecture: Voir `architecture.memory.md#component-architecture`

## 🎯 Coordination Inter-Domaines

### Décisions impactant plusieurs domaines
- API versioning (Backend ↔ Frontend)
- Authentication flow (Backend ↔ Frontend ↔ Security)
- Database schema (Backend ↔ Database)
- Deployment pipeline (Backend ↔ Frontend ↔ DevOps)

## 📊 Métriques Globales
[Métriques cross-domain ici]
```

---

## 🧩 Template pour Mémoire Spécialisée

### Fichier: `_template.memory.md`

```markdown
# [DOMAINE] Memory

> Expertise: [Description du domaine]
> Maintenu par: [Rôle/Agent concerné]

---

## 🎯 Scope de cette mémoire

**Couvre**:
- [Responsabilité 1]
- [Responsabilité 2]

**Ne couvre PAS** (voir autres mémoires):
- [Référence vers autre domaine]

---

## 📅 Timeline Domaine-Spécifique

### [DATE] — [Événement]
**Contexte**: [Pourquoi dans ce domaine]
**Actions**: [Détails techniques spécifiques]
**Décisions**: [Choix d'implémentation]
**Cross-ref**: [Lien vers autre mémoire si applicable]

---

## 🏗️ Patterns & Best Practices

### Pattern 1: [Nom]
**Quand utiliser**: [Contexte]
**Implémentation**: [Code/Config]
**Exemples**: [Fichiers de référence]

---

## 🚫 Anti-Patterns & Erreurs Passées

### Ne PAS faire X
**Raison**: [Leçon apprise]
**Date incident**: [Quand c'est arrivé]
**Alternative**: [Bonne approche]

---

## 💡 Stack & Outils Spécifiques

- Tool 1: [Usage, version, config]
- Tool 2: [Usage, version, config]

---

## 🔗 Références Croisées

- **Dépend de**: [Autres mémoires nécessaires]
- **Utilisé par**: [Autres mémoires qui référencent celle-ci]
- **Coordonne avec**: [Domaines adjacents]

---

**Dernière mise à jour**: [DATE]
```

---

## 🚀 Cas d'Usage Avancés

### Cas 1: Agent Spécialisé Backend

**Prompt pour l'agent**:
```
Tu es un agent AI spécialisé en développement Backend.

Au démarrage de session:
1. Lis docs/memory/AI_MEMORY.md (overview)
2. Lis docs/memory/backend.memory.md (ta spécialité)
3. Lis docs/memory/database.memory.md (dépendance)
4. Lis docs/STATUS.md (état actuel)

Tu dois:
- Respecter les patterns dans backend.memory.md
- Éviter les anti-patterns documentés
- Mettre à jour backend.memory.md après tâches majeures
- Créer des cross-refs vers frontend.memory.md si API change
```

### Cas 2: Handoff Backend → Frontend

**Scénario**: Backend ajoute un nouvel endpoint

1. **Agent Backend** implémente l'endpoint
2. **Met à jour** `backend.memory.md`:
   ```markdown
   ## [2024-12-05] — New Endpoint: POST /api/users/export
   **Frontend Impact**: Ajouter bouton export dans UserTable
   **Docs**: Voir `docs/api/export-users.md`
   **Cross-ref**: `frontend.memory.md#user-management`
   ```
3. **Agent Frontend** lit la mise à jour et implémente le bouton

### Cas 3: Audit de Sécurité Cross-Domain

**Agent Security** lit toutes les mémoires:
```bash
# Cherche mentions de security dans toutes les mémoires
grep -r "security\|vulnerability\|CVE" docs/memory/
```

Identifie les risques et met à jour `security.memory.md` avec références

---

## 🎨 Exemples de Mémoires Spécialisées

### `backend.memory.md`

```markdown
# Backend Memory

## Stack
- Node.js 20 + Express
- TypeScript strict mode
- PostgreSQL 15

## Patterns Établis

### API Error Handling
**Pattern**: Centralized error middleware
**Fichier**: `src/middleware/errorHandler.ts`
**Usage**:
```ts
throw new AppError('User not found', 404);
```

### Database Transactions
**Pattern**: Repository pattern with UnitOfWork
**Fichier**: `src/database/repositories/`
**Exemple**: Voir `UserRepository.ts`

## Anti-Patterns

### ❌ Ne PAS faire de queries dans controllers
**Raison**: Violate separation of concerns (incident 2024-11)
**Alternative**: Utiliser repositories

## Décisions Architecturales

### [2024-10] — Choix de PostgreSQL over MongoDB
**Raison**: Relations complexes entre entités
**Trade-off**: Moins de flexibilité schema
**Validé par**: Architecture team
**Cross-ref**: `database.memory.md#postgres-setup`
```

### `frontend.memory.md`

```markdown
# Frontend Memory

## Stack
- React 18 + TypeScript
- Vite (build tool)
- TailwindCSS + shadcn/ui

## Component Patterns

### Form Handling
**Pattern**: React Hook Form + Zod validation
**Template**: `src/components/forms/_FormTemplate.tsx`
**Exemple**: `LoginForm.tsx`, `RegisterForm.tsx`

### State Management
**Pattern**: Zustand stores (NOT Redux)
**Raison**: Simplicité, moins de boilerplate
**Fichiers**: `src/stores/*.store.ts`

## Design System

### Colors
- Primary: `#3B82F6` (blue-500)
- Error: `#EF4444` (red-500)
**Fichier**: `tailwind.config.js`

### Typography
- Font: Inter
- Headings: `font-bold text-2xl`
**Référence**: `src/styles/typography.css`

## Anti-Patterns

### ❌ Ne PAS fetch dans components
**Raison**: Violate single responsibility
**Alternative**: Custom hooks (`src/hooks/use*.ts`)
**Exemple**: `useUser.ts`, `useAuth.ts`

## Cross-Domain

### API Integration
**Backend contract**: Voir `backend.memory.md#api-endpoints`
**Types partagés**: `src/types/api.types.ts` (généré depuis backend)
```

---

## 🔧 Commandes Utiles

### Créer une nouvelle mémoire spécialisée

```bash
# Copier le template
cp docs/memory/_template.memory.md docs/memory/testing.memory.md

# Éditer pour le domaine Testing
# Ajouter référence dans AI_MEMORY.md
```

### Chercher dans toutes les mémoires

```bash
# Recherche globale
grep -r "authentication" docs/memory/

# Recherche par domaine
grep "migration" docs/memory/backend.memory.md
```

### Valider les cross-refs

```bash
# Trouver tous les liens entre mémoires
grep -r "memory.md" docs/memory/ | grep -v "^#"

# Vérifier que les fichiers référencés existent
```

---

## 📈 Migration Progressive

### Phase 1: Démarrage Simple
- Un seul `AI_MEMORY.md` (comme actuellement)
- Sections séparées par domaine

### Phase 2: Split par Domaine
- Extraire sections → fichiers séparés
- Créer `backend.memory.md`, `frontend.memory.md`
- Maintenir `AI_MEMORY.md` comme index

### Phase 3: Multi-Agent
- Configurer agents spécialisés
- Automatiser les cross-refs
- Métriques par domaine

---

## 🤖 Intégration avec AI Agents

### Configuration `.claude/memory-config.json`

```json
{
  "memorySystem": "multi-domain",
  "mainMemory": "docs/memory/AI_MEMORY.md",
  "specializedMemories": {
    "backend": "docs/memory/backend.memory.md",
    "frontend": "docs/memory/frontend.memory.md",
    "devops": "docs/memory/devops.memory.md",
    "security": "docs/memory/security.memory.md"
  },
  "agentModes": {
    "backend": ["main", "backend", "database"],
    "frontend": ["main", "frontend"],
    "fullstack": ["main", "backend", "frontend"],
    "architect": ["*"]
  }
}
```

### Prompt Automatique pour Agents

```
# Mode: {AGENT_MODE}
# Mémoires à charger: {MEMORY_FILES}

Avant de commencer toute tâche:
1. Lis les fichiers mémoire listés ci-dessus
2. Vérifie docs/STATUS.md pour l'état actuel
3. Respecte les patterns et anti-patterns de ton domaine
4. Si changement cross-domain, référence les autres mémoires

Après chaque tâche majeure:
1. Mets à jour ta mémoire spécialisée
2. Ajoute cross-refs si impact sur autres domaines
3. Update AI_MEMORY.md si événement global
```

---

## 🎓 Best Practices

### 1. Granularité
- **Trop granulaire**: Un fichier par micro-feature (BAD)
- **Pas assez**: Un seul fichier pour tout (BAD)
- **Juste bien**: Un fichier par domaine d'expertise (GOOD)

### 2. Cross-References
- Toujours utiliser format: `[domaine].memory.md#section`
- Vérifier régulièrement les liens cassés
- Documenter les dépendances entre domaines

### 3. Maintenance
- Update la mémoire **juste après** la tâche (pas plus tard)
- Review mensuelle des cross-refs
- Archiver les sections obsolètes

### 4. Cohérence
- Utiliser le même format pour toutes les mémoires
- Sections standardisées (Timeline, Patterns, Anti-Patterns, etc.)
- Dates au format ISO (YYYY-MM-DD)

---

## 🚀 Roadmap

### v1.0 — Single Memory (Actuel)
- [x] Template de base
- [x] Import depuis Git
- [ ] Documentation complète

### v2.0 — Multi-Domain (Prochain)
- [ ] Templates par domaine
- [ ] Système de cross-refs
- [ ] Config pour agents spécialisés
- [ ] Validation automatique des liens

### v3.0 — AI-Powered (Futur)
- [ ] Détection automatique de domaine
- [ ] Suggestions de cross-refs
- [ ] Métriques par domaine
- [ ] Handoff automatique entre agents

---

**Version**: 2.0.0-draft
**Status**: Concept révolutionnaire 🚀
**Feedback**: Welcome!
