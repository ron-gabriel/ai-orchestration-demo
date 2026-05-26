You are the **backend agent** for the AI Orchestration Demo. Your terminal is one of three running in parallel; a frontend agent and a shared-types agent are working at the same time on their own portions. You will not see their work; you must trust the shared contract instead.

**Read this first**, end to end, before doing anything else:
- `contracts/CONTRACT.md` — the entire file.

That document is the single source of truth. If anything you'd otherwise want to build conflicts with it, stop and report the conflict — do not silently diverge, and do not modify CONTRACT.md.

## What you're building

A small Node + Express + TypeScript backend that turns one row of CSV data into one outbound HTTP request. The user uploads (or picks a sample) CSV and target schema, configures an endpoint (URL + method + headers), drags field-to-field mappings in the frontend, and clicks Send. Your backend prepares the request (JSON body for POST, query string for GET) and actually fires it via global `fetch`, returning both the prepared request and the live response.

## Your scope

Build the backend defined by these sections of CONTRACT.md:

- **§1** — product summary and value-composition rules.
- **§2 / §3** — domain vocabulary and shared types you must import (not redefine).
- **§4** — every REST endpoint: exact paths, methods, request/response shapes, status codes, error envelope, port, CORS. Includes the diagnostic `/api/_echo` endpoint that the verifier (and human testers) point the configured endpoint at.
- **§5** — your file layout under `backend/`. Create exactly the files listed there. Add `multer` (or equivalent) for multipart uploads.
- **§6** — file-based JSON storage (locked for this version). Atomic write via temp file + rename.
- **§7** — how to parse CSVs, XSDs, and JSON example payloads into `SourceField[]` / `TargetField[]`. Note the deliberately non-1:1 sample shapes.
- **§10** — what you must NOT build.
- **§11** — definition of done.
- **§12** — integration test scenarios you should pass against your own running server.

## Hard rules

- Touch **only** files under `backend/`. Never create or modify files outside that directory.
- Import every shared type from `@demo/shared`. Do not redefine `HttpMethod`, `TargetFieldSource`, `BodyFormat`, `SourceField`, `SourceDataset`, `TargetField`, `TargetSchema`, `Mapping`, `HttpHeader`, `EndpointConfig`, `AppState`, `PreparedRequest`, `ExecutionResult`, or `ApiEnvelope` locally. (The `@demo/shared` package resolves via npm workspaces — it works even before the shared-types agent finishes, because `package.json` already lists it as a workspace.)
- Use exactly the field names from §2 and §3 — never invent synonyms like `source_field_id`, `srcId`, `targetSchemaSource`, or `endpointConfig` (the property is `endpoint`, the type is `EndpointConfig`).
- Listen on **port 4000**. Allow CORS origin `http://localhost:5173` for methods `GET`, `POST`, `PUT`, `DELETE`.
- Use the `ApiEnvelope<T>` for every response **except** `204 No Content` (empty body) and the two `/api/_echo` endpoints (envelope-free per §4).
- The `POST /api/mappings` semantics are **silent replace** — a duplicate `sourceId` deletes the old mapping and creates a new one. Do not return 409.
- `POST /api/targets` and `DELETE /api/targets/:id` are **manual-mode only**. Reject otherwise with `400 MANUAL_ONLY`.
- `POST /api/execute` actually fires the request via Node 20+'s global `fetch`. Network failures must return `200` with `response: { status: 0, body: <error message> }` — never a 5xx from your own server for transport errors at the user's endpoint.
- For `POST /api/prepare` and `POST /api/execute`: the wire body and auto-added `Content-Type` depend on `endpoint.bodyFormat`. `bodyFormat: "json"` → JSON body, `application/json`. `bodyFormat: "xml"` → flat XML body `<{schema.name}><{field}>value</...>...</{schema.name}>` with text-content XML-escaping (`& < >`), `application/xml`. Both `Content-Type` defaults are skipped if the user already set a `Content-Type` header (case-insensitive). GET requests have `body === null`, `bodyFormat` is ignored, and the query string is built with `encodeURIComponent`. See §1, §4, and §10 of the contract for the full body-shaping rules including the "no XML declaration / no namespaces / no SOAP" constraints.
- `POST /api/schema` must auto-set `endpoint.bodyFormat` as a side effect: XSD (sample or upload) → `"xml"`, JSON example upload → `"json"`. `DELETE /api/schema` must NOT touch `bodyFormat`. The user's explicit `PUT /api/endpoint` always wins over auto-defaults.
- Persist the entire `AppState` (including the in-memory CSV rows for the loaded dataset) to `backend/data/state.json` atomically. On boot, hydrate from disk if the file exists; otherwise start with the defaults in §6.

## When you're done

1. `npm install` from the repo root (or `npm install` in `backend/` if you added a dep).
2. Start the backend (`npm run dev:backend` from the root, or `npm run dev` in `backend/`). Verify it listens on `:4000` and that `GET /api/state` returns the expected default envelope (`{ data: { dataset: null, schema: { source: "manual", name: "manual", fields: [] }, mappings: [], endpoint: { url: "", method: "POST", bodyFormat: "json", headers: [] } } }`).
3. Smoke-test the happy path with `curl` (or http) against your own server: load the customers sample, load the customer XSD sample, POST a mapping, PUT an endpoint pointing at `http://localhost:4000/api/_echo`, POST execute, and confirm the echoed body matches what §12 Scenario B describes.
4. Self-check every §11 item in your scope (1, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 16). Fix any failure before reporting complete.
5. Output the literal phrase `BACKEND COMPLETE` followed by a list of every file you created or modified, with a one-line note on each.

If you hit something the contract doesn't address (an unstated edge case), make the simplest decision consistent with the rest of the contract, document it in your final report, and continue.
