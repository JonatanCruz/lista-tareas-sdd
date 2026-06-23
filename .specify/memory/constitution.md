# Constitución del proyecto — API de Lista de Tareas

> Principios no negociables. Toda fase (spec, plan, tareas, implementación) debe respetarlos.

## Principios

### 1. Simple primero
Se elige siempre la solución más simple que funcione. No se agregan dependencias, capas ni abstracciones que la versión actual no necesite. Si algo "podría servir después", no entra todavía.

### 2. Validación de entradas obligatoria
Toda entrada del usuario se valida antes de procesarse. Ningún dato sin validar llega a la capa de datos.

### 3. Cada endpoint con su prueba
Ningún endpoint se considera terminado sin una prueba automatizada que cubra el caso correcto y al menos un caso de error.

### 4. Stack consistente
Un solo lenguaje y un solo framework en todo el proyecto. No se mezclan tecnologías sin una razón documentada.

### 5. Código documentado
Cada módulo y cada función pública lleva una descripción breve de qué hace y por qué.

## Gobierno

Estos principios mandan sobre cualquier preferencia o atajo. Si una tarea entra en conflicto con la constitución, se detiene y se resuelve antes de continuar.
