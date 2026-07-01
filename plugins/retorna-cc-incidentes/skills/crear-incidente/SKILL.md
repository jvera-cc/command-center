---
name: crear-incidente-command-center
description: >
  Trigger phrases: "crear incidente", "crear ticket", "reportar incidente", "nuevo incidente", "crear incident cc", "generar incidente command center". 
  This skill renders an interactive visual form in Cowork for creating a new incident in Retorna's Command Center Notion database.
  After the user fills and submits the form, creates the incident in Notion and posts a notification to the #incidentes-command-center Slack channel.
  When origin is "Externo", shows a list of known providers with an option to specify manually if not in the list.
---

# Crear Incidente - Command Center

## Instrucción Principal

**NO hagas preguntas conversacionales.** Cuando el usuario active este skill:

1. Primero, en silencio, consulta los proveedores externos activos en Notion (ver "Paso 0" abajo) y construye los `<optgroup>` del campo Proveedor Externo con esos datos.
2. Inmediatamente después, renderiza el formulario visual usando `visualize:show_widget` con el código HTML de abajo, sustituyendo el marcador `<!-- OPTGROUPS_PROVEEDORES_DINAMICO -->` por los `<optgroup>` que generaste en el paso 1.

No le muestres al usuario el resultado de la consulta a Notion ni le anuncies que la estás haciendo — el formulario debe sentirse instantáneo.

## Paso 0: Obtener Proveedores Externos activos desde Notion

Antes de renderizar el formulario, ejecuta esta consulta (usa `notion-query-data-sources`, modo SQL):

```sql
SELECT "Nombre", "Tipo"
FROM "collection://4062ba59-b12e-43c2-80d4-8210aafe7247"
WHERE "Estado" = 'Activo'
ORDER BY "Tipo", "Nombre"
```

- `data_source_urls`: `["collection://4062ba59-b12e-43c2-80d4-8210aafe7247"]`
- Esta es la base **"Proveedores Externos"** del workspace de Notion del Command Center.
- Solo incluye proveedores con `Estado = "Activo"`. Ignora `Inactivo`, `En Evaluación` y `Deprecated`.

Con el resultado, agrupa los nombres por `Tipo` y construye un `<optgroup>` por cada valor de `Tipo` que tenga al menos un proveedor activo, en este orden: **Pay In, PayOut, KYC, Infraestructura, Servicios**. Dentro de cada optgroup, una `<option>` por proveedor (orden alfabético).

Ejemplo de salida esperada (con datos de ejemplo, los reales saldrán de la consulta):
```html
<optgroup label="Pay In"><option>Khipu</option><option>Transbank</option></optgroup>
<optgroup label="PayOut"><option>Banco Plaza</option><option>N58</option></optgroup>
<optgroup label="KYC"><option>Metamap</option></optgroup>
<optgroup label="Infraestructura"><option>AWS</option><option>Cloudflare</option></optgroup>
<optgroup label="Servicios"><option>Twilio</option></optgroup>
```

Si la consulta a Notion falla por cualquier razón (sin conexión, permisos, etc.), usa como respaldo esta lista estática y avísale al usuario al final que no se pudo refrescar la lista desde Notion:

```html
<optgroup label="Pay In"><option>Khipu</option><option>Transbank</option><option>Depasify</option><option>Transfero</option><option>PIX Brasil</option><option>CBPay</option></optgroup>
<optgroup label="PayOut"><option>Banco Plaza</option><option>Banco Activo</option><option>N58</option><option>Coincentral</option><option>Ligo</option><option>Yape</option><option>Nequi</option><option>Cobre</option><option>Kontigo</option><option>Transfiya</option><option>MINKA</option></optgroup>
<optgroup label="KYC"><option>Metamap</option></optgroup>
<optgroup label="Infraestructura"><option>AWS</option><option>Cloudflare</option><option>Redis</option><option>OpenTelemetry</option></optgroup>
<optgroup label="Servicios"><option>Twilio</option><option>Datadog</option></optgroup>
```

## Código HTML del Formulario

Renderiza exactamente este formulario con `visualize:show_widget`. Usa siempre las variables CSS del host (`var(--surface-2)`, `var(--text-primary)`, etc.) en vez de colores fijos, para que se vea bien tanto en modo claro como oscuro, y mantén el HTML lo más liviano posible (sin bloques `<style>` extensos, sin estilos repetidos campo por campo: los controles de formulario ya vienen con estilo base):

