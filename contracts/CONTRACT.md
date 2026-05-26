# CONTRACT.md

**This document is the single source of truth for the AI Orchestration Demo app.**
All sub-agents (backend, frontend, shared-types, verifier) read this contract and build from it.
The orchestrator agent fills in the `[FILLABLE]` sections during the user interview and otherwise leaves the document alone.

---

## §0 — How to read this document  `[LOCKED]`

Section headers are tagged either `[LOCKED]` (do not modify under any circumstance) or `[FILLABLE: <description>]` (the orchestrator edits this section once, before any sub-agent starts).

If you are a sub-agent and the contract conflicts with something you'd otherwise want to do — **stop and report the conflict to the user**. Do not silently diverge. The contract beats your intuition. If the contract is genuinely wrong, escalate; do not unilaterally rewrite it.

If you are the orchestrator and a `[LOCKED]` section needs to change to accommodate the user's request, **stop and tell the user** — the demo is designed around these locked invariants and changing them defeats the lesson.

---

## §1 — Product summary  `[LOCKED]`

A **CSV-to-HTTP-request mapping tool**. The app helps the user wire a tabular data source into an outbound HTTP API call by mapping CSV columns onto request fields.

The user flow:

1. **Load a source dataset.** Either pick one of the bundled sample CSVs in `samples/` or upload their own CSV. The app parses the header row to derive a list of *source fields* (one per column) and keeps the row data in memory.
2. **Load a target schema** (or skip this step). The schema describes the shape of the HTTP request body / query the user wants to build. Three ways to obtain it:
   - **XSD upload** (or pick a bundled sample XSD). The app shallow-parses the top-level `<xs:element>` children of the first `<xs:complexType><xs:sequence>` into *target fields*.
   - **JSON example upload.** The user uploads an example JSON object (NOT a JSON Schema document — just an example payload). The app reads the top-level keys as target field names and infers a coarse type from each value.
   - **Manual mode.** No schema uploaded. The user adds target fields by name, one at a time. This is also the default state on a fresh boot.
3. **Configure the endpoint.** The user enters a URL, picks a method (`GET` or `POST`), and adds zero or more HTTP headers (name + value).
4. **Map fields.** The user drags a source field (left panel) onto a target field (right panel). Each drop creates or replaces a *mapping*. Mappings are rendered as SVG lines between the panels.
5. **Prepare / execute.** The app shows a live preview of the prepared HTTP request (URL with query string for `GET`, JSON body for `POST`, plus headers) computed from one row of the source data. The user clicks **Send** to actually fire the request against the configured endpoint and see the live response.

**Cardinality rule.** Each source field maps to at most one target. A target field may receive many sources. Dragging from a source that already has a mapping **replaces** the previous mapping (silent replace; the backend returns 201 with the new mapping). There is no error response for "duplicate source"; replacement is the correct behavior.

**Value-composition rule.** When the request is prepared, each mapped target field's value is the source value(s) from the chosen row, concatenated with a single space when multiple sources map to that target. Target fields with no mapped sources are **omitted** from the prepared request entirely (no `null`, no empty string). No casting, no formatting, no expression language — just copy-and-concat.

**Request shaping.** The wire format of a `POST` body is controlled by `EndpointConfig.bodyFormat` (`"json"` or `"xml"`). The format is **auto-set** when a schema is loaded — XSD uploads/samples set it to `"xml"` because XSDs describe XML wire formats, JSON uploads set it to `"json"` — but the user can override it at any time via the EndpointBar toggle (so the field is auto-defaulted, not locked). Clearing the schema (returning to manual mode) leaves `bodyFormat` unchanged.

