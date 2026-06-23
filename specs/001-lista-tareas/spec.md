# Especificación — Lista de Tareas

## Resumen

Una API que permite a una persona gestionar su lista de tareas personales: crearlas, verlas, completarlas y borrarlas, con prioridad y filtros. Sin autenticación en esta primera versión.

## Por qué

El usuario necesita una forma simple de llevar el control de sus pendientes y enfocarse en lo importante mediante prioridades y filtros, sin la fricción de crear una cuenta para una primera prueba.

## Historias de usuario

- **HU-1 — Crear tarea:** como usuario, quiero crear una tarea con un título y una prioridad, para registrar un pendiente.
- **HU-2 — Listar tareas:** como usuario, quiero ver todas mis tareas, para tener una visión general.
- **HU-3 — Completar tarea:** como usuario, quiero marcar una tarea como completada, para saber qué ya terminé.
- **HU-4 — Borrar tarea:** como usuario, quiero borrar una tarea, para limpiar lo que ya no aplica.
- **HU-5 — Filtrar:** como usuario, quiero filtrar por estado (pendiente/completada) y por prioridad, para enfocarme.

## Requisitos funcionales

1. El sistema permite crear una tarea con: título (texto obligatorio) y prioridad (`alta`, `media` o `baja`).
2. Al crearse, una tarea queda en estado `pendiente` por defecto.
3. El sistema permite listar todas las tareas.
4. El sistema permite cambiar una tarea a estado `completada`.
5. El sistema permite borrar una tarea por su identificador.
6. El sistema permite filtrar la lista por estado y/o por prioridad.

## Criterios de aceptación

- Crear una tarea sin título devuelve un error de validación claro.
- Crear una tarea con una prioridad inválida devuelve un error de validación.
- Listar cuando no hay tareas devuelve una lista vacía, no un error.
- Completar o borrar una tarea inexistente devuelve un error de "no encontrada".
- El filtro por prioridad solo acepta `alta`, `media` o `baja`.

## Fuera de alcance (esta versión)

- Autenticación / cuentas de usuario.
- Fechas de vencimiento y recordatorios.
- Compartir tareas entre usuarios.

## Pendiente de aclarar

- `[NECESITA ACLARACIÓN]` ¿Hay un límite máximo de tareas por usuario?
- `[NECESITA ACLARACIÓN]` ¿El título tiene una longitud máxima?