```html
<h2 class="sr-only">Formulario para crear un incidente del Command Center de Retorna</h2>
<div style="background:var(--surface-2);border:0.5px solid var(--border);border-radius:12px;padding:1.25rem;display:flex;flex-direction:column;gap:1rem;max-width:680px;margin:0 auto">

  <div>
    <p style="font-size:16px;font-weight:500;color:var(--text-primary);margin:0">Crear incidente</p>
    <p style="font-size:13px;color:var(--text-secondary);margin:2px 0 0">Command Center · Retorna</p>
  </div>

  <div>
    <label style="font-size:13px;font-weight:500;color:var(--text-secondary)">Título *</label>
    <input id="f_titulo" type="text" placeholder="Ej: Errores 500 en endpoint de remesas" style="width:100%">
  </div>

  <div>
    <label style="font-size:13px;font-weight:500;color:var(--text-secondary)">Fecha y hora de inicio *</label>
    <input id="f_fecha" type="datetime-local" style="width:100%">
  </div>

  <div>
    <label style="font-size:13px;font-weight:500;color:var(--text-secondary)">Síntoma * <span style="font-weight:400;color:var(--text-muted)">(la severidad se calcula automáticamente)</span></label>
    <select id="f_sintoma" style="width:100%">
      <option value="">Seleccionar...</option>
      <option value="Lentitud">Lentitud</option>
      <option value="Intermitencia">Intermitencia</option>
      <option value="Indisponibilidad">Indisponibilidad</option>
    </select>
  </div>

  <div>
    <label style="font-size:13px;font-weight:500;color:var(--text-secondary)">Experiencia impactada * <span style="font-weight:400;color:var(--text-muted)">(puede ser más de una)</span></label>
    <div style="display:grid;grid-template-columns:repeat(3,1fr);gap:8px;margin-top:6px" id="experiencias">
      <label style="display:flex;align-items:center;gap:6px;padding:8px 10px;border:0.5px solid var(--border);border-radius:var(--radius);font-size:13px;color:var(--text-primary)"><input type="checkbox" value="App"> App</label>
      <label style="display:flex;align-items:center;gap:6px;padding:8px 10px;border:0.5px solid var(--border);border-radius:var(--radius);font-size:13px;color:var(--text-primary)"><input type="checkbox" value="Pay In"> Pay In</label>
      <label style="display:flex;align-items:center;gap:6px;padding:8px 10px;border:0.5px solid var(--border);border-radius:var(--radius);font-size:13px;color:var(--text-primary)"><input type="checkbox" value="PayOut"> PayOut</label>
      <label style="display:flex;align-items:center;gap:6px;padding:8px 10px;border:0.5px solid var(--border);border-radius:var(--radius);font-size:13px;color:var(--text-primary)"><input type="checkbox" value="Kyc"> Kyc</label>
      <label style="display:flex;align-items:center;gap:6px;padding:8px 10px;border:0.5px solid var(--border);border-radius:var(--radius);font-size:13px;color:var(--text-primary)"><input type="checkbox" value="Remesa"> Remesa</label>
      <label style="display:flex;align-items:center;gap:6px;padding:8px 10px;border:0.5px solid var(--border);border-radius:var(--radius);font-size:13px;color:var(--text-primary)"><input type="checkbox" value="B2B"> B2B</label>
    </div>
  </div>

  <div style="display:grid;grid-template-columns:1fr 1fr;gap:12px">
    <div>
      <label style="font-size:13px;font-weight:500;color:var(--text-secondary)">Sistema afectado *</label>
      <select id="f_sistema" style="width:100%">
        <option value="">Seleccionar...</option>
        <option>clients-bff</option>
        <option>pay-in</option>
        <option>pay-out</option>
        <option>kyc-onboarding</option>
        <option>wallet-provider</option>
        <option>core-payments</option>
        <option>App iOS</option>
        <option>App Android</option>
        <option>Otros</option>
      </select>
    </div>
    <div>
      <label style="font-size:13px;font-weight:500;color:var(--text-secondary)">Origen *</label>
      <select id="f_origen" onchange="toggleProveedor(this.value)" style="width:100%">
        <option value="">Seleccionar...</option>
        <option value="Interno">Interno</option>
        <option value="Externo">Externo</option>
      </select>
    </div>
  </div>

  <div>
    <label style="font-size:13px;font-weight:500;color:var(--text-secondary)">País afectado *</label>
    <select id="f_pais" style="width:100%">
      <option value="">Seleccionar país...</option>
      <option value="Todos">Todos</option>
      <optgroup label="América del Sur">
        <option>Brasil</option><option>Chile</option><option>Colombia</option><option>Perú</option><option>Venezuela</option><option>Argentina</option>
      </optgroup>
      <optgroup label="Unión Europea">
        <option>Unión Europea</option><option>España</option><option>Italia</option><option>Francia</option><option>Alemania</option><option>Portugal</option><option>Países Bajos</option><option>Bélgica</option><option>Austria</option><option>Bulgaria</option><option>Chipre</option><option>Croacia</option><option>Dinamarca</option><option>Eslovaquia</option><option>Eslovenia</option><option>Estonia</option><option>Finlandia</option><option>Grecia</option><option>Hungría</option><option>Irlanda</option><option>Letonia</option><option>Lituania</option><option>Luxemburgo</option><option>Malta</option><option>Polonia</option><option>República Checa</option><option>Rumania</option><option>Suecia</option>
      </optgroup>
      <optgroup label="Otros">
        <option>Estados Unidos</option>
      </optgroup>
    </select>
  </div>

  <div id="bloque_proveedor" style="display:none">
    <label style="font-size:13px;font-weight:500;color:var(--text-secondary)">Proveedor externo *</label>
    <select id="f_proveedor" onchange="toggleOtroProveedor(this.value)" style="width:100%">
      <option value="">Seleccionar proveedor...</option>
      <!-- OPTGROUPS_PROVEEDORES_DINAMICO -->
      <option value="__otro__">Otro - especificar</option>
    </select>
    <input id="f_proveedor_otro" type="text" placeholder="Nombre del proveedor" style="display:none;width:100%;margin-top:8px">
  </div>

  <div>
    <label style="font-size:13px;font-weight:500;color:var(--text-secondary)">Quién reporta *</label>
    <select id="f_reporta" style="width:100%">
      <option value="">Seleccionar...</option>
      <option>Sofía González</option>
      <option>Daviana Perez</option>
      <option>José Manuel Peña</option>
      <option>José Vera</option>
    </select>
  </div>

  <div>
    <label style="font-size:13px;font-weight:500;color:var(--text-secondary)">Descripción *</label>
    <textarea id="f_descripcion" placeholder="Describe brevemente el incidente..." style="width:100%;min-height:90px"></textarea>
  </div>

  <div id="f_error" style="display:none;background:var(--bg-danger);border:0.5px solid var(--border-danger);color:var(--text-danger);padding:10px 12px;border-radius:var(--radius);font-size:13px"></div>

  <div style="display:flex;gap:10px;margin-top:4px">
    <button onclick="cancelar()" style="flex:1">Cancelar</button>
    <button onclick="enviar()" style="flex:2;background:var(--fill-primary);color:var(--on-primary);border:none">Crear incidente</button>
  </div>
</div>

<script>
function toggleProveedor(v) {
  document.getElementById('bloque_proveedor').style.display = v === 'Externo' ? 'block' : 'none';
}
function toggleOtroProveedor(v) {
  document.getElementById('f_proveedor_otro').style.display = v === '__otro__' ? 'block' : 'none';
}
function cancelar() { sendPrompt('Cancelar formulario de incidente'); }
function enviar() {
  const titulo = document.getElementById('f_titulo').value.trim();
  const fecha = document.getElementById('f_fecha').value;
  const sintoma = document.getElementById('f_sintoma').value;
  const sistema = document.getElementById('f_sistema').value;
  const origen = document.getElementById('f_origen').value;
  const pais = document.getElementById('f_pais').value;
  const reporta = document.getElementById('f_reporta').value;
  const descripcion = document.getElementById('f_descripcion').value.trim();
  const experiencias = [...document.querySelectorAll('#experiencias input:checked')].map(x => x.value);
  let proveedor = '';
  if (origen === 'Externo') {
    const sel = document.getElementById('f_proveedor').value;
    proveedor = sel === '__otro__' ? document.getElementById('f_proveedor_otro').value.trim() : sel;
  }
  const errores = [];
  if (!titulo) errores.push('Título');
  if (!fecha) errores.push('Fecha y hora');
  if (!sintoma) errores.push('Síntoma');
  if (!experiencias.length) errores.push('Experiencia Impactada');
  if (!sistema) errores.push('Sistema Afectado');
  if (!origen) errores.push('Origen');
  if (!pais) errores.push('País Afectado');
  if (origen === 'Externo' && !proveedor) errores.push('Proveedor Externo');
  if (!reporta) errores.push('Quién Reporta');
  if (!descripcion) errores.push('Descripción');
  const errDiv = document.getElementById('f_error');
  if (errores.length) {
    errDiv.style.display = 'block';
    errDiv.textContent = 'Faltan campos obligatorios: ' + errores.join(', ');
    return;
  }
  errDiv.style.display = 'none';
  const datos = {titulo,fecha,sintoma,experiencias,sistema,origen,pais,proveedor,reporta,descripcion};
  sendPrompt('CREAR_INCIDENTE: ' + JSON.stringify(datos));
}
</script>
```

