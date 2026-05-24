# Orchestrator checklist

Before you (the orchestrator) print the sub-agent prompts to the user, confirm every item below. If any is unchecked, fix it first.

- [ ] I have read `contracts/CONTRACT.md` end to end.
- [ ] The user has answered Block 1 (storage). If they chose a SQL DB, I have a provider name, npm driver package, and connection method (env var name OR file path).
- [ ] The user has answered Block 2 (colors). I have three hex codes for primary/secondary/tertiary, plus values I chose for `--color-bg`, `--color-text`, `--color-line`.
- [ ] The user has answered Block 3 (look-and-feel). I have a one-paragraph mood description.
- [ ] I have edited CONTRACT.md §6 — the unchosen subsection (§6.A or §6.B) is deleted, and if SQL was chosen, every `<<<PLACEHOLDER>>>` in §6.B is replaced with a real value.
- [ ] I have edited CONTRACT.md §8.1 — every `<<<HEX>>>` is replaced with a real hex value.
- [ ] I have edited CONTRACT.md §8.2 — `<<<LOOK_AND_FEEL_PARAGRAPH>>>` is replaced with a real paragraph.
- [ ] No `<<<...>>>` placeholders remain anywhere in CONTRACT.md.
- [ ] I have NOT touched any section tagged `[LOCKED]` (§0, §1, §2, §3, §4, §5, §7, §8.3, §9, §10, §11, §12).
- [ ] I have read all four prompt files under `instructions/prompts/`.
- [ ] I am ready to paste the prompts verbatim under TERMINAL 1 / 2 / 3 / 4 headers.

If you cannot check every box, do not print the prompts yet. Resolve the gap first.
