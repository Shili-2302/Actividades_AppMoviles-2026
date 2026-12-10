# TaskFlow

Aplicación móvil desarrollada en **Flutter** para gestionar tareas académicas. Carga una lista de tareas desde una API con **Dio**, permite ver el detalle de cada una, crear una nueva, editar su título y eliminarla con confirmación, y muestra mensajes claros cuando ocurre un error de red. La navegación usa **go_router** y el nombre del usuario se guarda como preferencia local con **shared_preferences**.

> Proyecto del curso de Aplicaciones Móviles — ULEAM.

## Problema y usuario objetivo

**Problema:** como estudiante necesito organizar mis actividades académicas (entregar el informe de laboratorio, estudiar para el examen de Flutter, preparar la exposición grupal, leer el capítulo de Base de Datos y publicar el proyecto en GitHub) y saber cuáles me faltan por hacer.

**Usuario objetivo:** estudiante que planifica sus entregas semanales.

## Características

- Lista de tareas cargada desde una API, con título, prioridad e indicador de estado (completada / pendiente).
- Estados de carga, error (con botón "Reintentar") y lista vacía.
- Actualización de la lista con el botón de refrescar o deslizando hacia abajo.
- Pantalla de detalle con título, descripción, prioridad, estado y usuario asignado.
- Formulario de nueva tarea con validación del título, conectado a la API (POST).
- Edición del título desde el detalle mediante un diálogo (PATCH).
- Eliminación de tareas con diálogo de confirmación (DELETE).
- Mensajes de éxito solo después de que la API responde correctamente.
- **Manejo de errores con mensajes comprensibles** mediante la excepción `TaskFailure`.
- **Control de envíos repetidos:** los botones de crear, editar y eliminar se deshabilitan mientras se guarda (`isSaving`).
- Búsqueda de tareas por título.
- Filtro "Solo pendientes" y botón "Limpiar filtros".
- Navegación declarativa con rutas y parámetros (`/task/:id`).
- Manejo del caso en que la tarea no existe ("No se encontró esta tarea.").
- **Preferencia de usuario:** el nombre se guarda localmente con `shared_preferences` y se recupera al reiniciar la app.
- Tema Material 3 basado en `ColorScheme.fromSeed` (color índigo).

## Requisitos

