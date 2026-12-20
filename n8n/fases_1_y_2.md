# Agente de pedidos por WhatsApp: Fase 1 y plan de Fase 2

Documento de traspaso. Resume lo hecho en la Fase 1, lo que se investigó y lo que involucra la Fase 2.

## 1. Qué es

Un agente de IA que reemplaza al cajero en el chat de WhatsApp de un restaurante de comida rápida en Colombia: ofrece el menú, arma y modifica el pedido, lo confirma y lo deja registrado para la cocina. Más adelante avisa estados, coordina repartidores y cobra con link.

Decisiones base del negocio:

- **El bot solo responde.** Nunca inicia conversaciones con clientes (sin marketing ni recordatorios).
- **Tres roles en el mismo número:** cliente (habla con la IA), cocina y repartidor (solo mensajes de opciones, sin IA).
- **El domicilio no lo cobra el sistema.** El total es solo productos; el agente pide la dirección y avisa que el domicilio se paga aparte.
- **"Agendar" = armar el pedido para ahora.** No hay reservas ni pedidos programados.
- **Datos del cliente:** nombre, teléfono y dirección. Sin cédula ni NIT.
- **Pagos:** contra entrega o link (el link real llega en la Fase 3).
- **Volumen:** 30 a 150 pedidos al día.

## 2. Arquitectura

```
Cliente WhatsApp
   ⇅
WhatsApp Cloud API (Meta, oficial)
   ⇅ webhook / messages API
Evolution API v2 (integración WHATSAPP-BUSINESS)
   ⇅ webhook / REST
n8n (motor conversacional) ⇄ DeepSeek
   ⇅                      ⇅ REST / JWT M2M
Postgres (memoria)     SYNKORE Core (FastAPI, reglas de negocio) ⇄ Postgres (datos comerciales)
Redis (debounce, locks, dedupe)
```

Principios:

- **n8n orquesta, no decide precios.** Precios, totales, stock y estados salen siempre de SQL. El LLM nunca calcula.
- **El LLM no maneja ids** de cliente, sesión ni pedido; salen del contexto de la sesión.
- **Toda la configuración** (URL de Evolution, instancia, API key, modelo, tiempos, prompt del sistema) va en `$env` o en la tabla `config_negocio`, nunca en los nodos.
- **Modelo:** DeepSeek (`lmChatDeepSeek`), id del modelo en configuración, prompt del sistema estable para aprovechar su caché.

## 3. Fase 1

Se refactorizó el flujo anterior de fotograbados (29 nodos) para comida rápida, partiéndolo en flujos pequeños. El prompt usado con Claude Code está en el proyecto (`prompt_claude_code_fase1_pedidos.md`).

| Flujo | Qué hace |
|---|---|
| `01_ingesta_whatsapp` | Valida el secreto del webhook, filtra eventos, normaliza el mensaje a un formato interno, deduplica e identifica el rol |
| `02_buffer_despacho` | Junta mensajes seguidos con Redis (espera ~4 s de silencio) y toma un lock por cliente |
| `03_conversacion_cliente` | Respuestas fijas sin IA (saludo, horario, menú, estado, medios de pago), bot pausado, y si no aplica, el agente |
| `04_tool_*` | Herramientas del agente: `consultar_menu`, `agregar_item`, `modificar_item`, `quitar_item`, `ver_carrito`, `guardar_datos_entrega`, `confirmar_pedido`, `crear_cobro` (simulado), `consultar_estado`, `pedir_humano` |
| `05_enviar_whatsapp` | Único punto de envío, con 3 reintentos, registro y bloqueo fuera de la ventana de 24 h |
| `99_errores` | Error Workflow global: registra, manda mensaje de respaldo al cliente y alerta al admin |
| `98_backup_github` | Respalda en este repo los workflows con la etiqueta `Comida rapida` (crea, actualiza u omite si no hubo cambios) |

Base de datos nueva en Postgres: catálogo (productos, variantes, opciones, combos, horario), clientes y usuarios internos, sesiones y memoria del chat, carrito y pedido con historial de estados, pagos, configuración y logs. Las transiciones de estado pasan por la función `cambiar_estado_pedido`.

En la Fase 1 cocina y repartidor solo se identifican y se registran; no reciben nada todavía.

