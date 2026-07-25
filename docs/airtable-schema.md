# Esquema de Airtable — "Cerebro" del sistema

Base: **Inmobiliaria - Clasificación de Leads VIP**

## Tabla 1: `Leads`

| Campo | Tipo Airtable | Notas |
|---|---|---|
| Lead ID | Autonumber / Texto | Identificador único (LEAD-001, LEAD-002...) |
| Nombre | Texto simple | |
| Email | Email | |
| Telefono | Texto simple | Formato internacional obligatorio (`+`) |
| Fuente | Selección simple | `Formulario Web`, `WhatsApp`, `Email` |
| Mensaje Original | Texto largo | Input crudo del lead, insumo del prompt |
| Presupuesto Estimado | Número | Usado en comparaciones numéricas del router |
| Zona de Interés | Texto simple | |
| Tipo de Propiedad | Selección simple | `Departamento`, `Casa`, `Terreno` |
| Clasificación IA | Selección simple | `VIP`, `Estándar`, `Descartado` |
| Score IA | Número (0-100) | Salida de Claude, tipo numérico (no texto) |
| Justificación IA | Texto largo | Explicación generada por el LLM |
| **Estado** | Selección simple | `Pendiente` → `Procesado por IA` → `Esperando Aprobación` → `Aprobado por Humano` / `Rechazado` → `Contactado` \| `Error` |
| Aprobador | Texto simple / Colaborador | Quién aprobó/rechazó |
| Thread ID | Texto simple | ID de hilo Gmail/Slack para mantener conversación |
| Fecha Creación | Fecha | |
| Fecha Procesado IA | Fecha | |
| Interacciones (link) | Link to `Interacciones` | Relación 1-N |
| Errores (link) | Link to `Errores` | Relación 1-N |

## Tabla 2: `Interacciones`

| Campo | Tipo Airtable | Notas |
|---|---|---|
| Interacción ID | Autonumber / Texto | |
| Lead | **Link to `Leads`** | Evita datos aislados |
| Canal | Selección simple | `Slack`, `Email`, `WhatsApp` |
| Mensaje Enviado | Texto largo | |
| Thread ID | Texto simple | Debe coincidir con el de `Leads` |
| Fecha Envío | Fecha | |
| Estado Envío | Selección simple | `Enviado`, `Pendiente Respuesta`, `Fallido` |

## Tabla 3: `Errores`

| Campo | Tipo Airtable | Notas |
|---|---|---|
| Error ID | Autonumber / Texto | |
| Lead | **Link to `Leads`** | Trazabilidad completa del incidente |
| Tipo de Error | Selección simple | `API IA Timeout`, `Validación de Datos`, `Fallo de Envío` |
| Detalle del Error | Texto largo | Mensaje crudo devuelto por Make/API |
| Reintentos | Número | |
| Resuelto | Checkbox | |
| Fecha | Fecha | |

## Relaciones (evitan datos aislados)

```
Leads (1) ───< Interacciones (N)
Leads (1) ───< Errores (N)
```

Cada interacción y cada error queda vinculado a un lead específico, permitiendo
reconstruir el historial completo de cualquier registro desde una sola vista.

## Sincronización

Existe una única fuente de verdad: la tabla `Leads`. Todas las escrituras
(creación, actualización de `Estado`, `Clasificación IA`, etc.) ocurren
**exclusivamente a través del escenario de Make** — no hay edición manual
paralela — lo que evita inconsistencias entre la base y el flujo.

## Pasos para crear la base en Airtable

1. Crear una base nueva llamada `Inmobiliaria - Leads VIP`.
2. Crear las 3 tablas de arriba con los campos indicados (prestar atención a
   los campos `Selección simple` para que los valores coincidan exactamente
   con los que usa el flujo de Make — son case-sensitive).
3. Importar los CSV de `/airtable` como punto de partida (Add or import
   table → CSV file). Airtable creará los campos automáticamente; después
   ajustá los tipos (Número, Selección simple, Link to another record) según
   la tabla de arriba.
4. Crear los campos `Link to another record` en `Interacciones` y `Errores`
   apuntando a `Leads`.
5. Compartir la base en modo **lectura** (Share → "Read only link") para el
   entregable.
