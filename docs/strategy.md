# Veridian Flow — Documento estratégico

**Plataforma de automatización móvil con IA**
Versión 1.0 · Mayo 2026 · Autor: Walter — Veridian

---

## Tabla de contenidos

1. [Resumen ejecutivo](#1-resumen-ejecutivo)
2. [Análisis de mercado y oportunidad](#2-análisis-de-mercado-y-oportunidad)
3. [Visión de producto](#3-visión-de-producto)
4. [Arquitectura técnica](#4-arquitectura-técnica)
5. [Schema de base de datos](#5-schema-de-base-de-datos)
6. [MVP — triggers y acciones core](#6-mvp--triggers-y-acciones-core)
7. [Roadmap](#7-roadmap)
8. [Modelo de monetización](#8-modelo-de-monetización)
9. [Veridian Flow Business — detalle](#9-veridian-flow-business--detalle)
10. [Naming](#10-naming)
11. [Riesgos y mitigaciones](#11-riesgos-y-mitigaciones)
12. [Próximos pasos inmediatos](#12-próximos-pasos-inmediatos)

---

## 1. Resumen ejecutivo

Veridian Flow es una plataforma de automatización móvil para Android construida sobre tres pilares: una capa de IA conversacional que permite crear flujos en lenguaje natural, una experiencia de usuario diseñada para no-técnicos, y un motor con observabilidad real que muestra qué se ejecutó, cuándo y por qué falló.

El producto se entrega en dos formatos sobre el mismo motor de ejecución: una versión consumer (Veridian Flow) distribuida por Play Store con modelo Free + Pro mensual, y una versión empresarial (Veridian Flow Business) integrada con Veridian ERP que se vende por dispositivo gestionado a USD 8 a 15 mensuales.

La oportunidad nace de un mercado validado pero mal servido. Tasker, MacroDroid y Automate suman varios millones de descargas combinadas, demostrando demanda real, pero las tres comparten debilidades estructurales: interfaces anticuadas, curvas de aprendizaje empinadas, ecosistemas fragmentados con plugins pagos por separado, y nula presencia en el segmento empresarial. Veridian Flow ataca exactamente esos huecos.

El diferencial estratégico es la jerarquía deliberada entre los tres pilares: la IA es el gancho de marketing, la UX simple es el piso no negociable, y la confiabilidad técnica es el foso defensivo de largo plazo y la justificación del pricing B2B.

---

## 2. Análisis de mercado y oportunidad

### 2.1 Estado actual del mercado

El segmento de automatización móvil en Android está dominado por tres herramientas con público fiel pero limitado a usuarios técnicos.

#### Tasker
- Más de un millón de descargas, considerada la herramienta más potente del mercado.
- Interfaz anticuada y poco intuitiva, con curva de aprendizaje pronunciada.
- Para desbloquear funcionalidades avanzadas requiere ADB, en algunos casos root, y conocimiento de comandos de shell.
- Ecosistema fragmentado: AutoInput, AutoNotification, AutoTools y Join son apps separadas pagas.
- Cada update de Android rompe automatizaciones existentes (WiFi toggle desde API 29, clipboard monitoring en Android 13, force-stop en Android 14).
- Background execution inestable en fabricantes como Xiaomi, Samsung y Oppo.

#### MacroDroid
- Versión gratuita limitada a cinco macros, modelo de in-app purchases para todo.
- Más amigable que Tasker pero menos potente para flujos complejos.
- Permisos amplios sin granularidad clara, percibido como riesgo de privacidad.

#### Automate
- Editor visual de flowcharts, atractivo conceptualmente pero inmanejable en flujos grandes.
- Ecosistema de plugins reducido.
- Comunidad y curación inferiores a Tasker.

### 2.2 Vacíos de mercado identificados

Cinco huecos relevantes que ningún player actual cubre adecuadamente:

1. **Sin IA conversacional de primera clase.** Tasker recién agregó un asistente de IA en su versión 6.5 (2025), pero solo para creación, no para ejecución agéntica.
2. **Sin observabilidad real.** Cuando una automatización falla en silencio, el usuario no tiene logs centralizados ni explicación de causa raíz.
3. **Sin sincronización nativa multi-dispositivo.** Tasker requiere Join, una app aparte y paga.
4. **Sin marketplace curado.** Los marketplaces existentes (Taskernet) no tienen curación, ratings confiables ni control de calidad.
5. **Segmento B2B desatendido.** Las herramientas existentes son productos de hobby, no soluciones empresariales con gestión de flotas, compliance, auditoría e integración con sistemas corporativos.

---

## 3. Visión de producto

### 3.1 Estrategia de dos pisos sobre un motor único

Veridian Flow se construye como una plataforma con dos productos diferenciados que comparten el mismo motor de ejecución. Esta arquitectura permite construir cada feature una sola vez y monetizarla en dos canales con audiencias y willingness-to-pay distintos.

| Veridian Flow (Consumer) | Veridian Flow Business |
|---|---|
| B2C — usuarios individuales | B2B — empresas con flotas de dispositivos |
| Free + Pro USD 4,99/mes | USD 8 a 15 por dispositivo/mes |
| Distribución: Play Store + redes | Distribución: outbound, integración con Veridian ERP |
| Objetivo: volumen, validación, comunidad | Objetivo: revenue real, contratos anuales |
| Casos: hábitos personales, productividad, redes, smart home | Casos: field service, kioscos, fuerza de ventas, compliance industrial |

### 3.2 Tres pilares diferenciales con jerarquía explícita

La diferenciación se construye sobre tres pilares que no compiten entre sí sino que cumplen funciones distintas en el ciclo de vida del producto:

**Hook — IA conversacional.** Es el feature que vende. El usuario describe en lenguaje natural lo que quiere automatizar y el sistema genera el flujo editable. Es lo que aparece en el primer screenshot del Play Store, en el video viral, en el título de la landing.

**Base — UX simple para no-técnicos.** Es el piso, no el techo. Sin esto la IA no salva nada: si después de generar el flow el usuario no entiende qué tocar para editarlo, abandona. La UX no diferencia, pero su ausencia mata el producto.

**Foso — confiabilidad y observabilidad.** Es lo que retiene. Después de tres meses, el usuario que migró desde Tasker no vuelve porque sus automatizaciones funcionan, y cuando fallan entiende exactamente por qué. Esto justifica el pricing B2B.

---

## 4. Arquitectura técnica

### 4.1 Stack tecnológico

| Capa | Tecnología |
|---|---|
| **App Android** | Kotlin + Jetpack Compose. Nativo es indispensable por el uso de Accessibility Service, Notification Listener, foreground services y BroadcastReceivers. |
| **Backend API** | Node.js + Express + PostgreSQL + Redis. Stack ya dominado en el resto de Veridian (ERP, Outreach, AuthKit). |
| **Auth** | AuthKit Express como base. Reuso directo del producto ya en venta en Gumroad. |
| **IA on-device** | Gemini Nano (Pixel 8+ y compatibles) para parseo de lenguaje natural sin enviar datos a servidores. Privacidad por diseño y costo cero por inferencia. |
| **IA fallback** | Claude o Gemini Flash vía API para dispositivos sin soporte on-device o casos complejos. Solo plan Pro. |
| **Dashboard web** | React + Tailwind. Solo para plan Business y settings avanzados de Pro. |
| **Deployment** | Railway para backend (igual que ERP y Outreach). Vercel para landing. |
| **IDE móvil** | Android Studio con Gemini integrado. Antigravity sigue para backend, dashboard, scripts. |

### 4.2 Componentes del motor de ejecución

El motor (engine) es el corazón compartido entre consumer y business. Se descompone en cinco subsistemas:

**Trigger Manager.** Servicio en foreground que escucha eventos del sistema (hora, ubicación, conectividad, notificaciones, sensores) y dispara los flows asociados.

**Flow Executor.** Máquina de estados que ejecuta acciones secuencialmente o en paralelo, con manejo de variables, condicionales (if/else), loops y fallback chains.

**Action Registry.** Catálogo extensible de acciones disponibles (enviar mensaje, HTTP request, cambiar setting, abrir app). Cada acción declara permisos requeridos, parámetros y comportamiento ante fallo.

**Resilience Layer.** Capa de reintentos con fallback chains. Si la API directa falla, prueba Accessibility, después Shizuku, después ADB-over-WiFi. Esto es el diferenciador técnico clave frente a Tasker.

**Observability Engine.** Cada ejecución se registra localmente y opcionalmente se sincroniza al backend. Logs estructurados, traces, captura de errores con contexto.

---

## 5. Schema de base de datos

Modelo relacional inicial en PostgreSQL. Diseñado para soportar tanto el modo consumer (un usuario, sus flows) como business (organización con múltiples dispositivos y roles).

| Tabla | Propósito y campos clave |
|---|---|
| `organizations` | Cuenta (consumer = self-org de un solo user). `id`, `name`, `plan`, `billing_status`, `created_at`. |
| `users` | Usuarios. `id`, `org_id`, `email`, `password_hash`, `role` (owner/admin/member), `created_at`. |
| `devices` | Dispositivos vinculados. `id`, `org_id`, `user_id`, `device_name`, `android_version`, `manufacturer`, `last_seen`, `fcm_token`. |
| `flows` | Automatizaciones. `id`, `org_id`, `user_id`, `name`, `description`, `definition_json`, `version`, `enabled`, `created_at`, `updated_at`. |
| `flow_versions` | Historial tipo git. `id`, `flow_id`, `version`, `definition_json`, `change_summary`, `created_by`, `created_at`. |
| `flow_assignments` | Asignación flow a dispositivo (Business). `id`, `flow_id`, `device_id`, `assigned_at`, `status`. |
| `executions` | Cada corrida de un flow. `id`, `flow_id`, `device_id`, `started_at`, `finished_at`, `status` (success/failed/partial), `duration_ms`. |
| `execution_steps` | Detalle paso a paso. `id`, `execution_id`, `action_type`, `params`, `result`, `error_message`, `duration_ms`. |
| `templates` | Marketplace curado. `id`, `author_id`, `title`, `description`, `definition_json`, `category`, `downloads`, `rating`, `verified`. |
| `audit_logs` | Solo Business. `id`, `org_id`, `user_id`, `action`, `entity_type`, `entity_id`, `metadata`, `ip_address`, `created_at`. |

Decisiones de diseño relevantes:

- `definition_json` guarda la representación serializada del flow (estructura tipo árbol con nodos y conexiones).
- `flow_versions` habilita el rollback y diff.
- `execution_steps` es la base de la observabilidad y debe tener índice en `(flow_id, started_at)` para el dashboard.

---

## 6. MVP — triggers y acciones core

El alcance del MVP debe permitir resolver casos de uso reales en menos de sesenta segundos desde la apertura de la app. La selección sigue el principio de cubrir el 80% de los casos con el 20% de las features.

### 6.1 Triggers (cuándo se dispara)

- **Por hora** — schedule fijo o recurrente (diario, semanal, días específicos).
- **Por ubicación** — geofence de entrada/salida, con radio configurable.
- **Por conexión** — Wi-Fi específico conectado/desconectado, Bluetooth dispositivo emparejado/desemparejado.
- **Por estado de batería** — porcentaje umbral, conexión a cargador, modo ahorro.
- **Por notificación** — recibir notificación de app específica con texto que coincide.
- **Por evento de medios** — nueva foto en galería, nueva captura de pantalla.
- **Manual** — botón en widget, atajo en home screen, comando de voz.

### 6.2 Acciones (qué se ejecuta)

- **Mensajería** — enviar WhatsApp, Telegram, SMS (vía intent o servicio según permisos).
- **Compartir contenido** — abrir share sheet con archivo o texto pre-cargado para Instagram, X, LinkedIn, etc.
- **Settings del sistema** — Wi-Fi, Bluetooth, modo no molestar, brillo, volumen, modo oscuro.
- **Apps** — abrir app específica, abrir URL, ejecutar deep link.
- **Archivos** — copiar, mover, borrar, comprimir, subir a Drive o backend propio.
- **HTTP** — request GET/POST a endpoint con headers y body configurables.
- **Notificación local** — mostrar alerta en barra de status.
- **Voz** — leer texto en voz alta (TTS).
- **Espera y control de flujo** — wait, if/else, loop con condición, set variable.

### 6.3 Diferenciadores del MVP

**Modo IA conversacional.** Input de texto donde el usuario describe la automatización. El sistema genera el flow visual editable.

> Ejemplo: "cuando llegue a casa después de las 7 de la tarde, conectá el bluetooth y abrí Spotify" produce un flow con trigger de geofence + condición horaria + dos acciones.

**Dashboard de ejecuciones.** Lista cronológica de runs con estado, duración y, en caso de fallo, mensaje claro y sugerencia de fix. Para Tasker esto no existe.

**Templates curados.** Galería con búsqueda, categorías, ratings reales. En MVP, 30 templates seed creados internamente para garantizar calidad inicial.

**Backup automático.** Sincronización transparente con la nube. Restaurar todos los flows en un dispositivo nuevo en menos de un minuto.

---

## 7. Roadmap

Plan a ocho meses dividido en fases con entregables verificables. Cada fase termina con un milestone público o semi-público.

| Mes | Entregables |
|---|---|
| **Mes 1** | Setup de Android Studio. Estructura del proyecto Kotlin/Compose. Motor de ejecución básico con 3 triggers (hora, Wi-Fi, manual) y 5 acciones (mensaje, abrir app, settings, HTTP, notificación). Backend mínimo con auth y CRUD de flows. |
| **Mes 2** | Accessibility Service operativo. 10 triggers y 15 acciones cubiertas. Editor visual de flows con drag-and-drop. Persistencia local con Room. Sync con backend. |
| **Mes 3** | Integración Gemini Nano on-device. Parser de lenguaje natural genera `definition_json` válido. UI conversacional. Dashboard de ejecuciones (vista mobile). |
| **Mes 4** | Beta cerrada con 50 a 100 usuarios reclutados desde audiencia LinkedIn ("Construyendo Veridian"). Templates seed (30 piezas). Iteración rápida sobre feedback. |
| **Mes 5** | Lanzamiento público en Play Store (gratis con Pro mensual). Landing page deployada en Vercel. Onboarding optimizado. Plan Pro con paywall en features avanzadas. |
| **Mes 6** | Dashboard web (React) para Pro. Marketplace de templates abierto a creators. Métricas de retención y NPS instrumentadas. |
| **Mes 7** | Inicio de Veridian Flow Business. MDM básico (gestión de flotas), audit logs, roles. Primer cliente piloto desde la base de Veridian ERP. |
| **Mes 8+** | Integración nativa con Veridian ERP (work orders, evidencias fotográficas, geolocalización de tareas). Pricing por dispositivo activado. Outbound a empresas de field service. |

---

## 8. Modelo de monetización

### 8.1 Plan Free (consumer)

- Hasta 5 flows activos.
- Hasta 100 ejecuciones por día.
- Triggers y acciones core.
- Templates curados disponibles.
- Sin IA conversacional (o limitada a 5 generaciones por mes).
- Sin sync cloud (solo backup local).

### 8.2 Plan Pro (consumer) — USD 4,99/mes o USD 39 anual

- Flows ilimitados, ejecuciones ilimitadas.
- IA conversacional ilimitada.
- Sync multi-dispositivo.
- Dashboard web.
- HTTP request avanzado, scripting JavaScript embebido.
- Templates premium.
- Soporte prioritario.

### 8.3 Plan Business — USD 8 a 15 por dispositivo/mes

- Todo lo del Pro multiplicado por dispositivo gestionado.
- Consola de administración para flotas.
- Roles y permisos granulares.
- Audit logs y compliance.
- Deploy masivo de flows a múltiples dispositivos.
- Integración nativa con Veridian ERP.
- SLA de soporte y onboarding asistido.
- Pricing escalonado: USD 15/dispositivo hasta 10, USD 12 hasta 50, USD 8 sobre 50.

### 8.4 Proyección financiera conservadora a 12 meses post-lanzamiento

Asumiendo conversión Free a Pro del 3% (industria estándar para apps utility) y 1.000 usuarios Pro al mes 12: **USD 5.000 mensuales recurrentes** solo del consumer.

Con 5 clientes Business promedio de 20 dispositivos cada uno: **USD 1.200 adicionales mensuales**.

**Total objetivo año 1:** USD 6.000 a 8.000 MRR. Suficiente para sostener desarrollo y validar la hipótesis B2B antes de inversión mayor.

---

## 9. Veridian Flow Business — detalle

### 9.1 Casos de uso prioritarios

**Field service y mantenimiento industrial.** Técnicos en planta con teléfono corporativo. Al cerrar una orden de trabajo se dispara captura de evidencia fotográfica, geolocalización del activo intervenido, sync automático con Veridian ERP. Esto conecta directamente con el background del fundador como Técnico Electromecánico.

**Fuerza de ventas en ruta.** Visitas a clientes con check-in automático por geofence, registro de tiempo en cada cliente, generación de reportes diarios sin intervención manual.

**Kioscos y totems Android.** Líneas de producción, displays informativos, tablets de retail. Despliegue masivo de configuración, actualización remota de flows, monitoreo de salud del dispositivo.

**Logística y reparto.** Foto del paquete entregado, firma del receptor, notificación al destinatario, actualización del sistema central, todo en un flow disparado por geofence en la dirección de entrega.

### 9.2 Integración con Veridian ERP

La sinergia con el ERP existente es la ventaja competitiva más relevante del piso B2B. Casos concretos de integración:

- Módulo de **work orders** del ERP expone webhook al cerrar una orden. Veridian Flow lo recibe en el dispositivo del técnico y dispara el flow correspondiente.
- Módulo de **inventory** recibe automáticamente las fotos y datos capturados desde el dispositivo, sin intervención manual.
- Módulo de **HR** registra horas trabajadas en sitio basadas en geofences.
- **Automation engine** del ERP (ya planeado) puede invocar flows en dispositivos remotos como una de sus acciones.

### 9.3 Pricing y go-to-market

Outbound dirigido inicialmente a la base de prospectos del ERP. Argumento de venta: *"Si ya están considerando Veridian ERP, sumar Flow Business es la última milla — la conexión real entre la operación de campo y el sistema central"*. Onboarding asistido para primeros 10 clientes con cero costo de implementación. Caso de éxito documentado se vuelve material de marketing para el resto del funnel.

---

## 10. Naming

La recomendación primaria es **Veridian Flow**. Cumple los criterios de naming establecidos para la marca: pertenece al sistema Veridian + sustantivo descriptivo (igual que Veridian ERP, Veridian Events, Veridian Outreach). "Flow" es directo, evocativo del concepto de flujo de automatización, y suena bien en español e inglés.

| Nombre | Análisis |
|---|---|
| **Veridian Flow** ✅ | RECOMENDADO. Coherente con el sistema, fácil de pronunciar, dominio probable disponible (.app, .io). Versión Business: "Veridian Flow Business". |
| Veridian Loop | Evoca recurrencia y automatización. Más técnico pero menos universal que Flow. |
| Veridian Pulse | Sugiere actividad y eventos. Buena alternativa pero menos clara sobre qué hace el producto. |
| Veridian Auto | Demasiado genérico. Confusión con automotive. |
| Veridian Routine | Claro pero suena consumer-only. Penaliza el posicionamiento Business. |

---

## 11. Riesgos y mitigaciones

| Riesgo | Mitigación |
|---|---|
| Restricciones de Android rompen features cada release | Resilience Layer con fallback chains. Targeting de API conservador. Monitoreo proactivo de previews de Android Beta. Comunicación transparente con usuarios cuando una restricción de plataforma afecta funcionalidad. |
| Curva de aprendizaje propia para Kotlin/Compose | Workflow AI-assisted con Gemini en Android Studio. Compose se siente cercano a React (declarativo, hooks). Dedicar mes 1 a fundamentos, no a producto. |
| Tasker reacciona y agrega features que copamos | La velocidad de un equipo de una persona con AI-assisted iguala equipos de tres a cinco. La UX y el B2B son fosos difíciles de copiar para un producto con 15 años de deuda técnica. |
| Conversión Free a Pro por debajo del 3% | Paywall en features valiosas (IA, sync, dashboard) en vez de límites artificiales. A/B test de pricing y trial. Plan Business como cobertura si consumer no escala. |
| Exceso de scope en MVP | Disciplina explícita: la lista de la sección 6 es el corte. Nada nuevo entra al MVP sin sacar algo. Beta cerrada antes de Play Store para validar. |
| Recursos limitados (un solo desarrollador) | Reuso máximo del stack existente (AuthKit, backend Node, deploy Railway). Foco en consumer hasta MRR USD 5k antes de Business. Comunidad y contenido como motor de adquisición orgánica. |

---

## 12. Próximos pasos inmediatos

Las primeras dos semanas determinan si el proyecto avanza con tracción o se traba. Tareas concretas, ordenadas:

1. Instalar Android Studio en Windows 11, fuera de OneDrive, con SDK en ruta default.
2. Crear repositorio `veridian-flow` en la organización `veridian-ware` en GitHub.
3. Estudiar Jetpack Compose con un tutorial práctico (sugerido: el codelab oficial "Compose basics" de Google).
4. Reservar dominios: `veridianflow.app`, `veridianflow.io` o el equivalente disponible.
5. Crear primer proyecto vacío en Android Studio: app que muestre "Hola Veridian Flow" y conecte con un endpoint del backend de prueba.
6. Definir `definition_json` schema en detalle (formato del flow serializado). **Este es el contrato más importante del producto.**
7. Implementar el primer trigger end-to-end: alarma a hora fija dispara una notificación. Esto valida que el ciclo completo funciona.
8. Empezar a documentar el build público en LinkedIn bajo el hashtag "Construyendo Veridian". Cada milestone genera contenido y audiencia.
9. Reclutar 5 a 10 testers tempranos desde la red personal antes del mes 4.
10. Mantener Veridian Outreach y AuthKit en paralelo sin distraer foco — Flow es el siguiente caballo, no el reemplazo.

---

> El producto es una apuesta a que el mercado de automatización móvil necesita un reset generacional. Tasker abrió el camino hace más de una década; Veridian Flow lo moderniza con IA, UX accesible y un ángulo B2B que nadie está atendiendo. La ventana está abierta. Ejecutar con velocidad y disciplina importa más que la perfección.
