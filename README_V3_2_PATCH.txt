V3.2 patch for V3 / V3.1. Replace app.py, llm.py, test_llm.py; add test_retry.py and test result files. No database migration. Keep existing compose.yaml, kb.json and hospital files.

Windows VS Code PowerShell (from the existing V3 project folder):
  [bool]$env:GROQ_API_KEY
  $env:GROQ_API_KEY = Read-Host "Enter Groq API Key" # only if missing; do not share key
  docker compose up --build -d
  docker compose ps
Open http://127.0.0.1:8100 and refresh. Choose Groq, General education, Compare type 1 and type 2 diabetes.

The judge now returns a fixed reason code. Only classified semantic rejections permit one fresh generation and validation. Deterministic rule failures, prohibited content, malformed judge output, provider failure are not retried. Rejected drafts are not released or persisted. No automatic mock fallback. Two calls normally, four at most per workflow; no new data sent to the cloud. The reason code is an LLM judgment, not verified medical fact. Offline model contract tests: 18 passed; gateway mocked-dependency tests: 3 passed. Actual Groq and Docker deployment require verification on your machine. Synthetic non-clinical educational use only.
