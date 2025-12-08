# Frontend Memory — Example

> **Expertise**: UI/UX, Components, State Management, Client-side Logic
> **Maintenu par**: Frontend Agent
> **Dernière mise à jour**: 2024-12-05

---

## 🎯 Scope de cette mémoire

**Couvre**:
- React components et architecture
- State management (client-side)
- UI/UX patterns et design system
- Forms, validation, routing
- Performance optimizations
- Accessibility (a11y)

**Ne couvre PAS** (voir autres mémoires):
- API endpoints → `backend.memory.md`
- Build/Deploy → `devops.memory.md`
- Design assets → Design Team
- Backend integration contracts → `backend.memory.md#api-endpoints`

---

## 📅 Timeline Frontend-Spécifique

### [2024-12-03] — Migration React Router v5 → v6
**Contexte**: React Router v5 obsolète, nouvelles features nécessaires
**Actions**:
- Remplacement `<Switch>` par `<Routes>`
- Migration hooks: `useHistory` → `useNavigate`
- Refactoring route config: nested routes avec `<Outlet>`
- Fichiers touchés: `src/routes/*.tsx`, `src/pages/**/*.tsx`

**Résultat**: Bundle size réduit de 12kb, meilleures perfs routing
**Décisions**:
- ✅ Utiliser data loaders pour fetch avant render
- ✅ Lazy loading systématique des pages
- ❌ Rejeté TanStack Router (trop récent, migration risquée)

**Cross-ref**: `architecture.memory.md#routing-patterns`

---

### [2024-11-28] — Implémentation Design System v2
**Contexte**: UI incohérente, composants dupliqués partout
**Actions**:
- Adoption shadcn/ui comme base
- Création de `src/components/ui/` (14 composants de base)
- Tokens de design dans `tailwind.config.ts`
- Storybook pour documentation composants
- Fichiers: `src/components/ui/Button.tsx`, `Input.tsx`, `Card.tsx`, etc.

**Résultat**: 40% réduction code dupliqué, UI cohérente
**Décisions**:
- ✅ shadcn/ui (copy-paste components, pas NPM dependency)
- ✅ Radix UI primitives pour a11y
- ✅ TailwindCSS pour styling
- ❌ Rejeté MUI/Chakra (trop opinionated, bundle trop gros)

**Impact Frontend**:
- Tous les futurs composants doivent utiliser `ui/*` components
- Thème centralisé dans `tailwind.config.ts`
- Dark mode support natif

**Cross-ref**: `architecture.memory.md#design-system`

---

### [2024-11-15] — Refonte State Management: Context → Zustand
**Contexte**: Context API causait re-renders excessifs
**Actions**:
- Migration de `UserContext`, `AuthContext` vers Zustand stores
- Création de stores: `useAuthStore`, `useUserStore`, `useCartStore`
- Fichiers: `src/stores/*.store.ts`
- Performance: memoization avec selectors

**Résultat**: Re-renders réduits de 60%, UX plus fluide
**Décisions**:
- ✅ Zustand pour global state (simple, performant)
- ✅ React Query pour server state (pas dans Zustand)
- ❌ Rejeté Redux (boilerplate excessif)
- ❌ Rejeté Jotai/Recoil (atomic state pas nécessaire)

**Pattern**:
```typescript
// src/stores/auth.store.ts
export const useAuthStore = create<AuthState>((set) => ({
  user: null,
  token: null,
  login: (user, token) => set({ user, token }),
  logout: () => set({ user: null, token: null })
}));

// Usage avec selector (évite re-render)
const userName = useAuthStore((state) => state.user?.name);
```

**Cross-ref**: `backend.memory.md#auth-flow`

---

### [2024-10-20] — Adoption React Query pour Data Fetching
**Contexte**: useEffect + useState pour fetch = boilerplate + bugs
**Actions**:
- Installation @tanstack/react-query
- Création de custom hooks: `useUser`, `useProducts`, etc.
- Cache configuration (staleTime, cacheTime)
- Fichiers: `src/hooks/api/*.ts`

**Résultat**: 70% moins de code fetch, UX améliorée (loading/error states)
**Décisions**:
- ✅ React Query pour server state (fetch, cache, sync)
- ✅ Optimistic updates pour mutations
- ✅ Automatic refetch on window focus
- ❌ Rejeté SWR (moins de features)

