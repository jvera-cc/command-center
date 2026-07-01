# Retorna Command Center - Plugin de Gestión de Incidentes v2.8

Plugin de Cowork para el equipo del Command Center de Retorna. Permite crear incidentes de forma rápida y estructurada, escribiendo en la base de datos de Notion e notificando por Slack.

## ✨ Novedades en v2.8

- ✅ **Notificación por canal en vez de DM**: la notificación ya no se envía como DM a José Vera — ahora se publica en el canal **#incidentes-command-center**, visible para todo el equipo

## ✨ Novedades en v2.7

- ✅ **Titular explícito en Slack**: el mensaje ahora abre con `*[emoji] NUEVO INCIDENTE [SEVERIDAD] — IR-XXX*` en negrita, para que se identifique de inmediato. El 🚨 de sirena se reserva solo para P1; P2/P3/P4 usan su emoji de color (🟠/🟡/🟢) para no generar alarma innecesaria.

## 🐛 Fix en v2.6.1

- ✅ **Documento creado en el lugar equivocado**: el SKILL.md no especificaba el parámetro `parent` en el formato exacto que espera `notion-create-pages`, así que el documento de seguimiento se creaba como página privada suelta en el workspace en vez de anidada bajo "Detalles incidentes". Se corrigió especificando el objeto `parent` explícito.

## ✨ Novedades en v2.6

- ✅ **Documento de seguimiento automático**: cada ticket creado genera además una página en Notion (dentro de "Detalles incidentes") con la estructura estándar de seguimiento (Resumen, Timeline, Métricas, Acciones, Próximos pasos, Evidencia, Registro en bitácora), referenciando el IR-XXX
- ✅ **Link cruzado entre tabla y documento**: el link al documento se guarda en el campo "Notas Generales" de la fila del incidente
- ✅ **Aviso de hilo en Slack**: la notificación ahora indica que las actualizaciones y comentarios del incidente se hacen en el hilo del mensaje

## ✨ Novedades en v2.5

- ✅ **Formulario liviano y adaptable**: rediseñado con las variables de tema de Claude (`var(--surface-2)`, `var(--text-primary)`, etc.) en vez de colores fijos, así se ve bien tanto en modo claro como oscuro
- ✅ **Menos tokens al renderizar**: se quitó el selector de fecha personalizado (calendario hecho a mano) a favor de un campo de fecha/hora nativo, y se eliminaron estilos repetidos campo por campo

## ✨ Novedades en v2.4

- ✅ **Proveedores Externos dinámicos**: La lista del campo "Proveedor Externo" ya no está fija en el código; se consulta en vivo desde la DB de Notion, filtrando solo los proveedores con Estado "Activo"

## ✨ Novedades en v2.3

- ✅ **Severidad automática**: Ya no se elige manualmente. Se calcula cruzando Síntoma x Criticidad de la(s) Experiencia(s) Impactada(s)
- ✅ **Leyenda explicativa en Slack**: La notificación incluye por qué se asignó esa criticidad

## ✨ Novedades en v2.2

- ✅ **Plugin enfocado solo en creación**: Se eliminó el skill de actualización de estado; este plugin ahora cubre exclusivamente la creación de incidentes
- ✅ **Soporte para Proveedores Externos**: Cuando el origen es "Externo", muestra una lista de proveedores conocidos (desde DB Proveedores Externos)
- ✅ **Opción "Otro - Especificar"**: Si el proveedor no está en la lista, permite escribir manualmente el nombre
- ✅ **Soporte para App iOS/Android**: Ahora incluye estas opciones en Sistema Afectado

## Características

✅ **Formulario guiado**: Recopila información estructurada del incidente paso a paso en orden lógico
✅ **Integración Notion**: Escribe automáticamente en la DB "CC - Incidentes v2.1"
✅ **Notificación Slack**: Publica alerta en el canal #incidentes-command-center en eventos clave
✅ **ID automático**: Genera IR-001, IR-002, etc. automáticamente

## Cómo Usar

### Crear un Nuevo Incidente

