# Veridian Flow

> Mobile automation platform with conversational AI

Plataforma de automatización móvil para Android con tres pilares: IA conversacional, UX simple para no-técnicos, y observabilidad real. Parte de la familia [Veridian](https://github.com/veridian-ware).

## Estado

🚧 En desarrollo activo — setup completado, primer ping HTTP funcional. Próximo hito: definir `definition_json` schema (el contrato serializado de los flows).

## Documentación

- 📋 [Documento estratégico](docs/strategy.md) — visión, mercado, MVP, roadmap, monetización
- ⚙️ [Guía de setup](docs/setup.md) — configuración del entorno de desarrollo en Windows
- 🚀 [Backend y despliegue](docs/backend.md) — arquitectura, API, infraestructura, compliance Play Store
- 🤖 [CLAUDE.md](CLAUDE.md) — contexto operativo para Claude Code (convenciones, stack, reglas)
- ✍️ [Working with Claude Code](docs/working-with-claude-code.md) — plantillas de prompts y reglas de oro

## Stack

- **App:** Kotlin + Jetpack Compose
- **Min SDK:** 26 · **Target SDK:** 36
- **Backend:** Node.js + Express + PostgreSQL + Redis (repo separado)
- **HTTP:** Ktor · **Async:** Coroutines + Flow · **DI:** Hilt · **Persistencia:** Room
- **IA:** Gemini Nano (on-device) + fallback API

## Productos

| Producto | Audiencia | Pricing |
|---|---|---|
| **Veridian Flow** | Usuarios individuales (B2C) | Free + Pro USD 4,99/mes |
| **Veridian Flow Business** | Empresas con flotas (B2B) | USD 8 a 15 por dispositivo/mes |

## Quick start

```powershell
# Clonar
git clone https://github.com/veridian-ware/veridian-flow.git
cd veridian-flow

# Abrir en Android Studio
# File → Open → seleccionar la carpeta

# Build
.\gradlew assembleDebug

# Instalar en device conectado
.\gradlew installDebug
```

Para el setup completo del entorno, ver [docs/setup.md](docs/setup.md).

## Licencia

Privado — Veridian.
