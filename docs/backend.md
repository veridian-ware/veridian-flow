# Veridian Flow — Backend y Despliegue

**Arquitectura de servicios, infraestructura y operación**
Versión 1.0 · Mayo 2026

---

## Tabla de contenidos

1. [Visión general](#1-visión-general)
2. [Stack del backend](#2-stack-del-backend)
3. [Tres entornos: local, staging, producción](#3-tres-entornos)
4. [Estructura del repo backend](#4-estructura-del-repo-backend)
5. [Diseño de la API](#5-diseño-de-la-api)
6. [Despliegue en Railway](#6-despliegue-en-railway)
7. [Dominio y DNS](#7-dominio-y-dns)
8. [Seguridad](#8-seguridad)
9. [Observabilidad y monitoreo](#9-observabilidad-y-monitoreo)
10. [Compliance Google Play](#10-compliance-google-play)
11. [Costos y escalamiento](#11-costos-y-escalamiento)
12. [Roadmap del backend](#12-roadmap-del-backend)
13. [Próximos pasos concretos](#13-próximos-pasos-concretos)

---

## 1. Visión general

El backend de Veridian Flow es un servicio HTTP que provee autenticación, persistencia de flows, sincronización entre dispositivos, marketplace de templates, y orquestación de la versión Business. La app móvil es el cliente; el backend es la fuente de verdad cuando el usuario opta por sync cloud (plan Pro y Business).

### Diagrama de alto nivel

```
┌─────────────────────────────────────────────────────────┐
│                  USUARIOS                               │
│   App Android  ·  Dashboard Web  ·  Landing Page        │
└───────────────────────┬─────────────────────────────────┘
                        │ HTTPS
                        ▼
┌─────────────────────────────────────────────────────────┐
│               api.veridianflow.app                      │
│         (Railway · Node.js + Express)                   │
│                                                         │
│  ┌──────────┐  ┌──────────┐  ┌──────────────────┐       │
│  │  Auth    │  │  Flows   │  │  Templates       │       │
│  │  routes  │  │  routes  │  │  routes          │       │
│  └──────────┘  └──────────┘  └──────────────────┘       │
│  ┌──────────┐  ┌──────────┐  ┌──────────────────┐       │
│  │  Devices │  │  Audit   │  │  Webhooks (ERP)  │       │
│  └──────────┘  └──────────┘  └──────────────────┘       │
│                                                         │
│  ┌──────────────────────────────────────────────┐       │
│  │  BullMQ workers (jobs background)            │       │
│  └──────────────────────────────────────────────┘       │
└──────┬────────────────────┬─────────────────────────────┘
       │                    │
       ▼                    ▼
┌─────────────┐      ┌─────────────┐
│  Postgres   │      │   Redis     │
│  (Railway)  │      │  (Railway)  │
└─────────────┘      └─────────────┘
```

### Principios de diseño

- **Monolito modular antes que microservicios.** Un solo servicio Express con módulos bien separados internamente. Microservicios cuando haya más de 100k usuarios activos, no antes.
- **Stateless web tier.** El servidor no guarda estado en memoria entre requests. Todo el estado va a Postgres o Redis.
- **Versionado de API desde el día uno.** `/v1/...` para que cuando lance `/v2/` no se rompan apps viejas.
- **Backwards compatibility.** Apps publicadas en Play Store siguen funcionando con backend nuevo durante al menos 6 meses sin actualizar.
- **Configuración por entorno.** Cero hardcodeo de URLs, secretos o flags. Todo por variables de entorno.

---

## 2. Stack del backend

### 2.1 Tecnologías

| Componente | Tecnología | Por qué |
|---|---|---|
| **Runtime** | Node.js 20 LTS | Stack ya dominado en ERP, AuthKit, Outreach. |
| **Framework** | Express 4.x | Mismo patrón que el resto de Veridian. |
| **Lenguaje** | TypeScript | Tipado fuerte, mejor refactor, alineado con Outreach. |
| **ORM** | Prisma | Mismo patrón que Outreach. Mejor que Sequelize para proyectos nuevos. |
| **DB** | PostgreSQL 16 | Stack Veridian estándar. |
| **Cache / Queue** | Redis (Memurai en local) | BullMQ para jobs, sesiones, rate limiting. |
| **Job queue** | BullMQ | Mismo patrón que Outreach. |
| **Auth** | AuthKit Express | Producto Veridian existente, ya en producción. |
| **Validation** | Zod | Schemas reutilizables entre rutas y env. |
| **Logging** | Pino | Logs estructurados JSON, performance superior. |
| **Errors** | Sentry | Captura automática de excepciones no manejadas. |
| **Docs API** | Swagger (OpenAPI 3.1) | Mismo patrón que Veridian ERP. |
| **Testing** | Vitest + Supertest | Más rápido que Jest, ergonomía moderna. |

### 2.2 Por qué TypeScript y no JavaScript

Para un backend que va a evolucionar varios meses con esquemas de DB, contratos con la app móvil, y posiblemente otros desarrolladores en el futuro, TypeScript paga su costo en la primera refactorización. Prisma genera tipos automáticamente desde el schema, lo que multiplica el valor.

Si AuthKit Express está en JavaScript puro, conviene crear un wrapper TypeScript para Veridian Flow que importe AuthKit como dependencia y agregue tipos.

### 2.3 Por qué Prisma y no Sequelize

Prisma tiene tres ventajas concretas sobre Sequelize:

- **Schema declarativo en un solo archivo (`schema.prisma`).** Cambiar un campo es modificar una línea, no una migración manual.
- **Migrations automáticas.** `prisma migrate dev` genera la migración desde el diff del schema.
- **Tipos generados.** El cliente Prisma es 100% type-safe sin esfuerzo.

El ERP usa Sequelize por razones históricas. Para Veridian Flow (proyecto nuevo) elegir Prisma es el camino correcto, alineado con Outreach.

---

## 3. Tres entornos

Buena práctica obligatoria para una app que va a Play Store. Tres ambientes completamente aislados:

| Entorno | URL | Propósito | DB |
|---|---|---|---|
| **Local** | `http://localhost:3000` | Desarrollo diario en tu máquina | Postgres local + Memurai |
| **Staging** | `https://staging-api.veridianflow.app` | Pre-producción, testing de releases | Postgres Railway (instancia separada) |
| **Producción** | `https://api.veridianflow.app` | Lo que usa la app publicada | Postgres Railway (instancia separada) |

### 3.1 Aislamiento crítico

- **Tres bases de datos distintas.** Nunca compartir DB entre staging y producción. Un drop accidental en staging NO debe poder tocar usuarios reales.
- **Tres instancias de Redis distintas.** Misma razón.
- **Tres juegos de variables de entorno.** Tokens de Stripe, claves de Sentry, URLs de webhook — todo distinto.
- **Tres ramas de Git con auto-deploy.**
  - `main` → producción
  - `staging` → staging
  - `feature/*` → solo PR previews (Railway lo soporta)

### 3.2 Variables de entorno por entorno

```bash
# .env.example (committeado al repo, sin valores reales)

# Server
NODE_ENV=development|staging|production
PORT=3000
LOG_LEVEL=debug|info|warn|error

# Database
DATABASE_URL=postgresql://user:pass@host:5432/veridian_flow

# Redis
REDIS_URL=redis://host:6379

# Auth (AuthKit Express)
JWT_ACCESS_SECRET=<random 64 chars>
JWT_REFRESH_SECRET=<random 64 chars different>
JWT_ACCESS_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=30d

# AI fallback (Pro plan only)
ANTHROPIC_API_KEY=sk-ant-...
GEMINI_API_KEY=...

# Email (Resend, mismo que Outreach)
RESEND_API_KEY=re_...
EMAIL_FROM=noreply@veridianflow.app

# Observability
SENTRY_DSN=https://...@sentry.io/...

# CORS
ALLOWED_ORIGINS=https://veridianflow.app,https://app.veridianflow.app

# Rate limiting
RATE_LIMIT_WINDOW_MS=60000
RATE_LIMIT_MAX=100

# Storage (futuro)
S3_BUCKET=veridian-flow-uploads
S3_REGION=auto
S3_ENDPOINT=https://...r2.cloudflarestorage.com
S3_ACCESS_KEY_ID=...
S3_SECRET_ACCESS_KEY=...
```

**El archivo `.env` real NUNCA se committea.** Solo `.env.example` con valores placeholder.

---

## 4. Estructura del repo backend

### 4.1 Repo separado

El backend va en su propio repositorio: `github.com/veridian-ware/veridian-flow-api`. Razones:

- Permisos distintos a la app móvil (más adelante puede haber colaboradores backend que no toquen Android).
- CI/CD independiente.
- Versionado y releases desacoplados.
- Convención Veridian establecida (ERP, AuthKit y Outreach son repos separados).

### 4.2 Estructura de carpetas

```
veridian-flow-api/
├── src/
│   ├── config/                    ← env validation con Zod
│   │   ├── env.ts
│   │   └── logger.ts
│   ├── lib/                       ← clientes singleton
│   │   ├── prisma.ts
│   │   ├── redis.ts
│   │   ├── queue.ts               ← BullMQ
│   │   └── sentry.ts
│   ├── middleware/
│   │   ├── auth.ts                ← JWT verify
│   │   ├── error-handler.ts
│   │   ├── rate-limit.ts
│   │   ├── request-id.ts
│   │   └── validate.ts            ← Zod schemas
│   ├── modules/                   ← organizado por dominio (no por capa)
│   │   ├── auth/
│   │   │   ├── auth.routes.ts
│   │   │   ├── auth.controller.ts
│   │   │   ├── auth.service.ts
│   │   │   ├── auth.schemas.ts    ← Zod schemas para validación
│   │   │   └── auth.test.ts
│   │   ├── flows/
│   │   ├── devices/
│   │   ├── templates/
│   │   ├── executions/
│   │   ├── audit/
│   │   └── webhooks/              ← integración con Veridian ERP
│   ├── jobs/                      ← workers BullMQ
│   │   ├── execution-aggregator.ts
│   │   ├── email-notifier.ts
│   │   └── cleanup.ts
│   ├── utils/
│   ├── types/                     ← tipos compartidos
│   ├── app.ts                     ← Express app builder
│   └── server.ts                  ← entry point HTTP
├── prisma/
│   ├── schema.prisma              ← DB schema
│   ├── migrations/
│   └── seed.ts                    ← datos seed (templates iniciales)
├── tests/
│   ├── integration/
│   └── unit/
├── docker/
│   └── Dockerfile                 ← para deploy a Railway
├── .env.example
├── .gitignore
├── .nvmrc                         ← versión de Node
├── package.json
├── pnpm-lock.yaml                 ← o package-lock.json
├── tsconfig.json
├── vitest.config.ts
├── railway.json                   ← config Railway
└── README.md
```

### 4.3 Convenciones internas

- **Por módulo, no por capa.** No tener `controllers/`, `services/`, `routes/` en raíz; agrupar por dominio (`auth/`, `flows/`).
- **Naming consistente:** `*.routes.ts`, `*.controller.ts`, `*.service.ts`, `*.schemas.ts`, `*.test.ts`.
- **Schemas Zod centralizados por módulo** para reuso entre validación de input y tipos de output.
- **Servicios sin estado.** Inyectar `prisma`, `redis`, etc. como argumentos cuando ayude al testing.

---

## 5. Diseño de la API

### 5.1 Convención REST + versionado

Toda ruta empieza con `/v1/`. Cuando haya cambios incompatibles se lanza `/v2/` y se mantiene `/v1/` durante al menos 6 meses.

### 5.2 Endpoints del MVP

#### Auth
```
POST   /v1/auth/register          Crear cuenta
POST   /v1/auth/login             Login (devuelve access + refresh tokens)
POST   /v1/auth/refresh           Refresh del access token
POST   /v1/auth/logout            Invalida refresh token
DELETE /v1/auth/account           Eliminar cuenta (Google Play requirement)
POST   /v1/auth/forgot-password   Email con reset link
POST   /v1/auth/reset-password    Confirmar reset
```

#### Devices
```
POST   /v1/devices/register       Vincular un device (FCM token, info)
GET    /v1/devices                Listar devices del usuario
DELETE /v1/devices/:id            Desvincular device
PATCH  /v1/devices/:id            Actualizar metadata
```

#### Flows
```
GET    /v1/flows                  Listar flows del usuario
POST   /v1/flows                  Crear flow
GET    /v1/flows/:id              Obtener flow + última versión
PUT    /v1/flows/:id              Actualizar flow (crea nueva versión)
DELETE /v1/flows/:id              Eliminar flow
GET    /v1/flows/:id/versions     Historial
GET    /v1/flows/:id/executions   Logs de ejecución
POST   /v1/flows/sync             Sync masivo desde el device
```

#### Templates
```
GET    /v1/templates              Buscar templates (query params: q, category, sort)
GET    /v1/templates/:id          Detalle de un template
POST   /v1/templates/:id/install  Instalar template como flow propio
POST   /v1/templates              Publicar (Pro only)
POST   /v1/templates/:id/rate     Rating
```

#### Executions
```
POST   /v1/executions             Reportar una ejecución desde el device
GET    /v1/executions/:id         Detalle (incluye execution_steps)
```

#### Config (feature flags y settings remotos)
```
GET    /v1/config                 Devuelve flags y settings para este usuario
```

#### Health
```
GET    /v1/health                 Health check (siempre 200 si está vivo)
GET    /v1/health/deep            Verifica conexión a DB y Redis
```

### 5.3 Formato de response estándar

**Éxito:**
```json
{
  "data": { ... },
  "meta": { "request_id": "uuid", "timestamp": "2026-..." }
}
```

**Error:**
```json
{
  "error": {
    "code": "FLOW_NOT_FOUND",
    "message": "El flow solicitado no existe o no pertenece al usuario",
    "details": { ... }
  },
  "meta": { "request_id": "uuid", "timestamp": "2026-..." }
}
```

### 5.4 Códigos de error (estandarizados)

```
AUTH_INVALID_CREDENTIALS
AUTH_TOKEN_EXPIRED
AUTH_TOKEN_INVALID
AUTH_USER_EXISTS
RESOURCE_NOT_FOUND
RESOURCE_FORBIDDEN
VALIDATION_FAILED
RATE_LIMIT_EXCEEDED
PLAN_LIMIT_EXCEEDED
INTERNAL_ERROR
```

### 5.5 Paginación

Cursor-based (no offset) para listados grandes:

```
GET /v1/flows?cursor=abc123&limit=20

Response:
{
  "data": [...],
  "meta": {
    "next_cursor": "def456",
    "has_more": true
  }
}
```

---

## 6. Despliegue en Railway

### 6.1 Por qué Railway

Razones por las que Railway es la opción correcta para Veridian Flow:

- Plataforma ya conocida (ERP, AuthKit, Outreach están ahí).
- Auto-deploy desde GitHub.
- Postgres y Redis as a service en el mismo provider.
- HTTPS automático.
- Pricing predecible para la escala inicial.
- Logs y métricas integrados.
- PR previews automáticos.

Alternativas evaluadas (Render, Fly.io, AWS): para volumen actual y conveniencia, Railway gana.

### 6.2 Servicios a crear en Railway

Por entorno (staging y producción), crear 3 servicios:

1. **Web service** — el backend Node/Express. Auto-deploy desde la rama correspondiente.
2. **PostgreSQL** — instancia gestionada. Backups automáticos diarios.
3. **Redis** — para BullMQ y sesiones.

### 6.3 Configuración del proyecto Railway

`railway.json` en la raíz del repo:

```json
{
  "$schema": "https://railway.app/railway.schema.json",
  "build": {
    "builder": "NIXPACKS"
  },
  "deploy": {
    "startCommand": "node dist/server.js",
    "healthcheckPath": "/v1/health",
    "healthcheckTimeout": 30,
    "restartPolicyType": "ON_FAILURE",
    "restartPolicyMaxRetries": 3
  }
}
```

`package.json` scripts críticos:

```json
{
  "scripts": {
    "build": "tsc && prisma generate",
    "start": "node dist/server.js",
    "dev": "tsx watch src/server.ts",
    "migrate:deploy": "prisma migrate deploy",
    "postinstall": "prisma generate"
  }
}
```

### 6.4 Pipeline de deploy

```
Local (push a feature branch)
    ↓
GitHub
    ↓
Railway PR Preview (URL temporal)
    ↓
Merge a staging → Auto-deploy a staging-api.veridianflow.app
    ↓
QA en staging
    ↓
Merge a main → Auto-deploy a api.veridianflow.app
```

### 6.5 Migrations

Las migrations de Prisma se aplican como parte del deploy:

```bash
# En Railway, configurar como pre-deploy command:
npx prisma migrate deploy
```

Esto corre antes de iniciar el servidor nuevo. Si la migration falla, Railway no rota el deploy y se mantiene la versión anterior corriendo.

---

## 7. Dominio y DNS

### 7.1 Comprar el dominio

Recomendación primaria: `veridianflow.app` (USD ~14/año en Namecheap, Cloudflare o Porkbun).

Alternativas si no está disponible: `veridianflow.io` (USD ~35/año) o `getveridianflow.com`.

### 7.2 Subdominios a configurar

```
veridianflow.app                 ← landing (Vercel)
www.veridianflow.app             ← redirect a la raíz
api.veridianflow.app             ← backend producción (Railway)
staging-api.veridianflow.app     ← backend staging (Railway)
app.veridianflow.app             ← dashboard web Pro/Business (Vercel, futuro)
docs.veridianflow.app            ← documentación pública (futuro)
```

### 7.3 Cómo configurar DNS (Cloudflare recomendado)

Cloudflare es gratuito como DNS provider y agrega protección DDoS, caché, y SSL flexible. Pasos:

1. Crear cuenta en Cloudflare.
2. Agregar el dominio `veridianflow.app`.
3. Cambiar nameservers en el registrar (Namecheap/Porkbun) a los de Cloudflare.
4. Esperar propagación (15 min a 24 hs).
5. Crear registros CNAME:

| Tipo | Nombre | Valor | Proxy |
|---|---|---|---|
| CNAME | `api` | `<railway-production-url>.up.railway.app` | DNS only |
| CNAME | `staging-api` | `<railway-staging-url>.up.railway.app` | DNS only |
| CNAME | `www` | `cname.vercel-dns.com` | Proxied |
| A | `@` | `76.76.21.21` (Vercel) | Proxied |

> **Nota:** Railway requiere "DNS only" (sin proxy de Cloudflare) para que su SSL funcione bien. Vercel sí puede ir con proxy.

6. En Railway: en el servicio web, **Settings → Networking → Custom Domain** → agregar `api.veridianflow.app`. Railway genera un certificado SSL automático en minutos.

---

## 8. Seguridad

### 8.1 HTTPS only

- Railway provee HTTPS automático.
- En la app móvil, **bloquear HTTP cleartext** en `network_security_config.xml`. Si alguien intenta mitm con HTTP, falla.

### 8.2 Headers de seguridad (Helmet)

```typescript
import helmet from 'helmet';

app.use(helmet({
  contentSecurityPolicy: false, // API JSON, no necesita CSP
  crossOriginEmbedderPolicy: false
}));
```

### 8.3 Rate limiting

```typescript
import rateLimit from 'express-rate-limit';
import RedisStore from 'rate-limit-redis';

const limiter = rateLimit({
  store: new RedisStore({ /* ... */ }),
  windowMs: 60 * 1000,        // 1 minuto
  max: 100,                    // 100 requests por minuto por IP
  standardHeaders: true,
  legacyHeaders: false
});

// Endpoints sensibles más estrictos
const authLimiter = rateLimit({ windowMs: 15 * 60 * 1000, max: 5 });
app.use('/v1/auth/login', authLimiter);
```

### 8.4 CORS

```typescript
import cors from 'cors';

const allowedOrigins = process.env.ALLOWED_ORIGINS?.split(',') ?? [];

app.use(cors({
  origin: (origin, cb) => {
    if (!origin || allowedOrigins.includes(origin)) cb(null, true);
    else cb(new Error('CORS bloqueado'));
  },
  credentials: true
}));
```

### 8.5 Validación de input con Zod

Toda ruta valida body, params y query con un schema:

```typescript
import { z } from 'zod';

const createFlowSchema = z.object({
  body: z.object({
    name: z.string().min(1).max(100),
    description: z.string().max(500).optional(),
    definition_json: z.string().min(1)
  })
});

router.post('/flows',
  validate(createFlowSchema),
  flowsController.create
);
```

### 8.6 Secrets management

- **Local:** `.env` (en `.gitignore`).
- **Railway:** variables de entorno por servicio en el dashboard.
- **Nunca** committear secretos. Si pasa por accidente: rotar el secret inmediatamente, no solo borrar el commit (el git history queda).
- Usar `dotenv-vault` o similar a futuro para sync entre devs si se suma equipo.

### 8.7 Tokens y sesiones

- **Access token:** JWT firmado, 15 minutos de vida.
- **Refresh token:** JWT firmado distinto, 30 días, almacenado en Redis con posibilidad de revocar.
- **Revocación:** logout invalida el refresh token (lo elimina de Redis).
- **Reuso de refresh tokens:** rotación obligatoria — cada uso genera un refresh nuevo y revoca el viejo.

### 8.8 Encriptación en reposo

- Postgres en Railway tiene encriptación en reposo por default.
- Para datos especialmente sensibles (ej: tokens de servicios externos del usuario), usar encriptación a nivel de columna con una key derivada de un master key en env.

---

## 9. Observabilidad y monitoreo

### 9.1 Logs estructurados con Pino

```typescript
import pino from 'pino';

export const logger = pino({
  level: process.env.LOG_LEVEL ?? 'info',
  formatters: {
    level: (label) => ({ level: label })
  },
  timestamp: pino.stdTimeFunctions.isoTime
});

// Uso:
logger.info({ userId, flowId }, 'Flow created');
logger.error({ err, requestId }, 'Failed to execute flow');
```

Railway captura stdout y los muestra en su dashboard. Para retención más larga: pipear a un servicio externo cuando haga falta.

### 9.2 Sentry para errores

```typescript
import * as Sentry from '@sentry/node';

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  environment: process.env.NODE_ENV,
  tracesSampleRate: 0.1,        // 10% de transactions
  profilesSampleRate: 0.1
});

app.use(Sentry.Handlers.requestHandler());
// ... rutas ...
app.use(Sentry.Handlers.errorHandler());
```

Free tier de Sentry: 5.000 errores/mes. Suficiente al inicio.

### 9.3 Health checks

- `GET /v1/health` → siempre 200 si el proceso está vivo. Lo usa Railway para health checks.
- `GET /v1/health/deep` → verifica conexión a Postgres y Redis. 503 si alguno falla. Útil para alertas externas.

### 9.4 Monitoreo de uptime (Better Uptime o UptimeRobot)

Configurar checks cada 1 minuto contra:

- `https://api.veridianflow.app/v1/health` → debe responder 200.
- `https://veridianflow.app` → landing, debe responder 200.

Free tier de Better Uptime: 10 monitors, alertas por email. Para 24/7 con SMS conviene el plan pago (USD 18/mes) más adelante.

### 9.5 Métricas custom (opcional, futuro)

Cuando haga falta entender el comportamiento del producto:

- Counter de flows creados por día.
- Counter de ejecuciones reportadas.
- Latencia promedio de endpoints.

Empezar con logs y queries SQL ad-hoc. Si crece la escala, considerar Prometheus + Grafana o un servicio managed como Datadog (caro pero completo).

---

## 10. Compliance Google Play

Requisitos de la Play Console que dependen del backend o de la landing.

### 10.1 Política de privacidad pública

Google exige que la app declare una URL pública de privacy policy. Mínimo viable a publicar en `veridianflow.app/privacy`:

- Qué datos se recolectan (email, dispositivo, flows creados, ejecuciones).
- Cómo se usan (autenticación, sync, mejorar el producto).
- Con quién se comparten (proveedores de infraestructura: Railway, Sentry).
- Derechos del usuario (acceso, rectificación, eliminación).
- Datos de contacto (email).

### 10.2 Eliminación de cuenta sin reinstalar

Desde 2024, **obligatorio**: el usuario debe poder eliminar su cuenta completa desde dentro de la app (o desde una URL web), sin tener que escribirle a soporte.

Implementación:
- Endpoint backend: `DELETE /v1/auth/account` que dispara borrado en cascada de todo lo que pertenezca al usuario.
- UI en la app: Settings → Cuenta → Eliminar cuenta (con confirmación de 2 pasos).
- También: URL pública `veridianflow.app/delete-account` con instrucciones para usuarios sin la app instalada.

Buena práctica: soft delete inmediato (cuenta inactiva), purga real a los 30 días (permite revertir si fue accidental).

### 10.3 Data Safety form en Play Console

Antes de publicar, completar el formulario de "Seguridad de los datos". Hay que declarar para cada categoría de datos:

- ¿Se recolecta?
- ¿Se comparte con terceros?
- ¿Es opcional?
- ¿Se encripta en tránsito?
- ¿Hay forma de pedir borrado?

Tener la privacy policy y los flujos de eliminación bien definidos hace este formulario trivial.

### 10.4 Términos y condiciones

Publicar en `veridianflow.app/terms`. Mínimo viable:

- Descripción del servicio.
- Limitaciones de uso (no abuso, no contenido ilegal).
- Limitación de responsabilidad.
- Ley aplicable y jurisdicción (Argentina).
- Procedimiento de cambios de términos.

### 10.5 Plantillas

No reinventar la rueda. Sitios como `termly.io`, `iubenda.com` o `freeprivacypolicy.com` generan documentos personalizados gratis o por pocos dólares. Revisarlos manualmente para que reflejen exactamente lo que hace Veridian Flow.

---

## 11. Costos y escalamiento

### 11.1 Costos estimados — primeros 1.000 usuarios activos

| Componente | Costo mensual |
|---|---|
| Railway (web + Postgres + Redis × 2 entornos) | USD 10 a 25 |
| Dominio `veridianflow.app` | ~USD 1 (USD 14/año) |
| Cloudflare DNS | USD 0 |
| Sentry (free tier hasta 5k errores/mes) | USD 0 |
| Better Uptime (free tier hasta 10 monitors) | USD 0 |
| Resend (mismo que Outreach) | USD 0 a 20 según volumen |
| Cloudflare R2 (almacenamiento de archivos, opcional) | USD 0 a 5 |
| **Total** | **USD 11 a 51 / mes** |

### 11.2 Costos estimados — 10.000 usuarios activos

| Componente | Costo mensual |
|---|---|
| Railway (postgres más grande, web con más RAM) | USD 50 a 100 |
| Sentry plan Team | USD 26 |
| Better Uptime plan Pro | USD 18 |
| Cloudflare R2 (más uploads) | USD 5 a 20 |
| Email (Resend) | USD 20 a 50 |
| **Total** | **USD 119 a 214 / mes** |

A 10.000 usuarios activos, con conversión 3% al Pro (USD 4.99/mes) y 5 clientes Business, el revenue mensual es ~USD 2.700. Margen sobrado.

### 11.3 Cuándo escalar cada cosa

- **Postgres:** primer indicador es CPU sostenida >70% o conexiones cerca del límite. Subir tier en Railway o sacar cosas a una réplica de lectura.
- **Redis:** cuando memoria llegue a 80%. Subir tier.
- **Web:** Railway escala vertical (más RAM/CPU en una sola instancia) hasta cierto punto. Después, escalado horizontal con múltiples réplicas (la app es stateless, escala fácil).
- **Cuando el monolito molesta:** primero extraer los workers de BullMQ a un servicio separado. Después, si crece más, considerar microservicios. **No antes de 100k usuarios activos.**

---

## 12. Roadmap del backend

Alineado con el roadmap general del producto (sección 7 de `strategy.md`).

| Mes | Backend |
|---|---|
| **Mes 1** | Repo `veridian-flow-api` creado. Express + TypeScript + Prisma scaffold. Auth básica con AuthKit. CRUD de flows. Deploy a Railway con dominio temporal. |
| **Mes 2** | Endpoints de devices y executions. BullMQ con primer job (cleanup). Sync local ↔ remoto. Migration a `staging-api.veridianflow.app`. |
| **Mes 3** | Endpoint de templates. Endpoint de config (feature flags). Sentry integrado. Health checks deep. |
| **Mes 4** | Beta cerrada. Primer load testing (Artillery o k6). Optimización de queries lentas. Backups automáticos verificados. |
| **Mes 5** | Lanzamiento Play Store. Migración a `api.veridianflow.app`. Privacy policy y terms publicados. Endpoint `DELETE /account` operativo. |
| **Mes 6** | Marketplace de templates con publicación de creators. Rate limiting más fino por plan. Dashboard web (consume estos endpoints). |
| **Mes 7** | Endpoints de Business: organizations, devices fleet, audit logs. Webhooks ERP. Roles y permisos. |
| **Mes 8+** | Integración con Veridian ERP (work orders bidireccional). Reportes agregados. SDK Node para integraciones de clientes Business. |

---

## 13. Próximos pasos concretos

Para arrancar el backend en paralelo con el desarrollo de la app móvil:

1. Crear repositorio `veridian-flow-api` en `github.com/veridian-ware`.
2. Reservar el dominio `veridianflow.app` (Namecheap, Cloudflare o Porkbun).
3. Crear cuenta en Cloudflare y mover el DNS.
4. Crear proyecto en Railway con dos entornos (staging y producción).
5. Provisionar 3 servicios por entorno: web, Postgres, Redis.
6. Inicializar el repo con scaffold Express + TypeScript + Prisma.
7. Migrar AuthKit Express como dependencia o módulo interno.
8. Definir el `schema.prisma` inicial (las tablas de la sección 5 de `strategy.md`).
9. Implementar endpoints `/v1/health` y `/v1/auth/register` + `/v1/auth/login`.
10. Configurar auto-deploy desde GitHub a Railway.
11. Conectar el subdominio `api.veridianflow.app` (producción) y `staging-api.veridianflow.app` (staging).
12. Agregar Sentry y Pino logger.
13. Habilitar Better Uptime con health checks.
14. Crear la página `veridianflow.app/privacy` y `veridianflow.app/terms` (en la landing existente).
15. Documentar el endpoint `DELETE /v1/auth/account` y conectar con la UI de la app cuando llegue el momento.

> Empezar el backend en el **mes 1** del roadmap, no esperar al lanzamiento. Para el mes 5 (publicación en Play Store) ya tendría 4 meses de iteración real, no será el "Frankenstein de último momento" que se rompe el día del launch.

---

## Anexo A — Comandos útiles del backend

```bash
# Desarrollo local
pnpm dev                          # Levantar servidor con hot reload
pnpm test                         # Correr tests
pnpm test --watch                 # Tests en watch mode

# Prisma
pnpm prisma migrate dev           # Crear migration desde schema
pnpm prisma migrate deploy        # Aplicar migrations (CI/producción)
pnpm prisma studio                # GUI para ver datos
pnpm prisma generate              # Regenerar cliente

# Build
pnpm build                        # Compilar TypeScript
pnpm start                        # Levantar build (como producción)

# Linting y formato
pnpm lint                         # ESLint
pnpm format                       # Prettier

# Railway (si tenés CLI instalado)
railway login
railway link                      # Vincular repo local a proyecto Railway
railway logs                      # Ver logs en tiempo real
railway run pnpm dev              # Correr local con env vars de Railway
```

---

## Anexo B — Decisiones diferidas (no tomar todavía)

Cosas que vale la pena considerar pero NO definir en este momento:

- **Stripe vs MercadoPago para billing.** Decidir cuando se acerque el lanzamiento del Pro.
- **CDN para assets.** Cloudflare gratis cubre todo lo necesario al inicio.
- **GraphQL.** REST con Swagger es suficiente. Si el Dashboard web crece complejo, evaluar entonces.
- **Microservicios.** Solo después de 100k usuarios activos.
- **Multi-región.** No relevante hasta tener clientes Business en varios países.
- **Service Worker en el Dashboard web.** Cuando exista el Dashboard, no antes.
