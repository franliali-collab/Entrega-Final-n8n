# Workflow: Análisis de Sentimiento de Tweets
**Plataforma:** n8n | **LLM:** Google Gemini 2.5 Flash | **Notificación:** Gmail

---

## Descripción

Este workflow automatiza el análisis de sentimiento de tweets. Lee filas nuevas desde Google Sheets,
clasifica cada tweet como POSITIVO, NEGATIVO o ERROR usando Gemini 2.5 Flash, y en caso de tweet
negativo genera una respuesta sugerida para el community manager y envía una alerta por Gmail.

---

## Estructura del entregable

```
entrega.zip
├── workflow.json              ← Workflow exportado desde n8n
├── documentacion_tecnica.pdf  ← Descripción, diagramas y doc técnica completa
├── prompts.txt                ← Prompts de cada nodo LLM
├── evidencias/                ← Capturas de las pruebas ejecutadas
└── README.md                  ← Este archivo
```

---

## Requisitos

- n8n (versión cloud o self-hosted)
- Cuenta Google con acceso a Google Sheets y Gmail
- API Key de Google Gemini (obtener en https://aistudio.google.com)

---

## Cómo importar y ejecutar el workflow

### Paso 1 — Importar el workflow

1. Abrir n8n y ir a **Workflows** en el menú lateral.
2. Hacer clic en el botón **Import** (esquina superior derecha).
3. Seleccionar el archivo `workflow.json` incluido en este ZIP.
4. El workflow se importará con todos sus nodos y conexiones.

### Paso 2 — Configurar las credenciales

Una vez importado, configurar cada credencial:

| Credencial | Nodo | Cómo configurarla |
|---|---|---|
| Google Sheets Trigger OAuth2 | New Tweet Row | Settings > Credentials > Google Sheets Trigger OAuth2 API |
| Google PaLM API | Analizar Tweet, Respuesta CM | Settings > Credentials > Google PaLM API → ingresar API Key de Gemini |
| Gmail OAuth2 | Send a message | Settings > Credentials > Gmail OAuth2 API |
| Google Sheets OAuth2 | Update row in sheet (x2) | Settings > Credentials > Google Sheets OAuth2 API |

> **Importante:** En el nodo "Send a message", reemplazar el email `franliali@gmail.com`
> por el email destinatario real o configurarlo como variable de entorno de n8n.

### Paso 3 — Preparar el Google Sheets

Crear (o verificar) un Google Sheets con una hoja llamada **"Tweets recibidos"** con las siguientes columnas:

```
Tweet_text | User | Date | Sentiment | Summary | Reason1 | Reason2 | Cm_opinion | Response | Status
```

- Las columnas `Tweet_text`, `User` y `Date` se completan manualmente (o desde otra integración).
- Las columnas `Sentiment` en adelante las completa el workflow automáticamente.
- La columna `Status` indica si la fila fue procesada: vacía = pendiente, "Procesado" = ya analizado.

### Paso 4 — Activar el workflow

1. En n8n, abrir el workflow importado.
2. Hacer clic en el toggle **Inactive → Active** (esquina superior derecha).
3. El trigger comenzará a revisar el Sheets cada 1 minuto.

### Paso 5 — Ejecutar pruebas

Para reproducir las pruebas incluidas en las evidencias:

1. Abrir el Google Sheets y agregar una nueva fila con un tweet en la columna `Tweet_text`.
2. Dejar `Status` vacío (requisito para que el workflow lo procese).
3. Esperar hasta 1 minuto para que el trigger detecte la nueva fila.
4. Verificar que las columnas de análisis se completen automáticamente.
5. Si el tweet es NEGATIVO, verificar que llegue el email de alerta.

---

## Tweets de prueba recomendados

Agregar estas filas al Google Sheets para reproducir las 3 pruebas de la rúbrica:

| Tweet_text | Sentimiento esperado |
|---|---|
| `¡El producto llegó en perfectas condiciones y antes de lo esperado! Muy contento con la compra.` | POSITIVO |
| `Llevo 3 días esperando respuesta del soporte y nadie me contesta. Pésimo servicio al cliente.` | NEGATIVO |
| `Ok.` | ERROR (ambiguo) |

---

## Seguridad

- Este archivo NO contiene credenciales reales.
- Las credenciales de OAuth2 de Google son gestionadas internamente por n8n.
- La API Key de Gemini debe cargarse como credencial de tipo "Google PaLM API" en n8n.
- No compartir ni commitear credenciales reales en el ZIP de entrega.

---

## Flujo resumido

```
Google Sheets (nueva fila)
  └─→ Filtrar si Status vacío
        └─→ Gemini LLM #1: clasificar sentimiento
              └─→ Parse + validar JSON
                    ├─→ [NEGATIVO] Gemini LLM #2: generar respuesta CM
                    │         └─→ Gmail: enviar alerta
                    │               └─→ Google Sheets: actualizar fila completa
                    └─→ [POSITIVO/ERROR] Google Sheets: actualizar fila básica
```
