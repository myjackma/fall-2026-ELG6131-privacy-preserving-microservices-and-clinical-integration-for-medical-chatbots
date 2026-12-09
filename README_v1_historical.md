# Group 7 — Project 12 | Final live demo
**Privacy-Preserving Microservices and Clinical Integration for Medical Chatbots**

December 2, 2026 • local educational proof of concept • synthetic records only.

## Start on Windows (recommended: Docker Desktop)
1. Extract the ZIP to a new folder. Open PowerShell inside `Group7_Final_Demo`.
2. Start Docker Desktop (Linux containers), then run:
   ```powershell
   docker compose up --build -d
   docker compose ps
   ```
3. Open http://127.0.0.1:8100 in Chrome/Edge. Click **Refresh** until all six HTTP services show online. `docker compose ps` also shows PostgreSQL (seventh container). No external medical API or GPT key is needed. First build needs internet to obtain dependencies/images.
4. Run the scenarios using the buttons on the page. Do not enter actual patient information.
5. Stop after the demo: `docker compose down` (keeps audit volume). `docker compose down -v` deletes the local audit data.

Docker/PG path is supplied but was not executed in the creation environment (Docker unavailable). Rehearse before presenting. If Docker is not ready, use the tested local option below.

## Alternative: local Python + Node.js (tested in this environment)
Requires Python 3.11–3.13 and Node.js 20+ on PATH. No npm install required. Use a fresh PowerShell window:
```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe run_demo.py
```
Keep that terminal open. Open http://127.0.0.1:8100. This starts five Python/FastAPI HTTP services and one Node.js HTTP service. SQLite replaces PostgreSQL in local mode; results persist in `audit.sqlite3`. To stop, Ctrl+C. If `python` is not recognized, use `py` for the first command; check `node --version`. Ports 8100–8104 and 8106 must be free. Use one launch method at a time. The provided demo keys are intentionally public and for local synthetic testing only.

## Demo scenarios
Preset buttons load inputs; press **Run live workflow** after each preset.

| Scenario | Expected actual result | What to show |
|---|---|---|
| Authorized | HTTP 200 | Original Node route returns authorized synthetic record; name/email discarded; query redacted; KB-FEVER-01; validation; 8 audit events |
| Consent blocked | HTTP 403 | Patient 102 consent denied by original middleware; no retrieval/generation |
| Wrong doctor | HTTP 403 | Doctor 20 not assigned to patient 101; no retrieval |
| Invalid key | HTTP 401 | Gateway rejects before hospital call |
| Withdrawn consent | HTTP 403 | Patient 103 directive withdrawn |
| No evidence | HTTP 422 | No indexed source; no answer released |
| Auditor access | HTTP 200 with demo-auditor, HTTP 401 with demo-doctor | Separate permission; persisted records by request ID |
| Real dependency outage (Docker only) | HTTP 503 | `docker compose stop hospital`; run Authorized; `docker compose start hospital`; refresh status |

For alternate source: type `What is dehydration?` with Authorized selected, then run. To show audit access separation, change the auditor key to `demo-doctor`, click **Read last request**, then restore `demo-auditor`.

## Architecture and integration boundaries
```
Browser -> Gateway (FastAPI) -> Python HTTP adapter -> Node e-Hospital secure route
                |                     |                     | original JWT, RBAC,
                |                     |                     | assignment, consent
                |<--- allow/deny; record discarded ---------|
                +-> Privacy -> Retrieval -> Generation -> Validation
                +-> Audit database (PostgreSQL or local SQLite)
```
Workers are called sequentially over real REST requests by the gateway; arrows denote orchestration, not direct worker-to-worker calls. Only the gateway is published by Docker. Internal calls use a demo service key. Browser requests use a separate client key mapped server-side to synthetic doctor identity. Audit access uses a third key. The Python adapter requests a short-lived synthetic JWT, then POSTs to the exact original `/api/secure/patientRecord` contract. The upstream response includes synthetic name/email, which are discarded before worker calls. The chatbot uses only the sanitized question and knowledge-base passages, never hospital data. The hospital access check is for `accdr` record viewing, not authorization for AI processing of patient records. No AI-specific consent claim is made. The original supplied server's database connections, assets, secrets and external service calls are not run or included.