## Procesar la Creación (cuando recibes CREAR_INCIDENTE)

Cuando el usuario envíe un mensaje que empieza con `CREAR_INCIDENTE:`, extrae el JSON y:

### 1. Calcular la Severidad automáticamente

La severidad **ya no se pide en el formulario**: se calcula cruzando el **Síntoma** con si la incidencia afecta alguna **Experiencia Crítica**.

**Experiencias consideradas críticas (todas, por ahora):** App, Pay In, PayOut, Kyc, Remesa, B2B.
No hay actualmente ninguna experiencia "no crítica" en la lista — esa columna queda lista para el día que se agregue una experiencia que no lo sea.

**Regla:** si el array `experiencias` del JSON contiene una o más experiencias críticas, usa la columna "Experiencia crítica". (Con la lista actual, esto siempre será cierto.)

| Síntoma | Experiencia crítica | Experiencia no crítica |
|---|---|---|
| Indisponibilidad | 🔴 P1 Crítico | 🟠 P2 Alto |
| Intermitencia | 🟠 P2 Alto | 🟡 P3 Medio |
| Lentitud | 🟡 P3 Medio | 🟢 P4 Bajo |

### 2. Generar la leyenda explicativa

Junto con la severidad, genera una leyenda corta que explique por qué se clasificó así, usando este criterio (adapta el texto, no hace falta copiarlo literal, pero mantén la misma idea):

