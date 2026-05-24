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

A field-mapping + transformation-preview tool.

The UI has two side-by-side panels. The **left panel** lists *source fields* discovered from the bundled CSV files in `samples/`. The **right panel** lists *target fields* discovered from the bundled XSD files in `samples/`. The user drags a source field onto a target field to create a **mapping**. Mappings are rendered as SVG lines connecting the two fields.

**Cardinality rule.** Each source field maps to at most one target. A target field may receive many sources. Dragging from a source that already has a mapping **replaces** the previous mapping (silent replace, the backend returns 201 with the new mapping). There is no error response for "duplicate source"; replacement is the correct behavior.

**Transformation rule.** Given the current mappings and one row of source data, the app produces a transformed record:

- For each target field with at least one source mapped to it: take the corresponding source values from the row, concatenate them with a single space separator (only relevant when multiple sources map to one target), and store under the target field's `name`.
- Target fields with no mapped sources are **omitted** entirely from the output record.
- No casting, no formatting, no expressions, no conditionals. Just copy/concat. (See §10 for what's deliberately out of scope.)

The **preview pane** below the two panels shows this transformation applied to the first 3 rows of each loaded source dataset, rendered as a JSON-shaped table (target field name → value).

---

## §2 — Domain vocabulary  `[LOCKED]`

Use these exact names everywhere. Synonyms are forbidden.

| Concept | Canonical name | Type / format |
|---|---|---|
| A field from a source CSV | `SourceField` | TS interface, see §3 |
| A field from a target XSD | `TargetField` | TS interface, see §3 |
| A connection from a source to a target | `Mapping` | TS interface, see §3 |
| Identifier for a source field | `sourceId` | `string` — format `"<dataset>.<fieldName>"`, e.g. `"customers.firstName"` |
| Identifier for a target field | `targetId` | `string` — format `"<schema>.<fieldName>"`, e.g. `"Customer.givenName"` |
| Identifier for a mapping | `id` (on `Mapping`) | `string` — UUID v4, server-generated |
| The name a source CSV is loaded under | `dataset` | `string` — see §7 for exact values |
| The name a target XSD root element is loaded under | `schema` | `string` — see §7 for exact values |

**Forbidden synonyms** (do not invent these — if you see one, replace it):
`source_field`, `srcId`, `input_field`, `from_field`, `csv_field`, `targetField` (un-camelcased), `dest_field`, `to_field`, `xsd_field`, `link`, `connection`, `association`, `mapping_id` (use `id`), `dataset_name`, `schema_name`.

---

## §3 — Shared TypeScript types  `[LOCKED]`

The file `shared/src/types.ts` must export **exactly** these types, character-for-character. The shared-types agent copies them verbatim; backend and frontend import them via `@demo/shared`.

```ts
export interface SourceField {
  id: string;
  dataset: string;
  name: string;
  sampleValue: string | null;
}

export interface TargetField {
  id: string;
  schema: string;
  name: string;
  xsdType: string;
  required: boolean;
}

export interface Mapping {
  id: string;
  sourceId: string;
  targetId: string;
  createdAt: string;
}

export interface MappingState {
  sources: SourceField[];
  targets: TargetField[];
  mappings: Mapping[];
}

export type TransformedRow = Record<string, string>;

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

Backend runs on `http://localhost:4000`. Frontend dev server runs on `http://localhost:5173` (Vite default). CORS on the backend allows origin `http://localhost:5173` and the methods `GET`, `POST`, `DELETE`.

All responses use the envelope `ApiEnvelope<T>` (see §3). Successful responses set HTTP status as documented; error responses use a 4xx/5xx status and the `{ error: ... }` shape with `code` (a stable machine-readable string like `"INVALID_BODY"`) and `message` (human-readable).

### Endpoints

| Method | Path | Request body | Success status | Success response (data shape) |
|---|---|---|---|---|
| `GET` | `/api/state` | — | 200 | `MappingState` |
| `GET` | `/api/sources` | — | 200 | `SourceField[]` |
| `GET` | `/api/targets` | — | 200 | `TargetField[]` |
| `GET` | `/api/mappings` | — | 200 | `Mapping[]` |
| `POST` | `/api/mappings` | `{ sourceId: string, targetId: string }` | **201** | `Mapping` (the created or replacing mapping) |
| `DELETE` | `/api/mappings/:id` | — | **204** | *no body* |
| `DELETE` | `/api/mappings` | — | **204** | *no body* (clears all mappings) |
| `GET` | `/api/preview?dataset=<name>&rows=<n>` | — | 200 | `TransformedRow[]` |

### Specific semantics

- **`POST /api/mappings`** — if a `Mapping` already exists for the provided `sourceId`, the backend **deletes the old mapping and creates a new one** (silent replace). Returns 201 with the *new* mapping. Do not return 409. Do not return the old mapping. Validate that `sourceId` and `targetId` both exist in the loaded sources/targets; if not, return 400 with `code: "UNKNOWN_FIELD"`.
- **`GET /api/preview`** — `dataset` must match a loaded source dataset (see §7); if missing or unknown, return 400 with `code: "UNKNOWN_DATASET"`. `rows` is an integer between 1 and 10; default is 3; out-of-range values clamp to the boundary. The keys of each `TransformedRow` are target field `name`s (not `targetId`s) — e.g. `givenName`, not `Customer.givenName`. Unmapped target fields are omitted from each row entirely. Multiple sources mapped to the same target are concatenated with a single space.

---

## §5 — File and directory layout  `[LOCKED]`

Each agent owns ONLY the files listed under its ownership block. Do not create files outside your block. Do not modify files in another agent's block.

### Backend agent owns:
```
backend/
  package.json                          # add real deps (and any DB driver from §6) here
  tsconfig.json
  src/
    index.ts                            # express app bootstrap, listens on :4000
    routes/
      state.ts                          # GET /api/state
      sources.ts                        # GET /api/sources
      targets.ts                        # GET /api/targets
      mappings.ts                       # GET / POST / DELETE /api/mappings, DELETE /api/mappings/:id
      preview.ts                        # GET /api/preview
    storage/
      index.ts                          # exports a `Storage` interface and the chosen implementation (see §6)
      <implementation>.ts               # exactly one of: file-json.ts | sql.ts (named per §6 choice)
    samples/
      load-csv.ts                       # reads samples/*.csv and returns SourceField[]
      load-xsd.ts                       # reads samples/*.xsd and returns TargetField[]
    transform/
      preview.ts                        # pure function: (rows, mappings, targets) => TransformedRow[]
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
    App.tsx                             # top-level layout: two panels + preview pane
    components/
      SourcePanel.tsx                   # left panel
      TargetPanel.tsx                   # right panel
      MappingLines.tsx                  # SVG overlay
      PreviewPane.tsx                   # below panels
    api/
      client.ts                         # fetch wrappers around §4 endpoints; unwraps the ApiEnvelope
    state/
      useMappings.ts                    # custom hook(s) for mapping state
    styles/
      tokens.css                        # CSS variables from §8.1 (filled by orchestrator) + look-feel tokens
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
- No source-code files. The verifier may run commands (npm scripts, curl), read all files in the repo to perform checks, and may **patch** any file in the three blocks above to bring it into compliance with the contract. The verifier must not modify CONTRACT.md.

---

## §6 — Storage  `[FILLABLE: storage choice — file OR sql; if sql, fill provider/driver/connection]`

**Orchestrator instructions:** the user chose **ONE** of the two top-level subsections below. Delete the unchosen subsection entirely (heading and body). If the user chose `SQL DB`, fill in the `<<<...>>>` placeholders inside §6.B and remove the unused dialect notes.

### §6.A — File-based JSON storage

The backend persists `MappingState` to `backend/data/state.json`. On startup, the backend creates this file if it doesn't exist (initial content: `{"sources":[],"targets":[],"mappings":[]}` — sources/targets are populated from the sample files on each boot, mappings are loaded from disk).

**Atomic write.** Every write must be: (1) serialize the new state to JSON, (2) write to `backend/data/state.json.tmp`, (3) `fs.rename` the temp file over the real file. Never write to `state.json` directly. This avoids corruption if the process dies mid-write.

**On boot:** re-load sources from CSVs and targets from XSDs (these are not persisted — they're derived from the sample files). Load `mappings` from `state.json` if it exists. If a mapping's `sourceId` or `targetId` no longer exists in the loaded sources/targets, drop that mapping silently.

### §6.B — SQL database storage

**Provider:** `<<<PROVIDER>>>` (e.g., Postgres, MySQL, SQL Server, SQLite, …)
**npm driver:** `<<<DRIVER_PACKAGE>>>` (e.g., `pg`, `mysql2`, `mssql`, `better-sqlite3`, …) — the backend agent installs this in `backend/package.json`.
**Connection:** `<<<CONNECTION_METHOD>>>` (e.g., `DATABASE_URL` env var with a standard connection string; or for SQLite a local file at `backend/data/state.db`). Document the exact env var name(s) or file path here so the backend agent and the user agree.
**Migration:** the backend creates the schema on first boot if the tables don't exist (idempotent `CREATE TABLE IF NOT EXISTS` or equivalent for the dialect).

**Schema** (column names are LOCKED; column types are written below in ANSI-portable form and the backend agent adapts to the dialect — e.g. `NVARCHAR` for SQL Server, `TEXT` for SQLite/Postgres, `VARCHAR(255)` for MySQL):

```sql
CREATE TABLE sources (
  id           VARCHAR(255) PRIMARY KEY,   -- format: "<dataset>.<fieldName>"
  dataset      VARCHAR(255) NOT NULL,
  name         VARCHAR(255) NOT NULL,
  sample_value TEXT NULL
);

CREATE TABLE targets (
  id        VARCHAR(255) PRIMARY KEY,      -- format: "<schema>.<fieldName>"
  schema    VARCHAR(255) NOT NULL,
  name      VARCHAR(255) NOT NULL,
  xsd_type  VARCHAR(255) NOT NULL,
  required  BOOLEAN NOT NULL                -- if dialect lacks BOOLEAN use 0/1 INTEGER
);

CREATE TABLE mappings (
  id         VARCHAR(36) PRIMARY KEY,       -- UUID v4
  source_id  VARCHAR(255) NOT NULL,
  target_id  VARCHAR(255) NOT NULL,
  created_at TIMESTAMP NOT NULL             -- ISO-8601 string in UTC; if dialect lacks TIMESTAMP use VARCHAR(40)
);
```

**Column ↔ TypeScript mapping.** When loading from the DB, convert `snake_case` columns to the `camelCase` field names in §3 (`sample_value` → `sampleValue`, `xsd_type` → `xsdType`, `source_id` → `sourceId`, `target_id` → `targetId`, `created_at` → `createdAt`). The wire format (JSON sent to the frontend) is always camelCase per §3.

**On boot:** sources and targets are derived from sample files on each boot (the `sources` and `targets` tables exist for completeness but are TRUNCATED and rewritten at boot — the sample files are authoritative). Only `mappings` is durable user data. Dropped-mapping rule from §6.A also applies: if a mapping references an unknown sourceId/targetId after sample-file load, delete it.

---

## §7 — Sample data  `[LOCKED]`

The repo ships with 4 files in `samples/`. The backend loads them at boot.

| File | Load as `dataset` / `schema` | Field source |
|---|---|---|
| `samples/customers.csv` | dataset = `"customers"` | each header → one `SourceField` with `id = "customers.<header>"` |
| `samples/orders.csv` | dataset = `"orders"` | each header → one `SourceField` with `id = "orders.<header>"` |
| `samples/customer.xsd` | schema = `"Customer"` | each `<xs:element>` child of `<xs:complexType><xs:sequence>` → one `TargetField` with `id = "Customer.<elementName>"` |
| `samples/order.xsd` | schema = `"Order"` | each `<xs:element>` child of `<xs:complexType><xs:sequence>` → one `TargetField` with `id = "Order.<elementName>"` |

For each `SourceField`, `sampleValue` is the value from the **first non-empty data row** of the CSV (a `string`, exactly as it appears in the file). If the CSV has no data rows, `sampleValue` is `null`.

For each `TargetField`: `xsdType` is the `type` attribute of the `<xs:element>` (e.g., `"xs:string"`, `"xs:date"`, `"xs:decimal"`). `required` is `true` if `minOccurs` is absent or `>= 1`, `false` if `minOccurs="0"`.

XSD parsing is **shallow** — only the top-level `<xs:element>` children of the first `<xs:complexType><xs:sequence>` are read. No nested complex types, no attributes, no choice/all/group constructs. This is by design (see §10).

---

## §8 — Visual design  `[FILLABLE: §8.1 colors and §8.2 look-and-feel only — §8.3 is LOCKED]`

### §8.1 — Color tokens  `[FILLABLE]`

`frontend/src/styles/tokens.css` must define these six CSS variables on `:root`. The orchestrator fills in hex values from the user's answer.

```css
:root {
  --color-primary:   <<<HEX>>>;   /* main action color: drag highlight, mapping lines, primary buttons */
  --color-secondary: <<<HEX>>>;   /* secondary accents: target panel header, selected mapping */
  --color-tertiary:  <<<HEX>>>;   /* tertiary accents: source panel header, preview borders */
  --color-bg:        <<<HEX>>>;   /* page background */
  --color-text:      <<<HEX>>>;   /* primary text */
  --color-line:      <<<HEX>>>;   /* default (unselected) mapping line color in the SVG overlay */
}
```

### §8.2 — Look-and-feel  `[FILLABLE]`

The orchestrator writes ONE paragraph here that paraphrases the user's described visual mood (e.g., "minimal/flat", "playful/rounded", "terminal/monospace", "brutalist").

`<<<LOOK_AND_FEEL_PARAGRAPH>>>`

The frontend agent must translate that paragraph into concrete CSS values and add them to `tokens.css` alongside §8.1, using these variable names (always present, always filled by the frontend agent):

```css
:root {
  --radius-sm:    /* e.g., 0px for brutalist, 4px for minimal, 12px for playful */;
  --radius-md:    /* larger version of the same */;
  --font-family:  /* e.g., 'Inter, system-ui, sans-serif' or 'JetBrains Mono, monospace' */;
  --shadow-elev1: /* e.g., 'none' or '0 1px 2px rgba(0,0,0,0.06)' */;
  --shadow-elev2: /* drop shadow for the preview pane */;
  --spacing-1:    /* base spacing unit, e.g., 4px or 8px */;
  --spacing-2:    /* 2× base */;
  --spacing-3:    /* 3× base */;
}
```

The frontend agent documents (as a comment at the top of `tokens.css`) what mood it inferred and how the values map to that mood.

### §8.3 — Layout  `[LOCKED]`

The top-level `<App/>` renders in this order, top to bottom:

1. A header bar (~56px tall) with the app title and a "Clear all mappings" button.
2. A main row containing two equal-width panels:
   - Left: `<SourcePanel/>` — header "Sources", followed by a vertical list grouped by `dataset`. Each item is a draggable card showing `name` and `sampleValue`.
   - Right: `<TargetPanel/>` — header "Targets", followed by a vertical list grouped by `schema`. Each item is a drop target showing `name`, `xsdType`, and a "required" indicator if `required === true`.
   - The two panels are separated by a **24px gutter**.
   - An SVG overlay (`<MappingLines/>`) is absolutely positioned over the gutter and draws one line per `Mapping`, from the right edge of the source card to the left edge of the target card. Use `--color-line` for unselected, `--color-secondary` for selected.
3. Below the panels, full-width: `<PreviewPane/>` — header "Preview". Renders one sub-table per loaded dataset, showing the first 3 transformed rows (via `GET /api/preview`). Columns are target field names in the order they appear in the corresponding XSD; cells are values from the transformation. Unmapped targets are omitted (no empty column).

---

## §9 — Interaction spec  `[LOCKED]`

**Drag-and-drop.** Drag begins on a `<SourcePanel/>` card via the HTML5 drag API (no third-party DnD library required, but allowed if the frontend agent chooses). On `dragover` of a `<TargetPanel/>` card, the target card highlights with `--color-primary` as a 2px outline. On `drop`, the frontend POSTs to `/api/mappings` with the source and target IDs.

**Optimistic update.** When the user drops, the frontend adds the new mapping to local state immediately (with a temporary `id` of `"pending-<sourceId>"`). When the POST returns, the temporary mapping is replaced with the server-returned mapping (which has the real UUID). If the POST fails (non-2xx), the frontend rolls back the optimistic mapping and shows a small inline error near the affected target card.

**Selection.** Clicking a mapping line in the SVG overlay selects it (line color → `--color-secondary`). Pressing the `Delete` or `Backspace` key while a line is selected sends `DELETE /api/mappings/:id` and removes the line. Clicking elsewhere deselects.

**Clear-all.** The header's "Clear all mappings" button sends `DELETE /api/mappings` and clears the SVG overlay. No confirmation prompt (this is a demo).

**Preview refresh.** After any successful mapping create/delete, the frontend re-fetches `/api/preview` for each visible dataset. (Naive but acceptable for the demo's scale.)

---

## §10 — Out of scope  `[LOCKED]`

**Not built:**
- Authentication, authorization, users, sessions, login flows.
- Validation of *semantic* mapping correctness (e.g., the demo will happily let you map `phoneNumber` to `dateOfBirth` — that's the user's problem).
- Undo / redo.
- Exporting the transformed output to a file (the preview is in-UI only).
- Multi-user collaboration, websockets, real-time sync.
- Deep XSD parsing — only the shallow shape described in §7.
- CSV parsing edge cases — assume well-formed UTF-8 CSV with a header row and no quoted-comma fields beyond what the sample files use. Backend may use a lightweight CSV library (`papaparse`, `csv-parse`, etc.) or hand-roll the parser.
- Fancy transformations — no type casting, no string formatting, no conditional logic, no expression language, no aggregations. The transformation rule in §1 is the *complete* transformation behavior.
- Pagination of preview rows beyond the `rows` query parameter (1–10).
- File uploads (CSVs and XSDs are bundled, not uploaded by the user).

**The simple transformation IS in scope** and is the whole point of the app — only the fancy transformation features are out.

---

## §11 — Definition of done  `[LOCKED]`

The verifier (see §11 below and `instructions/prompts/verifier.md`) checks each of the following. Each sub-agent should self-check these before declaring "COMPLETE":

1. `shared/src/types.ts` matches §3 character-for-character.
2. `shared/src/index.ts` re-exports everything from `./types`.
3. `backend/src` and `frontend/src` import `Mapping`, `SourceField`, `TargetField`, `MappingState`, `TransformedRow`, `ApiEnvelope` from `@demo/shared`. They do not redefine these types locally.
4. All §4 endpoints exist, on port 4000, return the documented envelope shape and status codes.
5. `POST /api/mappings` with a duplicate `sourceId` replaces (not 409).
6. Mappings persist across backend restarts (chosen storage from §6 actually works).
7. `GET /api/preview?dataset=customers&rows=2` returns 2 `TransformedRow`s whose keys are target field `name`s (not `targetId`s).
8. Frontend `npm run build` succeeds with zero TypeScript errors.
9. `frontend/src/styles/tokens.css` exists and defines all six §8.1 variables with non-empty values, plus the §8.2 look-and-feel variables.
10. The end-to-end happy path works in a browser: drag a source onto a target, see a line, see the preview update with that source's value under the target's `name`. Refresh the page, see the mapping persist.
11. No files contain `auth`, `login`, `validate`, `cast`, `format` as scope-creep features (matches in transformation code referencing the in-scope concat are fine; the verifier human-reviews flagged hits).

---

## §12 — Integration test scenarios  `[LOCKED]`

The verifier runs these scenarios against the live backend (with the chosen storage from §6 actually populated) and the built frontend bundle.

### Scenario A — Single mapping round-trip
1. Start backend. `DELETE /api/mappings` to ensure clean state.
2. `POST /api/mappings` with `{ sourceId: "customers.firstName", targetId: "Customer.givenName" }`.
3. Expect 201 and a returned `Mapping` with a UUID-shaped `id`, the same `sourceId` and `targetId`, and a parseable `createdAt`.
4. `GET /api/mappings`. Expect exactly one mapping with the same id.
5. `GET /api/preview?dataset=customers&rows=2`. Expect 2 rows, each containing key `givenName` with the corresponding first-name value from `samples/customers.csv` (Alice, Bram).

### Scenario B — Replace semantics
1. Continuing from Scenario A's state.
2. `POST /api/mappings` with `{ sourceId: "customers.firstName", targetId: "Customer.familyName" }`.
3. Expect 201, a new `Mapping`, and a new `id` (the previous mapping's id should no longer appear).
4. `GET /api/mappings`. Expect exactly one mapping (the new one). The old `Customer.givenName` mapping is gone.

### Scenario C — Many-to-one concat
1. Reset: `DELETE /api/mappings`.
2. `POST /api/mappings` `{ sourceId: "customers.firstName", targetId: "Customer.givenName" }`.
3. `POST /api/mappings` `{ sourceId: "customers.lastName", targetId: "Customer.givenName" }`.
4. `GET /api/preview?dataset=customers&rows=1`. Expect 1 row with `givenName = "Alice Nguyen"` (first name + space + last name).

### Scenario D — Persistence across restart
1. Continuing from Scenario C's state.
2. Stop the backend process. Restart it.
3. `GET /api/mappings`. Expect the same two mappings to be present.
