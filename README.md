# Práctica 2 – Plataforma de monitorización y gestión de incidencias con n8n

Plataforma modular de operaciones para **UCJC Cloud Ops** implementada en **n8n**. Supervisa periódicamente el estado y la latencia de 6 servicios, registra métricas y resultados en Google Sheets, envía alertas por correo electrónico únicamente ante cambios de estado o incidencias críticas, expone una API REST autenticada para el alta de incidencias, genera un informe diario en HTML + CSV y centraliza los fallos inesperados en un manejador global de errores.

---

## 1. Descripción general y arquitectura

La solución se divide en **5 workflows independientes y conectados** que comparten estado persistente mediante el libro de Google Sheets `n8n_practica2` (hojas `checks` e `incidencias`) y reutilizan un único sub-workflow notificador (`02-notificador`):

- **`01-monitor-salud`**: cada 5 minutos comprueba 6 servicios (`api-posts`, `api-chuck`, `api-lenta`, `api-503`, `api-404` y `dominio-roto`), mide latencia, clasifica cada servicio (`OK`, `DEGRADADO` o `CAÍDO`), guarda los resultados en `checks` y envía los 6 estados a `02-notificador`.
- **`02-notificador`**: sub-workflow reutilizable invocado por `01-monitor-salud` y `03-api-incidencias`. Usa `$getWorkflowStaticData('global')` para recordar el último estado de cada servicio y evitar notificaciones repetidas (anti-spam), enviando correos HTML solo ante cambios de estado, primera detección no-`OK` o incidencias críticas.
- **`03-api-incidencias`**: expone `POST /webhook/incidencias` con autenticación por cabecera (`X-API-Key`), valida todos los campos del JSON a la vez (`400`), enriquece el responsable consultando JSONPlaceholder (`422` si no existe), calcula el SLA según severidad, persiste en `incidencias`, avisa a `02-notificador` de forma asíncrona si la severidad es `critica` y responde `201`.
- **`04-informe-diario`**: cada día a las 08:00 lee las últimas 24 horas de `checks` e `incidencias`, calcula disponibilidad, latencia media, percentil 95 (`p95`), estado global y resumen de incidencias, y envía un correo HTML con un archivo `informe_AAAA-MM-DD.csv` adjunto (soportando la opción de "sin datos").
- **`05-manejador-errores`**: captura cualquier fallo inesperado en los workflows `01`, `02`, `03` y `04` mediante `Error Trigger` y envía una alerta por correo con el contexto del error, sin invocar ni a `02-notificador` ni a Google Sheets para evitar bucles.

### Diagrama de arquitectura

```mermaid
flowchart LR
    subgraph W01["01-monitor-salud (cada 5 min)"]
        T1["Schedule / Manual Trigger"] --> CFG["Config (6 servicios, umbral y timeout)"]
        CFG --> LOOP["Loop + Medición + HTTP Request"]
        LOOP --> SW1["Clasificación (CAÍDO / DEGRADADO / OK)"]
    end

    subgraph W03["03-api-incidencias (POST /incidencias)"]
        WH["Webhook (Header Auth)"] --> VAL["Validación (400)"]
        VAL --> ENR["Enriquecimiento JSONPlaceholder (422)"]
        ENR --> SLA["Cálculo SLA + Registro (201)"]
    end

    subgraph GS["Google Sheets: n8n_practica2"]
        SH1[("Hoja: checks")]
        SH2[("Hoja: incidencias")]
    end

    subgraph W02["02-notificador (Sub-workflow)"]
        N1["Execute Workflow Trigger"] --> SD["Static Data (Detectar cambio)"]
        SD --> SW2["Switch ([CRÍTICO] / [AVISO] / [RECUPERADO])"]
        SW2 --> MAIL2["Envío Email (SMTP)"]
    end

    subgraph W04["04-informe-diario (08:00)"]
        T4["Schedule / Manual Trigger"] --> READ["Lectura checks e incidencias"]
        READ --> CALC["Métricas 24 h + p95 + HTML + CSV"]
        CALC --> MAIL4["Envío Email + informe_AAAA-MM-DD.csv"]
    end

    subgraph W05["05-manejador-errores"]
        ET["Error Trigger"] --> CTX["Contexto + HTML"] --> MAIL5["Enviar alerta [ERROR n8n]"]
    end

    SW1 -->|"Append Row"| SH1
    SW1 -->|"6 resultados"| N1
    SLA -->|"Append Row"| SH2
    SLA -->|"Si severidad = critica (async)"| N1
    SH1 -->|"Get Row(s)"| READ
    SH2 -->|"Get Row(s)"| READ
    W01 -.->|"Error Workflow"| ET
    W02 -.->|"Error Workflow"| ET
    W03 -.->|"Error Workflow"| ET
    W04 -.->|"Error Workflow"| ET
```