### What was reused vs. new
- Copied verbatim from supplied backend: `app/middleware/authMiddleware.js`, `consentCheck.js`, `app/utils/auth.js`, `accessAudit.js`, `app/controllers/ConsentController.js`.
- `app/routes/secureRoutes.js`: only `require("express")` changed to use local `demo-router.js`; route handler code unchanged. Original `/patientRecord` handlers run in sequence.
- Added `hospital/server.js`, `demo-router.js`, `db_login.js`: isolated local HTTP harness and synthetic in-memory Knex-like fixture. Only patientRecord, token and health exposed. This is not the complete professor-supplied Express server, nor a full database/EHR integration. The original consent code and authorization logic run, but original audit storage uses the fixture and resets on restart; the new gateway audit is persistent.
- Added `app.py`: gateway, Python HTTP adapter, four independently running worker services, SQL audit storage. Midterm source was not supplied; this is a replacement reference implementation based on the slides, not a patch against the prior code.
- Added `kb.json`: three link-based entries, original draft summaries, source IDs and metadata. MedlinePlus (NLM/NIH) was selected for authority and accessible educational topics. No whole articles/images copied. See https://medlineplus.gov/about/using/usingcontent/ . Review sources and summaries as a team before presenting; not clinician-approved. Corpus v1.0, manual review before future update; source update dates not inferred. Exclude commercial ads, unidentified authors, restricted documents, unverified sources and content requiring reuse permission. Keyword retrieval returns up to two matches; not semantic RAG.
- Added `index.html`: working browser console, not a screenshot or static simulated output.

### Safety and limitations
No real patient data, external LLM, clinical accuracy testing, production authentication, TLS, formal consent compliance, complete FHIR integration, comprehensive PHI detection or tamper-proof audit. Regex masks common email, North American phone and explicit capitalized name phrases only. Unrecognized identifiers may pass: this is why synthetic input is mandatory. The supplied consent evaluation contains permissive defaults in some cases; the fixture intentionally uses explicit directives, and the prototype does not claim regulatory compliance. The validator checks exact template/evidence matching, not medical validity. Gateway audit excludes raw questions, full tokens, patient identifiers and records; audit detail is limited to known technical decisions. Original hospital authorization audit is in-memory only. A single shared service key and public demo credentials are not suitable for deployment. No live clinical database access.

## Testing
In another terminal, with the system running:
```powershell
# Local launch (also tests private worker endpoints):
.\.venv\Scripts\python.exe test_demo.py --local
# Docker launch (gateway integration checks only):
python -m pip install httpx
python test_demo.py
```
`reference_test_results.json` contains actual results captured during creation (11 checks passed, local mode). Running the script writes your own results to `test_results.json`. Local outage verification was performed by suspending the real Node process and checking HTTP 503. Docker outage can be repeated using stop/start commands above. The UI was not browser-automation-tested in the creation environment because the environment blocked Chromium navigation to localhost; check the UI manually on your machine. API workflow was actually tested over HTTP. Do not represent the captured run as your team's own measurement unless you rerun it. Capture screenshots of your live UI, Docker ps and test output for the report.

## December 2: 10-minute presentation script
Use 3 speakers, roughly 3 minutes each. Keep slides brief; maximize live demo.

**0:00–3:00 — Student 1: problem, design, and scope**
- 0:00–0:45: “Medical chatbots involve multiple services. Our goal is to prevent unnecessary identifiers and unauthorized access from spreading through those services.”
- 0:45–1:30: “Our midterm had six containers. The final prototype adds the e-Hospital API adapter, synthetic consent and assignment checks, and a small traceable knowledge collection.”
- 1:30–3:00: Show architecture and data plan; clarify local fixture harness, no real patient records, no GPT.

**3:00–6:30 — Student 2: integration live demo**
- 3:00–3:25: Open browser, refresh health; optionally show `docker compose ps` if using Docker.
- 3:25–4:35: Authorized preset -> Run. Show HTTP 200, hospital access, name/email masking, source ID, validation and trace. Say “The Python gateway calls the actual supplied secure route handlers in a local Node harness. The returned synthetic record is discarded. Only sanitized question text reaches retrieval.”
- 4:35–5:25: Consent blocked -> Run. Show HTTP 403, stopped before retrieval. “The same doctor is assigned, but the patient's directive blocks record access.”
- 5:25–6:00: Wrong doctor -> Run. Show HTTP 403, `forbidden_not_assigned`.
- 6:00–6:30: Invalid key -> Run. Show HTTP 401, stopped at gateway.

**6:30–10:00 — Student 3: evidence, testing, audit, conclusions**
- 6:30–7:15: Authorized -> Run, open source link or show KB metadata; explain controlled summaries and source IDs. No evidence -> Run, HTTP 422; no hallucinated answer.
- 7:15–8:00: Show persisted audit records and separate auditor access. Change auditor key to doctor key and show denial; restore key.
- 8:00–9:00: Show rerun test results; explain status codes and timeout fail-closed behavior. If rehearsed with Docker, optionally stop/restart hospital; otherwise show the recorded test result and don't claim a live outage.
- 9:00–10:00: Explain limitations and future work: full sandbox e-Hospital connection, stronger identity and privacy controls, source update automation, clinician review and real LLM integration.

If time is shortened, prioritize Authorized, Consent blocked and Audit; keep the test report open. Do not spend class time installing dependencies. Prepare a screen recording as a fallback only after your own successful live rehearsal.
