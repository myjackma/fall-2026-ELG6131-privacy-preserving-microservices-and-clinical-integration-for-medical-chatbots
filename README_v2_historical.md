# Group 7 · Project 12 · Final Demo V2

Privacy-preserving microservices and e-Hospital integration. Classroom proof of concept using fictional data only. Not clinical decision support, not medical advice, not a production connection. Groq's services agreement restricts professional advice; this integration is limited to paraphrasing short educational excerpts and repeating fictional observations, never interpreting measurements or recommending care.

## Windows / Anaconda Prompt — quickest startup

1. Extract this archive to a new folder. Stop the V1 demo (Ctrl+C) or Docker containers first to free ports 8100–8106. Open Anaconda Prompt and `cd /d` to the extracted `Group7_Final_Demo_V2` directory.
2. Check `python --version` and `node --version` (Python 3.10+ / Node.js 18+ recommended). Install `python -m pip install -r requirements.txt`. No npm packages or Groq SDK are needed; the upgraded implementation uses httpx HTTPS requests.
3. For cloud mode only, set a NEW key in this same terminal. Never share the key, commit it, or include it in the submission. Use `set "GROQ_API_KEY=YOUR_NEW_KEY"` (replace placeholder). Alternatively `set /p GROQ_API_KEY=Enter key: ` then enter key at the prompt; do not place the key after the equals sign with set /p. For PowerShell use `$env:GROQ_API_KEY = Read-Host "Enter key"`. The old exposed key should be revoked.
4. `python run_demo.py`
5. Open http://127.0.0.1:8100 and choose **Mock** or **Groq** in Engine. Mock is the default even when a key is configured. For live Groq, select Groq and click **Fever**, then Run live workflow. A successful response explicitly shows model and both generation/validation stages. A rejected model answer returns 422; API error/missing key/timeouts return 503. There is no silent switch to mock. Switch manually to Mock for the offline fallback.
6. Keep the startup terminal open. Ctrl+C to stop. Local audit uses `audit.sqlite3`. The API key is session-scoped; set it again in a new terminal if needed.

## Docker (alternative)

From the project directory with Docker Desktop running, set GROQ_API_KEY in the same terminal using the appropriate command above, then run `docker compose up --build -d` and `docker compose ps`. Open the same URL. Only generation and validation containers receive the cloud key; only gateway port is published. Audit is in a PostgreSQL named volume. Use `docker compose down` to stop without deleting stored audit. Do not include keys in logs, screenshots, compose configuration exports or submissions. Do not use `docker compose down -v` unless you intend to delete audit history. Docker configuration supplied but not executed in this environment.

## What changed from V1

- Retained original JWT, assignment, role and consent middleware. The lightweight Node server still substitutes in-memory fixtures for the hospital's actual DB; it does not deploy the full hospital. Extended the patientRecord response with one fictional temperature field. Patient 101: 38.2 C; 104: 37.1 C. Both assigned to doctor 10 with consent allow. Patient 102 blocked; 103 withdrawn; doctor 20 not assigned.
- Clinical fixture mode checks hospital access first. Gateway projects only the allowlisted fictional observation, and only for fever-related evidence. The observation now actually appears in generation. No full record, name, email, actor ID, patient ID or JWT forwarded. General education mode skips hospital patient lookup (still requires demo client key).
- Local retrieval: same three MedlinePlus-linked summaries, keyword scoring, top 2; no evidence => HTTP 422. Sources are educational summaries, not formally approved/clinically reviewed.
- Mock engine: deterministic template with fictional observation when applicable; exact-template validation. Groq engine: GPT-OSS-120B generates a paraphrase of evidence plus fictional observation; separate model call as judge after deterministic privacy/citation/context checks. The same model is called twice, not two independent models. No guarantee of clinical correctness. The local Regex is limited.
- Cloud data boundary: arbitrary typed text NEVER sent to Groq; exact recognized questions map to canonical classroom prompts after local redaction. Only known local evidence IDs/summaries and allowlisted temperature values enter generation. The generated draft, same evidence and canonical question enter validation. No tools or web search. Unknown cloud prompt => HTTP 422. This is deliberately not an unrestricted chatbot. Never enter real patient data even in local mode.
- Audit: stored stage, request ID, timestamp, decision, reason; generation logs model name; validation logs decision; no raw input, answer, JWT, key or full record stored in audit. This is workflow traceability, not a full compliance audit. Separate audit key `demo-auditor`.

## Suggested live demo (4–5 minutes)

1. Select Mock, Clinical, Authorized. Default synthetic name/email example. Run; see HTTP 200, redacted input, source, fictional context, trace and persisted audit.
2. Select Groq, click Fever, choose patient 101, run. Show actual model and validation reason. Change to 104 and run again to show fictional observation changes; not a diagnosis. If provider rejects or is unavailable, show the rejection honestly, then explicitly switch to Mock.
3. Wrong doctor, Consent blocked: both HTTP 403 before generation. Withdrawn consent also available. No evidence => 422.
4. General education, Fever: no hospital access or patient context. Read last request or recent audit. Change auditor key to demo-doctor to show 401, then restore demo-auditor.
5. Show test result file and explain limitations. Do not claim real deployment, clinical approval, unrestricted RAG or clinical safety.

## Tests

In a second terminal, `cd /d` to project directory while the service is running.
- `python test_demo.py --local` : 13 local integration tests, default mock; includes local worker and hospital auth. For Docker omit --local (11 tests).
- `python test_llm.py` : 7 offline LLM contract tests, mocked model results; does not call the real API.
- `python test_demo.py --local --groq` : same local suite plus ONE real cloud end-to-end test (two model calls), requires key set in the **server startup** terminal, network and available quota. For Docker omit --local. Live test can fail if provider returns error or validator rejects; inspect audit and response. `test_results_groq.json` is written separately.
- `v2_local_test_results.json`, `llm_offline_test_results.txt` and `missing_key_test.json`: executed V2 evidence in the preparation environment. V1 historical results and README are separately labeled and not V2 evidence.

## Files
`app.py` gateway and workers; `llm.py` Groq API and rules; `hospital/db_login.js` synthetic in-memory fixture; `hospital/app/routes/secureRoutes.js` reused security chain plus synthetic field; `kb.json` evidence; `index.html` UI; `compose.yaml` Docker; `run_demo.py` local launcher; `test_demo.py` integration tests; `test_llm.py` offline unit tests.

Groq API reference: https://console.groq.com/docs/api-reference ; model: https://console.groq.com/docs/model/openai/gpt-oss-120b ; terms: https://console.groq.com/docs/legal/services-agreement .