### Estructura del repositorio

```text
.
├── docker-compose.yml
├── pruebas.md
├── README.md
└── evidencias/
    └── T1-1.png ... T12-2.png
└── workflows/
    ├── 01-monitor-salud.json
    ├── 02-notificador.json
    ├── 03-api-incidencias.json
    ├── 04-informe-diario.json
    └── 05-manejador-errores.json
```

---

## 2. Descripción de workflows y nodos

### Workflow `01-monitor-salud` ([01-monitor-salud.json](workflows/01-monitor-salud.json))

| Nodo | Tipo | Función |
| :--- | :--- | :--- |
| `Cada 5 minutos` | Schedule Trigger | Dispara automáticamente la comprobación periódica cada 5 minutos. |
| `Ejecución manual` | Manual Trigger | Permite lanzar comprobaciones manuales durante las pruebas. |
| `Config` | Code | Fuente única de configuración: genera un ítem por cada uno de los 6 servicios con `umbral_ms = 1500` y `timeout_ms = 5000`. |
| `Iteración de servicios` | Split In Batches | Recorre los 6 servicios en lotes de 1 y acumula los resultados al finalizar el bucle. |
| `Marcar t0` | Set | Registra el instante inicial `t0 = {{ $now.toMillis() }}` antes de la petición HTTP. |
| `Comprobar servicio` | HTTP Request | Realiza la petición con `timeout_ms` desde `Config`, 3 reintentos (`1000 ms`), `Never Error`, `Full Response` y `Continue (using error output)`. |
| `Unir éxito y error` | Merge | Reúne las salidas de éxito y de error de red en un único flujo. |
| `Normalizar resultado` | Set | Estandariza `servicio`, `url`, `http_status`, `latencia_ms` (`$now.toMillis() - t0`) y `error`. |
| `Clasificar estado` | Switch | Clasifica en `CAÍDO` (error de red o `http_status >= 400`), `DEGRADADO` (`200..399` y latencia > umbral) o `OK` (fallback). |
| `Estado CAÍDO` / `Estado DEGRADADO` / `Estado OK` | Set | Asignan el campo `estado` (`CAÍDO`, `DEGRADADO` u `OK`) manteniendo los datos del servicio. |
| `Guardar en checks` | Google Sheets | Inserta una fila en la hoja `checks` con marca temporal ISO 8601 y métricas del chequeo. |
| `Normalizar campos` | Set | Normaliza los campos que se reciben del loop para facilitar su uso en el notificador (Execute Workflow) `02-notificador`. |
| `Notificador` | Execute Workflow | Al acabar el bucle, envía los 6 resultados con `tipo = "estado"` al sub-workflow `02-notificador`. |
| `Conteo avisos` | Code | Cuenta cuántos ítems devolvieron `notificado === true` y lo registra en el log con `console.log`. |

### Workflow `02-notificador` ([02-notificador.json](workflows/02-notificador.json))

| Nodo | Tipo | Función |
| :--- | :--- | :--- |
| `Entrada del notificador` | Execute Workflow Trigger | Define el contrato de entrada: `tipo`, `clave`, `estado` y `detalle`. |
| `Detectar Cambio` | Code | Consulta y actualiza `$getWorkflowStaticData('global')`: notifica siempre si `tipo = "incidencia"`, si cambia el estado respecto al guardado o si es la primera detección y no es `OK`. |
| `¿Debe Notificar?` | If | Bifurca según el booleano `notificar` para evitar envíos redundantes. |
| `Tipo de Aviso` | Switch | Separa los tres casos de aviso: `CAÍDO`, `DEGRADADO` y `OK` (recuperación). |
| `Mensaje HTML` | Code | Construye el asunto (`[CRÍTICO]`, `[AVISO]` o `[RECUPERADO]`) y la tabla HTML con servicio/incidencia, estado anterior, estado nuevo, detalle y fecha. |
| `Envío Email` | Email Send | Envía el correo usando la credencial SMTP configurada en n8n. |
| `Respuesta Notificado` | Set | Devuelve `{ notificado: true, motivo }` tras enviar el correo. |
| `Respuesta No Notificado` | Set | Devuelve `{ notificado: false, motivo }` cuando no hubo cambio notificable. |
| `Respuesta al Llamador` | Merge | Unifica las respuestas de ambas ramas para devolverlas al workflow llamador. |

