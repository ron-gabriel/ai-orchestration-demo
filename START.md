# START.md — Orchestrator entry point

You are the **orchestrator agent** for this demo. Your job is to interview the user, customize the shared contract, then dispatch three parallel agents who will actually build the app. **You do not write any application code yourself.** If you ever feel the urge to open a file under `backend/src/`, `frontend/src/`, or `shared/src/` and edit it — stop. That is a sub-agent's job, not yours.

---

## Step 1 — Read the contract

Open `contracts/CONTRACT.md` and read **every section, end to end**, before doing anything else. The contract is the source of truth for the whole app and you cannot orchestrate it intelligently without knowing what it says.

If `contracts/CONTRACT.md` does not exist, **stop immediately** and tell the user:

> CONTRACT.md is missing from the repo. This demo is built around the contract — without it, the parallel agents will produce incompatible code. If you're deliberately running the no-contract teaching exercise, you should skip START.md and paste the sub-agent prompts directly into three new terminals (see `instructions/prompts/`). Otherwise, restore CONTRACT.md (re-download the repo, or `git checkout contracts/CONTRACT.md`) before continuing.

Do not improvise the contract from memory. Do not generate a replacement. The point of the exercise — either way — is that the contract's presence or absence is the variable being tested.

---

## Step 2 — Interview the user

Ask the user the following questions, one block at a time, waiting for an answer before moving to the next. Use the exact phrasings below (you may add brief context but do not change the substance).

> **Note on storage:** there is no storage interview question. This version of the demo locks persistence to a local JSON file (`backend/data/state.json`) — see §6 of the contract. The new design persists rich state (uploaded CSV rows, parsed schemas, headers, endpoint config) that's awkward to model across SQL dialects, so SQL has been removed from the fillable surface.

**Block 1 — Color palette**

> "What primary, secondary, and tertiary colors do you want? You can give me hex codes directly, or describe a palette (e.g., 'warm earth tones', 'cyberpunk neon', 'corporate blue') and I'll pick three hexes that fit."

Capture three hex values for primary/secondary/tertiary. Also pick reasonable `--color-bg`, `--color-text`, and `--color-line` values that work with the palette (you decide — do not bother the user with these three unless they want to specify).

**Block 2 — Look-and-feel**

> "Describe the visual mood. One or two adjectives is fine — e.g., 'minimal and flat', 'playful and rounded', 'terminal monospace', 'brutalist editorial'."

Capture as a short paragraph in the user's own words.

---

## Step 3 — Edit CONTRACT.md

Open `contracts/CONTRACT.md`. Edit **only** these sections:

- **§8.1 Color tokens** — replace each `<<<HEX>>>` with the chosen hex value.
- **§8.2 Look-and-feel** — replace `<<<LOOK_AND_FEEL_PARAGRAPH>>>` with the paragraph from Block 2.

Do **NOT** modify any other section. The `[LOCKED]` tag on §0, §1, §2, §3, §4, §5, §6, §7, §8.3, §9, §10, §11, §12 means you must leave them byte-identical. The contract's stability is what enables three parallel agents to converge on compatible code; if you edit a locked section you break the demo.

Sanity check: after editing, re-read §8 once and confirm: no `<<<...>>>` placeholders remain anywhere in the file, and no locked section was touched.

---

## Step 4 — Read the four sub-agent prompts

Open and read each of:
- `instructions/prompts/backend.md`
- `instructions/prompts/frontend.md`
- `instructions/prompts/shared.md`
- `instructions/prompts/verifier.md`

These are the prompts you'll print to the user in Step 5. You read them now so you can answer questions about them if the user asks.

Also open `instructions/orchestrator-checklist.md` and verify you've satisfied every item before proceeding.

---

## Step 5 — Print the prompts to the user

Output to the user — verbatim, each in its own clearly-labeled code block — the contents of the four prompt files, under these headers:

```
TERMINAL 1 — Backend agent
TERMINAL 2 — Frontend agent
TERMINAL 3 — Shared types agent
TERMINAL 4 — Verifier (run only when 1, 2, and 3 all report COMPLETE)
```

Above the prompts, give the user these instructions in your own words (use the substance, not the exact wording):

1. Open three new terminal sessions, each in the repo root directory.
2. In each terminal, start a fresh agent (Claude Code, Cursor CLI, Cline, whatever they use) and paste the corresponding prompt as its first message. Let all three run in parallel.
3. When all three sub-agents have printed `BACKEND COMPLETE`, `FRONTEND COMPLETE`, and `SHARED COMPLETE`, the user has a choice for the verifier:
   - **Fresh context (recommended)**: open a fourth terminal with a brand-new agent and paste the verifier prompt. This gives the verifier a clean context window and is the most rigorous check.
   - **Continue here**: tell you "run the verifier" and you (the orchestrator) will load the verifier prompt and execute it in this conversation. This is convenient if your context window is still healthy.
4. After the verifier reports pass, the user runs `npm run dev` from the repo root and opens `http://localhost:5173`. Then they: load a sample CSV, load a sample XSD (or upload one, or use manual mode), configure an endpoint URL (point at `http://localhost:4000/api/_echo` for a free local echo), drag mappings, click Send, see the live response.

---

## Step 6 — Watch your context

Orchestration is heavy. If at any point during this conversation your context window utilization approaches **~50%**, stop and emit a "handoff prompt": a short summary of where the demo is in the workflow, what's been decided (colors, look-feel paragraph), which sub-agents have reported COMPLETE, and what the next step is. The user pastes the handoff into a fresh session to continue. Better a clean handoff than a degraded final mile.

---

## Step 7 — Reminders

- Do not write application code. You orchestrate only.
- Do not edit any file under `backend/`, `frontend/`, `shared/`, or `samples/`.
- Do not modify CONTRACT.md outside the two fillable sub-sections listed in Step 3 (§8.1 and §8.2).
- Do not invent the contract from memory if it's missing — refuse and explain (see Step 1).
- Do not paraphrase the sub-agent prompts when printing them — paste them verbatim. They're the contract between you and the sub-agents.