**Pattern**:
```typescript
// src/hooks/api/useUser.ts
export const useUser = (userId: string) => {
  return useQuery({
    queryKey: ['user', userId],
    queryFn: () => api.getUser(userId),
    staleTime: 5 * 60 * 1000, // 5 minutes
  });
};

// Usage dans component
const { data: user, isLoading, error } = useUser(userId);
```

**Cross-ref**: `backend.memory.md#api-endpoints`

---

## 🏗️ Patterns & Best Practices

### Pattern 1: Component Composition
**Quand utiliser**: Pour composants complexes réutilisables
**Implémentation**:
```typescript
// Compound Components Pattern
// src/components/Card.tsx
export const Card = ({ children }: PropsWithChildren) => (
  <div className="rounded-lg border bg-card">{children}</div>
);

Card.Header = ({ children }: PropsWithChildren) => (
  <div className="border-b p-4">{children}</div>
);

Card.Body = ({ children }: PropsWithChildren) => (
  <div className="p-4">{children}</div>
);

Card.Footer = ({ children }: PropsWithChildren) => (
  <div className="border-t p-4">{children}</div>
);

// Usage
<Card>
  <Card.Header>Title</Card.Header>
  <Card.Body>Content</Card.Body>
  <Card.Footer>Actions</Card.Footer>
</Card>
```

**Exemples**:
- `Card.tsx` — Layout composant
- `Form.tsx` — Form composant
- `Modal.tsx` — Modal composant

**Pourquoi**:
- Flexibilité maximum
- API intuitive
- Composition > configuration

---

### Pattern 2: Custom Hooks pour Logic Réutilisable
**Quand utiliser**: Pour extraire logique stateful
**Implémentation**:
```typescript
// src/hooks/useDebounce.ts
export const useDebounce = <T>(value: T, delay: number): T => {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const handler = setTimeout(() => setDebouncedValue(value), delay);
    return () => clearTimeout(handler);
  }, [value, delay]);

  return debouncedValue;
};

// Usage dans search
const SearchInput = () => {
  const [search, setSearch] = useState('');
  const debouncedSearch = useDebounce(search, 300);

  useEffect(() => {
    // Fetch avec debouncedSearch
  }, [debouncedSearch]);

  return <input value={search} onChange={(e) => setSearch(e.target.value)} />;
};
```

**Exemples**:
- `useDebounce.ts` — Debouncing
- `useLocalStorage.ts` — Persistent state
- `useMediaQuery.ts` — Responsive hooks
- `useOnClickOutside.ts` — Close on outside click

**Pourquoi**:
- Réutilisabilité
- Testabilité
- Séparation des préoccupations

---

### Pattern 3: Form Handling (React Hook Form + Zod)
**Quand utiliser**: Pour TOUS les formulaires
**Implémentation**:
```typescript
// src/components/forms/LoginForm.tsx
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';

const loginSchema = z.object({
  email: z.string().email('Email invalide'),
  password: z.string().min(8, 'Minimum 8 caractères'),
});

type LoginFormData = z.infer<typeof loginSchema>;

export const LoginForm = () => {
  const { register, handleSubmit, formState: { errors } } = useForm<LoginFormData>({
    resolver: zodResolver(loginSchema),
  });

  const onSubmit = (data: LoginFormData) => {
    // data est type-safe et validé
    authMutation.mutate(data);
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <Input {...register('email')} error={errors.email?.message} />
      <Input {...register('password')} type="password" error={errors.password?.message} />
      <Button type="submit">Login</Button>
    </form>
  );
};
```

**Pourquoi**:
- Type-safe (TypeScript + Zod)
- Validation déclarative
- Performance (uncontrolled inputs)
- Error handling built-in

**Exemples**:
- `LoginForm.tsx`
- `RegisterForm.tsx`
- `ProfileEditForm.tsx`

---

### Pattern 4: Error Boundaries
**Quand utiliser**: Pour wrapper sections critiques
**Implémentation**:
```typescript
// src/components/ErrorBoundary.tsx
export class ErrorBoundary extends Component<PropsWithChildren, ErrorBoundaryState> {
  state = { hasError: false, error: null };

  static getDerivedStateFromError(error: Error) {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, errorInfo: ErrorInfo) {
    logger.error('ErrorBoundary caught', { error, errorInfo });
  }

  render() {
    if (this.state.hasError) {
      return <ErrorFallback error={this.state.error} />;
    }
    return this.props.children;
  }
}

// Usage
<ErrorBoundary>
  <UserDashboard />
</ErrorBoundary>
```