**Estado del repo:** por ahora solo está respaldado `05_enviar_whatsapp`. El resto se sube corriendo `98_backup_github` con los workflows etiquetados.

## 4. Investigación: Meta y Evolution API

**Conclusión: no hay que elegir entre Evolution y Meta.** Evolution API v2 se puede conectar a la API oficial de Meta con la integración `WHATSAPP-BUSINESS`.

- **Por qué se bloquean números:** el bloqueo viene de la conexión **Baileys** (simula WhatsApp Web, no es oficial). Con la integración Cloud API el número es oficial y no corre ese riesgo.
- **Recomendación:** dos instancias en Evolution.
  - Producción: `WHATSAPP-BUSINESS` (Cloud API). Requiere token permanente, ID del número y ID de la cuenta de negocio de Meta.
  - Pruebas: Baileys, siempre con un número de prueba, nunca el del restaurante.
- **Ventaja:** los flujos de n8n no cambian. Solo depende del formato interno que produce `01_ingesta_whatsapp`; si algún día se conecta Meta directo, solo cambia ese nodo.
- **Botones y listas:** funcionan bien con Cloud API y fallan a menudo con Baileys. Por eso siempre hay respaldo en texto numerado.
- **Fijar versiones** de Evolution y n8n (sin actualizaciones automáticas).

**Costos y ventana de 24 h (Meta cobra por mensaje desde julio de 2025):**

- Mensajes normales (sin plantilla) dentro de la ventana de 24 h desde el último mensaje del contacto: **gratis**.
- Plantillas de utilidad dentro de la ventana: gratis. Fuera de la ventana: se cobran y la plantilla debe estar aprobada por Meta.
- Fuente: [Pricing on the WhatsApp Business Platform](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing).

## 5. Fase 2: operación (siguiente)

Objetivo: que cocina y repartidor operen el pedido con mensajes de opciones, y que el cliente reciba los avisos de estado.

| Flujo | Qué hace |
|---|---|
| `07_operacion_staff` | Recibe las respuestas de cocina y repartidor (botón o número) y cambia el estado del pedido con validación |
| `08_avisos_estado` | Ante cada cambio de estado: comanda a cocina, asignación y aviso al repartidor, aviso al cliente. Una sola vez por estado |

Ejemplos de mensajes:

- Cocina: "Pedido #34 listo? Sí / No".
- Repartidor: "Pedido #34: Entregado / No encuentro al cliente".

Estados: `confirmado` → `en_preparacion` → `listo` → `en_camino` → `entregado`, más `cancelado` y `cliente_no_encontrado`. Solo cocina y repartidor mueven estos estados.

**Cambios que trae la investigación:**

1. **Ventana de 24 h del staff.** Con Cloud API, avisarle a cocina o al repartidor es un mensaje que inicia el negocio. Si no han escrito en 24 h, requiere plantilla aprobada (con costo). Propuesta: cada persona escribe "inicio turno" al llegar para abrir su ventana, y se aprueba una plantilla de utilidad como respaldo.
2. **Botones reales.** Probar botones y listas en la instancia oficial antes de depender de ellos; mantener el texto numerado de respaldo.
3. **Avisos al cliente.** Solo dentro de la ventana de 24 h, que normalmente sigue abierta porque el cliente acaba de pedir.
4. **SYNKORE Core.** Definir qué reglas de negocio (estados, pedidos, menú) pasan a vivir en FastAPI y cuáles siguen en las funciones SQL de n8n, y la autenticación JWT M2M entre ambos.

**Por hacer antes de arrancar:**

- Crear la app y el número en Meta Business y la instancia `WHATSAPP-BUSINESS` en Evolution.
- Registrar los teléfonos de cocina y repartidores en `usuario_interno`.
- Subir al repo todos los workflows de la Fase 1 con `98_backup_github`.

## 6. Fases siguientes

- **Fase 3, pagos:** link real con Nequi (push + webhook) o un proveedor Bre-B con QR/link y webhook. Requiere habilitación de comercio; mientras tanto se usa el cobro `simulado`.
- **Fase 4, robustez:** tareas programadas, 100 conversaciones de prueba, meta de 40 % menos costo por pedido y tablero.
