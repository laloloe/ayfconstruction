# SPEC-20261126-bots-eduardo-mcp

| Campo | Valor |
|---|---|
| Estado | BORRADOR |
| Versión | v0.1 |
| Fecha | 2026-11-26 |
| Autor de la intención | Eduardo |
| Nivel de riesgo (OPERACION.md) | SUPUESTO: Nivel 2 — no hay OPERACION.md en el repo; el conector no mueve dinero ni datos de clientes, pero da a Claude un canal para ordenar a bots que sí actúan hacia afuera. |
| Entidad | N.A. (infraestructura personal de Eduardo) |

## 1. Intención original

> Construye un conector MCP remoto llamado "bots-eduardo" para que Claude (app y voz) pueda mandar órdenes en tiempo real a los bots de Grok Bot de Eduardo.
>
> Contexto: cada bot tiene una rutina "Órdenes de Eduardo" con disparador por webhook. Se activa con un POST a su URL ("POST to") con el encabezado Authorization: Bearer <key>. El bot lee el campo "orden" del cuerpo, la ejecuta y reporta en la Bitácora de Notion.
>
> Requisitos:
> 1. Servidor MCP remoto (HTTP), desplegado en Railway como servicio nuevo, con autenticación para que solo Eduardo pueda usarlo desde Claude.
> 2. Las URL y claves de cada bot se guardan como variables de entorno en Railway (por ejemplo BOT_MAX_URL y BOT_MAX_KEY). Nunca en el código ni en el repo. Que agregar un bot nuevo sea solo agregar sus dos variables.
> 3. Herramientas:
>    - listar_bots: devuelve los nombres de los bots configurados.
>    - enviar_orden(bot, orden): hace el POST al webhook del bot con {"orden": "...", "enviado_por": "Claude, asistente de Eduardo", "fecha": "..."} y devuelve si la entrega fue aceptada (HTTP 202) o el error.
> 4. Registro de cada orden enviada (bot, fecha y resultado) en los logs del servicio, sin guardar las claves.
> 5. Al terminar, dale a Eduardo: la URL del conector, los pasos exactos para agregarlo en Claude como conector personalizado y la lista de variables que tiene que llenar en Railway.

## 2. Problema raíz

Para darle una orden a un bot, Eduardo tiene que abrir Grok Bot y operar cada bot a mano → pierde tiempo y no puede delegar en movimiento (manejando, en obra). → Raíz: **tiempo de Eduardo** y latencia entre decidir y ejecutar. El conector ataca eso directamente: una frase a Claude (incluida voz) = orden entregada.

## 3. Resultado observable (criterio de éxito)

- **Métrica:** Eduardo dice en Claude (voz o texto) "manda a <bot>: <orden>", Claude llama `enviar_orden`, recibe HTTP 202 y la orden aparece en la Bitácora de Notion del bot.
- **Valor actual → objetivo:** 0 bots alcanzables desde Claude → 100 % de los bots con sus 2 variables cargadas en Railway.
- **Fecha límite:** SUPUESTO: 2026-11-28 (servicio desplegado + 1 orden real de prueba a un bot).
- **Verificable por:** Eduardo (prueba de voz) + log del servicio en Railway mostrando `bot`, `fecha`, `resultado: 202`.
- **Seguridad verificable:** una llamada al endpoint MCP sin credencial responde 401; las claves de los bots no aparecen en logs ni en el repo (`git grep` limpio).

## 4. Restricciones

**Duras (inviolables):**
- Presupuesto máximo: SUPUESTO: plan actual de Railway (servicio pequeño, < US$5/mes de consumo).
- Tiempo: ver §3.
- Legal / fiscal: N.A.
- Personas: Eduardo (único usuario y único que carga variables).
- Técnicas:
  - URL y clave de cada bot SOLO en variables de Railway (`BOT_<NOMBRE>_URL`, `BOT_<NOMBRE>_KEY`). Nunca en código/repo.
  - Agregar bot = agregar 2 variables y redeploy (Railway redeploya solo al cambiar variables). Cero cambios de código.
  - Logs sin claves (ni la del bot ni la del conector).
  - Claude.ai (web, escritorio, móvil, voz) solo admite conectores personalizados sin auth o con OAuth; no permite encabezados fijos. La auth debe ser compatible con eso.

**Preferencias (negociables):**
- Node.js + SDK oficial de MCP (transporte Streamable HTTP).
- SUPUESTO de auth: OAuth 2.1 mínimo de un solo usuario (registro dinámico de cliente + pantalla de autorización con contraseña que Eduardo define en Railway, `CONNECTOR_PASSWORD`). Alternativa más simple: URL secreta (`/mcp/<token largo>`), menos robusta.
- SUPUESTO de ubicación del código: carpeta `bots-eduardo/` en este repo (rama `claude/mcp-grok-bots-connector-q5jpml`), servicio nuevo en un proyecto Railway nuevo llamado `bots-eduardo` con Root Directory = `bots-eduardo`.

## 5. Lo que ya existe (diagnóstico)

- **Reutilizable:** rutina "Órdenes de Eduardo" en cada bot de Grok Bot (webhook + Bearer, ya reporta en Bitácora de Notion). Cuenta Railway de Eduardo con 4 proyectos (club-las-quintas, valiant-peace, Ferez, awake-simplicity) — ninguno relacionado.
- **Intentos previos y causa de falla:** ninguno conocido.
- **Justificación si se construye de cero:** no existe ningún puente Claude → Grok Bot; el servidor es delgado (2 herramientas) y delega todo el trabajo al webhook existente.

## 6. Criterio de fracaso y escalamiento

- **Parar y replantear si:** tras 3 horas de trabajo Claude no logra conectar el conector (OAuth) desde claude.ai → caer a URL secreta y avisar.
- **Señal temprana de enfoque equivocado:** el webhook de Grok Bot responde algo distinto de 202 con el formato acordado (p. ej. exige otro campo o otro encabezado).
- **Escalar a Eduardo de inmediato si:** cualquier clave aparece en logs o repo; el endpoint MCP responde sin autenticación; un bot ejecuta una orden que no se le mandó.

## 7. Validación

| Qué se valida | Quién (nombre) | Canal | Plazo |
|---|---|---|---|
| "Eduardo: abre Claude, conecta bots-eduardo con tu contraseña y pregunta '¿qué bots tengo?'. ¿Salen todos tus bots?" | Eduardo | WhatsApp / Claude | Día del despliegue |
| "Eduardo: por voz dile a Claude 'manda a Max: confirma que recibes órdenes'. ¿Apareció en la Bitácora de Notion en menos de 2 minutos?" | Eduardo | WhatsApp / Notion | Día del despliegue |
| "Eduardo: en Railway → bots-eduardo → Logs, ¿ves la línea de la orden con bot, fecha y 202, y ninguna clave?" | Eduardo | Railway | Día del despliegue |

## 8. Checkpoints de aprobación

- [ ] Aprobación de este SPEC (método de auth y ubicación del código).
- [ ] Antes de crear el proyecto/servicio en Railway: Eduardo confirma nombre del proyecto.
- [ ] Primera orden real: la manda Eduardo, no Claude.

## 9. Fuera de alcance

- Leer la Bitácora de Notion o devolver el resultado de la orden (solo se confirma la entrega 202).
- Historial persistente de órdenes en base de datos (solo logs de Railway).
- Multiusuario o roles.
- Cambios a las rutinas de Grok Bot.

## Registro de cambios

- v0.1 — 2026-11-26 — Creación.