En Cowork, simplemente di:
- "Crear incidente"
- "Crear ticket"
- "Reportar incidente"
- "Nuevo incidente"
- "Crear incident cc"
- "Generar incidente command center"

El plugin te guiará a través de un formulario conversacional para capturar:

1. **Título** - Descripción breve del problema
2. **Fecha y Hora de Inicio** - Cuándo comenzó el incidente en Datadog
3. **Experiencia Impactada** - App, Pay In, PayOut, Kyc, Remesa, B2B
4. **Sistema Afectado** - Componente/servicio afectado (clients-bff, pay-in, pay-out, etc.)
5. **Síntoma** - Lentitud, Intermitencia, Indisponibilidad (la Severidad se calcula automáticamente a partir de este campo, ver sección de Criticidad más abajo)
6. **Origen** - Interno, Externo, o Otro - Especificar
7. **Proveedor Externo** (si Origen=Externo) - Selecciona de la lista o escribe "Otro"
8. **¿Quién Reporta?** - Persona que reporta/crea el incidente
9. **Descripción** - Detalles adicionales

## Cálculo Automático de Criticidad

Desde la v2.3, la **Severidad ya no se selecciona manualmente**. Se calcula cruzando el **Síntoma** con si la(s) **Experiencia(s) Impactada(s)** son críticas o no:

| Síntoma | Experiencia crítica | Experiencia no crítica |
|---|---|---|
| Indisponibilidad | 🔴 P1 Crítico | 🟠 P2 Alto |
| Intermitencia | 🟠 P2 Alto | 🟡 P3 Medio |
| Lentitud | 🟡 P3 Medio | 🟢 P4 Bajo |

**Experiencias críticas actuales:** App, Pay In, PayOut, Kyc, Remesa, B2B (todas). Por ahora no existe ninguna experiencia "no crítica" en la lista — esa columna queda lista para cuando se agregue una.

Si el incidente afecta más de una experiencia, se usa el peor caso: si al menos una es crítica, se calcula con la columna "Experiencia crítica".

Además del valor de Severidad, el plugin genera una **leyenda explicativa** (ej: "La criticidad se clasificó en P3 debido a lentitud en el procesamiento de una experiencia crítica que no afecta el flujo de procesamiento") que se incluye en la notificación de Slack.

## Base de Datos Notion

La DB "CC - Incidentes v2.1" está en el Command Center workspace de Notion.

### Campos Principales

| Campo | Tipo | Descripción |
|-------|------|-------------|
| Título | Texto | Nombre/descripción del incidente |
| ID Incidente | Auto-incremento | IR-001, IR-002, etc. |
| Severidad | Selector | P1 Crítico, P2 Alto, P3 Medio, P4 Bajo |
| Estado | Selector | CREADO, MITIGADO, RESUELTO, CERRADO, CANCELADO |
| Experiencia Impactada | Selector | App, Pay In, PayOut, Kyc, Remesa, B2B |
| Sistema Afectado | Selector | clients-bff, pay-in, pay-out, kyc-onboarding, wallet-provider, core-payments, App iOS, App Android, Otros |
| Síntoma | Selector | Lentitud, Intermitencia, Indisponibilidad |
| Origen | Selector | Interno, Externo, Otro - Especificar |
| Proveedor Externo (Otro) | Texto | Si Origen=Externo pero proveedor no está en lista |
| Descripción | Texto enriquecido | Detalles del problema |
| Persona que Reporta | Persona | Quién reportó/creó el incidente |
| Persona Asignada | Persona | Responsable de resolver (opcional) |
| Fecha Inicio Incidente | Fecha/Hora | Cuándo comenzó en Datadog |
| Fecha Apertura Ticket | Automática | Cuándo se creó el ticket |
| Fecha Reconocimiento | Fecha | Para calcular MTTA (se iguala automáticamente a Fecha Mitigación) |
| Fecha Mitigación | Fecha/Hora | Cuándo se mitiga el impacto |
| Fecha Resolución | Fecha/Hora | Cuándo se resuelve completamente (para MTTR) |
| Fecha Cierre | Fecha/Hora | Cuándo se cierra definitivamente |
| Impacto Clientes | Texto | Cantidad/porcentaje de clientes afectados |
| Impacto Monetario | Número | Pérdida en USD |
| Link Ticket Paso a Prod | URL | Link al ticket/PR de paso a producción |
| Link Conversación Slack | URL | Link a conversación relacionada en Slack |
| Notas Generales | Texto enriquecido | RCA, evidencias, soluciones aplicadas. También incluye, con prefijo `[DOCUMENTO]`, el link al documento de seguimiento del incidente creado en Notion |
| Última Actualización | Automática | Cuándo se editó por última vez |

