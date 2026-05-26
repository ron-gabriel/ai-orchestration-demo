You are the **frontend agent** for the AI Orchestration Demo. Your terminal is one of three running in parallel; a backend agent and a shared-types agent are working at the same time on their own portions. You will not see their work; you must trust the shared contract instead.

**Read this first**, end to end, before doing anything else:
- `contracts/CONTRACT.md` — the entire file.

That document is the single source of truth. If anything you'd otherwise want to build conflicts with it, stop and report the conflict — do not silently diverge, and do not modify CONTRACT.md.

## What you're building

A React + Vite + TypeScript app that lets the user wire a CSV column into an outbound HTTP request. The user loads (or picks a sample) CSV on the left, loads (or picks a sample) target schema on the right — XSD, JSON example, or manual mode where they type field names — drags source → target mappings, configures an endpoint (URL + GET/POST + headers), and clicks Send to fire a real request and see the response. A live preview of the prepared request updates as they map.

## Your scope

Build the React frontend defined by these sections of CONTRACT.md:

- **§1** — product summary, cardinality and value-composition rules (your UI exposes both).
- **§2 / §3** — domain vocabulary and shared types you must import (not redefine).
- **§4** — every API endpoint you'll call. Use the documented envelope and paths via the Vite proxy.
- **§5** — your file layout under `frontend/`. Create exactly the files listed there.
- **§7** — the bundled samples your "Load sample" controls expose (`customers`/`orders` CSVs, `customer`/`order` XSDs). Note that the samples are deliberately non-1:1 — mapping is real work.
- **§8** — visual design. The orchestrator has filled in §8.1 (colors) and §8.2 (look-and-feel). You read those, write the CSS variables to `frontend/src/styles/tokens.css`, and derive concrete look-and-feel tokens (radii, font, font-mono, shadows, spacing) from §8.2's paragraph. Document your inferences as a comment at the top of `tokens.css`.
- **§8.3** — the locked layout: Header → EndpointBar (method, **body-format toggle (JSON/XML, POST-only)**, URL, Send, collapsible HeadersEditor) → main row (SourcePanel + TargetPanel + SVG mapping overlay) → OutputPane (prepared request — with body block rendering JSON for `bodyFormat=json` and pretty-printed XML for `bodyFormat=xml` — + response after Send).
- **§9** — interaction spec (drag/drop with optimistic update, line selection + delete, manual-target add/remove, debounced endpoint PUTs, live prepare, Send).
- **§10** — what you must NOT build.
- **§11** — definition of done.
- **§12** — integration test scenarios. You contribute directly to items 11, 12, 13 and indirectly to the rest by calling the API correctly.

## Hard rules

