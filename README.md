# ResQAI — AI-Powered Smart Disaster Response & Emergency Management System

ResQAI transforms a basic emergency report prototype into a full-stack, modern emergency command platform combining natural-language AI triage, geospatial mapping, incident lifecycle tracking, resource/shelter logistics, emergency alert broadcasting, and a multilingual voice-enabled assistant.

## Key Capabilities

1. **Command Dashboard** — Real-time KPIs, active alerts banner, incident activity timeline, severity breakdown, hazard mix, readiness gauges, tactical mini-map, and prioritized incident queue.
2. **Interactive Disaster Map** — Zero-key dark Leaflet map (OpenStreetMap / CartoDB Dark Matter) with pulsing severity markers, impact radius rings, open shelters, hospitals, rescue hubs, deployed teams, layer filters, search, and side inspector drawer.
3. **Emergency Reporting & Incident Tracking** — Full validated report form with GPS capture, click-to-pin map coordinates, drag-and-drop evidence photo upload with preview, voice dictation (Web Speech API), **live AI pre-triage**, and complete workflow tracking (`Submitted → Under Review → Verified → Active → Resolved`) with audit timeline and coordinator notes.
4. **AI Disaster Intelligence Lab** —
   - Single-report natural-language analysis (category, confidence, severity, risk score, extracted locations/headcount/infrastructure/urgency cues, recommended actions).
   - Multi-report batch triage & hazard surge clustering.
   - Executive situation summarizer with clipboard copy.
5. **Smart Emergency Response Advisor** — Generates context-aware immediate actions, evacuation precautions, nearest shelter matching (Haversine distance), resource sufficiency checks, and copyable public advisories — clearly separating **AI Suggestions** from **Standard Safety Protocols**.
6. **Resource & Shelter Management** — Track Rescue Teams, Medical supplies, Vehicles, Food & Water, Equipment, and Shelters/Hospitals with live allocate/release actions, low-stock alerts, and occupancy controls.
7. **Emergency Alert Centre** — Create, broadcast, acknowledge, resolve, and filter emergency advisories.
8. **Response Performance Analytics** — Workflow funnel, priority band histogram, resource utilization, hazard severity matrix, shelter occupancy, plus CSV & JSON export.
9. **Multilingual AI Voice Assistant** — Supports English, Hindi, Spanish, French, Tamil, and Arabic with browser Speech-to-Text and Text-to-Speech (available as both a full page and quick slide-over drawer).

## Architecture

- **Backend**: `backend/` (Flask 3.1 + PyMongo optional + thread-safe atomic JSON fallback)
  - `app.py` — Preserves legacy routes (`/`, `/report`, `/reports`, `/uploads/<filename>`, `/test`) + full `/api/*` REST API
  - `ai_engine.py` — Built-in deterministic NLP triage engine + optional Gemini / OpenAI enhancement
  - `storage.py` — MongoDB Atlas/local support via `MONGODB_URI`, automatic fallback to `backend/data/store.json`, non-destructive import of legacy `backend/uploads/reports.json`
  - `seed_data.py` — Clearly labeled demonstration dataset (`isDemo: true`)
  - `config.py` — Environment-driven server configuration
- **Frontend**: `frontend/` (React 19 + Vite 8 + Recharts + Leaflet + Lucide Icons)

## Running Locally

### 1. Start the Backend (Flask API on port 5000)
```powershell
cd backend
.\venv\Scripts\python.exe app.py
```

### 2. Start the Frontend (Vite dev server on port 5173)
```powershell
cd frontend
npm run dev
```

Open `http://localhost:5173`.

## Optional Environment Configuration

No external API keys are required to run ResQAI out of the box. Copy the example files if you want to enable optional live integrations:

- **Backend**: copy `backend/.env.example` → `backend/.env`
  - `MONGODB_URI`: Connect to MongoDB Atlas or local MongoDB (otherwise uses `backend/data/store.json`).
  - `GEMINI_API_KEY` or `OPENAI_API_KEY`: Enable live LLM enrichment for the AI Lab & Assistant (always kept server-side; never exposed in frontend code).
- **Frontend**: copy `frontend/.env.example` → `frontend/.env.local`
  - `VITE_API_URL`: Override backend URL (defaults to `http://127.0.0.1:5000`).

## Transparency & Safety Notes

- **Demo Data**: Baseline sample incidents, shelters, resources, and alerts carry a visible **Demo** badge and can be toggled off via **Demo Data: ON / User Data Only** in the top navigation bar. Existing user-submitted records (including `backend/uploads/reports.json`) are preserved.
- **No Disaster Prediction Claims**: ResQAI performs incident analysis, triage, and response planning only. It does not claim to predict natural disasters.
- **AI vs Official Guidance**: AI-generated recommendations are explicitly labeled for decision support and never replace official emergency authority directives.