| Resultado | Leyenda |
|---|---|
| P1 (Indisponibilidad + crítica) | La criticidad se clasificó en P1 debido a indisponibilidad total en el procesamiento de una experiencia crítica del negocio. |
| P2 (Intermitencia + crítica) | La criticidad se clasificó en P2 debido a intermitencia en el procesamiento de una experiencia crítica del negocio. |
| P3 (Lentitud + crítica) | La criticidad se clasificó en P3 debido a lentitud en el procesamiento de una experiencia crítica que no afecta el flujo de procesamiento. |
| P2 (Indisponibilidad + no crítica) | La criticidad se clasificó en P2 debido a indisponibilidad en el procesamiento de una experiencia no crítica del negocio. |
| P3 (Intermitencia + no crítica) | La criticidad se clasificó en P3 debido a intermitencia en el procesamiento de una experiencia no crítica del negocio. |
| P4 (Lentitud + no crítica) | La criticidad se clasificó en P4 debido a lentitud en el procesamiento de una experiencia no crítica del negocio. |

### 3. Crear en Notion
Crea un page en la DB **CC - Incidentes v3** (data source: `collection://f95cb8d9-9a4b-4332-9fe5-42bea87b11ff`) con:

| Campo | Propiedad Notion |
|---|---|
| titulo | Título |
| fecha | Fecha Inicio Incidente (datetime) |
| severidad (calculada en el paso 1) | Severidad (SELECT) |
| experiencias | Experiencia Impactada (MULTI_SELECT) |
| sistema | Sistema Afectado (SELECT) |
| sintoma | Síntoma (SELECT) |
| origen | Origen (SELECT) |
| pais | País (SELECT) |
| proveedor (si Externo) | Proveedor Externo (Otro) |
| reporta | Persona que Reporta (PEOPLE) |
| descripcion | Descripción |
| — | Estado = "CREADO" |

**IMPORTANTE:** La propiedad **ID Incidente** se genera automáticamente en Notion. Debes obtenerla del response de la página creada.

### 4. Obtener el ID Incidente de Notion
Después de crear la página en Notion:
- Usa `notion-fetch` para obtener la página creada
- Extrae la propiedad `ID Incidente` del response
- Formatea el IR: `IR-{ID Incidente}` (ejemplo: IR-038)