- `POST` + `bodyFormat: "json"`: the body is a flat JSON object `{ targetFieldName: value, ... }`. `Content-Type: application/json` is added automatically (the user's headers can override, case-insensitive).
- `POST` + `bodyFormat: "xml"`: the body is a flat XML document `<{schema.name}><{targetFieldName}>value</{targetFieldName}>...</{schema.name}>`. Text content is XML-escaped (`&` → `&amp;`, `<` → `&lt;`, `>` → `&gt;`); element/attribute names are not escaped (they come from the schema and the contract's vocabulary rules, not from user data). `Content-Type: application/xml` is added automatically (user override applies the same way). The XML declaration `<?xml version="1.0" encoding="UTF-8"?>` is NOT added — keep the body lean and let the receiving server infer. No namespaces, no SOAP envelope, no attributes — see §10.
- `GET` (either `bodyFormat`): the prepared URL has a query string `?targetFieldName=value&...` (RFC 3986 percent-encoded; spaces may encode as `%20` or `+`). No request body. `bodyFormat` is irrelevant for GET.

The bundled samples are deliberately NOT 1:1: the CSVs have many columns; the XSDs and the suggested JSON shapes have fewer, differently-named fields, several of which require concatenation. Mapping is real work, not just dragging left-to-right.

---

## §2 — Domain vocabulary  `[LOCKED]`

Use these exact names everywhere. Synonyms are forbidden.

| Concept | Canonical name | Type / format |
|---|---|---|
| A column from the loaded CSV | `SourceField` | TS interface, see §3 |
| A field in the target request | `TargetField` | TS interface, see §3 |
| The loaded CSV as a whole (metadata + fields; rows live server-side) | `SourceDataset` | TS interface, see §3 |
| The loaded target schema as a whole | `TargetSchema` | TS interface, see §3 |
| A connection from a source field to a target field | `Mapping` | TS interface, see §3 |
| One HTTP header (name + value) | `HttpHeader` | TS interface, see §3 |
| HTTP method allowed for the user-configured endpoint | `HttpMethod` | `"GET" \| "POST"` |
| The user-configured outbound endpoint | `EndpointConfig` | TS interface, see §3 |
| Aggregate of all server state visible to the client | `AppState` | TS interface, see §3 |
| The HTTP request the backend computed from a single CSV row | `PreparedRequest` | TS interface, see §3 |
| The result of actually firing a `PreparedRequest` at the user's endpoint | `ExecutionResult` | TS interface, see §3 |
| Identifier for a source field | `sourceId` (on `Mapping`); `id` (on `SourceField`) | `string` — format `"<datasetName>.<columnName>"` exactly as it appears in the CSV header, e.g. `"customers.first_name"` |
| Identifier for a target field (XSD or JSON source) | `targetId` (on `Mapping`); `id` (on `TargetField`) | `string` — format `"<schemaName>.<fieldName>"`, e.g. `"Customer.displayName"` |
| Identifier for a manually-added target field | `id` (on `TargetField`) | `string` — UUID v4 (server-generated) |
| Identifier for a mapping | `id` (on `Mapping`) | `string` — UUID v4 (server-generated) |
| Where a target field came from | `source` (on `TargetField` and `TargetSchema`) | `"xsd" \| "json" \| "manual"` |
| The name a source CSV is loaded under | `dataset` (on `SourceField`); `name` (on `SourceDataset`) | `string` — for bundled samples see §7; for uploads, the filename without extension |
| The name a target schema is loaded under | `schema` (on `TargetField`); `name` (on `TargetSchema`) | `string` — for bundled XSDs see §7; for uploads, filename without extension; in manual mode the literal `"manual"` |

**Forbidden synonyms** (do not invent these — if you see one in code, replace it):
`source_field`, `srcId`, `input_field`, `from_field`, `csv_field`, `targetField` (un-camelcased), `dest_field`, `to_field`, `xsd_field`, `link`, `connection`, `association`, `mapping_id` (use `id`), `dataset_name`, `schema_name`, `endpointConfig` (the type IS `EndpointConfig` — but property/variable names use `endpoint`), `requestConfig`, `apiCall`, `apiRequest`, `headerList`, `headerArray` (use `headers`).

---

## §3 — Shared TypeScript types  `[LOCKED]`

The file `shared/src/types.ts` must export **exactly** these types, character-for-character. The shared-types agent copies them verbatim; backend and frontend import them via `@demo/shared`.

```ts
export type HttpMethod = "GET" | "POST";

export type TargetFieldSource = "xsd" | "json" | "manual";

export type BodyFormat = "json" | "xml";

export interface SourceField {
  id: string;            // "<datasetName>.<columnName>", e.g. "customers.first_name"
  dataset: string;       // dataset name, e.g. "customers"
  name: string;          // CSV column header, verbatim
  sampleValue: string | null;
}

export interface SourceDataset {
  name: string;          // dataset name (sample name or uploaded filename without extension)
  rowCount: number;      // number of data rows (header excluded)
  fields: SourceField[]; // ordered as the CSV columns
}

export interface TargetField {
  id: string;            // "xsd"/"json": "<schemaName>.<fieldName>". "manual": UUID v4.
  source: TargetFieldSource;
  schema: string;        // schema name; literal "manual" when source === "manual"
  name: string;          // field name as it should appear in the prepared request
  fieldType: string | null; // xsd: the xs:type (e.g. "xs:string"). json: inferred JS type ("string" | "number" | "boolean" | "null" | "object" | "array"). manual: null.
  required: boolean;     // xsd: true if minOccurs absent or >= 1. json/manual: false.
}

export interface TargetSchema {
  source: TargetFieldSource;
  name: string;          // schema name; literal "manual" when source === "manual"
  fields: TargetField[]; // ordered as in source schema, or insertion order for manual
}

export interface Mapping {
  id: string;            // UUID v4, server-generated
  sourceId: string;      // SourceField.id
  targetId: string;      // TargetField.id
  createdAt: string;     // ISO-8601 UTC
}

export interface HttpHeader {
  name: string;
  value: string;
}

export interface EndpointConfig {
  url: string;           // empty string on fresh boot — the frontend may render a placeholder
  method: HttpMethod;
  bodyFormat: BodyFormat; // controls POST body wire format; auto-set on schema load (xsd→xml, json→json), user-overridable
  headers: HttpHeader[];
}

export interface AppState {
  dataset: SourceDataset | null; // null when no dataset is loaded
  schema: TargetSchema;          // never null — defaults to { source: "manual", name: "manual", fields: [] }
  mappings: Mapping[];
  endpoint: EndpointConfig;      // never null — defaults to { url: "", method: "POST", bodyFormat: "json", headers: [] }
}

export interface PreparedRequest {
  method: HttpMethod;
  url: string;                       // for GET: includes the query string. for POST: bare URL.
  headers: Record<string, string>;   // includes user-configured headers; for POST, "Content-Type" is auto-added (application/json for bodyFormat=json, application/xml for bodyFormat=xml) unless the user already set it (case-insensitive)
  body: string | null;               // POST: serialized body (JSON for bodyFormat=json, XML for bodyFormat=xml). GET: null.
  rowIndex: number;                  // which row of the dataset this request was prepared from (0-based)
}

export interface ExecutionResult {
  request: PreparedRequest;
  response: {
    status: number;  // HTTP status code from the endpoint; 0 when the request failed before a response was received (DNS, connect refused, timeout, etc.)
    body: string;    // raw response body as text; on transport failure this is the error message
  };
}

export type ApiEnvelope<T> =
  | { data: T }
  | { error: { code: string; message: string } };
```

The file `shared/src/index.ts` must re-export all of these:

```ts
export * from "./types";
```

Neither the backend nor the frontend may redefine these types locally. They must `import { ... } from "@demo/shared";`.

---

## §4 — REST API contract  `[LOCKED]`

Backend runs on `http://localhost:4000`. Frontend dev server runs on `http://localhost:5173` (Vite default). CORS on the backend allows origin `http://localhost:5173` and the methods `GET`, `POST`, `PUT`, `DELETE`.

All responses use the envelope `ApiEnvelope<T>` (see §3). Successful responses set HTTP status as documented; error responses use a 4xx/5xx status and the `{ error: ... }` shape with `code` (a stable machine-readable string like `"INVALID_BODY"`) and `message` (human-readable). **Exception:** `204 No Content` responses have no body at all (envelope-free, per HTTP spec). Also exception: `GET /api/_echo` and `POST /api/_echo` are diagnostic endpoints that do NOT use the envelope (see below).

### Endpoints

| Method | Path | Request body | Success status | Success response (`data` shape) |
|---|---|---|---|---|
| `GET` | `/api/state` | — | 200 | `AppState` |
| `POST` | `/api/dataset` | see below | **201** | `SourceDataset` |
| `DELETE` | `/api/dataset` | — | **204** | *no body* |
| `GET` | `/api/sources` | — | 200 | `SourceField[]` (empty array when no dataset loaded) |
| `POST` | `/api/schema` | see below | **201** | `TargetSchema` |
| `DELETE` | `/api/schema` | — | **204** | *no body* (resets schema to manual empty) |
| `GET` | `/api/targets` | — | 200 | `TargetField[]` |
| `POST` | `/api/targets` | `{ name: string }` | **201** | `TargetField` (manual mode only) |
| `DELETE` | `/api/targets/:id` | — | **204** | *no body* (manual mode only; also deletes any mappings pointing at it) |
| `GET` | `/api/mappings` | — | 200 | `Mapping[]` |
| `POST` | `/api/mappings` | `{ sourceId: string, targetId: string }` | **201** | `Mapping` |
| `DELETE` | `/api/mappings/:id` | — | **204** | *no body* |
| `DELETE` | `/api/mappings` | — | **204** | *no body* (clears all mappings) |
| `GET` | `/api/endpoint` | — | 200 | `EndpointConfig` |
| `PUT` | `/api/endpoint` | `EndpointConfig` | 200 | `EndpointConfig` (the saved value) |
| `POST` | `/api/prepare?row=<n>` | — | 200 | `PreparedRequest` |
| `POST` | `/api/execute?row=<n>` | — | 200 | `ExecutionResult` |
| `GET` | `/api/_echo` | — | 200 | **envelope-free** echo JSON (see below) |
| `POST` | `/api/_echo` | any | 200 | **envelope-free** echo JSON (see below) |

### Specific semantics

#### `POST /api/dataset`
Two acceptable request shapes:
- `Content-Type: application/json` with body `{ "useSample": "customers" | "orders" }` — loads the corresponding bundled CSV from `samples/`.
- `multipart/form-data` with a `file` part whose filename ends in `.csv`. The dataset `name` is the filename without extension; non-`[a-zA-Z0-9_-]` characters are replaced with `_`.

Errors: `400 INVALID_BODY` if neither shape matches; `400 UNKNOWN_SAMPLE` if `useSample` is not a known sample name; `400 EMPTY_CSV` if the CSV has no header row.

Side effect: replaces any previously-loaded dataset. Mappings whose `sourceId` no longer matches any loaded source field are dropped silently (see "On boot" in §6 — same rule applies).

#### `POST /api/schema`
Two acceptable request shapes:
- `Content-Type: application/json` with body `{ "useSample": "customer" | "order" }` — loads the bundled XSD from `samples/`. Resulting `source` is `"xsd"`.
- `multipart/form-data` with parts `file` (the uploaded schema) and `kind` (the literal string `"xsd"` or `"json"`).
  - `kind=xsd`: parse the XSD per §7. Resulting `source` is `"xsd"`.
  - `kind=json`: parse the file as a JSON object. Each top-level key becomes one `TargetField` whose `name` is the key, whose `fieldType` is the JS-side type of the value (`"string" | "number" | "boolean" | "null" | "object" | "array"`), whose `required` is `false`, and whose `id` is `"<schemaName>.<key>"`. Schema `name` = filename without extension (sanitized as in dataset upload) or `"request"` if missing.

Errors: `400 INVALID_BODY`, `400 UNKNOWN_SAMPLE`, `400 UNKNOWN_KIND`, `400 INVALID_SCHEMA` (parse failure).

Side effect: replaces any previously-loaded schema. Mappings whose `targetId` no longer matches any loaded target field are dropped silently. **Also auto-sets `endpoint.bodyFormat`**: XSD load (sample or upload) sets it to `"xml"`; JSON load sets it to `"json"`. This is a default — the user can override at any time via `PUT /api/endpoint`. (Manual mode does not change `bodyFormat`; see `DELETE /api/schema` below.)

#### `DELETE /api/schema`
Resets `schema` to `{ source: "manual", name: "manual", fields: [] }`. Mappings that pointed at the prior schema's fields are dropped silently. Does NOT change `endpoint.bodyFormat` — whatever the user last had (or whatever the last schema auto-set) carries over into manual mode, where they can keep tweaking it.

#### `POST /api/targets`
Allowed only when `schema.source === "manual"`. Otherwise returns `400 MANUAL_ONLY`. On success: appends a new `TargetField` with a server-generated UUID `id`, `source: "manual"`, `schema: "manual"`, `fieldType: null`, `required: false`, and the supplied `name`. The new field is appended to `schema.fields`.

Validation: `name` must be a non-empty string of length ≤ 100; otherwise `400 INVALID_BODY`.

#### `DELETE /api/targets/:id`
Allowed only when the matched field has `source === "manual"`. Otherwise `400 MANUAL_ONLY`. If no field matches, `404 NOT_FOUND`. On success: removes the field from `schema.fields` AND deletes any mapping whose `targetId` equals this id.

#### `POST /api/mappings`
If a `Mapping` already exists with the provided `sourceId`, the backend **deletes the old mapping and creates a new one** (silent replace). Returns `201` with the new mapping. Do NOT return 409. Validate that both `sourceId` and `targetId` exist; otherwise `400 UNKNOWN_FIELD`. Returns `400 NO_DATASET` if no dataset is loaded (no source fields can possibly exist).

#### `PUT /api/endpoint`
Replaces the entire `EndpointConfig`. Validates: `url` is a string (may be empty — empty signals "not yet configured" and is allowed for partial-fill UX); `method` is `"GET"` or `"POST"`; `bodyFormat` is `"json"` or `"xml"`; `headers` is an array of `{ name: string, value: string }` with non-empty `name`s. Otherwise `400 INVALID_BODY`. The user's explicit choice here overrides any auto-default set by a prior `POST /api/schema` — i.e. the user can upload an XSD and then PUT `bodyFormat: "json"` to send JSON to that XML schema if they really want to.

#### `POST /api/prepare?row=<n>` and `POST /api/execute?row=<n>`
The `row` query parameter is an integer in `[0, dataset.rowCount - 1]`. If missing, defaults to `0`. Out-of-range values are clamped to the boundary. If no dataset is loaded, both return `400 NO_DATASET`. If `endpoint.url` is empty, both return `400 NO_ENDPOINT_URL`.

Preparation algorithm (used by both):
1. Take row `n` of the dataset.
2. For each `TargetField`, find all mappings with `targetId === field.id`. If none, skip the field. Otherwise: for each such mapping, look up the row value at `SourceField.name`. Concatenate values (in mapping-creation order) with a single space.
3. Build the request:
   - `headers`: start from the user-configured `headers` (as a `Record<string, string>` — duplicate `name`s, last write wins, case-insensitive comparison). If method is `POST` and the headers do NOT already contain a key whose lowercased name is `content-type`, add `"Content-Type": "application/json"` when `bodyFormat === "json"` or `"Content-Type": "application/xml"` when `bodyFormat === "xml"`.
   - For `POST` + `bodyFormat: "json"`: `body` is `JSON.stringify` of the assembled `{ [targetField.name]: value }` object (target fields preserved in `schema.fields` order). When no mappings produced values, the body is the literal `"{}"`. `url` is the bare endpoint URL.
   - For `POST` + `bodyFormat: "xml"`: `body` is a string `<{schema.name}><{targetField.name}>{xmlEscape(value)}</{targetField.name}>...</{schema.name}>` with children in `schema.fields` order. `xmlEscape` replaces `&` → `&amp;`, `<` → `&lt;`, `>` → `&gt;` in text content only. When no mappings produced values, the body is the self-closing `<{schema.name}/>`. No XML declaration, no namespaces, no attributes, no whitespace between tags (it's a wire format, not a pretty-printed document — the OutputPane pretty-prints for display). `url` is the bare endpoint URL.
   - For `GET` (either `bodyFormat`): `body` is `null`. `url` is the endpoint URL with `?key=value&...` appended, percent-encoded via `encodeURIComponent`. If the assembled object is empty (no mappings produced values), `url` has no `?` suffix at all.

For `/api/execute`: after preparing the request, actually fire it (e.g. via Node 20+'s global `fetch`). Capture status and response body text. On transport failure (`fetch` threw), return `response: { status: 0, body: <error message string> }` and still respond `200` with the envelope.

#### `GET /api/_echo` and `POST /api/_echo`
Diagnostic endpoint used by the verifier and by users testing locally without an external API. These are the **only** endpoints that bypass the `ApiEnvelope`. They respond `200` with bare JSON:

```json
{
  "method": "<request method>",
  "url": "<full request url including query string>",
  "query": { /* parsed query params as a flat string-valued object */ },
  "headers": { /* request headers as a flat string-valued object */ },
  "body": "<raw request body as a string, or empty string for GET>"
}
```

Use it as a target URL when you want to confirm what the app would send without hitting a real API.

---

## §5 — File and directory layout  `[LOCKED]`

Each agent owns ONLY the files listed under its ownership block. Do not create files outside your block. Do not modify files in another agent's block.

### Backend agent owns:
```
backend/
  package.json                          # add real deps (express, cors, uuid, multer for multipart) here
  tsconfig.json
  src/
    index.ts                            # express app bootstrap, listens on :4000
    routes/
      state.ts                          # GET /api/state
      dataset.ts                        # POST /api/dataset, DELETE /api/dataset, GET /api/sources
      schema.ts                         # POST /api/schema, DELETE /api/schema, GET /api/targets, POST /api/targets, DELETE /api/targets/:id
      mappings.ts                       # GET / POST / DELETE /api/mappings, DELETE /api/mappings/:id
      endpoint.ts                       # GET /api/endpoint, PUT /api/endpoint
      execute.ts                        # POST /api/prepare, POST /api/execute
      echo.ts                           # GET /api/_echo, POST /api/_echo
    parse/
      csv.ts                            # parse CSV text -> { fields: SourceField[], rows: string[][] }
      xsd.ts                            # parse XSD text -> TargetField[]
      json-example.ts                   # parse JSON example -> TargetField[]
    prepare/
      build-request.ts                  # pure function: (state, rowIndex) => PreparedRequest
    storage/
      index.ts                          # AppState load / save, atomic write per §6
    state.ts                            # in-memory AppState singleton + helpers (loadFromDisk, persist)
  data/
    (storage files write here at runtime — see §6)
```

### Frontend agent owns:
```
frontend/
  package.json                          # add real deps here
  tsconfig.json
  vite.config.ts                        # already configured; do not change the /api proxy or port
  index.html
  src/
    main.tsx                            # mounts <App/>
    App.tsx                             # top-level layout per §8.3
    components/
      EndpointBar.tsx                   # URL + method + headers editor + Send button
      HeadersEditor.tsx                 # rows of name/value inputs with add/remove
      DatasetControls.tsx               # "load sample", "upload CSV", "clear" + status
      SchemaControls.tsx                # "load sample XSD", "upload XSD", "upload JSON", "clear" + status
      SourcePanel.tsx                   # left panel, draggable source field cards
      TargetPanel.tsx                   # right panel, drop-target cards + manual-add input when applicable
      MappingLines.tsx                  # SVG overlay between panels
      OutputPane.tsx                    # Prepared Request preview + Response (after Send)
      ManualTargetInput.tsx             # inline input shown in TargetPanel when schema.source === "manual"
    api/
      client.ts                         # fetch wrappers around §4 endpoints; unwraps ApiEnvelope
    state/
      useAppState.ts                    # custom hook(s) holding AppState + dispatchers
    styles/
      tokens.css                        # CSS variables from §8.1 (filled by orchestrator) + §8.2 (filled by frontend agent)
      global.css                        # base styles
```

### Shared-types agent owns:
```
shared/
  package.json                          # already named "@demo/shared", do not rename
  tsconfig.json
  src/
    types.ts                            # the verbatim contents of §3
    index.ts                            # re-exports everything from ./types
```

### Verifier agent owns:
- No source-code files. The verifier may run commands (npm scripts, curl), read all files in the repo to perform checks, and may **patch** any file in the three blocks above to bring it into compliance with the contract. The verifier must not modify CONTRACT.md and must not modify anything under `samples/`.

---

## §6 — Storage  `[LOCKED]`

The backend persists the entire `AppState` (dataset including its in-memory rows, schema, mappings, endpoint) to **`backend/data/state.json`**.

**Persisted shape.** The wire `SourceDataset` does not include row data (rows are server-side only), but the persisted state DOES — so the on-disk JSON has an extra `rows` array alongside the dataset:

```json
{
  "dataset": {
    "name": "customers",
    "rowCount": 5,
    "fields": [ /* SourceField[] */ ],
    "rows": [ ["CUST-1001", "Alice", ...], ["CUST-1002", "Bram", ...], ... ]
  },
  "schema": { /* TargetSchema */ },
  "mappings": [ /* Mapping[] */ ],
  "endpoint": { /* EndpointConfig */ }
}
```

When `dataset` is `null` (no dataset loaded), the on-disk value is `null` and there are no `rows`.

**Atomic write.** Every write must be: (1) serialize the new state to JSON, (2) write to `backend/data/state.json.tmp`, (3) `fs.rename` the temp file over the real file. Never write to `state.json` directly. This avoids corruption if the process dies mid-write.

**On boot.**
- If `backend/data/state.json` exists: load it. Drop any mapping whose `sourceId` or `targetId` no longer matches a loaded field (defensive: should not happen if the file is well-formed, but absorbs hand-edits).
- If it does not exist: initialize to defaults — `dataset: null`, `schema: { source: "manual", name: "manual", fields: [] }`, `mappings: []`, `endpoint: { url: "", method: "POST", bodyFormat: "json", headers: [] }`. The file is created on the first state-mutating request.

**No SQL option.** This version of the demo persists only to a local JSON file. (Adding a SQL backend later would require schema design for the dataset rows, which is out of scope for the demo.)

---

## §7 — Sample data  `[LOCKED]`

The repo ships with 4 files in `samples/`. They are bundled fixtures: the backend reads them only when the client explicitly requests a sample (via `{ "useSample": "<name>" }`) — never on startup.

| File | `useSample` value | Loaded as |
|---|---|---|
| `samples/customers.csv` | `"customers"` | `SourceDataset` with `name = "customers"` |
| `samples/orders.csv` | `"orders"` | `SourceDataset` with `name = "orders"` |
| `samples/customer.xsd` | `"customer"` | `TargetSchema` with `name = "Customer"`, `source = "xsd"` |
| `samples/order.xsd` | `"order"` | `TargetSchema` with `name = "Order"`, `source = "xsd"` |

**Sources are deliberately wider than targets.** `customers.csv` has 15 columns; `customer.xsd` defines 8 target fields. Several target fields require concatenation (e.g. `displayName` = `first_name + " " + last_name`, `addressBlock` = `street_address + " " + city + " " + state + " " + postal_code`), several others have no obvious 1:1 source (e.g. `contactEmail` is one of `email_primary` or `email_secondary` — both are valid mappings, and mapping both produces a space-joined concat). Some source columns have no target at all. This is the test case for "real mapping work."

### CSV parsing rules
- UTF-8, comma-delimited. The samples do not exercise quoted-comma fields; the backend agent may use a lightweight library (`papaparse`, `csv-parse`, etc.) or hand-roll a parser, as long as the sample files parse correctly.
- Header row is the first row. Every header cell becomes one `SourceField` whose `name` is the header verbatim and whose `id` is `"<datasetName>.<header>"`.
- `sampleValue` is the value of that column in the **first non-empty data row** (a `string`, exactly as it appears, no trimming beyond what CSV parsing already does). If the CSV has no data rows, `sampleValue` is `null`.
- `SourceDataset.rowCount` excludes the header row.

### XSD parsing rules (shallow)
- Read only the top-level `<xs:element>` children of the first `<xs:complexType><xs:sequence>` inside the document's root element. Nested complex types, attributes, `<xs:choice>`, `<xs:all>`, `<xs:group>`, and substitution groups are all **ignored**.
- For each such `<xs:element>`: `name` is the `name` attribute. `fieldType` is the `type` attribute (e.g. `"xs:string"`, `"xs:date"`). `required` is `true` if `minOccurs` is absent or `>= 1`, `false` if `minOccurs="0"`.
- `id` is `"<schemaName>.<name>"`. `schemaName` is the `name` attribute of the root element (e.g. `Customer`, `Order`).

### JSON example parsing rules
- The upload is parsed as JSON. Must be a non-null object (NOT an array, NOT a primitive). Otherwise `400 INVALID_SCHEMA`.
- Each top-level key becomes one `TargetField`. `name` = the key. `fieldType` = `typeof value` extended: `"string" | "number" | "boolean" | "null" | "object" | "array"` (use `Array.isArray` and `value === null` checks). `required` = `false` always.
- `id` is `"<schemaName>.<key>"`. `schemaName` = uploaded filename without extension (sanitized: non-`[a-zA-Z0-9_-]` → `_`); if no filename, the literal `"request"`.

---

## §8 — Visual design  `[FILLABLE: §8.1 colors and §8.2 look-and-feel only — §8.3 layout is LOCKED]`

### §8.1 — Color tokens  `[FILLABLE]`

`frontend/src/styles/tokens.css` must define these six CSS variables on `:root`. The orchestrator fills in hex values from the user's answer.

```css
:root {
  --color-primary:   <<<HEX>>>;   /* main action color: Send button, drag highlight, mapping lines, primary buttons */
  --color-secondary: <<<HEX>>>;   /* secondary accents: target panel header, selected mapping line */
  --color-tertiary:  <<<HEX>>>;   /* tertiary accents: source panel header, output-pane borders */
  --color-bg:        <<<HEX>>>;   /* page background */
  --color-text:      <<<HEX>>>;   /* primary text */
  --color-line:      <<<HEX>>>;   /* default (unselected) mapping line color in the SVG overlay */
}
```

### §8.2 — Look-and-feel  `[FILLABLE]`

The orchestrator writes ONE paragraph here that paraphrases the user's described visual mood (e.g., "minimal/flat", "playful/rounded", "terminal/monospace", "brutalist").

<<<LOOK_AND_FEEL_PARAGRAPH>>>

The frontend agent must translate that paragraph into concrete CSS values and add the following nine variables to `:root` in `tokens.css` alongside §8.1. All nine must be present and non-empty.

```css
:root {
  --radius-sm:    /* e.g., 0px for brutalist, 4px for minimal, 12px for playful */;
  --radius-md:    /* larger version of the same */;
  --font-family:  /* primary UI font, e.g., 'Inter, system-ui, sans-serif' */;
  --font-mono:    /* monospace font for the prepared-request and response panels, e.g., 'JetBrains Mono, ui-monospace, monospace' */;
  --shadow-elev1: /* e.g., 'none' or '0 1px 2px rgba(0,0,0,0.06)' */;
  --shadow-elev2: /* drop shadow for the output pane */;
  --spacing-1:    /* base spacing unit, e.g., 4px or 8px */;
  --spacing-2:    /* 2× base */;
  --spacing-3:    /* 3× base */;
}
```

The frontend agent documents (as a comment at the top of `tokens.css`) what mood it inferred and how the values map to that mood.

### §8.3 — Layout  `[LOCKED]`

The top-level `<App/>` renders in this order, top to bottom:

1. **Header bar** (~56px tall): app title on the left, a "Clear all mappings" button on the right. No confirmation prompt (this is a demo).
2. **EndpointBar**: a full-width strip containing, left-to-right:
   - A method dropdown (`GET` / `POST`).
   - A **body-format toggle** (`JSON` / `XML`) — visible and enabled only when method is `POST`; hidden (or disabled and greyed) when method is `GET` since GET has no body. The toggle reflects `endpoint.bodyFormat` and PUTs the change on click. When the toggle's current value disagrees with what a fresh schema load would have auto-set (e.g., user has bodyFormat=json while schema.source=xsd), render a subtle hint near the toggle ("XSD usually sends XML — toggle to revert") — informational, not blocking.
   - A URL text input (flex-grows to fill).
   - A **Send** button (primary color).
   Below this strip, a collapsible **HeadersEditor**: a list of header rows, each with a `name` input, a `value` input, and a remove button; an "Add header" button below the list.
3. **Main row**: two equal-width panels with a 24px gutter between them, an SVG overlay (`<MappingLines/>`) absolutely positioned over the gutter:
   - **Left — SourcePanel**: header "Sources" with the **DatasetControls** inside (a "Load sample" dropdown with options `customers`/`orders`, an "Upload CSV" file picker, and a "Clear" button; below, status text showing the loaded dataset name and row count, or "No dataset loaded"). Then a vertical list of source-field cards (one per `SourceField`), each showing `name` and `sampleValue`. Cards are draggable via the HTML5 drag API. When no dataset is loaded, the list is replaced by an empty-state message.
   - **Right — TargetPanel**: header "Targets" with the **SchemaControls** inside (a "Load sample XSD" dropdown with options `customer`/`order`, an "Upload XSD" file picker, an "Upload JSON example" file picker, and a "Clear" button; below, status text showing `schema.source` and `schema.name`). Then a vertical list of target-field cards (one per `TargetField`), each showing `name`, `fieldType` (when non-null), and a "required" indicator if `required === true`. When `schema.source === "manual"`, a **ManualTargetInput** appears below the list (a text input + "Add field" button → `POST /api/targets`); each manual card also has a small "×" delete button → `DELETE /api/targets/:id`.
   - **SVG overlay**: draws one line per `Mapping`, from the right edge of the source card to the left edge of the target card. Uses `--color-line` for unselected, `--color-secondary` for selected. **Sizing gotcha:** an `<svg>` without explicit `width`/`height` attributes (or matching CSS) falls back to its intrinsic 300×150, which clips most lines off-screen. The overlay MUST size itself to the bounding box of the main panel row — set `width` and `height` (in pixels, via React state synced on mount, on window resize, and on any panel-content change via `ResizeObserver`) AND set `viewBox="0 0 <width> <height>"` so the coordinate system matches. Line endpoints are computed in the same coordinate space (use `getBoundingClientRect()` on the source/target cards and subtract the overlay's own bounding rect origin). If you skip the explicit sizing step, the demo will appear to "not draw lines" even though the DOM is correct — this is the most common failure mode for this component.
4. **OutputPane** (full-width, below the panels): header "Prepared Request" with a numeric **row selector** (0 to `rowCount - 1`, defaults to 0; hidden when no dataset). Below the header, three blocks:
   - **Method + URL** rendered in `--font-mono`.
   - **Headers** list (the merged `headers` from `PreparedRequest`).
   - **Body** block in `--font-mono`. For `POST` + `bodyFormat: "json"`: pretty-printed JSON (2-space indent). For `POST` + `bodyFormat: "xml"`: pretty-printed XML (each element on its own line, 2-space indent — the wire body has no whitespace, but the display version does for readability). For `GET`: the literal text `(no body)`.
   The Prepared Request live-updates whenever the dataset, schema, mappings, endpoint, or row index changes (via `POST /api/prepare?row=N`). Below it, a **Response** section that is empty until the user clicks **Send** (in the EndpointBar); after a Send, it renders the response status and body. If the request errored before reaching a response (`status === 0`), render the body as the error message in an error style.

---

## §9 — Interaction spec  `[LOCKED]`

**Drag-and-drop mapping.** Drag begins on a SourcePanel card via the HTML5 drag API (no third-party DnD library required, but allowed if the frontend agent prefers). On `dragover` of a TargetPanel card, the target card highlights with `--color-primary` as a 2px outline. On `drop`, the frontend `POST`s to `/api/mappings` with `{ sourceId, targetId }`.

**Optimistic update.** On drop, the frontend adds the new mapping to local state immediately with a temporary `id` of `"pending-<sourceId>"`. When the POST returns, the temporary mapping is replaced with the server-returned mapping (real UUID). If the POST fails (non-2xx), the frontend rolls back the optimistic mapping and shows a small inline error near the affected target card. Replace semantics are honored: dropping onto a different target from a source that's already mapped should optimistically remove the old line and add the new one in the same render.

**Line selection.** Clicking a mapping line selects it (color → `--color-secondary`). Pressing `Delete` or `Backspace` while a line is selected sends `DELETE /api/mappings/:id` and removes the line. Clicking outside any line deselects.

**Clear-all.** The header's "Clear all mappings" button sends `DELETE /api/mappings` and clears the SVG overlay.

**Dataset controls.**
- "Load sample" select → `POST /api/dataset` with `{ useSample }`.
- "Upload CSV" file input → `POST /api/dataset` as multipart with `file`.
- "Clear" → `DELETE /api/dataset`. (Removes all source fields and any mappings pointing at them.)

**Schema controls.**
- "Load sample XSD" select → `POST /api/schema` with `{ useSample }`.
- "Upload XSD" → `POST /api/schema` multipart with `file` + `kind=xsd`.
- "Upload JSON example" → `POST /api/schema` multipart with `file` + `kind=json`.
- "Clear" → `DELETE /api/schema`. Schema reverts to manual mode (empty); the **ManualTargetInput** becomes visible.

**Manual target add/remove.**
- Submitting the ManualTargetInput → `POST /api/targets` with `{ name }`. The field appears at the end of the target list.
- Clicking the "×" on a manual card → `DELETE /api/targets/:id`. Any mappings pointing at it disappear.
- The ManualTargetInput is hidden when `schema.source !== "manual"`.

**Endpoint config.** Every change to URL, method, or headers issues a `PUT /api/endpoint` with the full new `EndpointConfig`. URL and header-value inputs are debounced ~250ms to avoid one PUT per keystroke; method changes fire immediately.

**Live prepare.** Whenever `dataset`, `schema`, `mappings`, `endpoint`, or the row selector changes, the frontend `POST`s `/api/prepare?row=N` and renders the result in the OutputPane. If `/api/prepare` returns `400 NO_DATASET` or `400 NO_ENDPOINT_URL`, show a friendly inline message instead of the prepared request blocks.

**Send.** The Send button is disabled when `dataset === null` or `endpoint.url === ""`. On click: `POST /api/execute?row=N` (N = current row selector). While the request is in flight, the Send button shows a loading state. On response, the OutputPane renders `response.status` and `response.body`. A non-2xx status (or `status === 0`) is rendered with an error style but is not a UI error toast — it's the actual API response and the user wants to see it.

---

## §10 — Out of scope  `[LOCKED]`

**Not built:**
- Authentication, authorization, users, sessions, login flows. (If the user wants to call an authenticated API, they add the `Authorization` header manually in the HeadersEditor — that's the only "auth" support, and it's just a header.)
- Validation of *semantic* mapping correctness (the demo will happily let you map `phone_mobile` to a `dateOfBirth` target — that's the user's problem).
- Undo / redo.
- Multi-row bulk execute. Each `POST /api/execute` sends exactly one row at a time. No looping over the dataset, no batching, no progress bar.
- Streaming responses (the response body is read fully into a string before returning).
- Storing or replaying request history beyond the most-recent execute. The OutputPane only shows the current prepared request and (if executed) the last response.
- HTTP methods other than `GET` and `POST` for the user-configured endpoint. No `PUT`, `PATCH`, `DELETE`, `HEAD`, etc.
- JSON Schema documents as schema uploads. JSON uploads are *example* payloads only; the field set comes from the example's top-level keys.
- Nested target fields. Both the XSD parser and the JSON-example parser are strictly flat — one level of fields, no nesting.
- Deep XSD parsing. Only the shallow shape in §7. No nested types, no attributes, no choices/alls/groups.
- CSV parsing edge cases beyond what the sample files exercise. UTF-8, well-formed, no exotic quoting.
- Multiple datasets or multiple schemas loaded simultaneously. One of each at most.
- Renaming fields after upload, or editing existing manual fields. Re-upload, or delete + re-add.
- Fancy transformations: no type casting, no string formatting, no conditionals, no expression language, no aggregations. The value-composition rule in §1 is the *complete* transformation behavior.
- A SQL storage option (see §6 — locked to JSON file for this version).
- SOAP envelopes, WS-* anything, XML namespaces, XML attributes, processing instructions, CDATA sections, the `<?xml ...?>` declaration in the wire body, or any non-flat XML structure. XML bodies are exactly `<{schema.name}><{field}>text</{field}>...</{schema.name}>` with text-content escaping only. Element/attribute names are not user input and not escaped.
- Body formats other than `json` and `xml`. No `application/x-www-form-urlencoded`, no `multipart/form-data` outbound, no protocol buffers, no `text/plain`.
- Auto-detecting body format from a `Content-Type` header the user added manually. `bodyFormat` is the source of truth for the body shape; the auto-added `Content-Type` follows it. If the user sets their own `Content-Type` header, it wins for the wire request but does NOT change how the body was serialized.

**The simple copy/concat transformation IS in scope** and is the whole point of the app — only the fancy transformation features are out.

---

## §11 — Definition of done  `[LOCKED]`

The verifier (`instructions/prompts/verifier.md`) checks these. Each sub-agent should self-check the items in its scope before declaring "COMPLETE".

1. `shared/src/types.ts` matches §3 character-for-character and exports all fourteen symbols: `HttpMethod`, `TargetFieldSource`, `BodyFormat` (type aliases); `SourceField`, `SourceDataset`, `TargetField`, `TargetSchema`, `Mapping`, `HttpHeader`, `EndpointConfig`, `AppState`, `PreparedRequest`, `ExecutionResult` (interfaces); `ApiEnvelope<T>` (generic type alias).
2. `shared/src/index.ts` is `export * from "./types";`.
3. `backend/src` and `frontend/src` import every shared type from `@demo/shared` — never redefined locally.
4. All §4 endpoints exist on port 4000, return the documented envelope shape and status codes, with CORS allowing `http://localhost:5173` for `GET/POST/PUT/DELETE`.
5. `POST /api/mappings` with a duplicate `sourceId` replaces (not 409).
6. `POST /api/dataset` accepts both `{ useSample }` JSON and multipart upload. Same for `POST /api/schema` (with `kind=xsd` and `kind=json`).
7. `POST /api/targets` is allowed in manual mode and 400-rejects in xsd/json mode with `code: "MANUAL_ONLY"`.
8. `POST /api/schema { useSample: "customer" }` auto-sets `endpoint.bodyFormat = "xml"`; `POST /api/schema` with a JSON example upload auto-sets `endpoint.bodyFormat = "json"`. `DELETE /api/schema` leaves `bodyFormat` unchanged. `PUT /api/endpoint` accepts and persists any user-chosen `bodyFormat` regardless of `schema.source`.
9. `POST /api/execute` with the sample customers dataset, the sample customer XSD (bodyFormat auto-set to `xml`), and mappings (first_name + last_name → displayName, email_primary → contactEmail) produces a `PreparedRequest` whose POST body is the exact string `<Customer><displayName>Alice Nguyen</displayName><contactEmail>alice.nguyen@example.com</contactEmail></Customer>` for row 0 (children in `schema.fields` order, unmapped targets absent, no whitespace, no XML declaration). The `Content-Type` header starts with `application/xml`. The request actually hits the URL.
10. `POST /api/execute` with the same dataset, a JSON-example schema upload (auto-sets bodyFormat to `json`), and at least one mapping produces a POST body that parses as JSON with the mapped target field's `name` as a key. The `Content-Type` header starts with `application/json`.
11. Switching the endpoint to `GET` reshapes the request: `body === null`, query string contains URL-encoded mapped values, `bodyFormat` is irrelevant for GET.
12. State persists across backend restart (dataset, schema, mappings, endpoint including `bodyFormat`).
13. `frontend/src/styles/tokens.css` defines all six §8.1 variables AND all nine §8.2 variables, all non-empty.
14. `cd frontend && npm run build` completes with zero TypeScript errors.
15. End-to-end happy path works in a browser: load a sample CSV, load a sample XSD, drag a couple of mappings, confirm the body-format toggle in the EndpointBar shows `XML` and the OutputPane body block shows the XML; configure the endpoint to `http://localhost:4000/api/_echo`, click Send, see the echo response confirming the body shape. Toggle the body format to `JSON` and confirm the OutputPane body block re-renders as JSON. Refresh the page — all state survives, including `bodyFormat`.
16. No files contain `auth`, `login`, `validate`, or `cast` as scope-creep features (matches in body-shape checks or transformation code that incidentally use those words are fine on human review; the verifier flags but does not auto-fail).

---

## §12 — Integration test scenarios  `[LOCKED]`

These mirror the verifier's live-test scenarios. The verifier runs them against the live backend (with `backend/data/state.json` actually written) and the built frontend bundle.

### Scenario A — Sample dataset + sample XSD schema
1. Reset: `DELETE /api/dataset`, `DELETE /api/schema`, `DELETE /api/mappings`.
2. `POST /api/dataset` with `{ "useSample": "customers" }`. Expect 201; `data.name === "customers"`, `data.rowCount >= 3`, every `data.fields[i].id` starts with `"customers."`, and `data.fields[0].sampleValue` is populated from row 0.
3. `POST /api/schema` with `{ "useSample": "customer" }`. Expect 201; `data.source === "xsd"`, `data.name === "Customer"`, every `data.fields[i].id` starts with `"Customer."`.
4. `GET /api/state` reflects both.

### Scenario B — Non-trivial mapping + POST execution (XSD → XML body)
1. Continuing from A's state, `GET /api/state` and assert `endpoint.bodyFormat === "xml"` (Scenario A's XSD load auto-set it).
2. Find the target field whose `name === "displayName"`. Find the source field ids `customers.first_name` and `customers.last_name`.
3. `POST /api/mappings` `{ sourceId: "customers.first_name", targetId: "<displayName id>" }`. Expect 201, UUID `id`, parseable `createdAt`.
4. `POST /api/mappings` `{ sourceId: "customers.last_name", targetId: "<displayName id>" }`. Expect 201 (many-to-one allowed).
5. `POST /api/mappings` `{ sourceId: "customers.email_primary", targetId: "<contactEmail id>" }`. Expect 201.
6. `PUT /api/endpoint` `{ url: "http://localhost:4000/api/_echo", method: "POST", bodyFormat: "xml", headers: [{ name: "X-Demo-Source", value: "verifier" }] }`. Expect 200.
7. `POST /api/execute`. Expect 200 and an `ExecutionResult` where:
   - `request.method === "POST"`, `request.url === "http://localhost:4000/api/_echo"`.
   - `request.body` is the exact string `<Customer><displayName>Alice Nguyen</displayName><contactEmail>alice.nguyen@example.com</contactEmail></Customer>` — children in `schema.fields` order (after the reordered XSD, that's `displayName` before `contactEmail`), unmapped targets absent, no whitespace between tags, no XML declaration.
   - `request.headers["X-Demo-Source"] === "verifier"` and a header whose lowercased name is `content-type` starts with `application/xml`.
   - `response.status === 200`. Parse `response.body` as JSON (the echo endpoint always returns JSON regardless of input format): its `method === "POST"`, its echoed `body` equals the XML string above, its echoed headers include `X-Demo-Source` and a `Content-Type` starting with `application/xml`.

### Scenario C — GET method + query string
1. Continuing from B's state, `PUT /api/endpoint` `{ url: "http://localhost:4000/api/_echo", method: "GET", bodyFormat: "xml", headers: [] }` (bodyFormat is required in the PUT body even though GET ignores it).
2. `POST /api/execute`. Expect 200:
   - `request.method === "GET"`, `request.body === null`.
   - `request.url` starts with `"http://localhost:4000/api/_echo?"` and contains URL-encoded `displayName` and `contactEmail` parameters with the same composed values (spaces may encode as `%20` OR `+`). Query params appear in `schema.fields` order.
   - Parse `response.body` as JSON: its `query.displayName === "Alice Nguyen"`, its `query.contactEmail === "alice.nguyen@example.com"`.

### Scenario D — JSON example schema upload (JSON body)
1. `DELETE /api/schema`. `GET /api/state`: assert `endpoint.bodyFormat` is unchanged (still `"xml"` from Scenarios A/B — delete does NOT reset it).
2. `POST /api/schema` as multipart/form-data with a `file` containing the JSON `{ "id": "X", "fullName": "Y", "emailPrimary": "Z" }` and `kind=json`. Expect 201; `data.source === "json"`, `data.fields.length === 3`, field names exactly `id`, `fullName`, `emailPrimary`, every field's `source === "json"`. Then `GET /api/state` and assert `endpoint.bodyFormat === "json"` (the JSON upload auto-set it).
3. `POST /api/mappings` `{ sourceId: "customers.customer_id", targetId: "<id field's id>" }`. Expect 201.
4. `PUT /api/endpoint` `{ url: "http://localhost:4000/api/_echo", method: "POST", bodyFormat: "json", headers: [] }`. `POST /api/execute`. Parse `request.body` as JSON: must contain `id === "CUST-1001"`. `request.headers` content-type starts with `application/json`.

### Scenario E — Manual mode + target CRUD
1. `DELETE /api/schema`. `GET /api/state`: assert `schema.source === "manual"`, `schema.name === "manual"`, `schema.fields.length === 0`.
2. `POST /api/targets` `{ name: "custom_field_a" }`. Expect 201, returned `TargetField` has UUID `id`, `source: "manual"`, `name: "custom_field_a"`.
3. `POST /api/targets` `{ name: "custom_field_b" }`. Expect 201.
4. `POST /api/schema` `{ useSample: "customer" }`. Now schema is XSD again.
5. `POST /api/targets` `{ name: "rejected" }`. Expect **400** with envelope `{ error: { code: "MANUAL_ONLY", ... } }`.

### Scenario F — Replace semantics
1. Reset, load `customers` sample + `customer` XSD sample.
2. `POST /api/mappings` `{ sourceId: "customers.first_name", targetId: "<displayName id>" }`. Capture returned `id` as `mappingA`.
3. `POST /api/mappings` `{ sourceId: "customers.first_name", targetId: "<contactEmail id>" }`. Capture as `mappingB`. Expect 201; `mappingB.id !== mappingA.id`.
4. `GET /api/state`. Assert exactly one mapping has `sourceId === "customers.first_name"` and it equals `mappingB`.

### Scenario G — Persistence across restart
1. Set up: load customers + customer XSD (auto-sets bodyFormat=xml) + at least 2 mappings + a `PUT /api/endpoint` with one header (re-include `bodyFormat: "xml"` in the PUT body since the full config is required).
2. Stop the backend process cleanly. Restart it.
3. `GET /api/state`. Assert dataset (including `rowCount`), schema, mappings (same `id`s and `createdAt` timestamps), and endpoint config — including `bodyFormat === "xml"` — are all present and equal to the pre-restart state.

### Scenario H — User overrides auto-set bodyFormat
1. Reset, load `customers` sample + `customer` XSD sample. `GET /api/state`: assert `endpoint.bodyFormat === "xml"`.
2. `PUT /api/endpoint` `{ url: "http://localhost:4000/api/_echo", method: "POST", bodyFormat: "json", headers: [] }`. Expect 200; the body's `bodyFormat` echoes back as `"json"`.
3. `POST /api/mappings` `{ sourceId: "customers.first_name", targetId: "<displayName id>" }`. `POST /api/execute`. Parse `request.body` as JSON: must contain `displayName === "Alice"`. `request.headers` content-type starts with `application/json`. (Proves the user's PUT override beats the XSD auto-default.)
