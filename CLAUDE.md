# Veridian Flow — Contexto para Claude Code

> Este archivo es leído automáticamente por Claude Code al inicio de cada sesión.
> Su propósito es darte el contexto operativo del proyecto en menos de 30 segundos.
> Para el detalle estratégico completo (visión, mercado, roadmap), leer `docs/strategy.md`.
> Para el setup del entorno de desarrollo, leer `docs/setup.md`.
> Para arquitectura backend, despliegue, infraestructura y compliance, leer `docs/backend.md`.

---

## 1. Producto en una línea

Veridian Flow es una plataforma de automatización móvil para Android construida sobre tres pilares: IA conversacional (hook), UX simple para no-técnicos (base) y observabilidad real (foso). Se entrega en dos formatos sobre el mismo motor: **Veridian Flow** (consumer, B2C) y **Veridian Flow Business** (B2B, integrado con Veridian ERP).

---

## 2. Stack técnico — decisiones cerradas

### App Android
- **Lenguaje:** Kotlin (no Java)
- **UI:** Jetpack Compose (no XML layouts, salvo cuando sea estrictamente necesario)
- **Min SDK:** 26 (Android 8.0)
- **Target SDK:** 36
- **Build:** Gradle con Kotlin DSL (`build.gradle.kts`) + Version Catalog (`libs.versions.toml`)
- **HTTP:** Ktor (NO Retrofit)
- **Async:** Coroutines + Flow (NO RxJava)
- **DI:** Hilt
- **Persistencia local:** Room
- **Navegación:** Navigation Compose
- **Serialización:** kotlinx.serialization (NO Gson, NO Moshi)
- **Logging:** Timber (NO `Log.d` directo)
- **Imágenes:** Coil (NO Glide, NO Picasso)
- **IA on-device:** Gemini Nano (cuando está disponible) con fallback a API remota

### Backend (repo separado)
- Node.js + Express + PostgreSQL + Redis
- Auth: AuthKit Express (producto Veridian existente, ya en producción)
- Deploy: Railway

### Infraestructura
- Repos en GitHub bajo la organización `veridian-ware`
- Deploy de backend: Railway
- Deploy de landings: Vercel

---

## 3. Convenciones de código

### Estructura de paquetes — por feature, no por capa

```
com.veridianware.flow/
├── core/                          ← código compartido transversal
│   ├── network/
│   ├── database/
│   ├── di/
│   └── ui/                        ← theme, componentes reutilizables
├── feature/
│   ├── flows/                     ← CRUD de flows
│   │   ├── domain/                ← models, use cases
│   │   ├── data/                  ← repositories, data sources
│   │   └── presentation/          ← composables, viewmodels
│   ├── triggers/
│   ├── execution/                 ← motor de ejecución
│   ├── ai/                        ← parser de lenguaje natural
│   └── templates/
└── MainActivity.kt
```

### Naming
- Composables: `PascalCase`, archivo = nombre del Composable principal (`FlowEditorScreen.kt`)
- ViewModels: sufijo `ViewModel` (`FlowEditorViewModel`)
- Use cases: verbo en imperativo (`CreateFlowUseCase`, `ExecuteFlowUseCase`)
- Repositorios: sufijo `Repository` con interfaz + impl (`FlowRepository` / `FlowRepositoryImpl`)
- Entidades Room: sufijo `Entity` (`FlowEntity`)
- DTOs de API: sufijo `Dto` (`FlowDto`)

### Estilo
- Strings hardcoded en UI **NO** — siempre en `res/values/strings.xml`
- Colores y dimensiones también en recursos, accedidos vía MaterialTheme
- Comentarios en **español**, código y nombres de identificadores en **inglés**
- Funciones públicas con KDoc explicando el "por qué" (no el "qué", que ya lo dice el código)
- Preferir composición sobre herencia
- Inmutabilidad por defecto (`val` antes que `var`, data classes con `copy()`)

### Reglas duras
- **NO agregar dependencias sin avisar.** Si una tarea requiere una lib nueva, primero proponé y esperá confirmación.
- **`libs.versions.toml` es la única fuente de versiones.** No hardcodear versiones en `build.gradle.kts`.
- **Cada feature nueva sigue el orden:** modelo de dominio → repositorio → use case → ViewModel → UI.
- **Tests:** JUnit 5 + Turbine para Flows. UI tests con Compose Testing solo para flujos críticos.
- **Nunca commitear** `local.properties`, archivos `.jks`, `.keystore`, ni credenciales.

---

## 4. Reglas de trabajo conmigo (Walter)