- [Flutter SDK](https://docs.flutter.dev/get-started/install) con Dart `^3.13.7` o superior
- Android SDK (incluido con Android Studio)
- Un emulador Android o un teléfono con depuración USB activada
- Conexión a internet (la lista se carga desde una API)
- En Windows, el **Modo de desarrollador** activado para compilar con plugins como `shared_preferences`

## Instalación

```bash
# 1. Clonar el repositorio
git clone https://github.com/Shili-2302/Actividades_AppMoviles-2026.git
cd Actividades_AppMoviles-2026/taskflow

# 2. Instalar dependencias
flutter pub get

# 3. Ejecutar la app
flutter run
```

## Arquitectura

La app separa responsabilidades en capas. Cada capa solo conoce a la siguiente:

```
View → ViewModel → Repository → TaskApiService → API
```

| Capa | Archivo | Responsabilidad |
|------|---------|-----------------|
| View | `task_list_screen.dart`, `task_detail_screen.dart`, `task_form_screen.dart` | Mostrar datos y recibir acciones del usuario |
| ViewModel | `tasks_view_model.dart` | Guardar el estado (carga, error, lista, `isSaving`) y avisar a la pantalla |
| Repository | `remote_task_repository.dart` | Pedir los datos al servicio y traducir errores de Dio a `TaskFailure` |
| TaskApiService | `task_api_service.dart` | Hacer las peticiones HTTP con Dio |
| API | JSONPlaceholder | Responder con los datos en JSON |

### Estructura del proyecto

```
lib/
├── main.dart
├── app/
│   └── taskflow_app.dart              # MaterialApp.router y rutas
├── core/
│   ├── app_theme.dart                 # Tema de la app
│   ├── settings_screen.dart           # Pantalla de configuración
│   ├── task_failure.dart              # Excepción con mensaje comprensible
│   └── user_preferences.dart          # Lectura y guardado del nombre
└── features/tasks/
    ├── data/
    │   ├── task_api_service.dart          # Llamadas a la API (GET, POST, PATCH, DELETE)
    │   ├── remote_task_repository.dart    # Repositorio remoto (traduce errores)
    │   ├── local_task_repository.dart     # Repositorio local
    │   └── task_repository.dart           # Contrato del repositorio
    ├── domain/
    │   └── task.dart                      # Modelo Task
    └── presentation/
        ├── task_list_screen.dart          # Lista de tareas
        ├── task_detail_screen.dart        # Detalle, edición y eliminación
        ├── task_form_screen.dart          # Formulario de nueva tarea
        └── tasks_view_model.dart          # Estado, errores y lógica de la lista
```

## API y limitaciones

**URL base:** `https://jsonplaceholder.typicode.com`

| Método | Endpoint | Uso en la app |
|--------|----------|---------------|
| GET | `/todos` | Listar tareas |
| GET | `/todos/{id}` | Ver el detalle de una tarea |
| POST | `/todos` | Crear tarea |
| PATCH | `/todos/{id}` | Editar el título |
| DELETE | `/todos/{id}` | Eliminar tarea |

**Campos JSON que devuelve la API:**

| Campo JSON | Tipo | Campo en `Task` |
|------------|------|-----------------|
| `userId` | entero | `userId` |
| `id` | entero | `id` |
| `title` | texto | `title` |
| `completed` | booleano | `isCompleted` |

La API no tiene `description` ni `priority`. Esos campos existen solo en la app; por eso la lista muestra "Sin prioridad (API)".

### Qué cambios son simulados

- JSONPlaceholder **no guarda los cambios**. Crear, editar y eliminar responden como si hubieran funcionado, pero al reiniciar la app los datos vuelven a su estado original.
- Las tareas creadas reciben siempre el mismo id (`201`). Editarlas o eliminarlas en el servidor devuelve error porque no existen realmente.
- La descripción y la prioridad se mantienen solo de forma local.

## Manejo de errores

El Repository traduce los errores técnicos de Dio a `TaskFailure`, y el ViewModel guarda su mensaje para que la pantalla lo muestre junto al botón **Reintentar**. El detalle técnico queda solo en la consola.

| Situación | Mensaje que ve el usuario |
|-----------|---------------------------|
| Sin conexión a internet | "Revisa tu conexión a internet." |
| El servidor tarda demasiado | "El servidor tardó demasiado." |
| La API responde con un error HTTP | "La API respondió con HTTP [código]." |
| La API devuelve datos con formato inesperado | "La API devolvió datos inesperados." |
| Cualquier otro fallo | "Ocurrió un problema inesperado." |

## Preferencia de usuario

El nombre de usuario se guarda localmente con `shared_preferences` (`SharedPreferencesAsync`). Es una **preferencia local del dispositivo, no una sesión autenticada**: no hay inicio de sesión y no se guardan contraseñas ni tokens. Si no hay nombre guardado, la app muestra "Estudiante". Se edita desde la pantalla de configuración (ícono de engranaje en la lista de tareas).

- `UserPreferences` (`lib/core/user_preferences.dart`) lee y guarda el nombre de forma asíncrona.
- `SettingsScreen` (`lib/core/settings_screen.dart`) muestra el campo "Tu nombre" y el botón **Guardar**.

> Al probar en navegador, usa un puerto fijo (`flutter run -d chrome --web-port=5000`): el navegador guarda los datos por dirección y puerto, y si el puerto cambia la preferencia no se verá.

## Navegación

| Ruta | Pantalla | Descripción |
|------|----------|-------------|
| `/` | `TaskListScreen` | Lista de tareas |
| `/new` | `TaskFormScreen` | Formulario de nueva tarea |
| `/task/:id` | `TaskDetailScreen` | Detalle de la tarea seleccionada |
| `/settings` | `SettingsScreen` | Configuración del nombre de usuario |

- Desde la lista se navega al detalle con `context.push('/task/${task.id}')`. El `id` se lee con `state.pathParameters['id']`.
- El botón "Nueva tarea" abre el formulario con `context.push<TaskDraft>('/new')`, recibe el borrador al cerrarse y lo envía a la API.
- El botón de configuración (engranaje) abre `/settings` con `context.push('/settings')`.
- Al eliminar una tarea desde el detalle, la app regresa a la lista.

## Modelo de datos

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | `int` | Identificador único |
| `title` | `String` | Título de la tarea |
| `description` | `String` | Descripción detallada (solo local) |
| `priority` | `String` | Prioridad: Alta, Media o Baja (solo local) |
| `isCompleted` | `bool` | Indica si la tarea está completada |
| `userId` | `int` | Usuario al que pertenece |

## Tecnologías

| Tecnología | Versión | Uso |
|------------|---------|-----|
| Flutter / Dart | SDK ^3.13.7 | Framework y lenguaje |
| Material Design 3 | - | Interfaz de usuario |
| go_router | ^18.1.3 | Navegación y rutas |
| provider | ^6.1.5+1 | Gestión de estado (`TasksViewModel`) |
| dio | ^5.11.1 | Cliente HTTP para consumir la API REST |
| shared_preferences | ^2.x.x | Guardar el nombre del usuario como preferencia local |
| flutter_lints | ^6.0.0 | Reglas de estilo y análisis de código (desarrollo) |

## Pruebas

Antes de compilar el APK se ejecutan estas comprobaciones desde la carpeta del proyecto:

```bash
dart format lib test
flutter analyze
flutter test
```

- `dart format` ordena espacios y saltos de línea.
- `flutter analyze` detecta imports, tipos y usos incorrectos sin ejecutar la app. Resultado esperado: `No issues found!`
- `flutter test` ejecuta las pruebas automáticas de la carpeta `test/`. Resultado esperado: `All tests passed!`

## Capturas

| Lista | Detalle |
|-------|---------|
| <img src="screenshots/lista.png" width="250" alt="Lista de tareas"> | <img src="screenshots/detalle.png" width="250" alt="Detalle de una tarea"> |

| Formulario | Manejo de errores |
|------------|-------------------|
| <img src="screenshots/formulario.png" width="250" alt="Formulario de nueva tarea"> | <img src="screenshots/error.png" width="250" alt="Mensaje de error con botón Reintentar"> |

## Estado actual

- Listar tareas desde la API (GET): hecho.
- Ver detalle de una tarea: hecho.
- Formulario con validación: hecho.
- Crear tareas (POST): hecho.
- Editar el título (PATCH): hecho.
- Eliminar con confirmación (DELETE): hecho.
- Mensajes de error comprensibles y reintento de carga: hecho.
- Bloqueo de envíos repetidos mientras se guarda: hecho.
- Preferencia local del nombre de usuario con `shared_preferences`: hecho.
- Búsqueda por título y filtro de pendientes: hecho.
- Análisis estático y pruebas automáticas: hecho.

## Próximos pasos

- Compilar el APK de entrega.

## Historias de usuario y criterios de aceptación

1. Como estudiante, quiero listar mis tareas para ver qué debo hacer.
   **Criterio:** la lista muestra título, prioridad y estado de cada tarea (por ejemplo, "Entregar informe de laboratorio – Prioridad: Alta – pendiente").
2. Como estudiante, quiero abrir una tarea para leer su descripción.
   **Criterio:** al tocar una tarjeta aparece el detalle de la tarea elegida (por ejemplo, "Subir el PDF a la plataforma antes del viernes").
3. Como estudiante, quiero crear una tarea para registrar un pendiente.
   **Criterio:** el formulario guarda una tarea válida y la lista la muestra.
4. Como estudiante, quiero editar una tarea para corregir sus datos.
   **Criterio:** los cambios guardados aparecen en lista y detalle.
5. Como estudiante, quiero eliminar una tarea terminada (como "Crear repositorio en GitHub") para limpiar la lista.
   **Criterio:** después de confirmar, la tarea desaparece de la lista.

### Requisitos no funcionales

- La navegación debe tener textos comprensibles.
- Un id inexistente debe mostrar un mensaje ("No se encontró esta tarea.") en vez de cerrar la app.
- Los errores de red deben explicarse con mensajes comprensibles y ofrecer reintento.

## Autor

**Shirlesita**
Aplicaciones Móviles — ULEAM
GitHub: [Shili-2302](https://github.com/Shili-2302)