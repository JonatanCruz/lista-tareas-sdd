# Tareas — Lista de Tareas

> Generadas a partir de `plan.md`. Ordenadas por dependencias. `[P]` = se puede hacer en paralelo.

## Fase 1 — Cimientos

- [ ] **T-01** Inicializar el proyecto: estructura de carpetas, FastAPI y pytest instalados.
- [ ] **T-02** Configurar la conexión a SQLite y la creación de la tabla `tareas`.

## Fase 2 — Modelo y validación

- [ ] **T-03** Definir el modelo `Tarea` con validación de `titulo` (no vacío) y `prioridad` (alta/media/baja). *(depende de T-01)*

## Fase 3 — Endpoints (cada uno con su prueba)

- [ ] **T-04** `POST /tareas` — crear tarea + estado por defecto `pendiente`. *(depende de T-02, T-03)*
- [ ] **T-05** [P] `GET /tareas` — listar todas las tareas. *(depende de T-02)*
- [ ] **T-06** [P] `PATCH /tareas/{id}` — marcar como completada; 404 si no existe. *(depende de T-02)*
- [ ] **T-07** [P] `DELETE /tareas/{id}` — borrar; 404 si no existe. *(depende de T-02)*
- [ ] **T-08** Añadir filtros `?estado=` y `?prioridad=` a `GET /tareas`, con validación. *(depende de T-05)*

## Fase 4 — Cierre

- [ ] **T-09** Pruebas de error: título vacío, prioridad inválida, filtro inválido, recurso inexistente.
- [ ] **T-10** Documentar cada endpoint y módulo (principio de código documentado).

## Mapa a historias de usuario

| Tarea | Historia |
|-------|----------|
| T-04  | HU-1 |
| T-05  | HU-2 |
| T-06  | HU-3 |
| T-07  | HU-4 |
| T-08  | HU-5 |