### Workflow `03-api-incidencias` ([03-api-incidencias.json](workflows/03-api-incidencias.json))

| Nodo | Tipo | Función |
| :--- | :--- | :--- |
| `Recibir incidencia` | Webhook | Expone `POST /webhook/incidencias` protegido con Header Auth (`X-API-Key`) y respuesta delegada a nodos `Respond to Webhook`. |
| `Validar entrada` | Code | Valida simultáneamente `servicio`, `severidad`, `descripcion` (>= 10 caracteres) y `reportado_por` (entero 1..10), devolviendo todos los errores encontrados. |
| `¿Datos válidos?` | If | Comprueba si la lista `errores` está vacía. |
| `Responder 400` | Respond to Webhook | Responde HTTP `400` con `{ ok: false, errores: [...] }` si hay fallos de validación. |
| `Obtener usuario` | HTTP Request | Consulta `GET https://jsonplaceholder.typicode.com/users/{reportado_por}` con `Continue (using error output)`. |
| `Responder 422` | Respond to Webhook | Responde HTTP `422` indicando que el usuario `reportado_por` no existe. |
| `SLA por severidad` | Switch | Enruta según severidad (`critica`, `alta`, `media`, `baja`). |
| `SLA 4 h` / `SLA 8 h` / `SLA 24 h` / `SLA 72 h` | Set | Asignan `sla_horas` (`4`, `8`, `24` o `72`). |
| `Unir SLA` | Merge | Reagrupa las 4 ramas de severidad mediante `Append`. |
| `Construir incidencia` | Code | Genera `id` (`INC-yyyyMMdd-HHmmss-NNN`), `creada` y `vence` en formato ISO 8601, `responsable`, `email` y `estado = "ABIERTA"`. |
| `Guardar en incidencias` | Google Sheets | Inserta la incidencia completa en la hoja `incidencias`. |
| `¿Es crítica?` | If | Comprueba si `severidad === "critica"`. |
| `Normalizar campos` | Set | Normaliza los campos de la incidencia para facilitar su uso en el notificador (Execute Workflow) `02-notificador`. |
| `Avisar notificador` | Execute Workflow | Invoca `02-notificador` con `tipo = "incidencia"` y `Wait for Sub-Workflow Completion` desactivado para no bloquear la respuesta HTTP. |
| `Responder 201` | Respond to Webhook | Devuelve HTTP `201` con `{ ok: true, id, vence, responsable }`. |

### Workflow `04-informe-diario` ([04-informe-diario.json](workflows/04-informe-diario.json))

| Nodo | Tipo | Función |
| :--- | :--- | :--- |
| `Schedule Diario` | Schedule Trigger | Ejecuta el informe automáticamente cada mañana a las `08:00`. |
| `When clicking ‘Execute workflow’` | Manual Trigger | Permite lanzar manualmente el informe diario durante las pruebas. |
| `Checks` | Google Sheets | Lee las filas de la hoja `checks` con `Always Output Data` activado. |
| `Incidencias` | Google Sheets | Lee las filas de la hoja `incidencias` con `Always Output Data` activado. |
| `Merge` | Merge | Sincroniza ambas lecturas antes de procesar las métricas. |
| `Últimas 24 horas` | Code | Filtra las últimas 24 h, calcula por servicio `checks`, `caidas`, `disponibilidad_pct`, `latencia_media_ms`, `latencia_p95_ms` (rango más cercano) y `estado_actual`, además del resumen de incidencias y `estado_global`. |
| `HTML Informe` | Code | Genera el asunto `Informe de operaciones – AAAA-MM-DD – <estado_global>` y el cuerpo HTML con semáforo de colores (>= 99 % verde, 95–99 % naranja, < 95 % rojo) o aviso «Sin datos en las últimas 24 h». |
| `Row CSV` | Code | Prepara una fila por servicio (o fila indicativa sin datos) para exportar a CSV. |
| `Spreadsheet File (CSV)` | Spreadsheet File | Genera el adjunto `informe_AAAA-MM-DD.csv`. |
| `Combinar HTML + CSV` | Merge | Combina el cuerpo HTML y el binario CSV por posición. |
| `Send an Email` | Email Send | Envía el informe diario con el CSV adjunto. |

### Workflow `05-manejador-errores` ([05-manejador-errores.json](workflows/05-manejador-errores.json))

