# Telecom GIS Road Map — Starter Prototype

## Run locally
1. Install Node.js (LTS).
2. Extract this ZIP.
3. Open the folder in VS Code.
4. Run:
   ```bash
   npm install
   npm run dev
   ```
5. Open the local URL printed by Vite.

## What is included
- React + Vite application
- Leaflet + OpenStreetMap geographic map
- PDF text extraction using PDF.js
- Editable site table (add/update/remove)
- Editable ring-link table (add/update/remove)
- Road route calculation through the public OSRM demo endpoint
- Fit-to-sites behavior and JSON export

## Important limitations
- The included site rows and GPS coordinates are illustrative demo data, not real network data.
- PDF extraction currently reads selectable text and detects candidate IP addresses and coordinate pairs. It does not yet reliably infer site names, site types, ring order, or link endpoints.
- Scanned/image-only PDFs require OCR (for example, a FastAPI + Tesseract processing service) which is not included in this frontend starter.
- Road routing uses the public OSRM demo service. It is a road-following estimate, not proof of the actual buried/aerial fiber cable path. Do not use the public demo endpoint as a production service.
- The uploaded example diagram CTG_FHL_BKB_03089.pdf visibly shows ring links, link IDs and 10G labels, but its displayed page does not provide readable GPS coordinates. Enter verified coordinates before generating routes.

## Production next steps
- Build a FastAPI PDF/OCR extraction API.
- Add a review screen that maps extracted coordinates to site names.
- Validate ring continuity, duplicate IDs, missing coordinates, and invalid endpoints.
- Deploy a dedicated routing engine or use a licensed provider.
- Persist approved data in PostgreSQL/PostGIS.