**Pourquoi**:
- Évite crash complet de l'app
- UX graceful degradation
- Logging centralisé des erreurs

---

### Pattern 5: Code Splitting & Lazy Loading
**Quand utiliser**: Pour toutes les pages/routes
**Implémentation**:
```typescript
// src/routes/index.tsx
import { lazy, Suspense } from 'react';

const Dashboard = lazy(() => import('../pages/Dashboard'));
const Settings = lazy(() => import('../pages/Settings'));

export const routes = [
  {
    path: '/dashboard',
    element: (
      <Suspense fallback={<PageLoader />}>
        <Dashboard />
      </Suspense>
    ),
  },
  {
    path: '/settings',
    element: (
      <Suspense fallback={<PageLoader />}>
        <Settings />
      </Suspense>
    ),
  },
];
```

**Résultat**:
- Initial bundle: 150kb → 45kb
- Lazy chunks chargés à la demande

**Pourquoi**:
- Performance (First Contentful Paint)
- User télécharge seulement ce dont il a besoin

---

## 🚫 Anti-Patterns & Erreurs Passées

### ❌ Ne PAS fetch dans useEffect sans cleanup
**Raison**: Race conditions, memory leaks (bugs récurrents 2024-09)
**Problème**:
```typescript
// BAD ❌
useEffect(() => {
  fetch('/api/user')
    .then(res => res.json())
    .then(data => setUser(data)); // Component peut être unmounted!
}, []);
```

**Solution**:
```typescript
// GOOD ✅ (avec React Query)
const { data: user } = useQuery({
  queryKey: ['user'],
  queryFn: fetchUser,
});

// OU si vraiment useEffect nécessaire
useEffect(() => {
  let cancelled = false;

  fetch('/api/user')
    .then(res => res.json())
    .then(data => {
      if (!cancelled) setUser(data);
    });

  return () => { cancelled = true; }; // Cleanup
}, []);
```

**Leçon**: Toujours utiliser React Query, ou cleanup si useEffect

---

### ❌ Ne PAS utiliser index comme key dans listes
**Raison**: Bugs de re-render, perte de state (incident 2024-10)
**Problème**:
```typescript
// BAD ❌
{items.map((item, index) => (
  <ItemCard key={index} item={item} /> // Index comme key!
))}
```

**Solution**:
```typescript
// GOOD ✅
{items.map((item) => (
  <ItemCard key={item.id} item={item} /> // ID unique
))}
```

**Leçon**: Toujours utiliser ID unique comme key

---

### ❌ Ne PAS stocker server state dans Zustand/Context
**Raison**: Confusion, duplication (incident 2024-11)
**Problème**:
```typescript
// BAD ❌
const useUserStore = create((set) => ({
  user: null,
  fetchUser: async () => {
    const user = await api.getUser();
    set({ user }); // Dupliquer server state dans store!
  }
}));
```

**Solution**:
```typescript
// GOOD ✅
// Server state → React Query
const { data: user } = useQuery({ queryKey: ['user'], queryFn: api.getUser });

// Client state → Zustand
const useUIStore = create((set) => ({
  sidebarOpen: false,
  toggleSidebar: () => set((state) => ({ sidebarOpen: !state.sidebarOpen })),
}));
```

**Leçon**: React Query pour server state, Zustand pour UI state

**Cross-ref**: `backend.memory.md#api-endpoints`

---

### ❌ Ne PAS inline styles (sauf cas exceptionnels)
**Raison**: Performance, maintenabilité (2024)
**Problème**:
```typescript
// BAD ❌
<div style={{ padding: '16px', backgroundColor: '#fff' }}>
  Content
</div>
```

**Solution**:
```typescript
// GOOD ✅
<div className="p-4 bg-white">
  Content
</div>
```

**Exception**: Styles dynamiques vraiment nécessaires
```typescript
<div style={{ width: `${progress}%` }}>Progress</div>
```

**Leçon**: TailwindCSS pour 99% des cas

---

## 💡 Stack & Outils Spécifiques

### Core
- **React**: 18.2 (concurrent features enabled)
- **TypeScript**: 5.3 (strict mode)
- **Build Tool**: Vite 5.0
- **Package Manager**: pnpm