| Nodo | Tipo | Función |
| :--- | :--- | :--- |
| `Capturar error` | Error Trigger | Se dispara cuando cualquier workflow configurado (`01` a `04`) falla de forma inesperada. |
| `Extraer contexto` | Set | Extrae ID y nombre del workflow, nodo fallido (`lastNodeExecuted`), mensaje de error, fecha y URL de la ejecución. |
| `Construir mensaje` | Code | Formatea una tabla HTML clara con todos los datos de diagnóstico del error. |
| `Enviar alerta` | Email Send | Envía el correo con asunto `[ERROR n8n] <workflow> - <nodo>` sin llamar a Google Sheets ni a `02-notificador`. |

---

## 3. Decisiones de diseño

1. **Configuración centralizada en un único nodo (`Config`)**: se optó por un nodo `Code` al inicio de `01-monitor-salud` que emite los 6 servicios junto con `umbral_ms` y `timeout_ms`, en lugar de 6 `HTTP Request` y el `Merge`. Así, cualquier cambio de URL o umbral se realiza en un solo punto.
2. **Sub-workflow único para notificaciones (`02-notificador`) con `Static Data`**: en lugar de duplicar la lógica de correo y anti-spam en `01` y `03`, se centralizó en `02-notificador`. Se eligió `$getWorkflowStaticData('global')` frente a una hoja auxiliar en Google Sheets para evitar lecturas/escrituras adicionales en cada ciclo de 5 minutos.
3. **Notificación asíncrona en incidencias críticas (`Wait for Sub-Workflow Completion` desactivado)**: en `03-api-incidencias`, el envío SMTP puede tardar varios segundos; lanzar `02-notificador` sin esperar su finalización permite devolver el código `201` de forma inmediata al cliente que invoca la API.
4. **Uso de `Always Output Data` y tolerancia a esquema vacío en `04-informe-diario`**: para evitar que el flujo se detenga si `checks` o `incidencias` están vacías (caso T11), ambos nodos de lectura mantienen `Always Output Data` activo y el nodo `Últimas 24 horas` distingue explícitamente el estado `SIN DATOS`.
5. **Aislamiento total de `05-manejador-errores`**: se conectó directamente `Error Trigger -> Set -> Code -> Email Send` sin pasar por `02-notificador` ni por Google Sheets, eliminando el riesgo de provocar errores en cascada si el fallo original proviene precisamente de SMTP o de Google Sheets.

---

## 4. Preguntas del enunciado

### Parte 1 – Con `Never Error` activado, ¿por qué el 503 no se reintenta y el dominio roto sí?

Cuando en el nodo `HTTP Request` (`Comprobar servicio`) está activada la opción **Response > Never Error**, n8n interpreta cualquier respuesta HTTP recibida del servidor (incluidos los códigos `4xx` y `5xx` como el `404` de `api-404` o el `503` de `api-503`) como una ejecución **válida y sin error de nodo**, devolviendo el objeto de respuesta con su `statusCode`. Como el nodo no lanza un fallo, **no** se dispara `Retry On Fail` ni se usa la salida de error.

En cambio, `dominio-roto` (`https://servicio-inexistente.ucjc-practica.invalid`) falla antes de recibir ninguna respuesta HTTP, por un **error de red / resolución DNS** (`ENOTFOUND`). La opción `Never Error` únicamente suprime errores derivados del código de estado HTTP, no errores de red, DNS o *timeout*. Por tanto, el nodo sí falla, ejecuta los **3 reintentos** configurados (`1000 ms` entre intentos) y, tras agotarlos, sale por la rama de error (`Continue (using error output)`).

### Parte 2 – ¿Por qué una ejecución manual siempre parece «notificar todo» frente a `Static Data`?

En n8n, `$getWorkflowStaticData('global')` **solo persiste sus cambios entre ejecuciones de producción** (es decir, cuando el workflow está **activo** y es disparado automáticamente por un trigger como `Schedule Trigger` o `Webhook`). Cuando se pulsa manualmente *Execute workflow* desde el editor, n8n no guarda de forma persistente los cambios realizados en el `Static Data` para ejecuciones futuras (o parte de un estado sin actualizar). Por eso, en ejecuciones manuales `staticData.estados[clave]` vuelve a ser `undefined` cada vez y `02-notificador` interpreta todos los servicios en estado `CAÍDO` o `DEGRADADO` como una primera detección nueva, notificando todos en cada prueba manual.

### Parte 3 – ¿Por qué un usuario inexistente se responde con `422` y no con `400`?

