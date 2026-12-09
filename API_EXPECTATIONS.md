# API contract the frontend expects

Member 2 (Backend) owns the real contract in `/docs`. The frontend was written against the shape below.
If `/docs` differs, tell Member 1, or edit only `src/types/api.ts` and `src/lib/api.ts`.

Base path: `/api/v1` (set by `VITE_API_BASE_URL`). All bodies are JSON except the APK upload.

| Method | Path | Request | Success response |
|---|---|---|---|
| POST | `/analyze/url` | `{ "url": string }` | `AnalysisResult` (200) |
| POST | `/analyze/message` | `{ "text": string }` | `AnalysisResult` (200) |
| POST | `/analyze/digital-arrest` | `{ "text": string }` | `AnalysisResult` (200) |
| POST | `/analyze/apk` | multipart, field `file` | `ApkJob` (200 or 202) |
| GET | `/analyze/apk/{job_id}` | none | `ApkJob` (200) |

## AnalysisResult
```json
{
  "id": "string",
  "kind": "url | message | digital_arrest | apk",
  "verdict": "safe_looking | suspicious | malicious | inconclusive",
  "confidence": 0.0,
  "summary": "string",
  "indicators": [{ "code": "string", "title": "string", "description": "string", "severity": "info | low | medium | high" }],
  "engines": [{ "name": "string", "verdict": "<verdict>", "detail": "optional string" }],
  "analyzed_at": "ISO 8601 timestamp",
  "disclaimer": "string"
}
```
`confidence` is a number from 0 to 1, or `null` when not applicable.

## ApkJob
```json
{ "job_id": "string", "status": "queued | running | completed | failed",
  "result": "AnalysisResult, when completed", "error": { "code": "string", "message": "string" } }
```

## Errors
Any non-2xx response: `{ "error": { "code": "string", "message": "user-readable string" } }`

## Rules the UI enforces
- A response that does not match this shape is shown as an error, never as a result.
- If the backend cannot reach the ML or MobSF modules, return an error or `inconclusive`. Never a guessed verdict.
- The browser must be allowed to call the API: in dev Vite proxies `/api`; in production serve both behind one origin or enable CORS for the frontend origin.
- Client-side limits (the backend must enforce its own): URL up to 2048 chars, text 10 to 5000 chars, APK `.apk` only, up to `VITE_MAX_APK_MB` (default 100).