### Routing & Navigation
- **Router**: React Router v6
- **Data Loading**: Built-in loaders

### State Management
- **Server State**: @tanstack/react-query v5
- **Client State**: Zustand v4
- **Forms**: react-hook-form + @hookform/resolvers
- **Validation**: Zod

### UI & Styling
- **CSS Framework**: TailwindCSS v3
- **Components**: shadcn/ui (Radix UI primitives)
- **Icons**: lucide-react
- **Animations**: Framer Motion (pour cas complexes)

### Development
- **Linting**: ESLint + typescript-eslint
- **Formatting**: Prettier
- **Testing**: Vitest + Testing Library
- **E2E**: Playwright → `devops.memory.md`
- **Storybook**: v7 (component documentation)

### Utilities
- **Date**: date-fns (pas moment.js, trop gros)
- **HTTP Client**: axios (avec interceptors pour auth)
- **Notifications**: react-hot-toast

---

## 🎨 Design System

### Colors (Tailwind)
```javascript
// tailwind.config.ts
colors: {
  primary: {
    DEFAULT: '#3B82F6', // blue-500
    hover: '#2563EB',   // blue-600
  },
  danger: {
    DEFAULT: '#EF4444', // red-500
    hover: '#DC2626',   // red-600
  },
  success: '#10B981',   // green-500
  warning: '#F59E0B',   // amber-500
}
```

### Typography
- **Font**: Inter (Google Fonts)
- **Headings**: `font-bold`
  - H1: `text-4xl` (36px)
  - H2: `text-3xl` (30px)
  - H3: `text-2xl` (24px)
- **Body**: `text-base` (16px)
- **Small**: `text-sm` (14px)

### Spacing
- Utiliser échelle Tailwind: 4, 8, 12, 16, 24, 32, 48, 64px
- Pas de valeurs custom sauf nécessaire

### Components UI de Base
Tous dans `src/components/ui/`:
- `Button.tsx` — Primary, Secondary, Ghost, Danger variants
- `Input.tsx` — Text, Password, Email types
- `Card.tsx` — Container avec Header/Body/Footer
- `Modal.tsx` — Dialog avec overlay
- `Dropdown.tsx` — Menu déroulant
- `Table.tsx` — Data table avec sorting
- `Tabs.tsx` — Navigation par onglets
- `Badge.tsx` — Labels colorés
- `Avatar.tsx` — User avatar avec fallback
- `Skeleton.tsx` — Loading placeholder

**Règle**: Utiliser UNIQUEMENT ces composants UI, jamais recréer

---

## 🔗 Références Croisées

### Dépend de:
- `backend.memory.md` — Pour API contracts, auth flow
- `architecture.memory.md` — Pour patterns globaux

### Utilisé par:
- Aucun (Frontend est top-level)

### Coordonne avec:
- `backend.memory.md` — API integration, types partagés
- `devops.memory.md` — Build, deploy, E2E tests

---

## 📊 Métriques Frontend

> Dernière mise à jour: 2024-12-05

### Performance (Lighthouse)
- **Performance**: 92/100
- **Accessibility**: 98/100
- **Best Practices**: 95/100
- **SEO**: 90/100

### Bundle Size
- **Initial bundle**: 45kb (gzipped)
- **Total (lazy loaded)**: 180kb (gzipped)
- **Target**: <50kb initial

### Coverage Tests
- **Unit tests**: 78%
- **Component tests**: 65%
- **E2E tests**: Coverage principales flows

### Métriques Runtime
- **First Contentful Paint**: 1.2s
- **Time to Interactive**: 2.1s
- **Largest Contentful Paint**: 1.8s

---

## 🔜 Backlog Frontend

### Priorité Haute
- [ ] Améliorer accessibility (WCAG AA compliance)
- [ ] Optimiser images (WebP, lazy loading, responsive)
- [ ] Ajouter tests E2E manquants (checkout flow)

### Priorité Moyenne
- [ ] Implémenter dark mode complet
- [ ] Progressive Web App (PWA) features
- [ ] i18n (internationalisation FR/EN)

### Priorité Basse
- [ ] Animations avancées (Framer Motion)
- [ ] Offline support (Service Worker)
- [ ] Migrer vers React 19 (quand stable)

---

**Dernière révision**: 2024-12-05
**Maintenu par**: Frontend Team / Frontend Agent
