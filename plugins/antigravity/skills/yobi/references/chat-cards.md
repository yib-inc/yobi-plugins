# Yobi 11-Card Chat Kit Reference

Load this file only when emitting a `yobi-card`. Always lead your message with **1–2 plain-English sentences** explaining why the card is shown so the reader never has to guess.

Envelope (max 64 KB; pass via tool `card` param or fenced ```` ```yobi-card ````):
```json
{ "type": "<id>", "v": 1, "title": "Short title", "subtitle": "Optional context", "props": { } }
```

## Everyday 7

- **`quick-decision`** (2–6 options or Yes/No):
  `{ "question": "Ship tonight?", "options": [{ "id": "A", "title": "Tomorrow 9 AM", "subtitle": "Full team online", "recommended": true }, { "id": "B", "title": "Tonight 6 PM" }] }`
- **`structured-input-form`** (1–4 missing fields):
  `{ "fields": [{ "key": "domain", "label": "Sending domain", "placeholder": "mail.example.com" }] }`
- **`kpi-drilldown`** (2–4 metrics):
  `{ "range": "7d", "kpis": [{ "key": "leads", "title": "Qualified leads", "value": "148", "delta": "+12%", "note": "Search drove 74%." }] }`
- **`action-receipt`** (shipped/completed work):
  `{ "summary": "Deployed retry guard.", "items": [{ "kind": "Deploy", "label": "prod-api v2.14" }], "details": ["Commit abc1234", "0 errors in smoke check"] }`
- **`status-brief`** (multi-item digest/check):
  `{ "pills": [{ "label": "2 Live", "tone": "done" }, { "label": "1 Blocked", "tone": "problem" }], "rows": [{ "status": "LIVE", "tone": "done", "label": "Web build", "next": "Done" }, { "status": "BLOCKED", "tone": "problem", "label": "OAuth key", "next": "Rotate key", "detail": "Expired 04:00 UTC." }] }`
- **`batch-triage`** (multi-select cleanup/approval):
  `{ "items": [{ "id": "1", "title": "Archive duplicate draft", "meta": "4d old", "tag": "Cleanup", "selected": true }] }`
- **`visual-asset-review`** (compare creative variants):
  `{ "variants": [{ "id": "v1", "title": "Variant A", "headline": "0% missed calls", "note": "High contrast", "tone": "accent" }] }`

## Live Execution 4

- **`agent-plan`** (editable multi-step plan):
  `{ "owner": "Backend Agent", "steps": [{ "id": "s1", "text": "Backfill missing rows", "done": true }, { "id": "s2", "text": "Cut over read path", "done": false }] }`
- **`tool-calls`** (collapsible diagnostic trace):
  `{ "summary": "2 checks passed", "calls": [{ "code": "API", "label": "GET /health", "meta": "200 · 180ms", "ok": true }] }`
- **`git-pr-queue`** (open PRs with approve/changes):
  `{ "prs": [{ "id": "pr-42", "number": 42, "title": "Fix retry backoff", "repo": "web-api", "branch": "fix/retry", "author": "Zack", "add": 48, "del": 12, "checks": "Passing", "status": "Ready" }] }`
- **`code-review`** (file diff + merge review):
  `{ "branch": "fix/retry", "summary": "Caps backoff at 30s", "files": [{ "name": "retry.ts", "path": "src/retry.ts", "add": 1, "del": 1, "lines": [{ "num": 12, "op": "-", "text": "return delay * 2;" }, { "num": 12, "op": "+", "text": "return Math.min(delay * 2, 30_000);" }] }] }`
