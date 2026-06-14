# SDK — EduOne

> **BF-3115** — Versión 1.0 — 2026-06-14

---

## Paquetes compartidos

El monorepo incluye los siguientes paquetes en `packages/`:

| Paquete | Descripción |
|---|---|
| `@eduone/shared` | Tipos, interfaces y utilidades compartidas |
| `@eduone/validation` | Schemas Zod para validación |
| `@eduone/api-client` | Cliente HTTP tipado para la API |
| `@eduone/auth` | Lógica de autenticación compartida |
| `@eduone/ui-web` | Componentes UI reutilizables (web) |
| `@eduone/ui-mobile` | Componentes UI reutilizables (mobile) |
| `@eduone/config` | Configuración compartida |
| `@eduone/tsconfig` | Base de TypeScript config |
| `@eduone/eslint-config` | Configuración de ESLint |

---

## API Client

```typescript
import { ApiClient } from "@eduone/api-client";

const api = new ApiClient({
  baseUrl: "http://localhost:3000/api/v1",
  getToken: () => useAuthStore.getState().token,
});

// Tipado automático
const users = await api.get<User[]>("/users", {
  params: { page: 1, pageSize: 20 },
});

const newUser = await api.post<User>("/users", {
  email: "user@example.com",
  password: "secure123",
});
```

---

## Validation (Zod)

```typescript
import { z } from "@eduone/validation";

const CreateUserSchema = z.object({
  email: z.string().email(),
  password: z.string().min(8).max(128),
  firstName: z.string().min(1).max(100),
  lastName: z.string().min(1).max(100),
});

type CreateUserInput = z.infer<typeof CreateUserSchema>;
```

Los schemas se comparten entre API y frontend para validación consistente.

---

## Shared types

```typescript
import type { PaginatedResponse, ApiError, User, Role, Tenant, MenuItem } from "@eduone/shared";
```

---

## Consumo desde los frontends

**Web:**
```typescript
import { api } from "@/lib/api";
const data = await api.get("/users");
```

**Mobile:**
```typescript
import { api } from "@eduone/api-client";
const data = await api.get("/users");
```