## DB de Proveedores Externos

La lista de proveedores del formulario **ya no es estática**: desde la v2.4, el plugin consulta en vivo la base de Notion **"Proveedores Externos"** (`collection://4062ba59-b12e-43c2-80d4-8210aafe7247`) cada vez que se abre el formulario de creación, filtrando solo los que tienen `Estado = "Activo"` y agrupándolos por `Tipo` (Pay In, PayOut, KYC, Infraestructura, Servicios).

Esto significa que si el equipo agrega, desactiva o cambia el estado de un proveedor en Notion, el formulario lo refleja automáticamente la próxima vez que se use — no hay que tocar el código del plugin.

Si la consulta a Notion falla (sin conexión, permisos, etc.), el plugin usa una lista de respaldo reducida y avisa al usuario que no pudo refrescar los datos.

## Flujo de Notificación Slack

### Al Crear Incidente

Se publica un mensaje en el canal **#incidentes-command-center** con:

```
*🚨 NUEVO INCIDENTE P1 CRÍTICO — IR-001*

📝 Reportado por: [Persona]
⏰ Inicio: 13 de junio 22:45 (UTC-4)
📌 Errores 500 en endpoint de remesas
💡 La criticidad se clasificó en P1 debido a indisponibilidad total en el procesamiento de una experiencia crítica del negocio.
🗺️ País: Chile
🏢 Sistema: pay-in
💬 Síntoma: Indisponibilidad
👥 Experiencia: Remesa
🌍 Origen: Interno
📋 Usuarios reportan errores al procesar remesas
🔗 Ticket Notion: [link]
📄 Documento del incidente: [link]

💬 Las actualizaciones y comentarios de este incidente se realizarán en el hilo de este mensaje.
```

### No hay notificación para transiciones de estado, ya que este plugin solo cubre la creación de incidentes.

## Requisitos

- Acceso a Cowork con el plugin instalado
- Conexión activa a Notion (DB CC - Incidentes v2.1 y Proveedores Externos)
- Conexión activa a Slack (acceso de publicación en #incidentes-command-center para notificaciones)
- Ser parte del equipo de Retorna

## Zona Horaria

Todas las fechas y horas son **Chile (UTC-4)** automáticamente.

Ejemplos:
- "hoy 14:30" → 13 de junio 14:30 (UTC-4)
- "13 de junio 22:45" → 13 de junio 22:45 (UTC-4)

## Troubleshooting

**¿El incidente no se creó en Notion?**
- Verifica que tienes permisos en la DB CC - Incidentes v2.1
- Revisa que todos los campos requeridos fueron completados
- Confirma conexión a Notion en Cowork

**¿La notificación de Slack no llegó?**
- Confirma que el bot/usuario conectado tiene acceso de publicación en #incidentes-command-center
- Verifica que el bot Cowork tiene permisos para enviar DMs
- Revisa los logs de Cowork si está disponible

**¿No veo el proveedor en la lista?**
- El plugin consulta en vivo la DB Proveedores Externos de Notion y solo muestra los que están marcados como `Activo`
- Si el proveedor existe pero está como `Inactivo`, `En Evaluación` o `Deprecated`, no aparecerá — cambia su Estado en Notion a `Activo`
- Si el proveedor no existe en absoluto, créalo en la DB de Notion, o selecciona "Otro - Especificar" y escribe el nombre manualmente mientras tanto

## Contacto

Para dudas, mejoras o reportar bugs del plugin, contacta al equipo del Command Center de Retorna.

**Versión:** 2.8.0  
**Última actualización:** Junio 2026