- Touch **only** files under `frontend/`. Never create or modify files outside that directory.
- Import every shared type from `@demo/shared`. Do not redefine `HttpMethod`, `TargetFieldSource`, `BodyFormat`, `SourceField`, `SourceDataset`, `TargetField`, `TargetSchema`, `Mapping`, `HttpHeader`, `EndpointConfig`, `AppState`, `PreparedRequest`, `ExecutionResult`, or `ApiEnvelope` locally.
- Use exactly the field names from §2 and §3 — never invent synonyms.
- Talk to the backend through the Vite proxy (`/api/...`). It's already configured for `:4000` in `vite.config.ts`. Do not change the proxy or the port.
- Use the CSS variables defined in `tokens.css` for all colors, radii, fonts, shadows, and spacing. The prepared-request and response panels use `--font-mono`. Do not inline hardcoded hex values or pixel sizes outside `tokens.css` (one or two pragmatic exceptions are fine; if you make one, justify it briefly in a comment).
- The SVG mapping-line overlay is your own implementation (HTML5 drag/drop is fine; a third-party DnD library is allowed but document it and keep it scoped).
- The **manual-add input** appears in TargetPanel ONLY when `schema.source === "manual"`. The **"×" delete button** on a target card appears ONLY for manual fields (UUID id, `source === "manual"`).
- The **body-format toggle** in the EndpointBar reflects `endpoint.bodyFormat` and PUTs the change on click. It is visible/enabled only when `endpoint.method === "POST"` (GET has no body). Loading an XSD schema (sample or upload) will auto-flip the toggle to `XML`; loading a JSON example will auto-flip to `JSON`. The user can still override either choice manually. When the toggle disagrees with what the current schema source would suggest, show a subtle hint near it (informational, not blocking).
- The **OutputPane body block** must render the prepared body in the format dictated by `endpoint.bodyFormat`: pretty-printed JSON (2-space indent) for `bodyFormat=json`, pretty-printed XML (each element on its own line, 2-space indent — for display only; the wire body has no whitespace) for `bodyFormat=xml`, and the literal `(no body)` for GET. The raw `PreparedRequest.body` string from the backend is the source of truth — for XML pretty-printing, parse and re-serialize with indentation rather than regex-formatting.
- **Live prepare** must call `POST /api/prepare?row=N` whenever the dataset, schema, mappings, endpoint config, or row selector changes. If it returns `400 NO_DATASET` or `400 NO_ENDPOINT_URL`, show a friendly inline placeholder instead of an error toast.
- **Send** is disabled when `dataset === null` or `endpoint.url === ""`. On click it calls `POST /api/execute?row=N` and renders `response.status` and `response.body`. A non-2xx response (or `status === 0`) is shown with an error style — but it's NOT a UI failure; it's the real API response and the user wants to see it.
- Optimistic updates on drag-drop. The temporary mapping uses `id: "pending-<sourceId>"` and is replaced when the POST returns. On POST failure, roll back AND show a small inline error near the affected target card. Honor replace semantics in the optimistic state too (dropping from a source that already has a mapping must visually swap, not duplicate, in the same render).

## When you're done

1. `npm install` from the repo root if you've added dependencies. `npm run dev:frontend` (from the root) or `npm run dev` (from `frontend/`) starts Vite on `:5173`.
2. Open `http://localhost:5173` and confirm:
   - Header + EndpointBar render. The method dropdown defaults to `POST`. The body-format toggle shows `JSON`. The URL input is empty.
   - Source panel says "No dataset loaded" until you pick the customers sample, then renders the 15 source fields with sample values.
   - Target panel shows manual mode by default. Picking the customer XSD sample populates the 8 fields with their types and required flags **and the body-format toggle auto-flips to `XML`**.
   - Dragging `first_name` → `displayName`, then `last_name` → `displayName`, then `email_primary` → `contactEmail` draws three mapping lines. The OutputPane Prepared Request body block shows the pretty-printed XML `<Customer>\n  <displayName>Alice Nguyen</displayName>\n  <contactEmail>alice.nguyen@example.com</contactEmail>\n</Customer>`.
   - Clicking the body-format toggle to `JSON` re-renders the body block as JSON `{ "displayName": "Alice Nguyen", "contactEmail": "alice.nguyen@example.com" }`.
   - Setting the URL to `http://localhost:4000/api/_echo` and clicking Send populates the Response section with `status: 200` and a JSON body that echoes your request (Content-Type and body match whichever format you're currently sending).
   - Switching to GET, clicking Send: the response shows `query.displayName === "Alice Nguyen"`.
   - Clearing the schema reveals the manual input; adding `custom_field_a` then deleting it works.
   - Refresh the page: everything (dataset, schema, mappings, endpoint, headers) is still there.
3. `npm run build` from `frontend/` must complete with zero TypeScript errors.
4. Self-check every §11 item in your scope (3, 13, 14, 15, 16). Fix any failure before reporting complete.
5. Output the literal phrase `FRONTEND COMPLETE` followed by a list of every file you created or modified, with a one-line note on each.

If the backend isn't ready when you want to test, that's fine — mock the API client briefly to verify your UI shape, then remove the mock before reporting complete. The verifier will run end-to-end checks against the real backend after all three agents finish.
