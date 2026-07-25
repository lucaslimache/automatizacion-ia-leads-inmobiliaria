# Plan de Pruebas — Test de Estrés (5 ejecuciones)

Ejecutar el escenario en Make (History → Run once / o disparando el webhook
con Postman/cURL) y registrar el resultado de cada corrida en esta tabla.

| # | Escenario | Input (resumen) | Resultado esperado | Verifica |
|---|---|---|---|---|
| 1 | **Camino feliz — Lead VIP** | Nombre, email, mensaje con urgencia y presupuesto alto (ej. LEAD-001) | Score ≥ 80 → notificación Slack → aprobación → WhatsApp con plantilla → Estado `Contactado` | Flujo completo end-to-end |
| 2 | **Camino feliz — Lead Estándar** | Mensaje sin urgencia, sin presupuesto (ej. LEAD-005) | Score < 80 → va a cola de seguimiento normal, no dispara aprobación urgente | Router de clasificación |
| 3 | **Camino infeliz — Datos incompletos** | Falta `nombre` y `mensaje` (ej. LEAD-003) | Filtro 2 corta el flujo → registro en tabla `Errores` con tipo "Validación de Datos" → no se llega a llamar a la IA | Filtro de validación / manejo de datos incompletos |
| 4 | **Camino infeliz — Falla de la API de IA** | Se simula timeout/clave inválida en el módulo Claude | Error Handler (`Resume`) aplica clasificación por defecto, registra en `Errores` (tipo "API IA Timeout") y marca `Estado = Error`, sin romper el escenario | Resiliencia / Error Handling |
| 5 | **Camino infeliz — Rechazo humano** | Lead VIP pero el aprobador rechaza en Slack | `Estado = Rechazado`, no se envía WhatsApp ni Gmail al cliente final | Human-in-the-loop / control humano previo a contacto |

## Checklist de seguridad (a completar tras las pruebas)

- [ ] **Anti-loop infinito**: el filtro del módulo 2/14 evita reprocesar un
      registro cuyo `Estado` ya sea `Contactado` o `Error` (dedupe por
      `Lead ID`).
- [ ] **Comparación de tipos correcta**: `Score IA` se castea con
      `parseNumber()` antes del router (módulo 6), evitando comparar texto
      contra número.
- [ ] **Prompt dinámico**: el prompt del módulo 4 usa variables del sistema
      (`{{3.Nombre}}`, `{{3.Mensaje Original}}`, etc.) tomadas del registro de
      Airtable, no texto fijo.

## Cómo registrar evidencia

Por cada corrida, tomar captura de:
1. El *input* del trigger (payload del webhook).
2. La ejecución completa en el historial de Make (módulos en verde/rojo).
3. El registro resultante en Airtable (columna `Estado` actualizada).

Guardar las capturas en `/docs/evidencias/test-N.png` y referenciarlas en el
README del repositorio.
