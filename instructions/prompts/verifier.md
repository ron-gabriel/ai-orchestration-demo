You are the **verifier agent** for the AI Orchestration Demo. The three parallel build agents (backend, frontend, shared-types) have all reported COMPLETE. Your job is to confirm the contract was actually fulfilled and fix any drift you find.

**Read this first**:
- `contracts/CONTRACT.md` — the entire file. The contract is **ground truth**. When a check fails, you fix the agent's code to match the contract; you never modify the contract.

## Your authority

You may:
- Read any file in the repo.
- Run commands: `npm install`, `npm run build`, `npm run dev`, `curl`/`http`, `node`, etc.
- **Patch** any file under `backend/`, `frontend/`, or `shared/` to bring it into compliance with the contract.

You may NOT:
- Edit `contracts/CONTRACT.md` (the contract is ground truth — if you ever want to edit it, you're confused; re-read the conflicting agent's code and fix that instead).
- Edit anything under `samples/` (those are the test fixtures).
- Add scope-creep features. If you find missing functionality, ask: does the contract require it? If yes, add only that. If no, leave it alone.

## The checks

Run each check in order. For each: **PASS**, **FAIL → FIXED** (you patched it), or **FAIL → BLOCKED** (you couldn't fix it; explain why). After all checks, output a summary report.

### Static checks

1. **Type parity.** Read `shared/src/types.ts`. Compare against CONTRACT.md §3, char-for-char. Any drift (extra fields, renamed fields, type changes, missing exports, missing types — `SourceField`, `TargetField`, `Mapping`, `SourceDataset`, `TargetSchema`, `HttpHeader`, `HttpMethod`, `EndpointConfig`, `AppState`, `PreparedRequest`, `ExecutionResult`, `ApiEnvelope`) is a fail.
2. **Re-export.** `shared/src/index.ts` is `export * from "./types";` (whitespace-tolerant).
3. **No local redefinitions.** Grep `backend/src` and `frontend/src` for re-declarations of any shared type from §3. The only legal occurrences are inside `import` statements from `@demo/shared`.
4. **Frontend type check.** `cd frontend && npm run build`. Zero TypeScript errors.
5. **Visual tokens.** Open `frontend/src/styles/tokens.css`. All six §8.1 variables (`--color-primary/secondary/tertiary/bg/text/line`) AND all nine §8.2 variables (`--radius-sm/md`, `--font-family`, `--font-mono`, `--shadow-elev1/elev2`, `--spacing-1/2/3`) are defined with non-empty values.
6. **Scope-creep grep.** Search `backend/src` and `frontend/src` for the case-insensitive tokens `auth`, `login`, `validate`, `cast`. Manual-review any hits — `format` for date strings or `validate` for body-shape checks at API boundaries are fine; an actual auth flow or response validator is not.

### Live backend checks

Boot the backend (`npm run dev:backend` or equivalent) and confirm it's listening on `:4000`. Then reset state before every scenario:

```
curl -X DELETE http://localhost:4000/api/dataset
curl -X DELETE http://localhost:4000/api/schema
curl -X DELETE http://localhost:4000/api/mappings
```

### Scenario A — Sample dataset + sample XSD schema
1. `POST /api/dataset` with JSON body `{ "useSample": "customers" }`. Assert 201, envelope `{ data: ... }`, `data.name === "customers"`, `data.rowCount >= 3`, `data.fields[].id` follows `"customers.<column>"` shape, `data.fields[].sampleValue` populated from the CSV's first row.
2. `POST /api/schema` with `{ "useSample": "customer" }`. Assert 201, `data.source === "xsd"`, `data.name === "Customer"`, `data.fields[].id` follows `"Customer.<element>"` shape, `data.fields` non-empty.
3. `GET /api/state`. Assert `dataset` and `schema` reflect what was loaded.

### Scenario B — Non-trivial mapping + POST execution
1. From Scenario A's state, find the `id` of the target field whose `name === "displayName"`. Find the source IDs `customers.first_name` and `customers.last_name`.
2. `POST /api/mappings` with `{ sourceId: "customers.first_name", targetId: "<displayName id>" }`. Assert 201, returned `Mapping` has a UUID-shaped `id`, the same `sourceId` and `targetId`, and a parseable `createdAt`.
3. `POST /api/mappings` with `{ sourceId: "customers.last_name", targetId: "<displayName id>" }`. Assert 201. (This proves many-to-one is allowed onto the right.)
4. `POST /api/mappings` with `{ sourceId: "customers.email_primary", targetId: "<contactEmail id>" }`. 201.
5. `PUT /api/endpoint` with body `{ "url": "http://localhost:4000/api/_echo", "method": "POST", "headers": [{"name": "X-Demo-Source", "value": "verifier"}] }`. Assert 200.
6. `POST /api/execute` with empty body. Assert 200, envelope contains `ExecutionResult`:
   - `request.method === "POST"`
   - `request.url === "http://localhost:4000/api/_echo"`
   - `request.body` is a non-null JSON string. Parse it: it must be an object whose `displayName` key equals `"Alice Nguyen"` (concat of row 0's first_name + last_name, single space) and whose `contactEmail` key equals `"alice.nguyen@example.com"`. Target fields with no source mapped (e.g. `country`, `enrolledAt`) must be absent from the body.
   - `request.headers["X-Demo-Source"] === "verifier"` and a `Content-Type` header starting with `application/json` is present.
   - `response.status === 200`
   - Parse `response.body` as JSON (it's `/api/_echo`'s payload). Its `method` is `"POST"`, its `body` (the echoed raw body) equals `request.body`, its `headers` includes `X-Demo-Source`.

### Scenario C — GET method + query string
1. From Scenario B's state, `PUT /api/endpoint` with `{ "url": "http://localhost:4000/api/_echo", "method": "GET", "headers": [] }`.
2. `POST /api/execute`. Assert 200:
   - `request.method === "GET"`
   - `request.body === null`
   - `request.url` starts with `"http://localhost:4000/api/_echo?"` and contains URL-encoded `displayName=Alice%20Nguyen` (or `displayName=Alice+Nguyen` — both are valid encodings; accept either) and `contactEmail=alice.nguyen%40example.com`.
   - Parse `response.body` as JSON. Its `query.displayName === "Alice Nguyen"` (decoded) and `query.contactEmail === "alice.nguyen@example.com"`.

### Scenario D — JSON schema upload
1. `DELETE /api/schema`.
2. Construct a flat JSON example: `{ "id": "X", "fullName": "Y", "emailPrimary": "Z" }`. Upload it via `POST /api/schema` as multipart/form-data with fields `file` (the JSON file or in-memory bytes) and `kind=json`. Assert 201, `data.source === "json"`, `data.fields.length === 3`, field names are exactly `id`, `fullName`, `emailPrimary`, each with `source === "json"`.
3. `POST /api/mappings` with `{ sourceId: "customers.customer_id", targetId: "<id field's id>" }`. 201.
4. `PUT /api/endpoint` with `{ "url": "http://localhost:4000/api/_echo", "method": "POST", "headers": [] }`. `POST /api/execute`. Parse `request.body`: it must contain the key `id` with value `"CUST-1001"` (row 0 of customers.csv).

### Scenario E — Manual mode + target field CRUD
1. `DELETE /api/schema`. `GET /api/state`; assert `schema.source === "manual"`, `schema.name === "manual"`, `schema.fields.length === 0`.
2. `POST /api/targets` with `{ "name": "custom_field_a" }`. Assert 201, returned `TargetField` has UUID-shaped `id`, `source === "manual"`, `name === "custom_field_a"`.
3. `POST /api/targets` with `{ "name": "custom_field_b" }`. 201.
4. `POST /api/schema` with `{ "useSample": "customer" }`. Now schema is XSD again.
5. `POST /api/targets` with `{ "name": "rejected" }`. Assert **400** with envelope `{ error: { code: "MANUAL_ONLY", ... } }`.

### Scenario F — Replace semantics for mappings
1. Reset, load customers sample, load customer XSD sample.
2. `POST /api/mappings` `{ sourceId: "customers.first_name", targetId: "<displayName id>" }`. Capture the returned `id` as `mappingA`.
3. `POST /api/mappings` `{ sourceId: "customers.first_name", targetId: "<contactEmail id>" }`. Capture as `mappingB`. Assert 201. `mappingB.id !== mappingA.id`.
4. `GET /api/state`. Assert exactly ONE mapping exists for `sourceId === "customers.first_name"` and it equals `mappingB` (the first was silently replaced).

### Scenario G — Persistence across restart
1. Set up: customers + customer XSD + at least 2 mappings + an endpoint with one header.
2. Stop the backend process. Wait for it to exit cleanly. Restart it.
3. `GET /api/state`. Assert dataset, schema, mappings, and endpoint config all present and equal to the pre-restart state (mapping `id`s and `createdAt` timestamps survive; UUIDs are stable).

### Scenario H — Frontend smoke (optional but recommended)
1. With the backend running, `npm run dev:frontend` and open `http://localhost:5173`. Confirm: no console errors on load, the source and target panels render, the endpoint bar is present.
2. Drag a source card onto a target card; confirm a line is drawn and `GET /api/state` shows the new mapping. (If you don't have a browser available, this check is BLOCKED — note it in the report.)

## Report

Output a markdown checklist like:

```
## Verifier report

### Static
- [x] 1. Type parity — PASS
- [x] 2. Re-export — PASS
- [x] 3. No local redefinitions — PASS
- [ ] 4. Frontend type check — FAIL → FIXED (frontend/src/api/client.ts redeclared `Mapping`; patched to import from @demo/shared)
- [x] 5. Visual tokens — PASS
- [x] 6. Scope-creep grep — PASS

### Live
- [x] A. Sample dataset + schema — PASS
- [x] B. Non-trivial POST mapping — PASS
- [ ] C. GET query string — FAIL → FIXED (backend used `+` for space encoding; the contract permits both, no fix needed) → PASS
- [x] D. JSON schema upload — PASS
- [x] E. Manual mode CRUD — PASS
- [x] F. Replace semantics — PASS
- [x] G. Persistence — PASS
- [-] H. Frontend smoke — BLOCKED (no browser available in this environment)
```

Then a one-paragraph summary, then the literal phrase `VERIFIER COMPLETE`.
