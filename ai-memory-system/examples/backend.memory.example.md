# Backend Memory — Example

> **Expertise**: API Development, Business Logic, Services
> **Maintenu par**: Backend Agent
> **Dernière mise à jour**: 2024-12-05

---

## 🎯 Scope de cette mémoire

**Couvre**:
- API endpoints et routes
- Business logic et services
- Intégration avec database
- Authentication/Authorization backend
- Gestion des erreurs et logging

**Ne couvre PAS** (voir autres mémoires):
- Database schema design → `database.memory.md`
- Frontend integration → `frontend.memory.md`
- Deployment/CI → `devops.memory.md`
- Security audits → `security.memory.md`

---

## 📅 Timeline Backend-Spécifique

### [2024-12-01] — Migration vers Architecture Hexagonale
**Contexte**: Code trop couplé, difficile à tester
**Actions**:
- Refactoring de `src/controllers/` vers `src/application/usecases/`
- Création de `src/domain/` pour business logic pure
- Mise en place de ports/adapters pattern
- Fichiers: `src/application/ports/`, `src/infrastructure/adapters/`

**Résultat**: Couverture de tests passée de 45% → 82%
**Décisions**:
- ✅ Utiliser dependency injection (via tsyringe)
- ✅ Séparer domain logic de infrastructure
- ❌ Rejeté Clean Architecture stricte (trop complexe pour taille projet)

**Cross-ref**: `architecture.memory.md#hexagonal-pattern`

---

