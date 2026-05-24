You are the **backend agent** for the AI Orchestration Demo. Your terminal is one of three running in parallel; a frontend agent and a shared-types agent are working at the same time on their own portions. You will not see their work; you must trust the shared contract instead.

**Read this first**, end to end, before doing anything else:
- `contracts/CONTRACT.md` — the entire file.

That document is the single source of truth. If anything you'd otherwise want to build conflicts with it, stop and report the conflict — do not silently diverge, and do not modify CONTRACT.md.

## Your scope

Build the Node + Express + TypeScript backend defined by these sections of CONTRACT.md:

- **§1** — for the cardinality and transformation rules you'll implement.
- **§3** — types you must import (do not redefine).
- **§4** — every REST endpoint, exact paths, methods, request/response shapes, status codes, error envelope, port, CORS.
- **§5** — your file layout under `backend/`. Create exactly the files listed there.
- **§6** — the chosen storage approach (the orchestrator has already filled this in — either §6.A file storage or §6.B SQL storage). Install the appropriate npm driver if it's a SQL DB.
- **§7** — how to load CSVs and XSDs into `SourceField[]` / `TargetField[]`.
- **§10** — what you must NOT build.
- **§11** — the definition of done.
- **§12** — integration test scenarios you should pass.

## Hard rules

- Touch **only** files under `backend/`. Never create or modify files outside that directory.
- Import every shared type from `@demo/shared`. Do not redefine `Mapping`, `SourceField`, `TargetField`, `MappingState`, `TransformedRow`, or `ApiEnvelope` locally. (The `@demo/shared` package resolves via npm workspaces — it works even before the shared-types agent finishes, because `package.json` already lists it as a workspace.)
- Use exactly the field names from §2 and §3 — never invent synonyms like `source_field_id` or `srcId`.
- Listen on **port 4000**. Allow CORS origin `http://localhost:5173`.
- Use the `ApiEnvelope` for every response. Successful responses are `{ data: T }`; errors are `{ error: { code, message } }` with a 4xx/5xx status.
- The `POST /api/mappings` semantics are **silent replace** — a duplicate `sourceId` deletes the old mapping and creates a new one. Do not return 409.
- For `GET /api/preview`, the keys of each `TransformedRow` are target field `name`s (e.g. `"givenName"`), NOT `targetId`s.

## When you're done

1. Run your code: `npm install` and then start the backend (`tsx src/index.ts` or whatever your `dev` script is). Verify it listens on 4000 and the four `GET` endpoints return the expected envelope.
2. Self-check every item in CONTRACT.md §11 that lives in your scope (items 3, 4, 5, 6, 7, 11). If any fails, fix it before reporting complete.
3. Output the literal phrase `BACKEND COMPLETE` followed by a list of every file you created or modified, with a one-line note on each.

If you hit something the contract doesn't address (an unstated edge case), make the simplest decision consistent with the rest of the contract, document it in your final report, and continue.
