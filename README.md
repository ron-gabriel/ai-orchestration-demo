# AI Orchestration Demo

A teaching demo: **orchestrate three AI agents in parallel, using a shared `CONTRACT.md` as the coordination surface, to build a small full-stack app.** Then delete `CONTRACT.md` and try again — and watch the agents diverge into incompatible code. The contrast is the lesson.

## What the app is

A **CSV-to-HTTP-request mapping tool**.

- **Left panel:** load a CSV (bundled sample or your own upload) and see one *source field* per column, each showing the value from row 0.
- **Right panel:** load a target schema (bundled sample XSD, your own XSD upload, an example JSON object upload, or "manual mode" where you type field names one at a time).
- **Endpoint bar:** type a URL, pick `GET` or `POST`, pick a body format (`JSON` or `XML` — auto-set when you load a schema: XSDs default to XML, JSON examples default to JSON, and you can override either way), add any HTTP headers you want.
- **Map fields** by dragging a source onto a target. Many sources can map to one target (their values join with a space); each source maps to at most one target.
- **Live preview** below shows the prepared HTTP request — query string for `GET`, JSON body for `POST` — for the currently selected row.
- **Click Send** to actually fire the request and see the live response below. Point at the bundled `http://localhost:4000/api/_echo` to test without an external service.
- **State persists** to a local JSON file — refresh the page or restart the backend, and your dataset, schema, mappings, and endpoint config all survive.

The bundled samples are deliberately NOT a 1:1 rename. The customer CSV has 15 columns; the customer XSD has 8 fields, several of which require concatenating multiple CSV columns (`displayName = first_name + last_name`, `addressBlock = street + city + state + postal_code`). Mapping is real work, not just dragging left-to-right.

## Prerequisites

- Node 20+ and npm. (Node 20+ is required because the backend uses global `fetch`.)
- A coding-capable agent (Claude Code, Cursor, Cline, Aider, Codex, etc.).
- The ability to run **3 to 4 agent sessions in parallel** (three terminals for the parallel build agents, optionally a fourth for the verifier — or you can run the verifier in the same session as the orchestrator).
- Enough usage quota with your chosen agent for roughly 5–10 minutes of work per agent.
- No database or external service is needed. Storage is a local JSON file; the bundled `/api/_echo` endpoint lets you test the Send button without an external API.

## One-time setup

From the repo root:

```bash
npm install
```

This installs all three workspaces (`backend/`, `frontend/`, `shared/`) and wires up the `@demo/shared` workspace symlink.

To confirm the scaffold works before running the demo:

```bash
npm run dev:frontend
```

