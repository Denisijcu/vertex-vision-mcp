# Vertex Vision MCP — Analítica de atención por zonas

![Backend](https://img.shields.io/badge/FastAPI-Python%203.12+-009688?style=for-the-badge&logo=fastapi)
![Frontend](https://img.shields.io/badge/Angular%2021-Material%203-dd0031?style=for-the-badge&logo=angular)
![Vision](https://img.shields.io/badge/YOLO26-ByteTrack-7c3aed?style=for-the-badge)
![Data](https://img.shields.io/badge/DuckDB-SHA--256%20Ledger-f59e0b?style=for-the-badge)
![LLM](https://img.shields.io/badge/Gemma%204-LM%20Studio%20local-22d3ee?style=for-the-badge)

**¿Qué producto llama más la atención?** Vertex Vision MCP mira una cámara que cubre varias áreas
(secciones de un supermercado, carros de un concesionario, vitrinas de una tienda) y mide, por cada área:

- **Visitas**: cuántas personas entraron a la zona.
- **Interesados**: cuántas se quedaron al menos *N* segundos (se detuvieron a mirar).
- **Tiempo promedio, máximo y total** de atención.
- **Personas ahora mismo** en cada zona.

Con eso arma un **ranking de atención** y **Gemma 4** (local, en LM Studio) escribe un informe
comercial: qué productos tienen más potencial de venta, cuáles reciben paso pero poca atención y qué hacer.
Gemma también puede **mirar una zona e identificar el producto** que hay en ella (visión).

Desarrollado por **Vertex Coders LLC**.

---

## Cómo funciona

```text
Cámara (webcam / RTSP / video)
        │
        ▼
YOLO26 (solo personas) + ByteTrack ──► ¿el punto de la persona cae en una zona?
        │                                   │ entra  → abre visita
        │                                   │ sale   → cierra visita (con margen anti-parpadeo)
        ▼                                   ▼
Video MJPEG anotado                  DuckDB: zone_visits (zona, entrada, salida, segundos, interesado)
(zonas con nombre + contadores)             │
                                            ▼
                                   Métricas por zona ──► Ranking en la consola Angular
                                            │
                                            ▼
                         Gemma 4 (LM Studio) ──► Informe comercial (sellado SHA-256 en el ledger)
```

- **Zonas con nombre**: se dibujan sobre el video con clics y se guardan en DuckDB.
- **Punto de la persona**: *pies* (recomendado: dibuja la zona en el **piso frente al producto**)
  o *centro del cuerpo* (cámara de frente, a la altura de las personas).
- **Visitas partidas**: ByteTrack mantiene vivo un ID perdido `VERTEX_TRACK_BUFFER` frames y la visita
  no se cierra hasta pasar `VERTEX_EXIT_GRACE_SEC` fuera de la zona.

## Privacidad

- **No se guardan imágenes de personas.** Solo IDs de tracking efímeros y tiempos.
- El último frame vive solo en memoria, para que Gemma identifique el producto de una zona cuando lo pides.
- Gemma corre **local** en LM Studio: ni el video ni las métricas salen del PC.
- Kill-switch de webcam en la consola (HTTP 423 si está bloqueada).

---

## Arranque (Windows / PowerShell)

### 1. Backend

```powershell
cd E:\vertex-vision-mcp\backend
.\.venv\Scripts\Activate.ps1
uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload --timeout-graceful-shutdown 2
```

> `--timeout-graceful-shutdown 2` evita que la recarga se quede colgada esperando a que el navegador
> cierre el stream MJPEG.

Instalación desde cero (solo la primera vez, dentro del venv):

```powershell
cd E:\vertex-vision-mcp\backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -e .
pip install lap
```

### 2. Frontend

```powershell
cd E:\vertex-vision-mcp\frontend
npm install
ng serve
```

Abre **http://localhost:4200**.

### 3. LM Studio

Carga `google/gemma-4-12b-qat` (es `vlm`: ve imágenes) y enciende el Local Server en `:1234`.
**Desactiva el Thinking/Reasoning** del modelo: sin eso responde en ~30 s; con él puede tardar minutos.

### 4. Uso

1. **Iniciar** la cámara.
2. **Nueva zona** → clic en las esquinas del área sobre el video → nombre (ej. *Toyota Corolla rojo*) → **Guardar**.
3. Opcional: **Identificar** → Gemma mira la zona y propone el nombre del producto.
4. Deja que pase la gente. El **Ranking de atención** se actualiza con cada visita.
5. **Generar informe** → Gemma analiza el periodo elegido (*Esta sesión*, *Hoy*, *Todo*).
6. **CSV** → descarga todas las visitas para Excel.

---

## Configuración (`backend\.env`)

Ver `.env.example`. Las principales:

| Variable | Defecto | Qué hace |
| :--- | :--- | :--- |
| `VERTEX_ENGAGED_SEC` | `5` | Segundos en zona para contar como **interesado** |
| `VERTEX_PERSON_CONF` | `0.40` | Confianza mínima para contar a una persona |
| `VERTEX_MIN_VISIT_SEC` | `1` | Visitas más cortas se descartan |
| `VERTEX_EXIT_GRACE_SEC` | `2` | Margen antes de cerrar una visita |
| `VERTEX_ANCHOR` | `feet` | `feet` (zonas en el piso) o `center` |
| `VERTEX_TRACK_BUFFER` | `90` | Frames que ByteTrack recuerda un ID perdido |
| `VERTEX_TEACHER_MODEL_ID` | `google/gemma-4-12b-qat` | Modelo de LM Studio |

`VERTEX_ENGAGED_SEC`, `VERTEX_PERSON_CONF` y `VERTEX_ANCHOR` también se cambian en vivo desde la consola.

---

## API

| Método | Ruta | Rol | Descripción |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/stream/start` · `/stop` | ADMIN | Encender / apagar la cámara |
| `GET` | `/api/v1/stream/status` | READ | FPS, personas y ocupación por zona |
| `PUT` | `/api/v1/stream/config` | ADMIN | `person_conf`, `engaged_sec`, `anchor` en caliente |
| `GET` | `/api/v1/stream/mjpeg?token=` | TOKEN | Video anotado |
| `GET/POST` | `/api/v1/analytics/zones` | READ/ADMIN | Listar / crear zonas |
| `PUT/DELETE` | `/api/v1/analytics/zones/{id}` | ADMIN | Renombrar, mover o borrar (el histórico se conserva) |
| `POST` | `/api/v1/analytics/zones/{id}/identify` | ADMIN | Gemma identifica el producto de la zona |
| `GET` | `/api/v1/analytics/metrics?period=` | READ | Ranking: `session`, `today`, `all` |
| `GET` | `/api/v1/analytics/visits.csv?period=&token=` | TOKEN | Exportar visitas |
| `DELETE` | `/api/v1/analytics/visits?period=` | ADMIN | Borrar visitas del periodo |
| `POST` | `/api/v1/analytics/report?period=` | ADMIN | Informe de Gemma (sellado en el ledger) |
| `GET` | `/api/v1/audit/verify` | READ | Verifica la cadena SHA-256 |
| `WS` | `/ws/telemetry?token=` | TOKEN | Ocupación en vivo, visitas cerradas, cambios de zonas |

## Servidor MCP (para LM Studio / Claude Desktop)

`mcp.json` lanza `app.mcp.server` con estas herramientas:

- `get_attention_metrics(period)` — ranking de atención por zona.
- `list_attention_zones()` — zonas y lo que Gemma identificó en cada una.
- `scan_webcam(...)`, `scan_screen(...)`, `get_recent_detections(...)` — escaneo puntual con YOLOE-26.

---

## Estructura

```text
backend/app/
├── api/
│   ├── routes_analytics.py   # Zonas, métricas, CSV, informes, identificación
│   ├── routes_stream.py      # Cámara, ajustes y MJPEG
│   ├── routes_audit.py       # Ledger SHA-256
│   ├── routes_vision.py      # Escaneo puntual (MCP) y kill-switch
│   └── ws_telemetry.py       # WebSocket
├── db/
│   ├── attention_store.py    # Zonas, visitas, métricas, informes (DuckDB)
│   ├── audit_ledger.py       # Cadena SHA-256
│   └── duckdb_client.py      # Esquema
├── services/gemma_analyst.py # Gemma: informe e identificación por visión
├── vision/stream_engine.py   # Motor de atención (YOLO26 + ByteTrack + zonas)
└── mcp/server.py             # Herramientas MCP
frontend/src/app/              # Consola Angular + Material 3
```

---

**Denis Sanchez Leyva** (`Denisijcu`) — Founder & CEO, **Vertex Coders LLC**