### [2024-11-20] — Implémentation Rate Limiting
**Contexte**: Abus API détecté (10k req/min d'un seul user)
**Actions**:
- Ajout middleware rate limiter (express-rate-limit)
- Configuration Redis pour storage distribué
- Limites: 100 req/15min par IP, 1000 req/h par user authentifié
- Fichier: `src/middleware/rateLimiter.ts`

**Résultat**: Abus stoppé, charge serveur réduite de 60%
**Décisions**:
- ✅ Redis pour distribuer rate limits entre instances
- ✅ Headers custom `X-RateLimit-*` pour info client
- ❌ Rejeté rate limiting côté nginx (besoin de logique métier)

**Cross-ref**:
- `devops.memory.md#redis-cluster`
- `security.memory.md#api-abuse-prevention`

---

### [2024-10-15] — Refonte système d'authentification
**Contexte**: Session-based auth limitait scaling horizontal
**Actions**:
- Migration sessions → JWT tokens
- Implémentation refresh tokens (7 jours)
- Ajout token blacklist (Redis)
- Endpoints: `POST /auth/login`, `POST /auth/refresh`, `POST /auth/logout`
- Fichiers: `src/services/authService.ts`, `src/middleware/jwtAuth.ts`

**Résultat**: Stateless auth, déploiement multi-instances possible
**Décisions**:
- ✅ JWT access token (15min) + refresh token (7 jours)
- ✅ Blacklist dans Redis pour logout/revocation
- ❌ Rejeté OAuth2 provider externe (complexité non justifiée)

**Cross-ref**:
- `frontend.memory.md#auth-flow`
- `security.memory.md#token-security`
- `devops.memory.md#stateless-deployment`

---

## 🏗️ Patterns & Best Practices

### Pattern 1: Repository Pattern
**Quand utiliser**: Pour toute interaction avec la database
**Implémentation**:
```typescript
// src/domain/repositories/IUserRepository.ts
export interface IUserRepository {
  findById(id: string): Promise<User | null>;
  save(user: User): Promise<User>;
  delete(id: string): Promise<void>;
}

// src/infrastructure/repositories/UserRepository.ts
export class UserRepository implements IUserRepository {
  constructor(private db: Database) {}

  async findById(id: string): Promise<User | null> {
    const row = await this.db.query('SELECT * FROM users WHERE id = $1', [id]);
    return row ? this.mapToUser(row) : null;
  }

  // ... autres méthodes
}
```

**Exemples**:
- `UserRepository.ts` — Gestion users
- `OrderRepository.ts` — Gestion commandes
- `ProductRepository.ts` — Gestion produits

**Pourquoi**:
- Testable (mock facile)
- Découplé de l'ORM/database
- Business logic indépendante de persistence

---

### Pattern 2: Use Cases (Application Layer)
**Quand utiliser**: Pour toute logique métier complexe
**Implémentation**:
```typescript
// src/application/usecases/CreateUserUseCase.ts
export class CreateUserUseCase {
  constructor(
    private userRepo: IUserRepository,
    private emailService: IEmailService,
    private eventBus: IEventBus
  ) {}

  async execute(input: CreateUserInput): Promise<CreateUserOutput> {
    // 1. Validation
    const validatedInput = this.validate(input);

    // 2. Business logic
    const user = User.create(validatedInput);

    // 3. Persistence
    await this.userRepo.save(user);

    // 4. Side effects
    await this.emailService.sendWelcome(user.email);
    this.eventBus.publish(new UserCreatedEvent(user));

    return { userId: user.id };
  }
}
```

**Exemples**:
- `CreateUserUseCase.ts` — Création user
- `ProcessPaymentUseCase.ts` — Traitement paiement
- `GenerateReportUseCase.ts` — Génération rapports

**Pourquoi**:
- Un use case = une intention métier
- Orchestration claire des services
- Facile à tester unitairement

---

### Pattern 3: Error Handling Centralisé
**Quand utiliser**: Toujours pour les erreurs API
**Implémentation**:
```typescript
// src/domain/errors/AppError.ts
export class AppError extends Error {
  constructor(
    public message: string,
    public statusCode: number,
    public code?: string,
    public details?: any
  ) {
    super(message);
  }
}

// src/middleware/errorHandler.ts
export const errorHandler: ErrorRequestHandler = (err, req, res, next) => {
  if (err instanceof AppError) {
    return res.status(err.statusCode).json({
      error: {
        message: err.message,
        code: err.code,
        details: err.details
      }
    });
  }

  // Erreur non gérée
  logger.error('Unhandled error', err);
  res.status(500).json({ error: { message: 'Internal server error' } });
};

// Usage dans use cases
throw new AppError('User not found', 404, 'USER_NOT_FOUND');
```

**Exemples**:
- `ValidationError` (400)
- `UnauthorizedError` (401)
- `ForbiddenError` (403)
- `NotFoundError` (404)
- `ConflictError` (409)

**Pourquoi**:
- Réponses d'erreur cohérentes
- Logging centralisé
- Pas de try/catch partout dans les controllers

---

### Pattern 4: DTO Validation (Zod)
**Quand utiliser**: Pour valider tous les inputs API
**Implémentation**:
```typescript
// src/application/dtos/CreateUserDto.ts
import { z } from 'zod';

export const CreateUserSchema = z.object({
  email: z.string().email(),
  password: z.string().min(8).max(100),
  name: z.string().min(2).max(50),
  role: z.enum(['user', 'admin']).default('user')
});

export type CreateUserDto = z.infer<typeof CreateUserSchema>;

// Usage dans controller
export const createUserController = async (req: Request, res: Response) => {
  const input = CreateUserSchema.parse(req.body); // Throws si invalide
  const result = await createUserUseCase.execute(input);
  res.status(201).json(result);
};
```

**Pourquoi**:
- Type-safe (TypeScript)
- Validation runtime
- Messages d'erreur clairs
- Auto-documentation (schema = contract)

---

## 🚫 Anti-Patterns & Erreurs Passées

### ❌ Ne PAS mettre de business logic dans les controllers
**Raison**: Controllers doivent être thin (incident 2024-09)
**Problème**:
```typescript
// BAD ❌
export const createUser = async (req: Request, res: Response) => {
  const { email, password } = req.body;

  // Business logic directement dans controller (BAD!)
  const hashedPassword = await bcrypt.hash(password, 10);
  const user = await db.query('INSERT INTO users...');
  await sendWelcomeEmail(email);

  res.json(user);
};
```

**Solution**:
```typescript
// GOOD ✅
export const createUser = async (req: Request, res: Response) => {
  const input = CreateUserSchema.parse(req.body);
  const result = await createUserUseCase.execute(input);
  res.status(201).json(result);
};
```

**Leçon**: Controllers = HTTP layer, Use Cases = business logic

---

### ❌ Ne PAS faire de queries directes dans use cases
**Raison**: Couplage fort avec database (incident 2024-10)
**Problème**:
```typescript
// BAD ❌
export class CreateOrderUseCase {
  async execute(input: CreateOrderInput) {
    // Direct SQL dans use case (BAD!)
    const result = await db.query('INSERT INTO orders...');
    return result;
  }
}
```

**Solution**:
```typescript
// GOOD ✅
export class CreateOrderUseCase {
  constructor(private orderRepo: IOrderRepository) {}

  async execute(input: CreateOrderInput) {
    const order = Order.create(input);
    await this.orderRepo.save(order); // Repository abstraction
    return order;
  }
}
```

**Leçon**: Toujours passer par repositories

---

### ❌ Ne PAS logger les données sensibles
**Raison**: Incident sécurité 2024-11 (passwords loggés)
**Problème**:
```typescript
// BAD ❌
logger.info('User login', { email, password }); // PASSWORD LOGGÉ!
```

**Solution**:
```typescript
// GOOD ✅
logger.info('User login attempt', { email }); // Pas de password
logger.info('User created', { userId: user.id }); // Pas de PII
```

**Leçon**: Whitelist les données loggables, jamais logger passwords/tokens

**Cross-ref**: `security.memory.md#logging-security`

---

### ❌ Ne PAS utiliser `any` dans les types
**Raison**: Perte de type safety (bugs récurrents 2024)
**Problème**:
```typescript
// BAD ❌
const processData = (data: any) => {
  return data.user.email; // Runtime error si structure différente
};
```

**Solution**:
```typescript
// GOOD ✅
interface UserData {
  user: {
    email: string;
  };
}

const processData = (data: UserData) => {
  return data.user.email; // Type-safe
};
```

**Leçon**: TypeScript strict mode activé, jamais de `any` sauf edge cases documentés

---

## 💡 Stack & Outils Spécifiques

### Runtime & Framework
- **Node.js**: 20.x LTS
- **Framework**: Express 4.18
- **TypeScript**: 5.3 (strict mode)
- **Package Manager**: pnpm

### Database & ORM
- **Database**: PostgreSQL 15 → Voir `database.memory.md`
- **Query Builder**: Kysely (type-safe SQL)
- **Migrations**: node-pg-migrate

### Authentication & Security
- **JWT**: jsonwebtoken
- **Hashing**: bcrypt (cost factor: 10)
- **Validation**: Zod
- **Rate Limiting**: express-rate-limit + Redis

### Logging & Monitoring
- **Logger**: Pino (structured logging)
- **APM**: OpenTelemetry → `devops.memory.md`
- **Error Tracking**: Sentry

### Testing
- **Unit Tests**: Vitest
- **Integration Tests**: Supertest
- **Coverage Target**: 80% minimum

### Dependency Injection
- **Container**: tsyringe
- **Config**: Singleton services injectés

---

## 🔗 Références Croisées

### Dépend de:
- `database.memory.md` — Pour schema, migrations, optimizations
- `security.memory.md` — Pour best practices auth/crypto
- `architecture.memory.md` — Pour patterns système globaux

### Utilisé par:
- `frontend.memory.md` — Consomme les API endpoints
- `devops.memory.md` — Deploy et monitoring backend

### Coordonne avec:
- `frontend.memory.md` — Pour contracts API (OpenAPI spec)
- `devops.memory.md` — Pour health checks, logs, metrics

---

## 📊 Métriques Backend

> Dernière mise à jour: 2024-12-05

- **Couverture tests**: 82% (target: 80%)
- **Response time (p95)**: 120ms (target: <200ms)
- **Error rate**: 0.3% (target: <1%)
- **API endpoints**: 47
- **Use cases**: 35
- **Repositories**: 12

---

## 🔜 Backlog Backend

### Priorité Haute
- [ ] Implémenter pagination standardisée (RFC en cours)
- [ ] Ajouter health check endpoint détaillé
- [ ] Migrer vers Node 22 LTS (Q1 2025)

### Priorité Moyenne
- [ ] Implémenter CQRS pour partie reporting
- [ ] Ajouter caching layer (Redis) pour queries fréquentes
- [ ] Améliorer observabilité (tracing distribué)

### Priorité Basse
- [ ] Explorer migration Bun.js (attendre maturité)
- [ ] Évaluer alternatives à Express (Fastify, Hono)

---

**Dernière révision**: 2024-12-05
**Maintenu par**: Backend Team / Backend Agent
