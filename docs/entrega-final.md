# Presentación escrita de TaskFlow

## 1. Proyecto
- Repositorio: https://github.com/Shili-2302/Actividades_AppMoviles-2026.
- APK: [enlace de descarga]
- Problema que resuelve: Las tareas pendientes se olvidan o se pierden cuando no están organizadas. TaskFlow permite consultarlas y gestionarlas desde el teléfono.
- Usuario objetivo: Estudiantes y personas que necesitan organizar sus tareas diarias.
- Historial: el repositorio muestra al menos 16 commits del curso.

## 2. Resultado de la aplicación
![Listado remoto de tareas](capturas/01-lista.png)
La app carga y muestra la lista de tareas obtenida de la API.

![Detalle de una tarea](capturas/02-detalle.png)
Al seleccionar una tarea se muestra su información detallada.

![Formulario y validación](capturas/03-formulario.png)
El formulario valida los datos antes de guardar una tarea.

![Error recuperable y Reintentar](capturas/04-error.png)
Si falla la carga, se muestra un error con la opción de reintentar.

## 3. Cómo funciona
- Arquitectura: View → ViewModel → Repository → TaskApiService → API.
- API y endpoint utilizado: [método y URL]
- Flujo comprobado: listar, ver detalle y [una operación].
- Pruebas: `flutter analyze` sin problemas (No issues found!) y `flutter test` con 4 pruebas aprobadas.
- Limitación conocida: [limitación real de tu app o API]