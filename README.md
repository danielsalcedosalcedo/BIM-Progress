# BIM-Progress

Tablero web de seguimiento BIM para **Boulevard Gastronómico El Trébol**, construido con **React + Tailwind + FastAPI + That Open Viewer**.

## Características

- 📊 **Vistas:** Gerencia, Planificación, BIM
- 🎨 **Interfaz moderna** con React 18 y Tailwind CSS v4
- 🗺️ **Visor 3D** con That Open Fragments (36 MB, optimizado)
- 📈 **Gráficos:** Curva S, donuts, tablas de partidas
- 📥 **Descargas:** Excel de partidas y consolidado
- ⚡ **Backend:** FastAPI reutiliza lógica de Streamlit
- ✅ **Parity test:** 0 diferencias con Streamlit original

## Requisitos

- Node.js 20.18+
- Python 3.14+
- pip

## Instalación local

```bash
# Backend
pip install -r web/requirements.txt
python -m uvicorn web.api:server --port 8000 --reload

# Frontend (otra terminal)
cd web/frontend
npm install
npm run dev
```

Accede a: http://127.0.0.1:5173

## Despliegue

### Render
```bash
# Build Command
pip install -r web/requirements-render.txt && cd web/frontend && npm install && npm run build

# Start Command
python -m uvicorn web.api:server --host 0.0.0.0 --port 8000
```

### AWS Amplify
Conecta tu repo de GitHub y Amplify detectará automáticamente `package.json`.

## Estructura

```
web/
├── api.py                 # Backend FastAPI
├── core.py               # Lógica reutilizada de app.py
├── requirements-render.txt # Dependencias para Render
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── Planning.jsx
│   │   ├── Bim.jsx
│   │   ├── IfcViewer.jsx
│   │   └── ui.jsx
│   ├── package.json
│   ├── vite.config.js
│   └── dist/
└── cache/                # Modelos IFC convertidos
```

## Rutas de la API

- `GET /api/meta` — Metadatos (frentes, vistas, estados)
- `GET /api/dashboard` — Datos de Planificación/BIM
- `GET /api/ficha` — Detalle de una partida
- `GET /api/export` — Descargar Excel
- `GET /api/ifc` — Opciones del visor
- `GET /api/ifc/state` — Estado del visor
- `GET /api/ifc/fragment` — Modelo IFC convertido

## Notas

- Los modelos IFC se convierten a Fragments con Node.js (web-ifc)
- El primer acceso tarda ~50 segundos en Render Free (duerme)
- Render Starter ($7/mes) es recomendado para uso frecuente

## Autor

Daniel Salcedo Salcedo (Coordinador BIM, Boulevard Gastronómico El Trébol)

## Licencia

Privado (El Trébol)