Open `http://localhost:5173` — you should see a placeholder page. (The backend isn't running yet because there's nothing built; that's intentional.) Stop the dev server with `Ctrl+C`.

## Run the demo — the happy path (with CONTRACT.md)

1. **Open an agent in this directory.** Whatever you use — `claude` CLI, Cursor, Cline, etc.
2. **Tell it:** "Read `START.md` and follow the instructions there."
3. **Answer its questions** — two blocks:
   - Colors: three hex codes (or describe a palette).
   - Look-and-feel: one or two adjectives describing the visual mood.
   (Storage is no longer interview-fillable; this version of the demo always persists to a local JSON file. See §6 of the contract.)
4. **Receive four prompts** from the orchestrator under headers `TERMINAL 1 / 2 / 3 / 4`. The first three are for parallel build agents (backend, frontend, shared types). The fourth is for the verifier.
5. **Open three new terminals**, each in this repo's root directory. In each, start a fresh agent session and paste the corresponding prompt (`TERMINAL 1` into the first, `TERMINAL 2` into the second, `TERMINAL 3` into the third). Let them all run in parallel.
6. **Wait** for each agent to print its `COMPLETE` line: `BACKEND COMPLETE`, `FRONTEND COMPLETE`, `SHARED COMPLETE`.
7. **Run the verifier.** Either open a fourth fresh terminal/agent and paste the `TERMINAL 4` prompt, *or* return to your orchestrator and tell it "run the verifier." The fresh-context option is more rigorous.
8. **Run the app.** From the repo root:
   ```bash
   npm run dev
   ```
   Open `http://localhost:5173`. From the source panel, load the `customers` sample CSV. From the target panel, load the `customer` sample XSD. Drag `first_name` and then `last_name` onto `displayName`; drag `email_primary` onto `contactEmail`. The Prepared Request below should show a POST body with `{"displayName": "Alice Nguyen", "contactEmail": "alice.nguyen@example.com"}`. Put `http://localhost:4000/api/_echo` in the URL bar and click **Send** — the response section should echo your request back. Refresh the page; everything persists.

## Run the demo without CONTRACT.md

This is the comparison case. **Make sure to reset the repo first** (see "Reset between runs" below).

1. **Delete the contract** entirely:
   ```bash
   rm contracts/CONTRACT.md
   ```
2. **Repeat steps 1–8 from the happy path above.**
   - When you point the orchestrator at `START.md`, it will detect the missing contract and tell you the demo is built around it. You have two choices: restore the contract, or proceed without it as the teaching exercise.
   - To proceed without: skip the orchestrator entirely and paste the three sub-agent prompts (`instructions/prompts/backend.md`, `frontend.md`, `shared.md`) directly into three terminals. Each will discover the contract is missing and will improvise — independently, with no shared vocabulary or API spec.
3. **Watch where the integration breaks.** Likely culprits:
   - Field names disagree: the backend's `source_field_id` vs the frontend's `sourceFieldId` vs the shared types agent's `srcId`.
   - The response envelope differs: bare arrays from one agent, `{ data: [...] }` from another.
   - Ports / CORS mismatch: backend on `:3000` while frontend expects `:4000`.
   - Cardinality differs: backend returns 409 on duplicate source; frontend assumes silent replace.
   - The Send button does nothing because the backend never built `/api/execute` — or built it with a different shape, or expected the row to be in the request body instead of a query parameter, or chose `PUT` instead of `POST`, etc.
   - Schema upload disagrees: one agent expected `multipart/form-data`, another expected base64-in-JSON; or `kind` vs `type` vs no discriminator at all between XSD and JSON uploads.

The point isn't *which* of these you hit on any given run. The point is that **without an enforced coordination surface, parallel agents make independent choices that don't compose.** With the contract, they converge. That's the lesson.

## Reset between runs

The demo is designed so you can run the no-contract scenario *after* the happy-path scenario without ambiguity. To restore the repo to ship state:

- **If you cloned this repo with git:**
  ```bash
  git checkout contracts/CONTRACT.md
  git clean -fd backend/src frontend/src shared/src
  ```
  This restores the contract and discards all the code that the sub-agents wrote on the previous run.

- **If you downloaded a zip:** re-download and unzip into a fresh directory. Don't try to "clean up" in place — agent-generated code accumulates in subtle places (extra imports, new files, modified configs) and the easiest reset is a fresh tree.

**Why is there no `CONTRACT.template.md` backup file?** Because any backup that ships in the repo would be discovered by the parallel agents during their codebase exploration and silently used as the contract — defeating the entire point of the no-contract scenario. The contract has to genuinely vanish for the lesson to land.

## Troubleshooting

- **`Cannot find module @rollup/rollup-<platform>-<arch>` on `vite build` or `npm run build`.** This is a [known npm bug](https://github.com/npm/cli/issues/4828) with platform-specific optional dependencies. Fix:
  ```bash
  rm -rf node_modules package-lock.json
  npm install
  ```
  If that doesn't work, install the binary explicitly: `npm install --include=optional` from the repo root. (You only hit this on `vite build`, not on `vite dev`, so you can usually defer fixing it until the frontend agent runs its build self-check.)

## Tips

- **Watch context size.** Orchestration is verbose. If your agent's context window is approaching 50% utilization at any point, ask it for a "handoff prompt" you can paste into a fresh session to continue. The orchestrator is the most context-heavy role — it reads the contract, runs the interview, prints four prompts, then (optionally) becomes the verifier. Running the verifier as a fresh fourth agent is the easiest way to avoid context exhaustion.
- **Trust the agents.** Once you paste a sub-agent's prompt, let it work. The contract is detailed enough that you shouldn't need to micromanage. If an agent does something surprising, that's the verifier's job to catch.
- **Don't peek at the other terminals.** The demo simulates real-world parallelism where you can't see what other contributors are doing. The contract is the only communication channel.

## Repository tour

```
ai-orchestration-demo/
├── README.md                       ← you are here
├── START.md                        ← agent entry point
├── contracts/
│   └── CONTRACT.md                 ← the shared coordination surface
├── instructions/
│   ├── orchestrator-checklist.md
│   └── prompts/
│       ├── backend.md              ← TERMINAL 1
│       ├── frontend.md             ← TERMINAL 2
│       ├── shared.md               ← TERMINAL 3
│       └── verifier.md             ← TERMINAL 4
├── samples/
│   ├── customers.csv, orders.csv   ← source data
│   └── customer.xsd, order.xsd     ← target schemas
├── backend/                        ← scaffold; backend agent builds it out
├── frontend/                       ← scaffold; frontend agent builds it out
└── shared/                         ← scaffold; shared-types agent builds it out
```
