# taskflow

Aplicación móvil desarrollada en **Flutter** para gestionar tareas académicas. Carga una lista de tareas desde una API con **Dio**, permite ver el detalle de cada una, crear una nueva, editar su título y eliminarla con confirmación, y muestra mensajes claros cuando ocurre un error de red. La navegación usa **go_router**.

> Proyecto del curso de Flutter — Semana 5, Sesión 10.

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
- Navegación declarativa con rutas y parámetros (`/task/:id`).
- Manejo del caso en que la tarea no existe ("No se encontró esta tarea.").
- Tema Material 3 basado en `ColorScheme.fromSeed` (color índigo).

## Manejo de errores

El Repository traduce los errores técnicos de Dio a `TaskFailure`, y el ViewModel guarda su mensaje para que la pantalla lo muestre junto al botón **Reintentar**. El detalle técnico queda solo en la consola.

| Situación | Mensaje que ve el usuario |
|-----------|---------------------------|
| Sin conexión a internet | "Revisa tu conexión a internet." |
| El servidor tarda demasiado | "El servidor tardó demasiado." |
| La API responde con un error HTTP | "La API respondió con HTTP [código]." |
| La API devuelve datos con formato inesperado | "La API devolvió datos inesperados." |
| Cualquier otro fallo | "Ocurrió un problema inesperado." |

## Tecnologías

| Tecnología | Versión | Uso |
|------------|---------|-----|
| Flutter / Dart | SDK ^3.13.7 | Framework y lenguaje |
| Material Design 3 | - | Interfaz de usuario |
| go_router | ^18.1.3 | Navegación y rutas |
| provider | ^6.1.5+1 | Gestión de estado (`TasksViewModel`) |
| dio | ^5.11.1 | Cliente HTTP para consumir la API REST |
| flutter_lints | ^6.0.0 | Reglas de estilo y análisis de código (desarrollo) |

## Estructura del proyecto

```
lib/
├── main.dart
├── app/
│   └── taskflow_app.dart              # MaterialApp.router y rutas
├── core/
│   ├── app_theme.dart                 # Tema de la app
│   └── task_failure.dart              # Excepción con mensaje comprensible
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

## Modelo de datos

La clase `Task` contiene los siguientes campos:

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | `int` | Identificador único |
| `title` | `String` | Título de la tarea |
| `description` | `String` | Descripción detallada |
| `priority` | `String` | Prioridad: Alta, Media o Baja |
| `isCompleted` | `bool` | Indica si la tarea está completada |
| `userId` | `int` | Usuario al que pertenece |

> La API de pruebas no trae prioridad, por eso la lista muestra "Sin prioridad (API)".

## Navegación

| Ruta | Pantalla | Descripción |
|------|----------|-------------|
| `/` | `TaskListScreen` | Lista de tareas |
| `/new` | `TaskFormScreen` | Formulario de nueva tarea |
| `/task/:id` | `TaskDetailScreen` | Detalle de la tarea seleccionada |

- Desde la lista se navega al detalle con `context.push('/task/${task.id}')`. El `id` se lee con `state.pathParameters['id']`.
- El botón "Nueva tarea" abre el formulario con `context.push<TaskDraft>('/new')`, recibe el borrador al cerrarse y lo envía a la API.
- Al eliminar una tarea desde el detalle, la app regresa a la lista.

## Instalación y ejecución

### Requisitos

- [Flutter SDK](https://docs.flutter.dev/get-started/install) instalado, con un SDK de Dart `^3.13.7` o superior
- Un emulador, dispositivo físico o navegador configurado
- Conexión a internet (la lista se carga desde una API)

### Pasos

```bash
# 1. Clonar el repositorio
git clone <URL-DE-TU-REPOSITORIO>
cd taskflow

# 2. Instalar dependencias
flutter pub get

# 3. Ejecutar la app
flutter run
```

## Estado actual

- Listar tareas desde la API (GET): hecho.
- Ver detalle de una tarea: hecho.
- Formulario con validación: hecho.
- Crear tareas (POST): hecho.
- Editar el título (PATCH): hecho. La descripción y la prioridad se mantienen solo de forma local, porque la API de práctica únicamente conoce `title`, `completed` y `userId`.
- Eliminar con confirmación (DELETE): hecho.
- Mensajes de error comprensibles y reintento de carga: hecho.
- Bloqueo de envíos repetidos mientras se guarda: hecho.

### Limitación de la API de práctica

La API usada (JSONPlaceholder) simula las respuestas, pero **no guarda los cambios**. Al reiniciar la app los datos vuelven a su estado original. Además, las tareas creadas reciben siempre el mismo id (201), y editarlas o eliminarlas en el servidor devuelve error porque no existen realmente.

## Próximos pasos

- Pruebas automáticas con `flutter_test`.
- Persistencia de preferencias.
- Búsqueda y filtros por prioridad y estado.
- Calidad, documentación final y APK de entrega.

## Autor

**Shirlesita**
Materia APP Moviles — ULEAM
GitHub: Shili-2302 (https://github.com/Shili-2302)

---

## Alcance de TaskFlow

**Problema:** necesito organizar mis actividades académicas (entregar el informe de laboratorio, estudiar para el examen de Flutter, preparar la exposición grupal, leer el capítulo de Base de Datos y publicar el proyecto en GitHub) y saber cuáles me faltan por hacer.

**Usuario objetivo:** estudiante que planifica sus entregas semanales.

### Historias de usuario y criterios de aceptación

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

### Modelo de datos

`Task`: `id` (entero único), `title` (texto), `description` (texto), `priority` (Alta, Media o Baja), `isCompleted` (verdadero/falso), `userId` (entero que identifica al usuario de prueba).

### Pantallas previstas

- **Lista:** tarjetas de tareas y acción para crear.
- **Detalle:** información completa y acciones de editar o eliminar.
- **Formulario:** campos de título, descripción y prioridad.

### Requisitos no funcionales

- La navegación debe tener textos comprensibles.
- Un id inexistente debe mostrar un mensaje ("No se encontró esta tarea.") en vez de cerrar la app.
- Los errores de red deben explicarse con mensajes comprensibles y ofrecer reintento.

### Contrato de API que necesitaremos

| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/tasks` | Listar tareas |
| GET | `/tasks/:id` | Consultar detalle |
| POST | `/tasks` | Crear tarea |
| PATCH | `/tasks/:id` | Actualizar tarea |
| DELETE | `/tasks/:id` | Eliminar tarea |