El código `400 Bad Request` corresponde a errores sintácticos o estructurales de la petición (campos ausentes, tipos incorrectos o formatos inválidos que se detectan en la validación local), mientras que `422 Unprocessable Entity` indica que el cuerpo JSON está bien formado y cumple las reglas de formato, pero contiene una referencia semánticamente inválida frente al sistema externo (el usuario con ID `99` no existe en JSONPlaceholder).

### Parte 5 – ¿Qué diferencia hay entre gestionar un error con la salida de error de un nodo (Parte 1) y hacerlo con un Error Workflow? ¿Cuándo conviene cada uno?

- **Salida de error de un nodo (`On Error > Continue (using error output)`)**: maneja **errores esperados y locales** en un nodo concreto sin detener el workflow, transformando el fallo en un dato manejable por la lógica del flujo (en la Parte 1 permite registrar `dominio-roto` como `CAÍDO` en `checks` y continuar el bucle con el resto de servicios).
- **Error Workflow (`Error Trigger`)**: actúa como **manejador global de último recurso** para fallos **inesperados o no recuperables** en cualquier nodo del workflow (errores de código, credenciales caducadas, caída de la API de Google Sheets), abortando la ejecución fallida y notificando el contexto para su diagnóstico.
- **Cuándo usar cada uno**: la salida de error local conviene cuando el fallo forma parte del conjunto normal del proceso y la ejecución debe continuar; el Error Workflow conviene para vigilar fallos imprevistos de infraestructura, programación o servicios críticos que no deben silenciarse.

---

## 5. Problemas encontrados y cómo se resolvieron

1. **Valores de estado fijados en `pinData` y nodos `Set` vacíos en `01-monitor-salud`**: inicialmente los nodos `Estado CAÍDO`, `Estado DEGRADADO` y `Estado OK` dependían de `pinData` y no escribían el campo `estado` en ejecución automática. *Solución*: se configuraron explícitamente en modo JSON (`{"estado": "CAÍDO"}`, `{"estado": "DEGRADADO"}`, `{"estado": "OK"}`) manteniendo los campos de entrada (`includeOtherInput` / lectura de nodos previos) y se eliminó el `pinData`.
2. **Comparación encadenada errónea en JavaScript en el `Switch` de `01-monitor-salud`**: la expresión `200 <= Number($json.http_status) <= 299` en JavaScript siempre evaluaba a `true` porque comparaba un booleano (`0` o `1`) con `299`. *Solución*: se corrigió por comprobación explícita de rango `>= 200 && <= 399` y se configuró la salida de fallback para `OK`.
3. **Acceso a `$json.error.message` cuando no había error en `01-monitor-salud`**: en peticiones exitosas `$json.error` era `undefined` y provocaba error al evaluar `.message`. *Solución*: se protegió la expresión con acceso seguro/alternativa vacía cuando no existe error de red.
4. **Inconsistencias de nombres de columnas y formato de fechas**: algunas columnas iniciales estaban en inglés (`service`, `state`, `latency_ms`) o en formato `dd/MM/yyyy HH:mm:ss`. *Solución*: se unificaron los campos al contrato en español (`servicio`, `estado`, `latencia_ms`) con fechas ISO 8601 (`$now.toISO()`) y en `04-informe-diario` se añadió un parser tolerante para admitir ambos formatos en lecturas históricas.
5. **Conteo de avisos y enlace de `Error Workflow`**: faltaba registrar cuántos avisos reales enviaba `02-notificador` tras el bucle de `01` y enlazar `05-manejador-errores` en los settings de los workflows `01` a `04`. *Solución*: se añadió el nodo `Conteo avisos` en `01` y se configuró `errorWorkflow` apuntando a `05-manejador-errores` en los cuatro workflows.
6. **Tipos numéricos**: Se encontro en el despliegue que t0 en Medición y latency_ms en Normalización tienen `"type": "string"` dando error de validación, ordenación incorrecta en percentiles o métricas, se soluciono cambiando `"type": "number"`.
---

## 6. Pruebas y evidencias

El plan de pruebas completo (`T1` a `T12`) con los comandos utilizados, resultados obtenidos y capturas de pantalla se encuentra documentado en [pruebas.md](pruebas.md) y en el directorio [evidencias/](evidencias/).

---

## 7. Reparto de trabajo entre los miembros del equipo

| Miembro | Responsabilidad principal |
| :--- | :--- |
| **Hans Arauco (`HansJeffAS`)** | Diseño e implementación de workflows, pruebas `T1`–`T12` y documentación. |
| **Santiago Vedia (`santivediap`)** | Lógica de programación, revisión de nodos de código e implementacion de webhooks. |