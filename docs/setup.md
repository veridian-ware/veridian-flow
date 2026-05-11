# Veridian Flow — Setup de Android Studio

**Guía técnica de setup paso a paso en Windows 11**
Versión 1.0 · Mayo 2026 · Adaptado a PowerShell 5.1

---

## Tabla de contenidos

0. [Antes de empezar](#0-antes-de-empezar)
1. [Verificar el entorno](#1-verificar-el-entorno)
2. [Instalación de Android Studio](#2-instalación-de-android-studio)
3. [Configuración inicial](#3-configuración-inicial)
4. [SDK Manager](#4-sdk-manager)
5. [Crear el primer proyecto](#5-crear-el-primer-proyecto)
6. [Emulador](#6-emulador)
7. [Compose Preview y Live Edit](#7-compose-preview-y-live-edit)
8. [Conectar con GitHub veridian-ware](#8-conectar-con-github-veridian-ware)
9. [Asistencia de IA](#9-asistencia-de-ia)
10. [Primer ping al backend](#10-primer-ping-al-backend)

Apéndices: [Cheatsheet](#apéndice-a--cheatsheet-de-atajos) · [Troubleshooting](#apéndice-b--troubleshooting) · [Comandos PowerShell](#apéndice-c--comandos-powershell-útiles)

---

## 0. Antes de empezar

Esta guía te lleva desde una máquina Windows 11 sin Android Studio hasta tener el primer proyecto de Veridian Flow corriendo en un emulador, conectado al repositorio de la organización `veridian-ware` en GitHub, con asistencia de IA habilitada en el editor.

Inversión de tiempo total estimada: 2 a 3 horas (1 hora de descargas en paralelo + 1 a 2 horas de configuración activa).

### Estructura del documento

- **Pasos 1 a 4:** instalación y verificación del entorno.
- **Pasos 5 a 7:** primer proyecto Compose y emulador funcionando.
- **Pasos 8 a 10:** integración con GitHub, IA y backend.
- **Apéndices:** comandos, troubleshooting, cheatsheet.

### Requisitos previos

- Windows 11 Pro x64.
- Mínimo 8 GB de RAM (16 GB recomendado, especialmente con emulador).
- Mínimo 20 GB de espacio libre en disco (idealmente SSD).
- Conexión a internet estable para la primera descarga (~5 GB entre IDE y SDKs).
- Cuenta de Google (`veridianware@gmail.com` sirve para iniciar sesión en Android Studio).
- Cuenta de GitHub con acceso a la organización `veridian-ware`.

### ⚠️ Importante para tu setup

- Mantené todo **fuera de OneDrive** (igual que el resto de proyectos Veridian).
- **SDK:** dejarlo en la ruta default que propone el instalador (`C:\Users\Usuario\AppData\Local\Android\Sdk`).
- **Proyectos:** `C:\Users\Usuario\Proyectos Veridian\veridian-flow`.
- Aunque la ruta de proyectos tiene espacios, Android Studio los maneja bien (a diferencia de algunas tools del SDK que se invocan desde terminal — esas se manejan desde la ruta default sin espacios).

---

## 1. Verificar el entorno

Antes de descargar nada, abrí PowerShell y verificá qué tenés instalado.

### 1.1 Arquitectura y RAM

```powershell
# Verificar arquitectura del sistema
[System.Environment]::Is64BitOperatingSystem

# Verificar RAM total (en GB)
(Get-CimInstance Win32_ComputerSystem).TotalPhysicalMemory / 1GB
```

El primer comando debe devolver `True`. El segundo debe ser 8 o más.

### 1.2 Java

Android Studio trae su propio JDK embebido (JBR), así que técnicamente no necesitás un Java propio. Pero conviene saber qué tenés:

```powershell
java -version

# Si devuelve "no se reconoce el comando", no tenés Java en el PATH.
# No es problema: Android Studio se trae el suyo.
```

### 1.3 Git

```powershell
git --version

# Debería devolver: git version 2.x.x.windows.x
# Si no lo tenés, descargalo desde git-scm.com antes de seguir.
```

### 1.4 Virtualización (necesaria para el emulador)

```powershell
# Verificar virtualización habilitada
Get-ComputerInfo -Property 'HyperV*'

# Buscar la línea: HyperVisorPresent : True
```

> ⚠️ **Si `HyperVisorPresent` es `False`:** reiniciá la PC, entrá al BIOS/UEFI y habilitá Intel VT-x, AMD-V o SVM Mode. Sin virtualización el emulador es prácticamente inusable.

---

## 2. Instalación de Android Studio

### 2.1 Descarga

1. Ir a `https://developer.android.com/studio` desde el navegador.
2. Aceptar términos y descargar el instalador para Windows (.exe, ~1 GB).
3. Esperar a que termine — podés avanzar con el siguiente paso en paralelo.

### 2.2 Excluir Android Studio del antivirus (paso clave)

Windows Defender y otros antivirus escanean cada archivo que toca Gradle durante un build. Esto puede triplicar el tiempo de compilación.

**Carpetas a excluir:**

- `C:\Users\Usuario\AppData\Local\Android`
- `C:\Users\Usuario\.gradle`
- `C:\Users\Usuario\.android`
- `C:\Users\Usuario\Proyectos Veridian`
- Y el ejecutable: `C:\Program Files\Android\Android Studio\bin\studio64.exe`

#### Cómo excluirlas en Windows Defender

```powershell
# Abrir como Administrador en PowerShell:
Start-Process powershell -Verb RunAs

# Y dentro del PS elevado:
Add-MpPreference -ExclusionPath "C:\Users\Usuario\AppData\Local\Android"
Add-MpPreference -ExclusionPath "C:\Users\Usuario\.gradle"
Add-MpPreference -ExclusionPath "C:\Users\Usuario\.android"
Add-MpPreference -ExclusionPath "C:\Users\Usuario\Proyectos Veridian"
```

UI: **Configuración → Privacidad y seguridad → Seguridad de Windows → Protección antivirus y contra amenazas → Administrar configuración → Agregar o quitar exclusiones**.

### 2.3 Instalación

1. Ejecutar el instalador descargado (clic derecho → Ejecutar como administrador).
2. Aceptar la licencia.
3. Componentes a instalar: dejar marcados **Android Studio** y **Android Virtual Device**. Si te da opción de Performance (Intel HAXM), marcala también.
4. Ruta de instalación: dejar la default (`C:\Program Files\Android\Android Studio`).
5. Esperar que termine (~10 a 20 minutos según la PC).
6. Lanzar Android Studio al finalizar.

### 2.4 Primera ejecución

- **Import Settings:** `Do not import settings` (es instalación nueva).
- **Send usage statistics:** a tu criterio. `Don't send` es la opción más conservadora.
- **Setup Wizard:** elegir `Standard` (no Custom). Standard instala los SDKs más usados con configuración razonable.
- **UI Theme:** Darcula o Light, indistinto.
- Aceptar todas las licencias de los SDKs.
- Esperar la descarga (~3 a 4 GB de SDKs, emulador, herramientas). Aprovechá para tomar mate.

> ✅ Cuando termina, te queda la pantalla de bienvenida de Android Studio.

---

## 3. Configuración inicial

Estas configuraciones se hacen una sola vez y aplican a todos los proyectos futuros.

### 3.1 Memoria del IDE

Android Studio asigna por default 2 GB al heap de la JVM. Si tenés 16 GB de RAM, conviene subirlo a 4 GB.

1. Pantalla de bienvenida: ícono de engranaje → **Settings**.
2. Appearance & Behavior → System Settings → Memory Settings.
3. IDE max heap size: subir a `4096 MB` con 16 GB de RAM, `2048 MB` con 8 GB.

### 3.2 Gradle

1. Settings → Build, Execution, Deployment → Build Tools → Gradle.
2. **Gradle JDK:** dejar el `JetBrains Runtime` que viene embebido.
3. **Build and run using:** `Gradle` (no IntelliJ IDEA, para consistencia con CI/CD futuro).

### 3.3 Gradle daemon y caché

Crear o editar el archivo de configuración global de Gradle:

```powershell
# Crear el archivo si no existe
$gradleProps = "$env:USERPROFILE\.gradle\gradle.properties"
if (-not (Test-Path $gradleProps)) {
    New-Item -ItemType File -Path $gradleProps -Force
}

# Abrir con Notepad para editar
notepad $gradleProps
```

Pegar este contenido:

```properties
org.gradle.daemon=true
org.gradle.parallel=true
org.gradle.caching=true
org.gradle.configureondemand=true
org.gradle.jvmargs=-Xmx4g -XX:+HeapDumpOnOutOfMemoryError -XX:MaxMetaspaceSize=1g

# Kotlin
kotlin.code.style=official
kotlin.incremental=true

# Android
android.useAndroidX=true
android.nonTransitiveRClass=true
```

### 3.4 Long path support de Windows

Windows tiene un límite histórico de 260 caracteres en rutas. Habilitar long paths una sola vez:

```powershell
# PowerShell como administrador:
New-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\FileSystem' `
    -Name 'LongPathsEnabled' -Value 1 -PropertyType DWORD -Force

# Reiniciar la PC para que tome efecto.
```

---

## 4. SDK Manager

El Setup Wizard ya instaló lo básico, pero conviene verificar y agregar componentes específicos.

### 4.1 Abrir SDK Manager

Pantalla de bienvenida: engranaje → **SDK Manager**. O desde un proyecto: **Tools → SDK Manager**.

### 4.2 SDK Platforms

| Versión | API Level | Por qué |
|---|---|---|
| Android 14 (UpsideDownCake) | API 34 | Target SDK recomendado. Veridian Flow apunta a esta versión. |
| Android 13 (Tiramisu) | API 33 | Para testing en versión anterior. |
| Android 8.0 (Oreo) | API 26 | Min SDK propuesto. Cubre ~98% de devices activos. |

### 4.3 SDK Tools

Marcar:

- Android SDK Build-Tools (última versión).
- Android SDK Command-line Tools (latest).
- Android Emulator.
- Android Emulator hypervisor driver (AMD/Intel según tu CPU).
- Android SDK Platform-Tools — incluye `adb` y `fastboot`.
- Google Play services.
- Intel x86 Emulator Accelerator (HAXM) — solo si tu CPU es Intel.

> 💡 **Sobre adb:** crítico para Veridian Flow porque varias features requieren permisos otorgados por ADB (Shizuku, Accessibility avanzado, secure settings).

### 4.4 Agregar adb al PATH (PowerShell)

```powershell
# Agregar al PATH del usuario actual
$adbPath = "$env:LOCALAPPDATA\Android\Sdk\platform-tools"
$current = [Environment]::GetEnvironmentVariable('Path', 'User')
if ($current -notlike "*$adbPath*") {
    [Environment]::SetEnvironmentVariable('Path', "$current;$adbPath", 'User')
    Write-Host "adb agregado al PATH. Cerrá y abrí PowerShell de nuevo."
}

# Después de cerrar y reabrir PowerShell, verificar:
adb version
```

---

## 5. Crear el primer proyecto

### 5.1 Crear el proyecto

1. Pantalla de bienvenida → **New Project**.
2. Elegir **Empty Activity** (la que tiene el ícono de Compose con la M de Material). NO la "Empty Views Activity" (sistema viejo XML).

| Campo | Valor |
|---|---|
| Name | `Veridian Flow` |
| Package name | `com.veridianware.flow` |
| Save location | `C:\Users\Usuario\Proyectos Veridian\veridian-flow` |
| Language | `Kotlin` |
| Minimum SDK | `API 26 (Android 8.0 Oreo)` |
| Build configuration | Kotlin DSL (`build.gradle.kts`) + Version Catalog |

3. Click en **Finish** y esperar el primer Gradle sync (puede tardar varios minutos por el cache vacío).

### 5.2 Estructura del proyecto

| Carpeta o archivo | Para qué sirve |
|---|---|
| `app/` | Módulo principal. Equivalente al `src/` + `package.json`. |
| `app/src/main/java/` | Código Kotlin. Acá vive todo el código de producción. |
| `app/src/main/res/` | Recursos: strings, colores, themes, drawables, layouts XML legacy. |
| `app/src/main/AndroidManifest.xml` | Declaración de permisos, services, activities, receivers. **Crítico para Veridian Flow.** |
| `app/build.gradle.kts` | Configuración del módulo: dependencias, versiones, plugins. |
| `build.gradle.kts` (raíz) | Configuración del proyecto entero (rara vez se toca). |
| `gradle/libs.versions.toml` | Version Catalog. **Centralizar las versiones de las libs acá.** |
| `settings.gradle.kts` | Lista de módulos. Inicialmente solo `:app`. |
| `.gitignore` | Generado automáticamente. |

### 5.3 MainActivity.kt — el primer archivo a entender

```kotlin
package com.veridianware.flow

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Surface
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.tooling.preview.Preview

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            VeridianFlowTheme {
                Surface(modifier = Modifier.fillMaxSize(),
                        color = MaterialTheme.colorScheme.background) {
                    Greeting("Veridian Flow")
                }
            }
        }
    }
}

@Composable
fun Greeting(name: String) {
    Text(text = "Hola $name")
}

@Preview(showBackground = true)
@Composable
fun GreetingPreview() {
    VeridianFlowTheme {
        Greeting("Veridian Flow")
    }
}
```

### Traducciones React → Compose

| React | Jetpack Compose |
|---|---|
| Functional component | `@Composable` function |
| `ReactDOM.render(...)` | `setContent { ... }` |
| `className` / `style` | `Modifier` (encadenable y tipado) |
| `useState` | `remember { mutableStateOf(...) }` |
| `useEffect` | `LaunchedEffect` |
| `ThemeProvider` (styled-components) | `MaterialTheme` |

---

## 6. Emulador

### 6.1 Crear el AVD

1. **Tools → Device Manager** (o el ícono de teléfono en la barra lateral derecha).
2. **Create Device**.
3. Categoría: Phone. Recomendación: **Pixel 7** (estable, performance balanceada).
4. System Image: API 34 (Android 14), x86_64.
5. Nombre: `Pixel 7 API 34 - Veridian`. **Finish**.

### 6.2 Optimizar el AVD

Click en el ícono de lápiz (editar) → **Show Advanced Settings**:

- Graphics: **Hardware - GLES 2.0**.
- Multi-Core CPU: **4 cores** (con 8+ cores totales) o **2 cores** (con 4 cores totales).
- RAM del AVD: **2048 MB** default. Con 16 GB de RAM, podés subirlo a 4096.
- Internal Storage: **6 GB**.
- Boot option: **Cold boot** (más confiable que Quick boot al principio).

### 6.3 Lanzar el emulador

Click en el botón Play del AVD. Primera vez tarda 1 a 3 minutos.

> ⚠️ **Si el emulador es muy lento:** verificá virtualización (1.4), cerrá Docker Desktop si está corriendo, cerrá Chrome con muchas pestañas. Como último recurso: usá un dispositivo físico.

### 6.4 Alternativa: dispositivo físico vía USB

Si tenés un Android propio, **es la mejor opción** para Veridian Flow porque vas a probar features de sistema con comportamiento real.

1. En el teléfono: **Configuración → Acerca del teléfono → tocar 7 veces "Número de compilación"**. Se habilita Opciones de desarrollador.
2. **Configuración → Sistema → Opciones de desarrollador → activar "Depuración USB"**.
3. Conectar el teléfono por USB.
4. En el teléfono aparece un pop-up "Permitir depuración USB" → Aceptar (marcá "recordar").
5. En PowerShell:

```powershell
adb devices

# Debería listar tu teléfono. Si dice "unauthorized",
# fijate que no haya quedado un pop-up pendiente en el teléfono.

# Verificar comunicación:
adb shell getprop ro.product.model
```

6. En Android Studio: el dispositivo aparece en el dropdown de targets.

### 6.5 Run

1. Seleccionar como target el AVD o el dispositivo físico.
2. Click en **Run 'app'** (botón verde) o `Shift + F10`.
3. Esperar el primer build (3 a 5 minutos en la primera vez). Las siguientes son mucho más rápidas (10 a 30 segundos).

> ✅ Si todo salió bien: pantalla blanca con "Hola Veridian Flow" en el medio. Primer hito alcanzado.

---

## 7. Compose Preview y Live Edit

### 7.1 Split View

1. Con `MainActivity.kt` abierto, mirar la esquina superior derecha del editor.
2. Tres íconos: **Code** / **Split** / **Design**. Click en **Split**.
3. Aparece un panel lateral con el preview del `@Composable` marcado con `@Preview`.

### 7.2 Live Edit

Permite ver cambios en el preview (y en el dispositivo activo) sin recompilar.

1. **Settings → Editor → Live Edit**.
2. Marcar `Push edits manually or automatically` → `Automatic`.
3. Apply → OK.

A partir de ahora, modificar texto, colores o estructura de un `@Composable` refleja el cambio en menos de 1 segundo.

---

## 8. Conectar con GitHub veridian-ware

### 8.1 Crear el repo en GitHub primero

1. Ir a `https://github.com/veridian-ware` → **New repository**.
2. Nombre: `veridian-flow`.
3. Descripción: `Mobile automation platform with conversational AI`.
4. Visibility: **Private**.
5. **NO** marcar "Add a README" ni "Add .gitignore" — los va a generar Android Studio.
6. Create repository. Copiar la URL del repo.

### 8.2 Inicializar Git desde Android Studio

1. **VCS → Enable Version Control Integration → Git → OK**.
2. **VCS → Commit** (`Ctrl + K`) → marcar todos los archivos → mensaje: `Initial commit: project scaffold` → Commit.

### 8.3 Vincular con el remote y push

Desde la terminal integrada de Android Studio (`Alt + F12`):

```powershell
# Verificar que estamos en la carpeta correcta
pwd

# Vincular el remote
git remote add origin https://github.com/veridian-ware/veridian-flow.git

# Renombrar la rama a main si está como master
git branch -M main

# Primer push
git push -u origin main
```

> 💡 **Sobre las credenciales:** si te pide usuario y contraseña, GitHub ya no acepta password directo. Necesitás un Personal Access Token: `https://github.com/settings/tokens → Generate new token (classic) → marcar 'repo' → copiar el token`. Pegá el token en lugar de la password. Windows lo guarda en Credential Manager.

### 8.4 Identidad de Git

```powershell
git config --global user.name "Walter"
git config --global user.email "veridianware@gmail.com"

# Verificar:
git config --global --list
```

### 8.5 .gitignore — verificar

Agregar al final de `.gitignore`:

```gitignore
# IDE
.idea/
*.iml

# Local config
local.properties

# Builds
build/
.gradle/
captures/

# Keys (NUNCA commitear keystore!)
*.jks
*.keystore
keystore.properties

# OS
Thumbs.db
.DS_Store
```

---

## 9. Asistencia de IA

### 9.1 Gemini in Android Studio (recomendado, gratis)

1. **Settings → Tools → Gemini**.
2. Login con cuenta Google (`veridianware@gmail.com`).
3. Aceptar términos.
4. Aparece un panel lateral derecho con el ícono de Gemini. Atajo: `Ctrl + Shift + G`.

**Comandos útiles:**

- Seleccionar código → "Explain this".
- "Generate unit tests for this function".
- "Convert this XML layout to Compose".
- "Why is this Gradle build failing?" — pegar el error.

### 9.2 GitHub Copilot (alternativa)

1. **Settings → Plugins → Marketplace → buscar "GitHub Copilot" → Install**.
2. Reiniciar IDE → login con GitHub.
3. Funciona idéntico a VS Code: autocompletado inline con Tab.

### 9.3 Claude / ChatGPT en ventana aparte

Para análisis arquitectónicos, decisiones de diseño y debugging complejo, seguir usando Claude en navegador como hacés con el resto de proyectos Veridian. La integración inline no reemplaza la conversación de planificación.

---

## 10. Primer ping al backend

El último paso del setup: que la app levantada haga una request HTTP al backend.

### 10.1 Agregar dependencias HTTP

Abrir `app/build.gradle.kts` y agregar en `dependencies`:

```kotlin
dependencies {
    // ... las que ya están

    // HTTP client — Ktor (idiomatico en Kotlin)
    implementation("io.ktor:ktor-client-core:2.3.12")
    implementation("io.ktor:ktor-client-cio:2.3.12")
    implementation("io.ktor:ktor-client-content-negotiation:2.3.12")
    implementation("io.ktor:ktor-serialization-kotlinx-json:2.3.12")

    // Coroutines
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.8.1")
}
```

**Sync Now** (banner amarillo arriba).

### 10.2 Permiso de internet

`app/src/main/AndroidManifest.xml`, arriba de `<application>`:

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

### 10.3 Modificar MainActivity

```kotlin
package com.veridianware.flow

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import io.ktor.client.*
import io.ktor.client.engine.cio.*
import io.ktor.client.request.*
import io.ktor.client.statement.*
import kotlinx.coroutines.launch

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme {
                Surface(modifier = Modifier.fillMaxSize()) {
                    PingScreen()
                }
            }
        }
    }
}

@Composable
fun PingScreen() {
    var status by remember { mutableStateOf("Listo para ping") }
    val scope = rememberCoroutineScope()

    Column(
        modifier = Modifier.fillMaxSize().padding(24.dp),
        verticalArrangement = Arrangement.Center,
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Text("Veridian Flow", style = MaterialTheme.typography.headlineLarge)
        Spacer(Modifier.height(16.dp))
        Text(status)
        Spacer(Modifier.height(24.dp))
        Button(onClick = {
            scope.launch {
                status = "Pingueando..."
                status = try {
                    val client = HttpClient(CIO)
                    val r: HttpResponse = client.get("https://httpbin.org/get")
                    client.close()
                    "OK · status ${r.status.value}"
                } catch (e: Exception) {
                    "Error: ${e.message}"
                }
            }
        }) {
            Text("Ping al backend")
        }
    }
}
```

### 10.4 Run y test

1. Run la app (`Shift + F10`).
2. Presionar el botón "Ping al backend".
3. Después de 1 a 3 segundos: "OK · status 200".

> ✅ **Setup completo.** Si llegaste acá con `OK · status 200`, todo el entorno de desarrollo está operativo.

5. Hacer commit y push:

```powershell
git add .
git commit -m "First HTTP ping working"
git push
```

---

## Apéndice A — Cheatsheet de atajos

| Atajo | Acción |
|---|---|
| `Shift + F10` | Run app |
| `Shift + F9` | Debug app |
| `Ctrl + F9` | Build project |
| `Double Shift` | Search Everywhere |
| `Ctrl + Shift + F` | Find in path |
| `Ctrl + Alt + L` | Reformatear código |
| `Ctrl + Alt + O` | Optimizar imports |
| `Ctrl + B` | Ir a la declaración |
| `Alt + Enter` | Quick fix / sugerencia (importantísimo en Compose) |
| `Ctrl + K` | Commit |
| `Ctrl + Shift + K` | Push |
| `Alt + F12` | Abrir terminal integrada |
| `Ctrl + Shift + G` | Abrir Gemini chat |

---

## Apéndice B — Troubleshooting

### "Gradle sync failed" después de abrir el proyecto
- **File → Invalidate Caches and Restart → Invalidate and Restart**.
- Si persiste: borrar la carpeta `~\.gradle` y volver a sincronizar.
- Verificar conexión a internet.

### "SDK location not found"
- Crear archivo `local.properties` en la raíz con: `sdk.dir=C\:\\Users\\Usuario\\AppData\\Local\\Android\\Sdk`.

### "x86 emulation requires hardware acceleration"
- Habilitar virtualización en BIOS (1.4).
- Intel: instalar Intel HAXM desde SDK Manager.
- AMD: habilitar Hyper-V.
- Cerrar Docker Desktop si está corriendo.

### Build muy lento (más de 1 minuto)
- Verificar exclusiones del antivirus (2.2).
- Aumentar heap de Gradle en `gradle.properties` (3.3).
- Cerrar otras instancias de Android Studio.

### "Could not resolve dependency"
- Internet caído o lento → reintentar.
- Detrás de proxy: configurar **Settings → System Settings → HTTP Proxy**.

### Compose Preview en blanco
- Click en "Build & Refresh" en el panel del preview.
- La función con `@Preview` debe tener `@Composable` y no debe tener parámetros sin valores por defecto.

### PowerShell no reconoce `&&`
- PowerShell 5.1 no soporta `&&` ni `||`. Usar `;` para encadenar.
- Para encadenamiento condicional: `if ($?) { comando2 }`.

### Git pide credenciales en cada push
- Verificar: `git config --global credential.helper` debería devolver `manager`.

---

## Apéndice C — Comandos PowerShell útiles

### Verificación rápida del setup

```powershell
Write-Host "=== Veridian Flow Setup Check ==="
Write-Host ""

Write-Host "Java:"
java -version
Write-Host ""

Write-Host "Git:"
git --version
Write-Host ""

Write-Host "adb:"
adb version
Write-Host ""

Write-Host "Dispositivos conectados:"
adb devices
Write-Host ""

Write-Host "Carpetas Android:"
Test-Path "$env:LOCALAPPDATA\Android\Sdk"
Test-Path "$env:USERPROFILE\.gradle"
```

### Limpiar cache de Gradle

```powershell
# Detener todos los procesos Gradle
& "$env:USERPROFILE\.gradle\wrapper\dists\gradle-*\*\bin\gradle.bat" --stop

# Borrar cache
Remove-Item -Recurse -Force "$env:USERPROFILE\.gradle\caches"

# Después: reabrir Android Studio.
```

### Listar AVDs creados

```powershell
& "$env:LOCALAPPDATA\Android\Sdk\emulator\emulator.exe" -list-avds
```

### Instalar APK manualmente

```powershell
adb install -r app\build\outputs\apk\debug\app-debug.apk
```

### Logs en tiempo real

```powershell
# Logs del dispositivo conectado
adb logcat

# Filtrar solo logs de Veridian Flow
adb logcat | Select-String "com.veridianware.flow"
```

---

## Resumen — los 10 hitos del setup

1. Verificar entorno (Windows, RAM, virtualización, Java, Git).
2. Descargar e instalar Android Studio (excluyendo carpetas del antivirus primero).
3. Configurar memoria del IDE y Gradle properties.
4. Habilitar long path support de Windows.
5. Instalar SDKs (API 26 min, API 34 target) y agregar `adb` al PATH.
6. Crear proyecto `veridian-flow` con Compose y Kotlin DSL.
7. Crear AVD optimizado (Pixel 7 API 34) o conectar dispositivo físico.
8. Conectar el repo con `github.com/veridian-ware`.
9. Habilitar Gemini en Android Studio.
10. Primer ping HTTP funcional desde la app, commit y push.

> Una vez completados estos diez hitos, el entorno está listo para empezar a construir el motor de Veridian Flow. El próximo paso natural es definir el `definition_json` schema (el formato serializado de los flows), que es el contrato más importante del producto.