### 5. Crear el documento del incidente en Notion

Cada ticket debe tener asociado un documento de seguimiento, creado como página hija de **"Detalles incidentes"** (`page_id: 3d9f695d2d6d42b2a3e13626039b295e`, dentro de "🧭 Gestión de incidentes Command Center" → "Command Center").

**IMPORTANTE:** al llamar a `notion-create-pages`, pasa el parámetro `parent` explícitamente así (si lo omites, la página se crea suelta al nivel del workspace en vez de anidada donde corresponde):

```json
{
  "parent": {"type": "page_id", "page_id": "3d9f695d2d6d42b2a3e13626039b295e"},
  "pages": [ ... ]
}
```

**Título de la página:** `📑 {fecha corta YYYY-MM-DD} — {título corto del incidente} 🔵 Creado`

**Contenido** (usa `notion-create-pages` con este markdown, reemplazando los valores entre `[ ]`):

```
> 🔵 ESTADO ACTUAL: CREADO — Incidente recién reportado, en investigación.

---
**1. Resumen del Incidente**
- Servicio Afectado: [sistema]
- Componente Crítico: Por determinar
- Causa Raíz: Por determinar
- Estado: CREADO
- Severidad: [severidad calculada] — [leyenda de criticidad]
- Ticket Apertura Bitácora: [fecha en Chile UTC-4]
- Fecha Resolución: Pendiente
- Duración Total: Pendiente

---
**2. Línea de Tiempo (Timeline)**
- [hora] [emoji severidad] [Detección — [reporta]] Reportado en #status-operación. [descripcion]. País: [pais]. Experiencia: [experiencias].

---
**3. Evolución de Métricas e Impacto Operativo**
Pendiente de completar conforme avance el incidente.

---
**4. Acciones Realizadas**
Pendiente.

---
**5. Próximos Pasos / Acciones Pendientes**
- ⏳ Investigar causa raíz.
- ⏳ Actualizar estado cuando se mitigue o resuelva.

---
**6. Evidencia Gráfica**
Pendiente.

---
**7. Registro en Bitácora CC - Incidentes v3**
📋 Ticket [IR-XXX] abierto el [fecha en Chile UTC-4] en la base de datos de incidentes del Command Center.
🔗 Ver registro en CC - Incidentes v3 → [link a la fila creada en el paso 3]
```

Guarda la URL de la página recién creada (la necesitas para el paso 6 y 7).

### 6. Guardar el link del documento en la fila de Notion

Actualiza la fila del incidente creada en el paso 3: agrega al campo **Notas Generales** una línea con el link al documento, con el prefijo `[DOCUMENTO]`, por ejemplo:

```
[DOCUMENTO] Documento de seguimiento: [link a la página creada en el paso 5]
```

Si "Notas Generales" ya tiene contenido (no debería en una fila recién creada, pero por seguridad), agrega esta línea al final en vez de sobreescribir.

### 7. Notificar en el canal #incidentes-command-center
Publica en el canal **#incidentes-command-center** (`channel_id: C0B7N7K7C21`) un mensaje con un titular claro al inicio, el ID Incidente, la severidad calculada, la leyenda y el link al documento.

**Emoji del titular según severidad** (el 🚨 de sirena es exclusivo de P1, para no generar alarma innecesaria en el resto):

| Severidad | Emoji del titular |
|---|---|
| P1 Crítico | 🚨 |
| P2 Alto | 🟠 |
| P3 Medio | 🟡 |
| P4 Bajo | 🟢 |

```
*[emoji del titular] NUEVO INCIDENTE [SEVERIDAD EN MAYÚSCULAS] — IR-XXX*

📝 Reportado por: [reporta]
⏰ Inicio: [fecha en Chile UTC-4]
📌 [titulo]
💡 [leyenda de criticidad]
🗺️ País: [pais]
🏢 Sistema: [sistema]
💬 Síntoma: [sintoma]
👥 Experiencia: [experiencias]
🌍 Origen: [origen][+ proveedor si aplica]
📋 [descripcion]
🔗 Ticket Notion: [link a la fila creada en el paso 3]
📄 Documento del incidente: [link a la página creada en el paso 5]

💬 Las actualizaciones y comentarios de este incidente se realizarán en el hilo de este mensaje.
```

### 8. Confirmar al usuario
Muestra mensaje de éxito con el IR-XXX obtenido de Notion, la severidad calculada, el link a la fila de Notion y el link al documento del incidente.