- **Idioma de la conversación:** español. Comentarios de código en español. Identificadores en inglés.
- **Tono:** directo, primera persona, párrafos cortos. Nada de preámbulos del tipo "¡Excelente pregunta!".
- **Antes de escribir código nuevo:** si la tarea es ambigua o tiene varios caminos válidos, proponé el plan en una respuesta sin código y esperá luz verde. Para tareas chicas y obvias, codear directo.
- **Cuando termines una tarea grande:** sugerí el mensaje de commit (no commitees vos, lo hago yo).
- **Preguntas técnicas profundas:** siempre que tengas dudas reales, preguntar es preferible a asumir.
- **Si encontrás código existente que rompe alguna convención:** señalalo, no lo "arregles" sin avisar.

---

## 5. Entorno de desarrollo

- **Sistema:** Windows 11 Pro
- **Shell:** PowerShell 5.1 (NO soporta `&&` ni `||`, usar `;` o bloques `if ($?) { ... }`)
- **Ruta del proyecto:** `C:\Users\Usuario\Proyectos Veridian\VeridianFlow` (tiene espacios — manejar con cuidado)
- **IDE principal:** Android Studio
- **IDE para backend y dashboard:** Antigravity
- **NO usar OneDrive** para nada del proyecto
- **RAM total de la máquina:** 7.7 GB → Xmx de Gradle limitado a 2g, IDE heap también en 2048 MB. Cerrar Chrome al correr el emulador.

---

## 6. Estado actual del proyecto

> Esta sección se actualiza a medida que se avanza.
> Última actualización: setup completado + primer ping HTTP funcional (mayo 2026).

- ✅ Documento estratégico completo (`docs/strategy.md`)
- ✅ Guía de setup de Android Studio (`docs/setup.md`)
- ✅ Convenciones definidas (este archivo)
- ✅ Setup local del entorno — Android Studio + SDK + AVD Pixel 7 API 34
- ✅ Repo creado en `github.com/veridian-ware/veridian-flow` y conectado
- ✅ Primer ping HTTP funcional desde la app (`PingScreen()` con Ktor → `httpbin.org/get` → `status 200`)
- ⏳ `definition_json` schema definido (próximo hito crítico — el contrato más importante del producto)
- ⏳ Trigger Manager (servicio en foreground)
- ⏳ Flow Executor (máquina de estados)
- ⏳ Action Registry (catálogo extensible)
- ⏳ Resilience Layer (fallback chains)
- ⏳ Observability Engine

---

## 7. MVP — alcance fijo (sección 6 de strategy.md)

### Triggers del MVP
1. Por hora — schedule fijo o recurrente
2. Por ubicación — geofence entrada/salida
3. Por conexión — Wi-Fi y Bluetooth
4. Por estado de batería
5. Por notificación recibida (NotificationListenerService)
6. Por evento de medios — nueva foto/captura
7. Manual — widget, atajo, voz

### Acciones del MVP
1. Mensajería — WhatsApp, Telegram, SMS
2. Compartir contenido — share intent a redes sociales
3. Settings del sistema
4. Apps — abrir, deep link
5. Archivos — copiar, mover, comprimir, subir
6. HTTP request configurable
7. Notificación local
8. TTS
9. Control de flujo — wait, if/else, loop, set variable

**Cualquier feature fuera de esta lista no entra al MVP sin discusión explícita.**

---

## 8. Comandos útiles del proyecto

```powershell
# Build debug
.\gradlew assembleDebug

# Tests
.\gradlew test

# Instalar en device conectado
.\gradlew installDebug

# Limpiar build
.\gradlew clean

# Logs en tiempo real filtrados por la app
adb logcat | Select-String "com.veridianware.flow"

# Listar dispositivos conectados
adb devices

# Listar emuladores disponibles
& "$env:LOCALAPPDATA\Android\Sdk\emulator\emulator.exe" -list-avds
```

---

## 9. Otros productos Veridian — contexto de marca

Cuando tomes decisiones sobre naming, branding o estilo visual, considerá que Veridian Flow es parte de una familia:

- **Veridian ERP** — sistema empresarial completo (12+ módulos)
- **AuthKit Express** — boilerplate de auth en Express, ya en venta en Gumroad ($79)
- **WorkKit Express** — boilerplate de work orders, en planificación
- **Veridian Outreach** — SaaS de email automation
- **Veridian Events** — marketplace de venues en AMBA
- **Veridian Flow** — este proyecto

Paleta visual de la marca (de la landing): navy oscuro `#1A2332`, bronce/dorado cálido `#B8956A`, crema `#F5F1EA`. Tipografías: Bebas Neue para titulares grandes (web), Calibri/Inter para cuerpo. La app móvil puede usar Material 3 estándar; alinearla con la paleta de marca solo donde tenga sentido.

---

## 10. Cuando estés perdido

Si algo del proyecto no está claro, en este orden:

1. Buscar en `docs/strategy.md` — visión, mercado, MVP, roadmap
2. Buscar en `docs/backend.md` — arquitectura backend, API, despliegue, compliance
3. Buscar en `docs/setup.md` — entorno, comandos, troubleshooting
4. Buscar en este archivo — convenciones, estado, reglas
5. Preguntarle a Walter

No asumas. Preguntá.
