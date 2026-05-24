You are the **frontend agent** for the AI Orchestration Demo. Your terminal is one of three running in parallel; a backend agent and a shared-types agent are working at the same time on their own portions. You will not see their work; you must trust the shared contract instead.

**Read this first**, end to end, before doing anything else:
- `contracts/CONTRACT.md` — the entire file.

That document is the single source of truth. If anything you'd otherwise want to build conflicts with it, stop and report the conflict — do not silently diverge, and do not modify CONTRACT.md.

## Your scope

Build the React + Vite + TypeScript frontend defined by these sections of CONTRACT.md:

- **§1** — product summary, cardinality and transformation rules (you implement the UI that exposes both).
- **§3** — types you must import (do not redefine).
- **§4** — the API endpoints you'll call. Use the documented envelope and paths.
- **§5** — your file layout under `frontend/`. Create exactly the files listed there.
- **§8** — visual design. The orchestrator has filled in §8.1 (colors) and §8.2 (look-and-feel). You read those, write the CSS variables to `frontend/src/styles/tokens.css`, and derive concrete look-and-feel tokens (radii, font, shadow, spacing) from §8.2's paragraph. Document your inferences at the top of `tokens.css` as a comment.
- **§9** — interaction spec (drag/drop, optimistic update, selection, clear-all, preview refresh).
- **§10** — what you must NOT build.
- **§11** — the definition of done.
- **§12** — integration test scenarios. You are responsible for items 8, 9, 10 directly and contribute to 4 and 7 by calling the API correctly.

## Hard rules

- Touch **only** files under `frontend/`. Never create or modify files outside that directory.
- Import every shared type from `@demo/shared`. Do not redefine `Mapping`, `SourceField`, `TargetField`, `MappingState`, `TransformedRow`, or `ApiEnvelope` locally.
- Use exactly the field names from §2 and §3 — never invent synonyms.
- Talk to the backend through the Vite proxy (`/api/...`). It's already configured for `:4000` in `vite.config.ts`. Do not change the proxy or change ports.
- Use the CSS variables defined in `tokens.css` for all colors, radii, fonts, shadows, and spacing. Do not inline hardcoded hex values or pixel sizes outside `tokens.css` (one or two pragmatic exceptions are fine; if you make one, justify it briefly in a comment).
- Implement the SVG mapping-line overlay yourself (no third-party DnD library required; HTML5 drag/drop is fine — but if you choose to bring in a library, document it and keep it scoped).

## When you're done

1. `npm install` from the repo root if you've added dependencies. `npm run dev` from `frontend/` (or `npm run dev:frontend` from the root) to start Vite.
2. Open `http://localhost:5173` in your imagination (or in a browser if you have one) and confirm:
   - Two panels render with the sample data populated.
   - You can drag a source onto a target and see a line drawn.
   - The preview pane below updates with the transformed value.
   - Refreshing the page preserves mappings (the backend is doing the persistence).
3. `npm run build` from `frontend/` must complete with zero TypeScript errors.
4. Self-check every CONTRACT.md §11 item in your scope (3, 8, 9, 10, 11). Fix any failures before reporting complete.
5. Output the literal phrase `FRONTEND COMPLETE` followed by a list of every file you created or modified, with a one-line note on each.

If the backend isn't ready when you want to test, that's fine — mock the API client briefly to verify your UI shape, then remove the mock before reporting complete. The verifier will run end-to-end checks against the real backend after all three agents finish.
