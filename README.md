# PulseBridge — Accessible Remote Health Monitoring (SDG 3)

**PulseBridge** is a lightweight, offline-resilient digital health platform built to help community healthcare workers in rural and underserved areas record, monitor, and export patient vital signs (**Heart Rate**, **$\text{SpO}_2$**, and **Blood Pressure**).

## Problem & Goal (SDG 3: Good Health and Well-being)
In many rural communities, routine health checkups are infrequent and longitudinal paper records are easily lost. PulseBridge bridges portable vital-sign screening hardware with an accessible clinic web dashboard:
- **Portable Sensor Ingestion**: Accepts live or offline-buffered readings via REST API (`/api/devices/ingest` & `/api/devices/ingest/batch`) from ESP32-based field kits or the included Python simulator.
- **Automated Clinical Triage**: Flags abnormal readings (`Normal`, `Follow-Up / Warning`, `Critical`) to support timely referral and medical attention.
- **Longitudinal Tracking**: Visualizes Heart Rate, $\text{SpO}_2$, and Systolic/Diastolic Blood Pressure trends over time with zero external CDN dependencies.
- **One-Click CSV Export**: Lets healthcare workers download individual patient histories, filtered clinic readings, or the full patient summary roster as spreadsheet-ready CSV files.

## Project Structure
- `backend/` — FastAPI application, SQLite persistence (`data/pulsebridge.db`), clinical triage classifier, and RFC-4180 CSV exporter.
- `frontend/` — Accessible vanilla HTML/CSS/JS dashboard with interactive SVG trend charts and offline `localStorage` queue fallback.
- `simulator/` — Python CLI virtual device simulator (`device_simulator.py`) for testing live & batch telemetry uploads.
- `firmware/` — Reference ESP32 firmware (`esp32_pulsebridge.ino`) with MAX30102, UART BP sensor, OLED display, and LittleFS offline buffering.
- `tests/` — Automated API, triage, and CSV export test suite (`unittest`).

## Quickstart

1. **Install dependencies** (if not already present):
   ```bash
   pip install -r requirements.txt
   ```

2. **Start the PulseBridge server**:
   ```bash
   uvicorn backend.main:app --reload --host 127.0.0.1 --port 8000
   ```
   Open [http://127.0.0.1:8000](http://127.0.0.1:8000) in your browser. On first launch, PulseBridge automatically seeds realistic sample rural clinic patients and historical checkups.

3. **Run the virtual portable device simulator** (in another terminal):
   ```bash
   python simulator/device_simulator.py --patient PB-1001 --profile warning --mode single
   python simulator/device_simulator.py --patient PB-1002 --profile random --mode batch --count 3
   ```

4. **Run automated tests**:
   ```bash
   python -m unittest discover -s tests -v
   ```

## Key API Endpoints
- `GET /api/dashboard` — Clinic KPIs, priority alerts, communities, and portable devices
- `GET /api/patients` & `POST /api/patients` — Search/filter patient roster or register a patient
- `GET /api/patients/{id}` — Patient profile, summary statistics, and vital sign history
- `POST /api/readings` — Save a manual checkup reading
- `POST /api/devices/ingest` — Upload a single reading from a portable device
- `POST /api/devices/ingest/batch` — Upload offline-buffered readings from a portable device
- `GET /api/export/patients/{id}.csv` — Download an individual patient's vital signs CSV
- `GET /api/export/readings.csv` — Download filtered clinic-wide readings CSV
- `GET /api/export/summary.csv` — Download the patient roster summary CSV
