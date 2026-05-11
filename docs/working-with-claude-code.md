# Primeros prompts para Claude Code

> Esta no es documentación del producto. Es una hoja de trucos para vos
> sobre cómo arrancar a trabajar con Claude Code en este repo.

---

## Cómo abrir Claude Code en el proyecto

```powershell
# Desde PowerShell, dentro de la carpeta del proyecto:
cd "C:\Users\Usuario\Proyectos Veridian\veridian-flow"
claude
```

Claude Code lee automáticamente `CLAUDE.md` en la raíz al iniciar.

---

## Antes de cada sesión: rama nueva

```powershell
# Crear una rama para la tarea
git checkout -b feature/nombre-descriptivo

# Si la sesión sale mal:
git checkout main
git branch -D feature/nombre-descriptivo
```

**Nunca trabajes directo sobre `main`.**

---

## Plantilla de primer prompt

Tres elementos críticos en un buen primer prompt:

1. **Referencia al docs:** que sepa qué leer.
2. **Tarea acotada:** un objetivo verificable.
3. **Checkpoint antes de codear:** que muestre el plan.

### Ejemplo: definir el `definition_json` schema

```
Leí CLAUDE.md y docs/strategy.md.

Quiero empezar definiendo el `definition_json` schema (formato serializado
de los flows). Es el contrato más importante del producto según el roadmap.

Proponé una primera versión basada en los triggers y acciones del MVP
en docs/strategy.md sección 6.

Necesito:
- Kotlin data classes con kotlinx.serialization
- Ubicación: feature/flows/domain/model/
- Cobertura: los 7 triggers y 9 acciones del MVP
- Soporte para condiciones (if/else) y secuencias (then)
- Versionado del schema (campo `schema_version`)

Antes de escribir código, mostrame:
1. Un ejemplo de JSON para un flow real ("al llegar a casa, conectar
   bluetooth y abrir Spotify")
2. La estructura de las data classes (sin implementación todavía)

Si tenés dudas o ves alternativas válidas, listámelas.
```

### Ejemplo: implementar el primer trigger

```
Necesito implementar el trigger #1 del MVP: "Por hora — schedule fijo
o recurrente".

Stack ya definido en CLAUDE.md (Hilt, Coroutines, Room).

Cumplir con las convenciones de paquetes por feature:
feature/triggers/

Plan en orden:
1. Modelo de dominio (TimeTrigger data class)
2. Repositorio (interfaz + impl)
3. Worker que se registra con WorkManager para ejecutarse a la hora
4. ViewModel para la UI de configuración
5. Composable básico de configuración (selector de hora + recurrencia)

Hacelo de a un paso. Mostrame cada paso, pregunto/aclaro, y pasás al
siguiente. No avances solo.
```

### Ejemplo: review de algo que ya hice

```
Revisá el archivo feature/flows/domain/FlowDefinition.kt que acabo
de pegar.

Quiero feedback sobre:
- Si las data classes respetan las convenciones de CLAUDE.md
- Si el modelo cubre los casos del MVP (sección 6 de strategy.md)
- Cualquier edge case que esté ignorando

NO modifiques nada, solo respondeme con el análisis.
```

---

## Reglas de oro al trabajar con Claude Code

1. **Commits chicos y frecuentes.** Después de cada feature funcional, commit. Si la sesión se rompe, no perdés horas de trabajo.

2. **Revisá los diffs.** Claude Code muestra los cambios antes de aplicarlos. Tomate el tiempo de leerlos. Si modifica algo que no esperabas, frenalo.

3. **No le dejes "improvisar arquitectura".** Si la tarea es ambigua, antes de codear pedile el plan en texto. Aprobarlo o corregirlo en esa instancia es 10x más barato que después.

4. **Si rompe algo, pedile que lo deshaga.** "Revertí los cambios del último paso" funciona. O usá Git: `git restore .` borra todo lo no commiteado.

5. **Actualizá el `CLAUDE.md` periódicamente.** La sección 6 ("Estado actual del proyecto") debería reflejar la realidad. Si terminás el `definition_json` schema, marcalo como ✅ antes de la próxima sesión.

6. **Para tareas grandes, dividí.** En vez de "implementá el motor de ejecución completo", andá feature por feature: trigger manager, después flow executor, después action registry.

---

## Cuándo NO usar Claude Code

- **Decisiones de arquitectura grandes:** mejor charlar primero conmigo (Claude en navegador) o pensarlo solo. El IDE es para ejecutar, no para deliberar.
- **Aprender Kotlin/Compose desde cero:** los codelabs oficiales y la doc son mejores que pedirle que te enseñe mientras codea.
- **Debugging muy específico de un bug puntual:** a veces es más rápido leer el stack trace vos mismo.

---

## Próximas tareas según el roadmap (mes 1)

En orden, cada una merece su propia sesión:

- [ ] `definition_json` schema (el contrato del producto)
- [ ] CRUD básico de flows (sin ejecución todavía)
- [ ] Primer trigger end-to-end: schedule por hora → notificación
- [ ] UI mínima: lista de flows, crear flow, editar flow
- [ ] Backend mínimo: auth + endpoints CRUD de flows
- [ ] Sync local ↔ backend
- [ ] Segundo trigger: Wi-Fi conectado/desconectado
- [ ] Tercer trigger: manual (botón en widget)
- [ ] Acciones core: mensaje, abrir app, settings, HTTP, notificación

Una de estas cosas por sesión de Claude Code es un buen pace.
