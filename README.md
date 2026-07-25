# Ecosistema de Automatización IA — Clasificación de Leads VIP (Inmobiliaria)

Trabajo final del curso de Automatización con IA. Sistema que recibe leads de
una inmobiliaria, los clasifica con Claude (Anthropic), aplica un control
humano antes de contactar al cliente final, y responde por el canal
correspondiente (Slack, Gmail o WhatsApp).

## Caso de uso

Una inmobiliaria recibe leads por formulario web y WhatsApp. El sistema:
1. Valida que el lead tenga datos completos.
2. Usa Claude para clasificarlo (`VIP` / `Estándar`) con un score 0-100 y una
   justificación, en base al mensaje, presupuesto y zona de interés.
3. Si es VIP, pide aprobación humana antes de contactarlo (Human-in-the-loop).
4. Contacta al lead por WhatsApp (plantilla aprobada) o Gmail (con Thread ID),
   y deja todo registrado en Airtable.

## Stack

| Componente | Herramienta |
|---|---|
| Orquestador | Make.com |
| Base de datos / memoria | Airtable |
| Motor de razonamiento | Claude (Anthropic API) |
| Aprobación humana | Slack |
| Salida al cliente | WhatsApp Business API / Gmail |

## Estructura del repositorio

```
├── docs/
│   ├── arquitectura.pdf          # Diagrama de arquitectura completo
│   ├── arquitectura.svg          # Fuente editable del diagrama
│   ├── airtable-schema.md        # Esquema de tablas, campos y relaciones
│   ├── plan-de-pruebas.md        # 5 tests (camino feliz + camino infeliz)
│   ├── guion-video-demo.md       # Guion para grabar el video de 3 min
│   └── evidencias/               # Screenshots de las corridas (agregar)
├── make/
│   ├── escenario-1-clasificacion-leads.blueprint.json  # Trigger, filtro, IA, router, Slack
│   └── escenario-2-aprobacion-lead.blueprint.json      # Webhook aprobación, contacto final
├── airtable/
│   ├── Leads.csv                 # Datos de ejemplo / plantilla de importación
│   ├── Interacciones.csv
│   └── Errores.csv
└── README.md
```

## Enlaces obligatorios

- **Base de datos (Airtable, modo lectura):** https://airtable.com/appRmtwPAuIAeFG9w/shrI455sxHwlxknk1
- **Video demo (3 min):** `<pegar acá el link de YouTube/Drive>`

## Cómo reconstruir el sistema

1. **Airtable**: crear una base con las 3 tablas descritas en
   `docs/airtable-schema.md`, importando los CSV de `/airtable` como punto
   de partida.
2. **Make**: el sistema se armó en **2 escenarios**:
   - **Escenario 1** (`escenario-1-clasificacion-leads.blueprint.json`):
     Webhook → Filtro de validación → Airtable (crear registro) → Claude
     (clasificación) → Parse JSON → Airtable (actualizar) → Router
     (VIP/Estándar) → Slack (notificación de aprobación, con links al
     Escenario 2) → Airtable (`Estado = Esperando Aprobación`) → Error
     Handler sobre el módulo de Claude (registra en tabla `Errores` si
     falla la API).
   - **Escenario 2** (`escenario-2-aprobacion-lead.blueprint.json`):
     Webhook (recibe `leadId` + `decision` desde el link de Slack) → Router
     (Aprobado/Rechazado) → si aprobado: Airtable (get record) → Gmail
     (envío al cliente, con Thread ID) → Airtable (log en `Interacciones`)
     → Airtable (`Estado = Contactado`); si rechazado: Airtable
     (`Estado = Rechazado`).

   Para reconstruirlos: crear un escenario nuevo → menú "..." → Import
   Blueprint → seleccionar cada archivo. Ninguno de los dos incluye API
   Keys reales (Make solo exporta referencias a las conexiones ya
   autenticadas), así que vas a tener que reconectar tus propias cuentas
   de Airtable, Anthropic, Slack y Gmail al importar.
3. Correr el **plan de pruebas** (`docs/plan-de-pruebas.md`) 5 veces y
   guardar las capturas en `docs/evidencias/`.
4. Grabar el video siguiendo `docs/guion-video-demo.md`.

## Checklist de seguridad

- ✅ Filtro anti-loop infinito: dedupe por `Lead ID` / verificación de
  `Estado` antes de reprocesar un registro.
- ✅ Comparaciones numéricas correctas: `Score IA` se castea con
  `parseNumber()` antes de compararlo en el router.
- ✅ Prompt dinámico: usa variables del sistema (`{{Nombre}}`,
  `{{Mensaje Original}}`, `{{Presupuesto}}`, `{{Zona}}`) tomadas de Airtable.
- ✅ Manejo de errores: directiva `Resume` con valor por defecto si falla la
  API de IA, con registro en la tabla `Errores`.
- ✅ API Keys ocultas en el video demo y no incluidas en este repositorio.

## Human-in-the-loop

Para evitar el "efecto metralleta" (contactar automáticamente a un lead sin
supervisión), ningún mensaje llega al cliente final sin que un humano
apruebe la clasificación VIP desde Slack o Email.
