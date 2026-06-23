# Plan técnico — Lista de Tareas

> Implementa la especificación `spec.md` respetando `constitution.md`.

## Stack

- **Lenguaje:** Python 3.12
- **Framework:** FastAPI
- **Persistencia:** SQLite (un solo archivo, sin servidor aparte)
- **Pruebas:** pytest

Justificación: es el stack más simple que cubre los requisitos (principio "simple primero"). FastAPI da validación de entradas automática con Pydantic, lo que satisface el principio de validación obligatoria.

## Arquitectura

Una sola capa de servicio entre la API y la base de datos. Sin microservicios ni colas: el alcance no los necesita.

```
cliente HTTP  ->  rutas (FastAPI)  ->  servicio  ->  SQLite
```

## Modelo de datos

**Tabla `tareas`**

| Campo       | Tipo                          | Notas                          |
|-------------|-------------------------------|--------------------------------|
| `id`        | entero, autoincremental       | clave primaria                 |
| `titulo`    | texto, obligatorio            | no vacío                       |
| `prioridad` | texto: alta / media / baja    | validado                       |
| `estado`    | texto: pendiente / completada | por defecto `pendiente`        |
| `creada_en` | fecha-hora                    | se asigna al crear             |

## Endpoints

| Método | Ruta            | Qué hace                              | Historia |
|--------|-----------------|---------------------------------------|----------|
| POST   | `/tareas`       | Crea una tarea                        | HU-1     |
| GET    | `/tareas`       | Lista tareas (acepta filtros)         | HU-2, HU-5 |
| PATCH  | `/tareas/{id}`  | Marca una tarea como completada       | HU-3     |
| DELETE | `/tareas/{id}`  | Borra una tarea                       | HU-4     |

Filtros de `GET /tareas`: `?estado=` y `?prioridad=`.

## Manejo de errores

- 400 para validación (título vacío, prioridad inválida, filtro inválido).
- 404 para tarea inexistente al completar o borrar.

## Pruebas previstas

Una prueba por endpoint cubriendo el caso correcto y un caso de error, según el principio "cada endpoint con su prueba".
